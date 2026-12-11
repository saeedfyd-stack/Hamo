# تقرير إصلاح المصادقة ولوحة الإدارة — 5YD - Study

> **تحديث لاحق:** تم نشر Backend فعليًا على `https://backend-production-07056212.up.railway.app` واختبار المصادقة والإدارة عليه، وتم بناء APK برابط HTTPS. راجع `PRODUCTION_DEPLOYMENT_AR.md` للنتائج النهائية. بقية هذا التقرير توثق مرحلة الإصلاح المحلية قبل النشر.

**التاريخ:** 2026-12-11  
**نطاق العمل:** تعديل المشروع الحالي المستخرج من `5YD-Study-Final-Source (2).zip` مع إبقاء الأرشيف الأصلي دون تغيير. لم يُنشأ مشروع جديد، ولم يُبنَ APK/AAB، ولم يُنشر Backend عام.

> **حالة النشر بصراحة:** الخادم أصبح قابلًا للبناء والتشغيل والنشر، وتم اختباره محليًا في وضع الإنتاج. لا يوجد حتى الآن عنوان HTTPS سحابي منشور ومختبر، لذلك لم يتم وضع أي رابط افتراضي داخل التطبيق ولم يُدَّعَ نجاح اتصال سحابي.

## 1. سبب المشكلة

1. يقرأ `app/build.gradle.kts:24-26` الخاصية `fiveyd.cloudBackendBaseUrl` مع قيمة افتراضية فارغة `""`. لم تكن هناك قيمة إنتاجية في `gradle.properties` ولا رابط محفوظ في DataStore.
2. يستخدم `NetworkModule.kt:71-72` القيمة المحلية ثم `BuildConfig.CLOUD_BACKEND_BASE_URL`. عند بقائهما فارغتين يوقف `HttpCloudGatewayClient` الطلب قبل الاتصال، وتظهر رسالة `Cloud backend endpoint is not configured` من `OfflineFirstAuthRepository`.
3. لم يكن هناك Backend منشور أو إعداد استضافة مكتمل. لذلك لم يكن من الصحيح استبدال الرسالة برابط تجريبي.
4. كان عميل Android يستدعي `POST /api/auth/google`، لكن الخادم لم يكن يحتوي على هذا المسار أو على تحقق حقيقي من Google ID Token.
5. لم يكن هناك نظام أدوار أو إدارة حسابات. إشراف المجتمع كان يعتمد على `COMMUNITY_ADMIN_EMAIL` / UID، مع بريد افتراضي مكتوب في المصدر، بدل دور موثوق محفوظ على السيرفر.
6. التخزين كان ملفات JSON غير مكتوبة بصورة ذرّية، وكانت وثائق النشر لا تمنع استخدام filesystem مؤقت. كما كان توثيق البريد واستعادة كلمة المرور يعيدان نجاحًا دون إرسال بريد حقيقي.
7. Firebase ليس سبب الرسالة: المصدر يحتوي على `google-services.json.template` بقيم placeholders، ولا يفعّل Google Services plugin أو Firebase Authentication في مسار الحسابات الحالي.

## 2. الإصلاحات والملفات المعدلة

### Backend — المصادقة والحسابات

- `backend-proxy-template/src/cloudRoutes.ts`
  - تسجيل طالب حقيقي بكلمة مرور `scrypt` مع salt عشوائي.
  - تسجيل دخول وخروج وجلسات أجهزة موقعة بـHMAC-SHA256 وانتهاء صلاحية.
  - إضافة `GET /api/auth/me` لإعادة التحقق من الحساب والدور.
  - إضافة `POST /api/auth/google` مع ربط الحساب بهوية Google على السيرفر.
  - منع أي دور قادم من التسجيل العام؛ كل حساب عام يبدأ `STUDENT`.
  - إضافة إدارة المستخدمين والأدوار والتعطيل وإلغاء الجلسات عبر `requireAdmin`.
  - حماية آخر Admin نشط من الإرجاع لطالب أو التعطيل أو الحذف.
  - كتابة المتجر بصورة ذرّية وبصلاحيات ملف `0600`، وعدم إرجاع hashes أو salts أو tokens إدارية في الاستجابات.
  - توثيق البريد واستعادة كلمة المرور برموز عشوائية أحادية الاستخدام، مخزنة كـSHA-256 hashes وتنتهي خلال 30 دقيقة. استعادة كلمة المرور تلغي الجلسات القديمة.
- `backend-proxy-template/src/googleAuth.ts` — **جديد**: تحقق حقيقي من توقيع Google و`audience` و`issuer` وانتهاء الرمز والبريد الموثّق.
- `backend-proxy-template/src/emailService.ts` — **جديد**: إرسال روابط التوثيق والاستعادة عبر SMTP، دون أسرار في Android.
- `backend-proxy-template/src/communityChatRoutes.ts`
  - إزالة البريد الافتراضي وقواعد Admin القديمة.
  - ربط الحذف/الكتم الإداري بـ`requireAdmin` والدور الحالي على السيرفر.
  - كتابة بيانات المجتمع بصورة ذرّية، ومنع token في WebSocket query string في وضع الإنتاج؛ يستخدم التطبيق Authorization header أصلًا.
- `backend-proxy-template/src/server.ts`
  - تمرير خدمات Google والبريد، وإضافة security headers و`trust proxy` الاختياري.
  - إضافة مؤشرات جاهزية Google والبريد إلى `/health`.
  - رفض بدء وضع الإنتاج دون `AUTH_TOKEN_SECRET` و`CLOUD_DATA_DIR` صريح.
  - الاستماع على `0.0.0.0` للنشر.
- `backend-proxy-template/scripts/bootstrap-admin.mjs` — **جديد**: أداة تفاعلية لإنشاء أول Admin دون إظهار أو حفظ كلمة المرور/مفتاح التهيئة.
- `backend-proxy-template/package.json` و`package-lock.json`: إضافة `google-auth-library` و`nodemailer` وأمر `admin:bootstrap`.
- `backend-proxy-template/test/authAdmin.integration.test.ts` — **جديد**: 7 مجموعات اختبار للمصادقة والإدارة والبريد وGoogle.
- `backend-proxy-template/test/communityChat.integration.test.ts`: تحديث اختبار الإشراف ليستخدم التهيئة الآمنة بدل البريد.

### النشر والإعداد

- `backend-proxy-template/render.yaml` — **جديد**: Blueprint بخدمة Docker، نسخة واحدة، health check، وقرص دائم.
- `backend-proxy-template/Dockerfile`: تجهيز مسارات القرص الدائم وصلاحيات مستخدم التشغيل.
- `backend-proxy-template/.env.example`: جميع متغيرات المصادقة وGoogle وSMTP والتخزين دون قيم سرية.
- `backend-proxy-template/README.md`: دليل النشر والربط وإنشاء Admin والاختبارات والقيود.
- `FIREBASE_SETUP.md`: تصحيح الفرق بين Google Identity وFirebase والـBackend الحالي.
- `docs/SECURE_CONFIGURATION_PHASE_13.md`: تحديث متطلبات التخزين والأسرار.
- `KNOWN_LIMITATIONS.md`: توضيح SMTP والقرص الدائم وعدم دعم multi-instance حاليًا.
- `README.md`: إضافة روابط الأدلة والتقرير.

### Android — الربط ولوحة الإدارة

- `app/src/main/java/com/fayed/study/core/network/cloud/CloudGatewayModels.kt`
  - إضافة الدور، بيانات `/me` و`/health` ونماذج الإدارة الآمنة.
  - حفظ رسالة HTTP 401 الفعلية بدل فقدانها.
- `app/src/main/java/com/fayed/study/core/network/cloud/CloudGatewayClient.kt`
  - ربط `/health` و`/me` ومسارات الإدارة.
  - استخدام `PATCH` الصحيح للدور والحالة.
  - إظهار رسالة السيرفر الفعلية، ورفض URLs التي تحتوي credentials/query/fragment.
- `app/src/main/java/com/fayed/study/domain/model/CloudAccountModels.kt`: إضافة `role` و`isAdmin` للجلسة.
- `app/src/main/java/com/fayed/study/domain/repository/AuthRepository.kt`: إضافة تحديث الجلسة من السيرفر.
- `app/src/main/java/com/fayed/study/data/repository/OfflineFirstAuthRepository.kt`
  - حفظ الدور القادم من السيرفر وتحديث الحساب عبر `/me`.
  - إنهاء الجلسة المحلية عند انتهائها أو تعطيل الحساب.
  - تحسين رسائل الأخطاء الفعلية.
- `app/src/main/java/com/fayed/study/data/repository/OfflineFirstCloudSyncRepository.kt`: تحسين رسالة 401 أثناء المزامنة.
- `app/src/main/java/com/fayed/study/feature/cloud/CloudAccountViewModel.kt`
  - فحص `/health` عند حفظ الرابط؛ لا يظهر نجاح اتصال إلا بعد استجابة صحيحة وجاهزية الحسابات.
  - تحديث الجلسة والدور، وإدارة المستخدمين والبحث والتعطيل وإلغاء الجلسات.
  - رسالة توثيق البريد توضح إرسال الرابط بدل ادعاء توثيقه فورًا.
- `app/src/main/java/com/fayed/study/feature/cloud/CloudSettingsScreen.kt`
  - إضافة **Account Administration** داخل الشاشة الحالية فقط عند تأكيد دور Admin.
  - البحث، الترقية/الإرجاع، التعطيل/التفعيل، وإلغاء الجلسات.
- `app/src/main/res/values/strings.xml` و`values-ar/strings.xml`: نصوص الإدارة بالعربية والإنجليزية.

### اختبارات Android المعدلة/المضافة

- `app/src/test/java/com/fayed/study/core/network/cloud/HttpCloudGatewayClientTest.kt` — **جديد**.
- `app/src/test/java/com/fayed/study/core/network/EndpointSecurityValidationTest.kt`.
- `app/src/test/java/com/fayed/study/data/repository/OfflineFirstAuthRepositoryTest.kt`.
- `app/src/test/java/com/fayed/study/data/repository/OfflineFirstCloudSyncRepositoryTest.kt`.
- `app/src/test/java/com/fayed/study/data/repository/OfflineSyncResilienceAndOcrValidationTest.kt`.

**لم يتم تعديل** `AuthScreens.kt` أو الألوان أو الأيقونات أو الخطوط أو ملفات التنقل. لم تُحذف مسارات المزامنة أو النسخ الاحتياطي أو المحادثة أو AI.

## 3. طريقة نشر Backend

التفاصيل الكاملة في `backend-proxy-template/README.md`. المسار المختصر باستخدام Render:

1. اجعل ملفات المشروع المستخرجة متاحة في المستودع الحالي؛ ملف ZIP وحده داخل GitHub لا يكفي لنشر المصدر.
2. اختر **New → Blueprint** وحدد `backend-proxy-template/render.yaml`.
3. استخدم خطة مدفوعة تدعم Persistent Disk، واحتفظ بـ**نسخة واحدة فقط** وقرص على `/var/lib/5yd-study`. القرص ضروري لأن التخزين الحالي ملفات ذرّية وليس قاعدة بيانات خارجية. مرجع Render عن الأقراص وعدم دعم تعدد النسخ: [4](https://render.com/docs/disks).
4. اضبط على الأقل:
   - `NODE_ENV=production`
   - `CLOUD_DATA_DIR=/var/lib/5yd-study`
   - `TRUST_PROXY=1`
   - `AUTH_TOKEN_SECRET` عشوائي مستقل (`openssl rand -hex 32`)
   - `ADMIN_BOOTSTRAP_SECRET` عشوائي مستقل لأول تهيئة فقط
   - `GOOGLE_WEB_CLIENT_ID` عند استخدام Google
   - `PUBLIC_BACKEND_URL` برابط النشر الحقيقي عند تفعيل SMTP
   - `GEMINI_API_KEY` فقط لميزات AI
5. انشر الخدمة ثم اختبر الرابط الحقيقي، دون نسخ placeholder:

   ```bash
   curl --fail --silent --show-error https://YOUR_REAL_SERVICE_HOST/health
   ```

   المطلوب للحسابات: `"ok":true` و`"cloudAccountsConfigured":true`. ولميزة Google: `"googleSignInConfigured":true`. ولرسائل البريد: `"emailDeliveryConfigured":true`.
6. أنشئ أول Admin، ثم احذف `ADMIN_BOOTSTRAP_SECRET` من إعدادات الاستضافة وأعد النشر.
7. اختبر إنشاء حساب طالب وتسجيل الدخول فعليًا على رابط HTTPS المنشور قبل اعتبار النشر مكتملًا.

يمكن استخدام VPS/Docker بدل Render مع نفس شرط القرص الدائم والنسخة الواحدة. لم تُختبر صورة Docker في هذه البيئة لأن Docker غير مثبت، لكن تم بناء TypeScript وتشغيل `dist/server.js` فعليًا.

## 4. ربط عنوان HTTPS بالتطبيق

1. افتح **Cloud & Account Settings → Configure Cloud Endpoint**، أو زر الإعداد الموجود في شاشة الدخول/التسجيل الحالية.
2. أدخل **الرابط الأساسي الحقيقي فقط** مثل الأصل الصادر من الاستضافة، دون `/health` أو `/api` ودون بيانات اعتماد أو query string.
3. احفظ. يستدعي التطبيق `/health`:
   - عند نجاح الاتصال وجاهزية الحسابات تظهر رسالة نجاح فعلية.
   - عند فشل الاتصال يحفظ الرابط مع رسالة توضح أن health check فشل.
   - إذا كان السر غير مضبوط تظهر رسالة تطلب إعداد `AUTH_TOKEN_SECRET` على السيرفر.
4. للبنايات اللاحقة يمكن استخدام الخصائص الحالية، وليس لتخزين أسرار:

   ```properties
   fiveyd.cloudBackendBaseUrl=https://YOUR_REAL_SERVICE_HOST
   fiveyd.aiProxyBaseUrl=https://YOUR_REAL_SERVICE_HOST
   fiveyd.googleWebClientId=YOUR_WEB_OAUTH_CLIENT_ID
   ```

لم يتم وضع قيمة افتراضية وهمية، ولم يُبنَ APK في هذه المهمة.

## 5. إنشاء أول حساب Admin بأمان

من جهاز إداري موثوق، بعد النشر وضبط `ADMIN_BOOTSTRAP_SECRET`:

```bash
cd backend-proxy-template
npm ci
npm run admin:bootstrap -- \
  --endpoint https://YOUR_REAL_SERVICE_HOST \
  --email admin@your-real-domain.example \
  --display-name "System Administrator"
```

- تطلب الأداة كلمة المرور ومفتاح التهيئة دون إظهارهما، ولا تحفظهما.
- تستدعي `/api/admin/bootstrap` وليس التسجيل العام.
- يجب أن يكون البريد غير مسجل مسبقًا. بعد دخول أول Admin يمكن ترقية طالب موجود من لوحة الإدارة.
- لا تعيد العملية session token، ويغلق المسار بعد وجود أول Admin ويعيد `409` لأي محاولة أخرى.
- كل عملية إدارية لاحقة تتحقق من الدور الحالي على السيرفر، حتى لو تغيرت واجهة Android أو أرسل العميل دورًا مزيفًا.

## 6. الاختبارات ونتائجها

| الاختبار | النتيجة |
| --- | --- |
| خط الأساس قبل التعديل — Backend | `23/23` ناجحة |
| `npm run build` للخادم | ناجح، TypeScript دون أخطاء |
| `npm test` النهائي للخادم | **30/30 ناجحة، 0 فشل، 0 تخطي** |
| `npm audit --audit-level=high` | **0 ثغرات معروفة** |
| `node --check scripts/bootstrap-admin.mjs` | ناجح |
| `./gradlew testDebugUnitTest` | **204/204 ناجحة، 0 فشل، 0 أخطاء، 0 تخطي** — `BUILD SUCCESSFUL` |
| تشغيل `dist/server.js` محليًا في `NODE_ENV=production` | ناجح على `127.0.0.1:8787` |
| `/health` المحلي | `ok=true` و`cloudAccountsConfigured=true` |
| إنشاء أول Admin بالأداة ثم login و`/me` وقائمة الإدارة | `201` للتهيئة، ثم `200` للعمليات الثلاث |
| محاولة طالب إرسال `role=ADMIN` | الحساب الناتج `STUDENT`، والوصول للإدارة `403` |
| البريد/الاستعادة | تدفق كامل ناجح بخدمة بريد اختبارية ورموز أحادية الاستخدام |
| Google | تدفق ناجح بموّهِم اختبار؛ رفض الرمز غير الصالح وإعدادات الخادم الناقصة |
| تطابق strings العربية/الإنجليزية | **1564/1564** مفتاحًا دون تكرار أو نقص |
| `render.yaml` | تم تحليله بنجاح باستخدام YAML parser |
| APK/AAB | لم يتم تشغيل assemble، ولا توجد ملفات APK/AAB في المصدر الناتج |

**لم يتم اختباره:** عنوان HTTPS منشور، Google OAuth حقيقي من جهاز، SMTP حقيقي، شهادات SHA-1/SHA-256 الخاصة بالتوقيع، اختبارات جهاز/emulator، أو بناء Docker. لذلك هذه العناصر ليست معلنة كناجحة.

## 7. إعدادات خارجية ما زالت مطلوبة

1. حساب استضافة HTTPS وخطة بقرص دائم، ونسخة Backend واحدة، ونسخ احتياطية للقرص.
2. أسرار إنتاج مستقلة لـ`AUTH_TOKEN_SECRET` و`ADMIN_BOOTSTRAP_SECRET`؛ لا ترسلها داخل المحادثة أو Android.
3. نشر فعلي ثم إدخال الرابط الحقيقي في التطبيق واختبار register/login/logout على الخدمة المنشورة.
4. Web OAuth Client ID مطابق في Google Cloud وAndroid والخادم، مع تسجيل package والشهادات الحقيقية.
5. SMTP موثّق إذا كانت رسائل توثيق البريد واستعادة كلمة المرور مطلوبة. بدونه تظهر رسالة إعداد صادقة ولا يدّعي التطبيق إرسال بريد.
6. `GEMINI_API_KEY` على السيرفر فقط إذا كانت ميزات AI السحابية مطلوبة.
7. Firebase اختياري في المسار الحالي؛ لا يلزم نقل الحسابات إليه. إذا فُعّلت خدمات Firebase لاحقًا، استخدم ملف `google-services.json` الرسمي وإعداد plugin المناسب.
8. عند الحاجة إلى أكثر من نسخة Backend أو scale مرتفع، يجب أولًا استبدال المتجر الحالي بقاعدة بيانات معاملات؛ هذا خارج الإصلاح الحالي ولم يُخفَ في الوثائق.

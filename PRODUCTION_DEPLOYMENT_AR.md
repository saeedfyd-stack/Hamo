# تقرير النشر الفعلي على HTTPS — 5YD - Study

**التاريخ:** 2026-12-11  
**الحالة:** تم نشر Backend حقيقي واختباره على HTTPS، وتم بناء Debug APK يحتوي على الرابط العام المختبر.

## 1. عنوان Backend المنشور

```text
https://backend-production-07056212.up.railway.app
```

فحص الصحة العام:

```text
https://backend-production-07056212.up.railway.app/health
```

الاستجابة الفعلية كانت HTTP `200` وتتضمن:

```json
{
  "ok": true,
  "cloudAccountsConfigured": true,
  "googleSignInConfigured": false,
  "emailDeliveryConfigured": false,
  "aiConfigured": false
}
```

الخدمة تعمل في مشروع Railway `5yd-study-backend` داخل خدمة `backend`. النشر النهائي `acfd133a-285b-462c-a1e3-07fdb57d356b` حالته `SUCCESS` ويستخدم `DOCKERFILE` وhealth check على `/health`.

## 2. التخزين والأسرار

- تم إنشاء Volume دائم وتركيبه على `/var/lib/5yd-study`.
- `CLOUD_DATA_DIR=/var/lib/5yd-study`.
- الخدمة تعمل بنسخة واحدة، بما يتوافق مع المتجر الحالي.
- يبدأ container لإصلاح ملكية مجلد البيانات ثم يُسقط صلاحيات root ويشغّل Node كمستخدم `node`.
- `AUTH_TOKEN_SECRET` عشوائي ومخزن في Railway فقط، ولم يدخل Android أو Git.
- تم إنشاء أول Admin ثم حذف `ADMIN_BOOTSTRAP_SECRET` من الاستضافة ومن الملف المحلي للأسرار.
- أصبح مسار التهيئة يعيد HTTP `503`؛ لا يمكن استخدامه لإنشاء Admin ثانٍ.
- بيانات دخول Admin موجودة فقط في `ADMIN_CREDENTIALS_LOCAL_ONLY.txt` خارج Git. يجب حفظها في مدير كلمات مرور ثم حذف الملف.

## 3. اختبارات تمت على الرابط المنشور نفسه

| العملية | النتيجة |
| --- | --- |
| `GET /health` | HTTP `200` و`ok=true` |
| إنشاء طالب مع إرسال `role=ADMIN` | HTTP `201` والدور الناتج `STUDENT` |
| وصول الطالب إلى `/api/admin/users` | HTTP `403` |
| تسجيل الدخول بالبريد وكلمة المرور | HTTP `200` |
| التحقق من الحساب عبر `/api/auth/me` | HTTP `200` |
| تسجيل الخروج | HTTP `200` |
| استخدام الجلسة بعد الخروج | HTTP `401` |
| إنشاء أول Admin | HTTP `201` و`role=ADMIN` |
| دخول Admin بعد redeploy | HTTP `200`، ما يؤكد بقاء بيانات الحساب على الـVolume |
| قائمة المستخدمين للـAdmin | HTTP `200` دون password hashes/salts/tokens |
| ترقية طالب إلى Admin | HTTP `200` وظهر الدور الجديد في `/me` |
| إرجاعه إلى طالب | HTTP `200` ثم أصبح وصوله الإداري `403` |
| تعطيل الحساب | HTTP `200` وأصبح `/me` يعيد `403` |
| تفعيل الحساب | HTTP `200` وسمح بتسجيل دخول جديد |
| إلغاء جلسات الحساب | HTTP `200` وأصبح الرمز القديم `401` |
| إعادة استخدام مسار bootstrap بعد حذف المفتاح | HTTP `503` |
| حذف حسابات الاختبار | HTTP `200`؛ لم تُترك حسابات طلاب اختبارية |

## 4. ربط Android بالرابط الحقيقي

تم تعديل `gradle.properties` ليحتوي على الأصل العام فقط، دون أي أسرار:

```properties
fiveyd.cloudBackendBaseUrl=https://backend-production-07056212.up.railway.app
fiveyd.aiProxyBaseUrl=https://backend-production-07056212.up.railway.app
```

وتأكدت القيم داخل `BuildConfig.java` الناتج أثناء البناء. لا يحتاج المستخدم إلى إدخال الرابط يدويًا في هذه النسخة من APK.

## 5. APK الناتج

- الملف: `5YD-Study-https-production-debug.apk`
- النوع: Debug APK موقّع بتوقيع Debug، وليس Release للنشر على المتجر.
- اختبارات Android: **204/204 ناجحة، 0 فشل، 0 تخطي**.
- `assembleDebug`: **BUILD SUCCESSFUL**.
- التحقق من التوقيع: APK Signature Scheme v2 ناجح.
- SHA-256:

```text
eae9c2cab30b388c801cb80c32b96e0a51c2e49687bedd1d6e063085d28184eb
```

## 6. ما تم تغييره للنشر

- `backend-proxy-template/docker-entrypoint.sh`: إصلاح ملكية الـVolume ثم إسقاط صلاحيات root.
- `backend-proxy-template/Dockerfile`: إضافة `su-exec` وentrypoint.
- `backend-proxy-template/railway.json`: إعداد Docker وhealth check.
- `backend-proxy-template/.gitignore`: منع رفع `node_modules` و`dist` والبيانات والأسرار.
- `gradle.properties`: إضافة رابط HTTPS العام المختبر.

## 7. إعدادات ما زالت خارج نطاق هذا النشر

1. **Google Sign-In:** يحتاج Web OAuth Client ID حقيقي ومطابق في `GOOGLE_WEB_CLIENT_ID` و`fiveyd.googleWebClientId`، مع تسجيل package والشهادات. لذلك `googleSignInConfigured=false` حاليًا.
2. **SMTP:** توثيق البريد واستعادة كلمة المرور يحتاجان إعدادات مزود بريد حقيقية. الخادم يعيد `503` بدل ادعاء إرسال رسائل.
3. **Gemini AI:** يحتاج `GEMINI_API_KEY` على السيرفر؛ `aiConfigured=false` حاليًا. ميزات Offline لا تتأثر.
4. **Release APK:** يحتاج keystore إنتاجيًا وتوقيع Release منفصلًا. الملف الحالي Debug للتجربة والتثبيت المباشر.

هذه العناصر لم يتم ادعاء نجاحها، أما HTTPS والمصادقة بالبريد وكلمة المرور ونظام Admin فتم اختبارها على الخدمة المنشورة فعليًا.

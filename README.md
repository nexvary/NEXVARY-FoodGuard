# NEXVARY FoodGuard | فود جارد

**دليل للأغذية على Android يساعدك على التعرّف على علامات التلف الظاهرة ومراجعة إرشادات التخزين.** ابحث عن الصنف، راجع ما تلاحظه، واستعن بصورة من الكاميرا أو المعرض. يعمل تقييم جودة الصورة على جهازك دون رفعها.

## لقطات من التطبيق

| الشاشة الرئيسية | دليل الأغذية | التحقق اليدوي |
| :---: | :---: | :---: |
| <img src="docs/screenshots/home-ar.png" width="220" alt="الشاشة الرئيسية العربية لتطبيق فود جارد"> | <img src="docs/screenshots/catalog-ar.png" width="220" alt="دليل الأغذية مع البحث والتصفية"> | <img src="docs/screenshots/scanner-ar.png" width="220" alt="شاشة الصورة وقائمة التحقق اليدوي"> |

التُقطت الصور أثناء تشغيل الإصدار التجريبي **0.7.0-rc2** على محاكي Android. [سجل التحقق على GitHub Actions](https://github.com/nexvary/NEXVARY-FoodGuard/actions/runs/44728076411)

## ماذا يمكنك أن تفعل؟

- **ابحث في دليل يضم 220 صنفًا عبر 10 فئات.** تصفّح الفواكه والخضروات واللحوم ومنتجات الألبان وغيرها، واطّلع على العلامات الظاهرة وإرشادات التخزين لكل صنف.
- **راجع ملاحظاتك خطوة بخطوة.** اختر صورة واستخدم قائمة التحقق لتسجيل ما لاحظته عن حالة الطعام والعبوة وظروف التخزين.
- **ارجع إلى تقييماتك السابقة.** يُحفظ السجل على الجهاز ويمكنك مسحه أو مشاركة ملخص نصي عبر Android. لا يرفق التطبيق الصورة الأصلية بالملخص.
- **استخدم التطبيق بلغتك.** يدعم العربية باتجاه من اليمين إلى اليسار، والإنجليزية والتركية والفرنسية والإسبانية والألمانية والإيطالية.

> فود جارد أداة توعوية. يقيّم التطبيق جودة الصورة ويساعدك على مراجعة ملاحظاتك. لا تستطيع الصورة إثبات أن الطعام آمن للأكل.

## عن المشروع

طُوّر التطبيق بـ Kotlin وJetpack Compose وMaterial 3، ويدعم Android 8.0 ‏(API 26) فأحدث. إصدار المستودع الحالي **0.7.0-rc2**، والكود منشور بترخيص [Apache 2.0](LICENSE). [بنية التطبيق](docs/ARCHITECTURE.md) · [الخصوصية](docs/PRIVACY.md) · [جاهزية بيانات الصور](docs/DATASET_READINESS.md)

<details>
<summary>تعليمات البناء والاختبار</summary>

## Build stack

- Android Gradle Plugin 9.4.0
- Gradle 9.6.0 in CI
- Kotlin 2.3.21
- JDK 17
- compileSdk / targetSdk 36
- minSdk 26

## Local build

The repository relies on CI-installed Gradle rather than committing a binary Gradle wrapper JAR. With JDK 17 and Gradle 9.6 installed:

```bash
gradle :app:testDebugUnitTest
gradle :app:lintDebug
gradle :app:assembleDebug
```

The APK is produced at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

تتوفر نتائج الاختبارات وملفات البناء في [GitHub Actions](https://github.com/nexvary/NEXVARY-FoodGuard/actions).

</details>

## تابع NEXVARY

[فيسبوك](https://www.facebook.com/share/14p9krEn5ij/) · [تويتر / X](https://x.com/Nexvary) · [الموقع الرسمي](https://nexvary.com/)

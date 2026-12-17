# مشروع APK Builder

تم ترتيب هذا المشروع تلقائياً بواسطة APK Builder.

## معلومات المشروع
- **الاسم:** MacTool-3.3.0-source.
- **النوع:** android
- **الحجم:** 312636 بايت
- **عدد الملفات:** 43
- **لغات البرمجة:** Java
- **درجة التحليل الذكي:** 100%
- **نظام البناء المختار:** Gradle Wrapper
- **سبب الاختيار:** إضافة Android في ملفات Gradle، AndroidManifest.xml (app/src/main/AndroidManifest.xml)، settings.gradle في الجذر، gradlew في الجذر، build.gradle في الجذر، Gradle Wrapper مكتمل

## خطة الفحص قبل البناء
- التحقق من نوع المشروع وملفات التعريف
- التحقق من AndroidManifest.xml وإعدادات Gradle
- التحقق من اكتمال Gradle Wrapper وصلاحيته
- تحديد نسخة Java وGradle وAndroid SDK المناسبة
- البناء ثم التحقق من سلامة APK
- استبعاد أسماء ملفات الاعتماد المعروفة قبل الرفع
- مشاريع فرعية مكتشفة: java@.، java@app

## التنظيم
- `APKBUILDER_PROJECT.md`: ملخص المشروع وطريقة تنظيمه.
- `.apkbuilder/project-info.json`: بيانات قابلة للقراءة آلياً.
- `.apkbuilder/analysis-report.md`: تقرير الفحص والاعتماديات والاختبارات.
- `.github/workflows/apk-builder.yml`: سير عمل البناء على GitHub Actions.

## أمر البناء المقترح
`./gradlew assembleDebug`

GAME TURBO X - Android Kotlin

تم تجهيز هذا المصدر لدمج Start.io Rewarded Video.

إعدادات Start.io:
- App ID: 211941551
- SDK: com.startapp:inapp-sdk:5.5.2
- صيغة الإعلان: AdMode.REWARDED_VIDEO
- مدة المكافأة المحلية: 4 ساعات
- لا تُضاف المكافأة إلا عند استدعاء VideoListener.onVideoCompleted().
- تم تعطيل Return Ads وSplash Ads حتى لا تظهر إعلانات تلقائية خارج زر المكافأة.

مهم:
1. هذا تعديل للمصدر وليس APK مبنياً.
2. لم يتم إجراء بناء Gradle أو اختبار إعلان فعلي في هذا السياق.
3. ظهور إعلان فعلي يعتمد على قبول التطبيق وحالة الحساب وتوفر مخزون إعلاني من Start.io.
4. التخزين الحالي للمكافأة محلي على الجهاز، ويمكن التلاعب به أو فقدانه عند حذف بيانات التطبيق. للإنتاج القوي يلزم تحقق خادمي.
5. أوضاع Turbo في التطبيق توصيات فقط، ولا ترفع فعلياً تردد CPU/GPU أو تفرض FPS على لعبة أخرى.

البناء:
- Android Studio
- JDK 17
- Android SDK 35
- Gradle 8.9 أو أحدث متوافق مع Android Gradle Plugin في المشروع.

مراجع التكامل الرسمية:
https://support.start.io/hc/en-us/articles/360014774799-Integration-via-Maven
https://github.com/StartApp-SDK/android-sdk-demo

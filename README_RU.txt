УНИТАЗНАЯ ГУСЕНИЦА — Android-проект

Это отдельное Android-приложение: игра запускается внутри собственного окна WebView,
не требует браузера и не требует подключения к интернету для самой игры.
Исходная игровая логика сохранена в app/src/main/assets/index.html.
Локальные рекорды, монеты, покупки и прогресс хранятся через localStorage WebView.

КАК ПОЛУЧИТЬ APK
1. Установи Android Studio.
2. Распакуй архив в отдельную папку.
3. В Android Studio выбери File → Open и укажи папку ToiletSnakeAndroid.
4. Дождись завершения Gradle Sync. Если Android Studio предложит установить Android SDK
   Platform 35 и Build Tools, согласись.
5. Для APK выбери Build → Build Bundle(s) / APK(s) → Build APK(s).
6. Готовый APK Android Studio покажет ссылкой в уведомлении; обычно он находится здесь:
   app/build/outputs/apk/debug/app-debug.apk

Для публикации в Google Play понадобится подписанный release-сборник:
Build → Generate Signed Bundle / APK.

ПРИМЕЧАНИЕ
В текущей среде нет Android SDK и Gradle, поэтому готовый бинарный APK здесь собрать
не получилось. Архив содержит Android Studio-проект, из которого APK собирается указанными
шагами. Название приложения: «Унитазная гусеница».

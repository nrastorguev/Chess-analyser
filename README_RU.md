# Шахматный разбор (Android APK)

Готовый проект Android Studio с встроенным приложением `chess_coach.html` (автономный WebView + быстрый движок + автоэкспорт с Chess.com).

## Способ 1: Android Studio (самый простой)
1. Скачай и установи **Android Studio** (https://developer.android.com/studio).
2. Распакуй этот архив в любую папку (без кириллицы в пути, например `C:\ChessCoachAndroid`).
3. Открой папку в Android Studio (**Open**). Дождись окончания синхронизации Gradle (1–2 минуты).
4. В верхнем меню нажми **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Когда сборка завершится, нажми **locate** в уведомлении — готовый файл лежит здесь:
   `app/build/outputs/apk/debug/app-debug.apk`.
6. Скопируй `app-debug.apk` на телефон, открой и разреши установку из неизвестных источников.

## Способ 2: Облачная сборка через GitHub Actions (без Android Studio)
В архив уже добавлен готовый файл `.github/workflows/build-apk.yml`.
Просто залей папку проекта в новый репозиторий на GitHub — во вкладке **Actions** автоматически соберётся и появится для скачивания `app-debug.apk`.

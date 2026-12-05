# Печной эксперт — сборка APK

Проект содержит Android-оболочку Capacitor и локальный каталог FERRUM (274 записи, прайс от 02.11.2026).

## Облачная сборка через GitHub Actions
1. Загрузите содержимое этой папки в новый GitHub-репозиторий.
2. Откройте **Actions** → **Build Android APK** → **Run workflow**.
3. После успешной сборки скачайте artifact `pechnoi-ekspert-debug-apk`.
4. Внутри будет `app-debug.apk` для установки и тестирования на Android.

## Локальная сборка
Требуются Node.js 22+, Java 21, Android Studio и Android SDK:
```bash
npm install
npx cap add android
npm run android:sync
cd android
./gradlew assembleDebug
```

## Текущие ограничения
- Включён FERRUM; Craft добавим следующим этапом.
- Расчёт прямых секций и подбор фасонных элементов предварительные; совместимость требует проверки продавцом по документации производителя.
- Цены и наличие проверяйте по действующему прайсу.
- APK в этой среде не собран: отсутствуют Android SDK и Gradle.

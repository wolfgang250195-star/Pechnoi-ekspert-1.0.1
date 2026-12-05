# Печной эксперт — подготовка Android

В проект добавлена конфигурация Capacitor. Веб-версия находится в `www/index.html`.

## Требования
- Node.js 22+ и npm
- Android Studio
- Android SDK (API 26 или новее)

## Создание Android-проекта (один раз)
```bash
npm install
npx cap add android
```

## Обновление веб-части и синхронизация
```bash
npm run android:sync
```

## Открытие в Android Studio
```bash
npm run android:open
```

В Android Studio выберите Build → Build Bundle(s) / APK(s) → Build APK(s).

## Важно
Сборка APK не была выполнена в текущей среде: здесь отсутствуют Android SDK и Gradle. Перед распространением нужно проверить приложение на реальном Android-устройстве, включая печать/экспорт файлов и локальное хранение. Расчёты дымохода остаются предварительными и не заменяют проектирование и проверку требований производителя и норм.

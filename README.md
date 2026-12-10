# fResell

Сгенерировано в **fBuild Builder**. Package: fworld.resell.fork

## Сборка APK

### Android Studio
Откройте эту папку в Android Studio и нажмите Run.

### Командная строка
Требуется JDK 17 и Android SDK.
```bash
gradle wrapper --gradle-version 8.7
./gradlew assembleDebug
```
APK: app/build/outputs/apk/debug/app-debug.apk

### GitHub Actions
Workflow `.github/workflows/build-apk.yml` собирает APK при push и pull request.

## Конфигурация
Все настройки приложения хранятся в `app/src/main/assets/config.json`
и применяются MainActivity при запуске.

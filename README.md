# CityPulse AI

CityPulse AI — прототип приложения для сообщений о проблемах городской инфраструктуры на Android.

## Текущий статус

Это пока **не готовая муниципальная система**. Исходный публичный репозиторий содержал только README и APK-релиз, поэтому файлы WebView и Android-моста были восстановлены из APK. Локальный клиент остаётся прототипом и не должен использоваться как официальное хранилище обращений.

В этой версии:

- демонстрационные учетные записи жителя, модератора и службы отключены;
- после передачи обращения модератору список обновляется перед дальнейшей обработкой;
- Android WebView блокирует смешанное содержимое и лишний доступ к поставщикам данных;
- признаки локальных административных ролей и локального анализа фотографий отключены;
- старый небезопасный модуль AI удалён из публичной версии.
- голосовой ответ настроен на спокойную русскую скорость и установленный русский голос Android;
- карта обновляет открытые заметки OpenStreetMap по текущей области с ограничением частоты запросов;
- проверка обращения показывает модератору объяснимые сигналы риска, а не выдает AI-оценку за доказательство.

## Состав репозитория

- `app/src/main/assets/` — файлы интерфейса WebView;
- `app/src/main/java/` — Android-мост WebView;
- `.gitignore` — защита от случайной загрузки секретов и локальных файлов.

Закрытая серверная часть находится отдельно в приватном репозитории:

`https://github.com/maskanazyan/citypulse-ai-private`

## Граница безопасности

Клиенту нельзя доверять роли, официальные даты, статусы, историю обработки или решения администрации. Для реального внедрения нужны корпоративная авторизация, закрытая база данных, защищённое хранилище фотографий, резервные копии, мониторинг, правила хранения данных и независимый аудит безопасности.

Публичная версия не содержит API-ключей, паролей, APK с обнаруженным ключом или персональных данных жителей.

## Важно

Полноценная общая очередь жалоб, авторизация модераторов, MFA и официальный AI-сервис работают только через закрытый backend. Локальный APK без подключения backend не может передавать обращения другим устройствам.

## Перенос на другой ноутбук

### 1. Скачать проект

Установите Git и выполните в PowerShell:

```powershell
git clone https://github.com/maskanazyan/citypulse-ai-public.git
cd citypulse-ai-public
```

Приватную серверную часть скачивайте только после входа в аккаунт с доступом:

```powershell
git clone https://github.com/maskanazyan/citypulse-ai-private.git
```

### 2. Установить Android Studio

Установите Android Studio с официального сайта Android Developers. В SDK Manager установите:

- Android SDK Platform 35;
- Android SDK Build-Tools 35;
- Android SDK Platform-Tools;
- Android SDK Command-line Tools.

Откройте папку `citypulse-ai-public` в Android Studio и дождитесь синхронизации Gradle.

### 3. Собрать APK

В Android Studio выберите `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`.

Или в PowerShell из корня проекта:

```powershell
./gradlew assembleDebug
```

APK появится по пути:

```text
app/build/outputs/apk/debug/app-debug.apk
```

Для установки на подключённый телефон:

```powershell
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Публичная версия использует отдельный пакет `app.citypulse.ai.v25`, поэтому устанавливается рядом со старой сборкой. Для настоящего обновления старого приложения нужен его оригинальный ключ подписи.

### 4. Запустить backend

Установите Node.js 20 или новее и PostgreSQL. Перейдите в каталог `backend` приватного репозитория:

```powershell
cd ..\citypulse-ai-private\backend
Copy-Item .env.example .env
npm install
psql "$env:DATABASE_URL" -f schema.sql
npm run check
npm start
```

Реальные значения `DATABASE_URL`, `JWT_SECRET`, AI-ключей и других секретов не копируйте в Git. Используйте переменные окружения, GitHub Actions Secrets или Vault.

### 5. Скачать готовый APK без сборки

Готовая сборка находится в GitHub Releases:

`https://github.com/maskanazyan/citypulse-ai-public/releases/tag/v2.5.2`

Прямая ссылка:

`https://github.com/maskanazyan/citypulse-ai-public/releases/download/v2.5.2/CityPulse_AI_2.5.2.apk`

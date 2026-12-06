# goden-do-releases

**Годен до** — релизы APK и список изменений.

Здесь публикуются готовые сборки приложения. Исходный код хранится в закрытом
репозитории.

## Как приложение узнаёт об обновлении

При запуске приложение запрашивает файл
[`latest.json`](https://raw.githubusercontent.com/adidasd40-maker/goden-do-releases/main/latest.json).
Если в нём номер версии больше установленного, показывается баннер:

- «Что нового» — список изменений;
- **Скачать** — открывает APK из последнего релиза;
- **Позже** — напоминание откладывается до следующего запуска.

## Скачать последнюю версию

👉 [Последний релиз](https://github.com/adidasd40-maker/goden-do-releases/releases/latest)

Файл APK: `goden-do.apk`

## Формат latest.json

```json
{
  "versionCode": 42,
  "versionName": "4.2.0-beta",
  "changelog": "• что нового",
  "apkUrl": "https://github.com/.../releases/latest/download/goden-do.apk",
  "publishedAt": "2026-12-06T22:00:00Z",
  "minVersionCode": 1,
  "mandatory": false
}
```

| Поле | Назначение |
|---|---|
| `versionCode` | целовое число версии, сравнивается с установленной |
| `versionName` | версия для показа пользователю |
| `changelog` | список изменений |
| `apkUrl` | прямая ссылка на APK |
| `publishedAt` | дата публикации |
| `minVersionCode` | минимально допустимая версия |
| `mandatory` | обязательность обновления |

## Установка вручную

1. Скачайте `goden-do.apk`.
2. Разрешите установку из неизвестного источника.
3. Установите поверх старой версии — данные сохранятся.

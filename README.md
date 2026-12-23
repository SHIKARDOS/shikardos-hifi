# Hi-Fi Shikardos

Официальные релизы Android-плеера **Hi-Fi Shikardos**.

- Сайт: https://shikardos.net
- Полный мануал: https://shikardos.net/hifi-manual.html
- Купить лицензию: https://shikardos.net/hifi-buy.html
- Последний релиз: https://github.com/SHIKARDOS/shikardos-hifi/releases/latest
- Зеркало (прямая ссылка на APK): https://cloud.mail.ru/public/UAPb/afTpGYmkG
- Папка в Облаке Mail.ru: https://cloud.mail.ru/public/9nD1/aNpKotcU8

## Как выглядит плеер

Один трек — три настроения плеера. На этих экранах — Hi‑Fi Shikardos, трек «Код без ошибок» (Shikardos · Melody) и виниловая обложка «Мелодия». Тема «Умная» берёт оттенок интерфейса с обложки.

| День | Ночь | Умная |
|---|---|---|
| <img src="screenshots/hifi-main-day.webp" width="250" alt="Hi-Fi Shikardos, тема День, трек Код без ошибок"> | <img src="screenshots/hifi-main-night.webp" width="250" alt="Hi-Fi Shikardos, тема Ночь"> | <img src="screenshots/hifi-main-smart.webp" width="250" alt="Hi-Fi Shikardos, тема Умная"> |

| Медиатека · альбом Melody | Медиатека · Ночь | Тракт |
|---|---|---|
| <img src="screenshots/hifi-album-day.webp" width="250" alt="Медиатека Hi-Fi Shikardos: альбом Melody, трек Код без ошибок"> | <img src="screenshots/hifi-album-night.webp" width="250" alt="Альбом Melody в ночной теме Hi-Fi Shikardos"> | <img src="screenshots/hifi-tract-day.webp" width="250" alt="Тракт Hi-Fi Shikardos: FLAC 96 кГц 24 бита"> |

Больше экранов — в [полном мануале](https://shikardos.net/hifi-manual.html).

Пошаговые фотоуроки Honor с рамками и пояснениями: [PEq, TONE, STAGE, REVERB, PREAMP, L/R, AutoEq, темы, таймер, настройки и лицензия](MANUAL-HONOR-PHOTO-1.0.4.md). Все 10 новых глав также на сайте: https://shikardos.net/hifi-manual.html#s20

## Скачать

Готовый APK прикреплён к разделу **Releases**. Контрольная сумма SHA-256
лежит рядом с файлом и в `SHA256SUMS`.

Версия 1.0.5 (versionCode 457), Android 8.0+.

В 1.0.5 добавлена поддержка CUE: одиночные аудиофайлы с листом, многофайловые
листы и встроенный Cuesheet в APEv2 у WavPack/APE. Дорожки CUE имеют свои
границы и длительность, работают в очереди, избранном, плейлистах и при
выводе через VULAN/USB-ЦАП. CUE читается из публичных папок Mail.ru и
Яндекс.Диска. В медиатеке появилась подписанная кнопка «К текущему» во всех
списках, переходы к текущему из корней «Папки»/«Исполнители» и сохранение
последней папки и позиции прокрутки. Лимит переносов лицензии увеличен до 33.

## Установка

1. Скачайте APK и разрешите установку из выбранного браузера/файлового менеджера.
2. Если Honor показывает проверку безопасности — дождитесь окончания и пройдите
   предложенные окна: «Продолжить установку», «Всё равно установить» и синюю ссылку
   **Allow installation** в тексте предупреждения. Если появится Google Play
   Защита — нажмите «Проверить», затем «Установить».
3. На Huawei встроенный браузер может зависать на скачивании APK — откройте ссылку
   в Chrome и подтвердите «Всё равно скачать».
4. После установки: **Настройки → Лицензия**.

Первые 14 дней бесплатны. Лицензия бессрочная, 800 ₽, привязана к одному
телефону; перенос на новый телефон — до 33 раз. Ключ проверяется офлайн.

## Исходный код

В этом репозитории публикуются только готовые APK и документация.
Исходный код приложения здесь не опубликован.

## Проверка файла

Для версии 1.0.5 (vc457):

```
d2a687c9640f48a14e6bfa0d95a0359d382b4c059dc8ab4569344583892638bd  SHIKARDOS-HiFi-1.0.5-vc457.apk
```

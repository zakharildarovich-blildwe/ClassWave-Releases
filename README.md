# ClassWave для Windows

Мессенджер для класса с чатами, передачей файлов, голосовыми сообщениями и звонками.

**[Скачать установщик для Windows 10 и 11 x64](https://github.com/zakharildarovich-blildwe/ClassWave-Releases/releases/latest/download/ClassWave-Setup.exe)** · [Все версии](https://github.com/zakharildarovich-blildwe/ClassWave-Releases/releases) · [Открыть в браузере](https://classwave.ildarka-iskhakov.chatgpt.site/)

## Установка

1. Скачайте `ClassWave-Setup.exe`. Запустите установщик для текущего пользователя Windows. Для работы интерфейса нужен Microsoft Edge WebView2 Runtime.
2. Откройте ClassWave через меню «Пуск». Войдите по почте и паролю или создайте аккаунт.
3. Чтобы присоединиться к классу, введите код приглашения от его создателя.

## Обновления

При переходе с версий 1.1.0 и 1.2.0 один раз скачайте установщик вручную. Начиная с 1.2.1 ClassWave проверяет выпуски на GitHub при запуске и каждые 30 минут. Если вверху появилась кнопка **Обновить**, завершите звонок, сохраните незаконченные записи и нажмите её. Подтвердите установку после загрузки. Установить новую версию вручную можно по ссылке выше.

## Проверка загрузки

Установщик без цифровой подписи издателя. Публикуем контрольную сумму SHA-256 в файле [ClassWave-Setup.sha256](https://github.com/zakharildarovich-blildwe/ClassWave-Releases/releases/latest/download/ClassWave-Setup.sha256). Для проверки откройте PowerShell в папке загрузки и сравните результат команды с суммой для той же версии.

```powershell
Get-FileHash -LiteralPath .\ClassWave-Setup.exe -Algorithm SHA256
```

Этот репозиторий предназначен для распространения выпусков ClassWave.

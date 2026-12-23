# Zvumi

<img src="docs/icon.png" width="128" alt="Zvumi icon">

[English](#english) · [Русский](#русский)

![Zvumi player](docs/player.jpg)

## English

Zvumi (called Veyra before version 4.0) is a music player for Windows and Android. You don't need an account and there are no ads. An account (a username and a password, no email) is only for chats and listening together, and you can skip it. Type a song once and it searches SoundCloud, YouTube Music, Spotify and Deezer at the same time, then plays whatever you pick right in the app. The interface comes in English and Russian (Settings, Interface, Language).

### Download

Grab the latest build from [Releases](https://github.com/d4nvix/Zvumi/releases/latest). There's an installer for Windows, a zip if you'd rather not install anything, and an APK for Android.

### What it does

- One search box for SoundCloud, YouTube Music, Spotify and Deezer. Each result has a small icon showing where it came from, and you can turn platforms off.
- Spotify and Deezer don't let other apps stream their audio, so Zvumi finds the same song on YouTube Music and plays that. If YouTube Music doesn't have it, it tries SoundCloud. It goes for the original upload and skips sped up versions and reuploads.
- "My wave" keeps playing music in your taste with no end. You can switch it to favorites, new stuff, popular or discoveries. There's also radio built from your favorite artists, and a "For you" strip that pulls tracks from all four platforms.
- Synced lyrics. If the timing is off, nudge it with `[` and `]`, or paste your own lyrics.
- An equalizer with bass, vocals and treble sliders, plus presets, slowed, speed up, nightcore, reverb and 8D.
- Vocals off and karaoke. A slider mutes the vocals live while the lyrics fill the screen. It is not a neural network, so some songs keep an echo.
- Section repeat, smooth transitions between songs, and lyric cards you can drop into a chat.
- 119 themes in 16 styles: Windows 95, a terminal, a handheld console, comics, Material 3 and more. A rat, a cat or your own GIF dances at the bottom while music plays.
- A look editor. The app stays live on screen while you change the background photo, colors, shapes, menu and font. There are 12 palettes and 8 pictures drawn for Zvumi, or use your own photo. The player has its own look, separate from the app, and you can save your own themes for both.
- A marketplace with plugins. Every plugin has a live preview that shows what it does. You can make your own with sliders or CSS (plugins only change the look) and publish it for everyone.
- Your own face: 12 expressions in any color.
- Backgrounds: a lava lamp, gradients or the cover of the current track. The whole app can also pick up the cover's colors.
- Find people by username and send them messages, stickers, photos, GIFs and tracks that play right in the chat, or listen to the same music together.
- Voice calls with people you already chat with. The sound goes straight between the two devices. Both of you need Zvumi open, and on some networks a call may not connect.
- A list of people who like the same artists as you.
- TikTok hits, new releases and 28 genres, refreshed every day.
- Folders for saved songs, and import from Spotify, YouTube Music, Apple Music, Deezer, SoundCloud or a plain text list.
- Playlists with cover art, a mini player with volume, a visualizer and a vinyl mode for the cover.
- On PC it can show what you're playing in Discord, and it has global hotkeys and track notifications.

| Home | Look editor | Marketplace |
| --- | --- | --- |
| ![Home](docs/home.jpg) | ![Look editor](docs/editor.jpg) | ![Marketplace](docs/market.jpg) |

![Themes](docs/themes.jpg)

<img src="docs/phone.jpg" width="860" alt="Zvumi on a phone: home, the look editor, a chat with a photo and search">

### Before you install

- The installer isn't signed, so Windows SmartScreen will probably warn you the first time. Click "More info", then "Run anyway".
- The APK isn't on Google Play, so Android will ask you to allow installs from this source.
- On Android, YouTube tracks may pause when you minimize the app, and the equalizer does not affect them.
- Zvumi doesn't host any music. Every track streams from the platform it's on.

### Copyright

© 2026 d4nvix. All rights reserved.

Zvumi is free to use, but it is not open source. You may not copy, modify, sell or redistribute it without permission. Sharing a link to this page is fine. The full terms are in [LICENSE.txt](LICENSE.txt).

## Русский

Zvumi (до версии 4.0 назывался Veyra) это музыкальный плеер для Windows и Android. Регистрироваться не нужно, рекламы нет. Аккаунт (username и пароль, без почты) нужен только для чатов и совместного прослушивания, его можно пропустить. Пишешь название один раз, и он ищет сразу на SoundCloud, YouTube Music, Spotify и Deezer, а выбранный трек играет прямо в приложении. Интерфейс на русском и английском (Настройки, Интерфейс, Язык).

### Скачать

Свежая сборка лежит в [Releases](https://github.com/d4nvix/Zvumi/releases/latest). Там установщик для Windows, zip для тех, кто не хочет ничего устанавливать, и APK для Android.

### Что умеет

- Одна строка поиска на SoundCloud, YouTube Music, Spotify и Deezer. У каждого результата значок площадки, лишние площадки можно выключить.
- Spotify и Deezer не дают другим приложениям играть свой звук, поэтому Zvumi находит этот же трек на YouTube Music и включает его. Если там его нет, ищет на SoundCloud. Берёт оригинал, а sped up и перезаливы пропускает.
- «Моя волна» играет музыку под твой вкус без конца. Её можно переключить на любимое, новое, популярное или открытия. Ещё есть радио по любимым исполнителям и лента «Для тебя» с треками со всех четырёх площадок.
- Тексты песен с синхронизацией. Если строки опаздывают, подвинь их клавишами `[` и `]` или вставь свой текст.
- Эквалайзер с ползунками басов, голоса и высоких, пресеты, slowed, speed up, nightcore, реверб и 8D.
- Режим без голоса и караоке. Ползунок глушит голос на лету, а текст идёт на весь экран. Это не нейросеть, на части песен остаётся эхо.
- Прокси HTTP и SOCKS5 в версии для ПК и проверка, какие площадки открываются. Адрес прокси нужен свой. На Android нужен включённый VPN.
- Повтор куска песни, плавная смена песен и карточка со строчкой, которую можно кинуть в чат.
- 119 тем в 16 стилях: Windows 95, терминал, карманная консоль, комикс, Material 3 и другие. Внизу экрана под музыку танцует крыса, кот или твоя гифка.
- Редактор вида. Приложение остаётся живым на экране, а ты меняешь фото на фоне, цвета, формы, меню и шрифт. Внутри 12 палитр и 8 картинок, нарисованных для Zvumi, или ставь своё фото. У плеера свой вид отдельно от приложения, и свои темы можно сохранять для обоих.
- Маркетплейс с плагинами. У каждого плагина живой показ того, что он делает. Свой можно собрать ползунками или на CSS (плагины меняют только внешний вид) и выложить для всех.
- Своё лицо: 12 выражений любого цвета.
- Фоны: лава-лампа, градиенты или обложка текущего трека. Всё приложение может перекрашиваться в цвета обложки.
- Можно найти человека по username, отправить ему сообщение, стикер, фото, гифку или трек, который играет прямо в чате, или слушать музыку вместе.
- Звонки голосом тем, с кем уже переписываешься. Звук идёт напрямую между двумя устройствами. Zvumi должен быть открыт у обоих, а в некоторых сетях звонок может не соединиться.
- Список людей, которым нравятся те же исполнители, что и тебе.
- Хиты тиктока, новинки и 28 жанров, обновляются каждый день.
- Папки для сохранённых песен и перенос музыки из Spotify, YouTube Music, Apple Music, Deezer, SoundCloud или обычным списком.
- Плейлисты с обложками, мини-плеер с громкостью, визуализатор и обложка-пластинка.
- На ПК показывает в Discord, что играет, работают глобальные горячие клавиши и уведомления о треке.

### Перед установкой

- У установщика нет подписи, поэтому Windows SmartScreen скорее всего предупредит при первом запуске. Нажми «Подробнее», потом «Выполнить в любом случае».
- APK не из Google Play, Android попросит разрешить установку из этого источника.
- На Android треки с YouTube могут вставать на паузу, когда сворачиваешь приложение, и эквалайзер на них не действует.
- Сам Zvumi музыку не хранит. Каждый трек идёт с той площадки, где он лежит.

### Авторские права

© 2026 d4nvix. Все права защищены.

Пользоваться Zvumi можно бесплатно, но это не open source. Копировать, менять, продавать и распространять приложение без разрешения нельзя. Делиться ссылкой на эту страницу можно. Полные условия в [LICENSE.txt](LICENSE.txt).

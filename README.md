[![Мимо. Пропуск рекламы на Rutube и VK Видео](mimo.png)](https://vincere-mori.github.io/mimo/)

<p align="center">
  <a href="https://vincere-mori.github.io/mimo/#iphone"><img width="31%" src="ios.png" alt="Установить в Safari на iPhone"></a>
  <a href="https://vincere-mori.github.io/mimo/android/"><img width="31%" src="android.png" alt="Установить в Firefox на Android"></a>
  <a href="https://vincere-mori.github.io/mimo/#pc"><img width="31%" src="pc.png" alt="Установить в Chrome, Яндекс Браузере или Firefox на ПК"></a>
</p>

**[Скачать Мимо 1.4.0 для ПК (ZIP)](https://github.com/vincere-mori/mimo/releases/latest/download/mimo.zip)** / [Открыть инструкцию для своего браузера](https://vincere-mori.github.io/mimo/)

<a id="firefox"></a>
<details>
<summary><strong>Установка на ПК</strong> / Chrome, Яндекс Браузер и Firefox</summary>

Для всех трёх браузеров нужен один и тот же архив `mimo.zip`

**Chrome и Яндекс Браузер**

1. Распакуй ZIP в папку, которую не будешь удалять.
2. Открой `chrome://extensions` в Chrome или `browser://extensions` в Яндекс Браузере.
3. Включи «Режим разработчика», нажми «Загрузить распакованное расширение» и выбери папку с `manifest.json`.

**Firefox**

1. Открой `about:debugging#/runtime/this-firefox`.
2. Нажми «Загрузить временное дополнение» и выбери ZIP без распаковки. После перезапуска Firefox повтори оба шага.

**После установки** обнови вкладку с видео. В меню Мимо можно добавить свои таймкоды.

</details>

На компьютере Мимо блокирует запросы видеорекламы на Rutube и VK Видео. Если плеер всё же загрузил отдельную рекламу, Мимо скрывает её, выключает звук и пытается пропустить ролик.

На телефоне работает скрипт без сетевой блокировки. Обе версии скрывают баннеры и пропускают интеграции по таймкодам из описания. Нажми **«Вернуть»**, если хочешь посмотреть пропущенный фрагмент.

Открывай видео в браузере. В приложениях Rutube и VK Видео Мимо не работает.

<details>
<summary><strong>Как обновить Мимо</strong></summary>

- **Chrome и Яндекс Браузер.** Распакуй новый ZIP поверх файлов в прежней папке. На [странице установки](https://vincere-mori.github.io/mimo/#pc) скопируй адрес для своего браузера, открой его и нажми кнопку перезагрузки на карточке Мимо.
- **Firefox на ПК.** Перезапусти браузер и загрузи новый ZIP как временное дополнение.
- **iPhone.** [Открой скрипт в Safari](https://vincere-mori.github.io/mimo/mimo.user.js), выбери Userscripts в меню страницы и нажми **Tap to re-install**. Подтверди установку.
- **Android.** [Открой скрипт в Firefox](https://vincere-mori.github.io/mimo/mimo.user.js) и подтверди обновление в Violentmonkey.

Обнови вкладку с видео

</details>

### Установка по QR-коду

<p align="center"><img src="phones.png" width="408" alt="Слева скрипт для Safari на iPhone, справа установка для Firefox на Android"></p>

<a id="iphone"></a>
<details>
<summary><strong>iPhone</strong> / Как установить в Safari</summary>

1. Установи [Userscripts](https://apps.apple.com/app/userscripts/id1463298887) и один раз открой приложение.
2. В меню Safari слева от адреса нажми «Управлять расширениями» и включи Userscripts.
3. [Открой Мимо в Safari](https://vincere-mori.github.io/mimo/mimo.user.js) или отсканируй код для iPhone. Если сканер открыл предпросмотр, нажми на компас.
4. На странице с кодом выбери в меню **Userscripts** и подтверди установку кнопкой **Install**. Зелёная строка [Tap to re-install](iphone/installed.jpg) означает, что скрипт уже установлен.
5. Разреши Userscripts работать на Rutube и VK Видео. Обнови вкладку с роликом.

<p align="center">
  <a href="iphone/app-store.jpg"><img src="iphone/app-store.jpg" width="30%" alt="Userscripts в App Store"></a>
  <a href="iphone/menu.jpg"><img src="iphone/menu.jpg" width="30%" alt="Userscripts в меню Safari"></a>
  <a href="iphone/install.jpg"><img src="iphone/install.jpg" width="30%" alt="Подтверждение установки Мимо"></a>
</p>

Если Safari скачал файл, открой Userscripts и нажми на путь к папке скриптов. В «Файлах» перемести `mimo.user.js` из «Загрузок» в эту папку.

</details>

<a id="android"></a>
<details>
<summary><strong>Android</strong> / Установка через Violentmonkey</summary>

Для установки скрипта в Firefox понадобится Violentmonkey. Он запрашивает доступ ко всем сайтам, чтобы запускать пользовательские скрипты. Сам скрипт Мимо запускается только на Rutube и сайтах VK.

1. [Открой установку](https://vincere-mori.github.io/mimo/android/) в [Firefox](https://play.google.com/store/apps/details?id=org.mozilla.firefox). Если код открылся в Chrome, нажми «Открыть в Firefox».
2. Добавь [Violentmonkey](https://addons.mozilla.org/ru/firefox/addon/violentmonkey/) в Firefox и вернись сюда.
3. [Установи Мимо](https://vincere-mori.github.io/mimo/mimo.user.js). После [подтверждения установки](android/installed.png) обнови вкладку с видео.

</details>

[Сообщить о проблеме](https://github.com/vincere-mori/mimo/issues/new) / [Скачать файлы вручную](https://github.com/vincere-mori/mimo/releases/latest)

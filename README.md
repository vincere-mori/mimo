[![Мимо. Пропуск рекламы на Rutube и VK Видео](mimo.png)](https://vincere-mori.github.io/mimo/)

Мимо скрывает баннеры и пропускает рекламные интеграции по таймкодам из описания видео. Если хочешь посмотреть пропущенный фрагмент, нажми **«Вернуть»**.

Открывай видео в браузере. В приложениях Rutube и VK Видео Мимо не работает.

## Установка

<p align="center">
  <a href="https://vincere-mori.github.io/mimo/#pc"><img width="31%" src="pc.png" alt="Установить в Chrome, Яндекс Браузере или Firefox на ПК"></a>
  <a href="https://vincere-mori.github.io/mimo/#iphone"><img width="31%" src="ios.png" alt="Установить в Safari на iPhone"></a>
  <a href="https://vincere-mori.github.io/mimo/android/"><img width="31%" src="android.png" alt="Установить в Firefox на Android"></a>
</p>

### На компьютере

Расширение блокирует запросы видеорекламы. Если плеер всё же загрузил отдельный рекламный ролик, Мимо скрывает его, выключает звук и пытается пропустить.

<a id="firefox"></a>

**[Добавить в Firefox](https://vincere-mori.github.io/mimo/mimo-firefox.xpi)**

Открой ссылку в Firefox и подтверди установку. Мимо останется после перезапуска. Если раньше ставил временную версию, сначала перезапусти браузер.

<details>
<summary>Firefox скачал файл вместо установки</summary>

Открой «Дополнения и темы», нажми на шестерёнку и выбери «Установить дополнение из файла…». Укажи скачанный `mimo-firefox.xpi`.

</details>

**[Скачать для Chrome и Яндекс Браузера (ZIP)](https://github.com/vincere-mori/mimo/releases/latest/download/mimo.zip)**

<details>
<summary>Как установить из папки</summary>

1. Распакуй ZIP в папку, которую не будешь удалять.
2. Открой `chrome://extensions` в Chrome или `browser://extensions` в Яндекс Браузере.
3. Включи «Режим разработчика», нажми «Загрузить распакованное расширение» и выбери папку с `manifest.json`.

</details>

После установки обнови вкладку с видео. В меню Мимо можно добавить свои таймкоды.

### На телефоне

На Android установи расширение в Firefox. На iPhone открой скрипт в Safari через Userscripts.

<p align="center"><img src="phones.png" width="448" alt="Слева QR-код скрипта для iPhone, справа инструкция и скачивание XPI для Firefox на Android"></p>

<a id="iphone"></a>
<details>
<summary><strong>iPhone</strong> / Safari</summary>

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
<summary><strong>Android</strong> / Firefox</summary>

Нужен [Firefox для Android](https://play.google.com/store/apps/details?id=org.mozilla.firefox) версии 142 или новее. Если раньше ставил Мимо как скрипт, отключи его, чтобы две копии не работали одновременно.

1. [Скачай Мимо для Android (XPI)](https://github.com/vincere-mori/mimo/releases/download/v1.4.0/mimo-firefox.xpi). Оставь файл в «Загрузках».
2. В Firefox открой **Настройки >> О Firefox** и быстро нажми на логотип Firefox **5 раз**.
3. Вернись в настройки. В разделе «Дополнительно» нажми **«Установить расширение из файла»**.
4. Выбери `mimo-firefox.xpi` в «Недавних» или «Загрузках» и нажми **«Добавить»**. Обнови вкладку с видео.

<p align="center">
  <a href="android/about.png"><img src="android/about.png" width="30%" alt="Нажми пять раз на логотип Firefox"></a>
  <a href="android/settings.png"><img src="android/settings.png" width="30%" alt="Новый пункт Install extension from file в настройках"></a>
  <a href="android/installed.png"><img src="android/installed.png" width="30%" alt="Мимо включено после перезапуска Firefox"></a>
</p>

</details>

## Обновление и помощь

<details>
<summary><strong>Как обновить Мимо</strong></summary>

- **Chrome и Яндекс Браузер.** Распакуй новый ZIP в прежнюю папку с заменой файлов. На странице расширений нажми кнопку перезагрузки на карточке Мимо.
- **Firefox на ПК.** [Открой новый XPI в Firefox](https://vincere-mori.github.io/mimo/mimo-firefox.xpi) и подтверди обновление.
- **iPhone.** [Открой скрипт в Safari](https://vincere-mori.github.io/mimo/mimo.user.js), выбери Userscripts в меню страницы и нажми **Tap to re-install**. Подтверди установку.
- **Android.** [Скачай свежий XPI](https://github.com/vincere-mori/mimo/releases/latest/download/mimo-firefox.xpi) и выбери его в настройках Firefox через «Установить расширение из файла».

После обновления перезагрузи вкладку с видео

</details>

[Скачать файлы вручную](https://github.com/vincere-mori/mimo/releases/latest) / [Сообщить о проблеме](https://github.com/vincere-mori/mimo/issues/new)

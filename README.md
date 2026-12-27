![Мимо для Firefox и Safari. Слева QR-код скрипта для iPhone, справа установка на Android](mimo.png)

<p align="center">
  <a href="#iphone"><strong>iPhone</strong></a>
  &nbsp; / &nbsp;
  <a href="#android"><strong>Android</strong></a>
  &nbsp; / &nbsp;
  <a href="#firefox"><strong>Firefox на ПК</strong></a>
</p>

Мимо пропускает рекламу в плеере Rutube и VK Видео и скрывает баннеры. Если в описании есть таймкоды рекламы, Мимо перемотает ролик до следующей главы. Нажми «Вернуть», если хочешь посмотреть пропущенный фрагмент.

Открывай видео в браузере. В приложениях Rutube и VK Видео Мимо не работает.

<a id="iphone"></a>
## Safari на iPhone

1. Установи [Userscripts из App Store](https://apps.apple.com/app/userscripts/id1463298887) и один раз открой приложение.
2. В Safari нажми значок меню слева от адреса. Выбери **«Управлять расширениями»** и включи **Userscripts**.
3. [Открой скрипт «Мимо» в Safari](https://vincere-mori.github.io/mimo/mimo.user.js) или отсканируй код для iPhone. Если видишь текст скрипта, всё правильно. В окне сканера нажми на компас, чтобы перейти в Safari.
4. В меню страницы выбери **Userscripts**, нажми на предложение установить скрипт, прокрути окно вниз и нажми **Install**.
5. Открой ролик на [Rutube](https://rutube.ru/) или [VK Видео](https://vkvideo.ru/). Разреши Userscripts доступ к сайту и обнови вкладку. Для второго сайта повтори этот шаг.

<p align="center">
  <a href="iphone/app-store.jpg"><img src="iphone/app-store.jpg" width="30%" alt="Userscripts от Justin Wasack в App Store"></a>
  <a href="iphone/menu.jpg"><img src="iphone/menu.jpg" width="30%" alt="Меню страницы Safari с пунктами Userscripts и Управлять расширениями"></a>
  <a href="iphone/install.jpg"><img src="iphone/install.jpg" width="30%" alt="Окно Install Userscript с названием Мимо для Rutube и VK"></a>
</p>

<details>
<summary>Safari скачал файл вместо открытия страницы</summary>

Открой приложение Userscripts и нажми на путь к папке скриптов. В «Файлах» перемести [mimo.user.js](https://github.com/vincere-mori/mimo/releases/download/v1.3.0/mimo.user.js) из «Загрузок» в эту папку. Переходи к шагу 5.

</details>

<details>
<summary>Вижу зелёную строку «Tap to re-install»</summary>

Скрипт уже установлен. Нажми синюю галочку и открой видео.

<img src="iphone/installed.jpg" width="270" alt="Зелёная строка Userscript Installed подтверждает установку">

</details>

<details>
<summary>Как проверить, что всё работает</summary>

На странице видео открой Userscripts. В списке должен быть включён «Мимо для Rutube и VK». Если его нет, проверь папку в приложении Userscripts и имя файла. Оно должно заканчиваться на `.user.js` без `.txt`.

В [этом ролике на Rutube](https://rutube.ru/video/3ed5c5e7936721d6a0743c671004b9f2/) начни просмотр с 03:15. Если таймкоды доступны, на 03:20 плеер перейдёт к 04:00. Кнопка «Вернуть» отменит пропуск.

</details>

<a id="android"></a>
## Firefox на Android

[Открыть установку на Android](https://vincere-mori.github.io/mimo/android/)

1. Открой страницу в [Firefox](https://play.google.com/store/apps/details?id=org.mozilla.firefox). В Chrome на Android расширения не поддерживаются.
2. Установи [Violentmonkey](https://addons.mozilla.org/ru/firefox/addon/violentmonkey/) из каталога Mozilla и вернись сюда.
3. [Открой «Мимо»](https://vincere-mori.github.io/mimo/mimo.user.js) в Firefox и подтверди установку в окне Violentmonkey. Если он уже установлен, достаточно этого шага.

На телефоне скрипт пропускает рекламу автоматически. Свои таймкоды можно добавлять в полной версии расширения для Firefox. Достаточно одного варианта установки.

<a id="firefox"></a>
## Firefox на ПК

Ждём публикации в [каталоге Mozilla](https://addons.mozilla.org/ru/firefox/addon/мимо-для-rutube-и-vk-видео/). До этого страница может не открываться.

На ПК можно установить Мимо временно. [Скачай ZIP для Firefox](https://github.com/vincere-mori/mimo/releases/latest/download/mimo-firefox.zip), открой `about:debugging#/runtime/this-firefox`, нажми «Загрузить временное дополнение» и выбери архив целиком. Обнови вкладку с видео. После перезапуска браузера архив нужно загрузить снова.

[Сообщить о проблеме](https://github.com/vincere-mori/mimo/issues/new)

[![Мимо для Firefox и Safari. QR-код открывает инструкцию для iPhone](mimo.png)](#iphone)

<p align="center">
  <a href="#iphone"><strong>Safari на iPhone</strong></a>
  &nbsp; / &nbsp;
  <a href="#firefox"><strong>Firefox на ПК и Android</strong></a>
</p>

Мимо пропускает рекламу в плеере Rutube и VK Видео и скрывает баннеры. Если в описании есть таймкоды рекламы, Мимо перемотает ролик до следующей главы. Нажми «Вернуть», если хочешь посмотреть пропущенный фрагмент.

Открывай видео в браузере. В приложениях Rutube и VK Видео Мимо не работает.

<a id="iphone"></a>
## Safari на iPhone

Открой эту страницу в Safari. Установка бесплатная, компьютер не понадобится.

1. Установи [Userscripts из App Store](https://apps.apple.com/app/userscripts/id1463298887). Открой приложение и нажми на путь к папке скриптов. Запомни, где она находится.
2. В Safari нажми значок меню слева от адреса. Выбери **«Управлять расширениями»** и включи **Userscripts**.
3. [Скачай mimo.user.js](https://github.com/vincere-mori/mimo/releases/download/v1.3.0/mimo.user.js). В приложении «Файлы» открой «Загрузки», зажми файл и выбери **«Переместить»**. Укажи папку из первого шага.
4. Открой ролик на [Rutube](https://rutube.ru/) или [VK Видео](https://vkvideo.ru/) в Safari. В меню страницы выбери **Userscripts**, разреши доступ к сайту и обнови вкладку. Для второго сайта повтори этот шаг.

<p align="center">
  <a href="iphone/app-store.jpg"><img src="iphone/app-store.jpg" width="30%" alt="Userscripts от Justin Wasack в App Store"></a>
  <a href="iphone/menu.jpg"><img src="iphone/menu.jpg" width="30%" alt="Меню страницы Safari с пунктами Userscripts и Управлять расширениями"></a>
  <a href="iphone/install.jpg"><img src="iphone/install.jpg" width="30%" alt="Окно Install Userscript с названием Мимо для Rutube и VK"></a>
</p>

**Если открылся текст скрипта**, как на втором снимке, копировать код не нужно. Открой меню Safari >> Userscripts, нажми на предложение установить скрипт, прокрути окно вниз и нажми **Install**. После этого переходи к шагу 4.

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

<a id="firefox"></a>
## Firefox на ПК и Android

Ждём публикации в [каталоге Mozilla](https://addons.mozilla.org/ru/firefox/addon/мимо-для-rutube-и-vk-видео/). До этого страница может не открываться.

На ПК можно установить Мимо временно. [Скачай ZIP для Firefox](https://github.com/vincere-mori/mimo/releases/latest/download/mimo-firefox.zip), открой `about:debugging#/runtime/this-firefox`, нажми «Загрузить временное дополнение» и выбери архив целиком. Обнови вкладку с видео. После перезапуска браузера архив нужно загрузить снова.

В Firefox можно добавить свои таймкоды в меню Мимо. Они сохраняются в браузере. В Safari на iPhone пропуск работает автоматически, без ручных отметок.

[Сообщить о проблеме](https://github.com/vincere-mori/mimo/issues/new)

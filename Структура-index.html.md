Структурно [index.html](https://github.com/dot-cat/creative_assistant_web/blob/master/index.html) состоит из:
 - блок подключения файлов стилей
 - блок подключения файлов скриптов
 - блок основной разметки страницы
***
### Подключение файлов стилей ###
Подключаются файлы, описывающие стили сайта (папка [css](https://github.com/dot-cat/creative_assistant_web/tree/desigh-v0.3/css) в корневом каталоге сайта), основные файлы изображений (папка [images](https://github.com/dot-cat/creative_assistant_web/tree/desigh-v0.3/images) в корневом каталоге сайта):
 - файл иконки — [favicon.png](https://github.com/dot-cat/creative_assistant_web/blob/desigh-v0.3/images/favicon.png), иконка во вкладке браузера;
 - файл стилей — [all.css](https://github.com/dot-cat/creative_assistant_web/blob/desigh-v0.3/css/all.css), содержащий стили сетки сайта;
 - файл стилей — [header.css](https://github.com/dot-cat/creative_assistant_web/blob/desigh-v0.3/css/header.css), содержащий стили шапки сайта;
 - файл стилей — [rooms_box.css](https://github.com/dot-cat/creative_assistant_web/blob/desigh-v0.3/css/rooms_box.css), содержащий стили отображения комнат;
 - файл стилей — [footer.css](https://github.com/dot-cat/creative_assistant_web/blob/desigh-v0.3/css/footer.css), содержащий стили подвала сайта.
***
### Подключение файлов скриптов ###
Подключаются файлы используемых js-библиотек (папка [libraries](https://github.com/dot-cat/creative_assistant_web/tree/desigh-v0.3/js) в каталоге [js](https://github.com/dot-cat/creative_assistant_web/tree/desigh-v0.3/js)), файлы собственных скриптов (папка [js]() в корневом каталоге):
 - файл библиотеки —[jquery.js](https://github.com/dot-cat/creative_assistant_web/blob/desigh-v0.3/js/jquery-2.2.0.min.js), библиотека jQuery
 - файл скриптов — [main.js](https://github.com/dot-cat/creative_assistant_web/blob/desigh-v0.3/js/main.js), файл с основными скриптами сайта
***
### Основная разметка страницы" ###
Отображена html-разметка страницы. Элемент

    <div class="all"></div>
    
является контейнером всех отображаемых пользователю элементов сайта. В нем размещено 3 основных области страницы сайта:
    
    <div class="all">
        <header><header>            // шапка страницы
        <div class="main"></div>    // контент страницы
        <footer><footer>            // подвал страницы
    </div>
Каждый из этих элементов содержит в себе
    
    <div class="wrapper"></div>.
    
Это обертка для всех дочерних элементов задающая одинаковое горизонтальное расположение для всего контента сайта.
***
### Header — шапка сайта. ###
Содержит в себе блок навигации

    <header>
        <div class="wrapper">
            <nav class="navigation"></nav>
        </div>
    </header>
    
Todo...
***
### Main — основной контент сайта ###
Содержит в себе следующие блоки:

    <div class="main">
        <div class="wrapper">
            <ul class="rooms_list"></ul>
            <div class="rooms_box"></div>
            <div class="messages"></div>
        </div>
    </div>

***Rooms list*** — содержит список всех комнат для выбора блока управления объектами в выбранной комнате. Отдельный пункт в списке отображен элементом списка, который содержит в себе заголовок с названием комнаты.
    
    <li class="list_item" name="название комнаты">
        <h2>название комнаты</h2>
    </li>
    
***Rooms box*** — содержит блоки управления объектами во всех комнатах. Отдельный элемент в блоке комнат отображен элементом 
    
    <div class="room_item" name="название комнаты" id="идентификатор комнаты">
    </div>
    
который содержит в себе блоки управления каждым объектом в комнате.

Messages — содержит сообщение отправленные на сервер и полученные от сервера.
***
### Footer — подвал сайта. ###
Todo...
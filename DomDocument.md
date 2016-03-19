Класс для взаимодействия со страницей.

#### constructor
На вход принимает объект - текущую тему.

#### loadTheme
Возвращает промис, который выполнится когда все ресурсы(скрипты, стили и т.д.) темы будут загружены.
````js
domDocument.loadTheme().then(() => { /* code here */ })
````

#### setBlock
Устанавливает содержимое блока на странице. На вход принимает название блока и строку html. Блоком на странице является элемент с id="\<block name\>-block"
````js
domDocument.setBlock('main', html)
````

#### setTitle
Устанавливает title страницы

#### setMeta
На вход принимает строку с html, где html содержит мета-тэги. Для создания мета-тэгов в приложении есть модуль [мета](https://github.com/one-more/sprute/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-Meta). 
````js
domDocument.setMeta([
    new meta.Description('cool page description'),
    new meta.Keywords(['cool', 'page', 'keywords'])
].reduce((meta, obj) => `${meta}\n${obj.toString()}`, ''));
````

#### initViews
На вход принимает массив с путями к файлам с view-классами. Пути относительные от theme.viewsPath.
````js
domDocument.initViews(['awesome-view', 'cools/cool-view'])
````
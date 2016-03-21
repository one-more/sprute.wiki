Базовый класс для сущностей View.

#### constructor
Принимает на вход объект текущей темы.

#### el
Свойство. Может быть как css селектором, так и DOM элементом. Если не задано, будет создан DOM элемент со свойствами tagName, className, id и attributes. Если ни одино из свойств не представлено, будет создан пустой div.

#### tagName
Свойство. Значение по умолчанию div.

#### className
Свойство.

#### id
Свойство.

#### attributes
Свойство. Хэш атрибутов DOM элемента.

#### $el
Свойство. jquery объект c элементом View сущности.

#### events
Хэш событий, привязываемых к DOM элементу.
````js
class CoolView extends BaseView {
    get events() {
        return {
            'click': 'greet',
            'focus [name="name"]': () => { /* code here */ }
        }
    }

    greet() {
        alert('hello!') 
    }
}
````

#### setElement
Устанавливает новый элемент для View.

#### $
Обертка для `this.$el.find`

#### render
Интерфейсный метод. Должен быть реализован классом-потомком.

#### remove
Удаляет DOM эелемент.

#### setTemplateDir
Устанавливает директории, где хранятся шаблоны.
````js
//add one directory
this.setTemplateDir(theme.templatesPath+'/some-dir')

//add array of directories
this.setTemplateDir([
    theme.templatesPath+'/some-dir',
    theme.templatesPath+'/some-other-dir'
])
````

#### addTemplateDir
Добавляет директорию к списку директорий, в которых хранятся шаблоны.

#### getTemplate
Принимает на вход название файла шаблона и хэш с данными, возвращает скомпилированный шаблон. Для компиляции шаблонов используется компонент [templateEngine](https://github.com/one-more/sprute/wiki/%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82-templateEngine)
````js
render() {
     return this.getTemplate('index.tpl.html', { someVar: 1 })
}
````
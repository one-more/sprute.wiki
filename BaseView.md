Базовый класс для сущностей View.

#### constructor
Принимает на вход объект текущей темы.

#### el
Свойство. Может быть как css селектором, так и DOM элементом. Если не задано, будет создан DOM элемент со свойствами tagName, className, id и attributes. Если ни один из аттрибутов не представлен, будет создан пустой div.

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

Класс, реализующий роутер.

#### constructor
Принимает на вход хэш с аттрибутами. Аттрибуты будут присвоены создаваемому объекту. Если среди аттрибутов есть ключ route - роутер будет обрабатывать соответствующий адрес.
````js
class Router extends BaseRouter {
    index(req, res) { /* rendering code here */ }
}
new Router({
    routes: {
        '/': 'index'
    }
})
```` 
#### loadPage
Принимает на вход объект класса [DomDocument](https://github.com/one-more/sprute/wiki/DomDocument) и response объект. 
````js
this.loadPage(domDocument, res)
````
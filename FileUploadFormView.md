Класс расширяет [FormView](https://github.com/one-more/sprute/wiki/FormView). Переопределяет методы сериализации и отправки данных форм с типом содержимого [multipart/form-data](https://ru.wikipedia.org/wiki/Multipart/form-data)

#### events
Добавляет обработчик события change для [type=file]

#### concatFiles
Если равен true, при выборе файлов в инпуте они добавляются к файлам, выбранным ранее. Значение по умолчанию - true.

#### onFileSelect
Входной параметр - инпут.
Вызывается при выборе файлов в инпуте.

#### removeFile
Входной параметр - файл.
Удаляет файл из списка фалов view.

#### clearFiles
Очистить список файлов view.

#### formDataFileName
Входные параметры - файл, инпут.
Позволяет задать название файла при отправке на сервер.
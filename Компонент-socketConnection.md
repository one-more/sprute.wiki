В качестве драйвера используется socket.io. 

Пример:
```js
app.get('socketConnection').emit('event', data);

app.get('socketConnection').emit('event', data, response => { /* code */ });

app..get('socketConnection').on('event', data => { /* code */ });

app..get('socketConnection').on('event', (data, callback) => { /* code */ });
```
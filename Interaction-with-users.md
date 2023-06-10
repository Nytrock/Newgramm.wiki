# Взаимодействие с пользователями
Через API можно создавать пользователя, удалять его, получать информацию о конкретном пользователе или о всех сразу.

## Создание пользователя
Чтобы создать нового пользователя, необходимо на адрес https://newgramm.pythonanywhere.com/api/users отправить json такого формата:

```shell
{
    "name": "Имя пользователя",
    "description": "Описание аккаунта",
    "age": Возраст пользователя, 
    "email": "Почта пользователя",
    "password": "Пароль от аккаунта", 
    "themes": "1,2,3,5,7"
}
```

Последний ключ - themes, является опциональным и обозначает, какие темы интересны пользователю. Значение должно представлять собой список из айди тем через запятую. Список тем и их айди можно найти [здесь](https://github.com/Nytrock/Newgramm/wiki/List-of-themes). <br><br>
Если пользователь будет успешно создан, после запроса будет получен такой json-файл:
```shell
{
    "success": "OK"
}
```
Пример создания пользователя:
```shell
    from requests import post

    post("https://newgramm.pythonanywhere.com/api/users", json={"name": "DTEAA",
                                                                "description": "Один из создателей этого всего",
                                                                "age": 17, 
                                                                "email": "ya_hz@mail.ru",
                                                                "password": "yandex_lyceum", 
                                                                "themes": "1"}).json()
```

## Удаление пользователя
Чтобы удалить пользователя, нужно отправить запрос на удаление на адрес https://newgramm.pythonanywhere.com/api/users/id/password, где id - айди пользователя, passsword - пароль от аккаунта. Пример:
```shell
    from requests import delete

    delete("https://newgramm.pythonanywhere.com/api/users/3/qwerty").json()
```

## Получение информации о всех пользователях
Чтобы получить информацию обо всех пользователях, сделайте get запрос на адрес https://newgramm.pythonanywhere.com/api/users. В итоге будет получен json такого формата:
```shell
{
    "users":
    [   
        {
            "id": 0,
            "age": 17, 
            "description": "Описание аккаунта 1",
            "email": "Почта пользователя 1",
            "name": "Имя пользователя 1",
            "number_of_posts": 1,
            "subscribers": "1,2,3,5,7"
            "subscriptions": "3,4,5,6,8,9,10,2,11,12,13,14,"
        },
        {
            "id": 1,
            "age": 34, 
            "description": "Описание аккаунта 1",
            "email": "Почта пользователя 1",
            "name": "Имя пользователя 1",
            "number_of_posts": 1,
            "subscribers": "2,1,4,6,10,"
            "subscriptions": "2,3,1,"
        },
        ...
    ]
}
```
subscribers - список айди людей через запятую, подписанных на пользователя<br>
subscriptions - список айди людей через запятую, на которых подписан пользователь<br>
Остальные ключи, думаю, понятны.<br>

Пример запроса:
```shell
    from requests import get

    get("https://newgramm.pythonanywhere.com/api/users").json()
```

## Получение информации о пользователе
Чтобы получить информацию о конкретном пользователе, нужно сделать get запрос на адрес https://newgramm.pythonanywhere.com/api/users/id, где id - айди пользователя. В итоге будет получен такой json-файл:
```shell
{
    "user":
    {
        "age": 17, 
        "description": "Описание аккаунта",
        "email": "Почта пользователя",
        "name": "Имя пользователя",
        "number_of_posts": 1,
        "subscribers": "1,2,3,5,7"
        "subscriptions": "3,4,5,6,8,9,10,2,11,12,13,14,"
    }
}
```
Пример запроса:
```shell
    from requests import get

    get("https://newgramm.pythonanywhere.com/api/users/1").json()
```

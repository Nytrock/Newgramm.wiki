# Взаимодействие с комментариями
Через API можно создавать комментарий, удалять его, получать информацию о конкретном комментарии или о всех сразу.

## Создание комментария
Чтобы создать новый комментарий, необходимо на адрес https://newgramm.pythonanywhere.com/api/comments отправить json такого формата:

```shell
{
    "user_id": "Айди пишущего комментарий пользователя",
    "post_id": "Айди поста, под которым пишут комментарий",
    "text": "Текст комментария",
    "password": "Пароль от аккаунта", 
}
```
Если комментарий будет успешно создан, после запроса будет получен такой json-файл:
```shell
{
    "success": "OK"
}
```
Пример создания комментария:
```shell
    from requests import post

    post("https://newgramm.pythonanywhere.com/api/comments", json={"user_id": "1",
                                                                   "post_id": "1",
                                                                   "text": "Комментарий, сделанный через API",
                                                                   "password": "qwerty"}).json()
```

## Удаление комментария
Чтобы удалить комментарий, нужно отправить запрос на удаление на адрес https://newgramm.pythonanywhere.com/api/comments/id/password, где id - айди комментария, passsword - пароль от аккаунта пользователя, написавшего его. Пример:
```shell
    from requests import delete

    delete("https://newgramm.pythonanywhere.com/api/comments/2/qwerty").json()
```

## Получение информации о всех комментариях
Чтобы получить информацию обо всех комментариях, сделайте get запрос на адрес https://newgramm.pythonanywhere.com/api/comments. В итоге будет получен json такого формата:
```shell
{
    "comments":
    [   
        {
            "id": 0,
            "text": "Текст комментария 1",
            "user_id": 1,
            "post_id": 6,
            "create_date": "2022-03-20 20:52:11",
        },
        {
            "id": 1,
            "text": "Текст комментария 2",
            "user_id": 4,
            "post_id": 12,
            "create_date": "2022-05-07 11:27:28",
        },
        ...
    ]
}
```
Пример запроса:
```shell
    from requests import get

    get("https://newgramm.pythonanywhere.com/api/comments").json()
```

## Получение информации о комментарии
Чтобы получить информацию о конкретном комментарии, нужно сделать get запрос на адрес https://newgramm.pythonanywhere.com/api/comments/id, где id - айди комментария. В итоге будет получен такой json-файл:
```shell
{
    "comment":
    {
        "text": "Текст комментария",
        "user_id": 1,
        "post_id": 6,
        "create_date": "2022-03-20 20:52:11",
    }
}
```
Пример запроса:
```shell
    from requests import get

    get("https://newgramm.pythonanywhere.com/api/comments/1").json()
```

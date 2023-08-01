# Взаимодействие с постами
Через API на сайте можно получать информацию о конкретном посте или о всех сразу. На локальной версии также можно создавать посты и удалять их.

## Создание поста (только для локалки)
Чтобы создать новый пост, необходимо на адрес http://127.0.0.1:8000/api/posts отправить json такого формата:

```shell
{
    "user_id": "Айди пишущего пост пользователя",
    "description": "Описание поста",
    "password": "Пароль от аккаунта пишущего пост пользователя", 
    "themes": "1,2,3,5,7"
}
```
Последний ключ - themes, является опциональным и обозначает, тэги каких тем будет содержать пост. Значение должно представлять собой список из айди тем через запятую. Список тем и их айди можно найти [здесь](https://github.com/Nytrock/Newgramm/wiki/List-of-themes). <br><br>
Если пост будет успешно создан, после запроса будет получен такой json-файл:
```shell
{
    "success": "OK"
}
```
Пример создания поста:
```shell
    from requests import post

    post("http://127.0.0.1:8000/api/posts", json={"user_id": "3",
                                                                "description": "Пост, сделанный через API",
                                                                "password": qwerty,  
                                                                "themes": "1"}).json()
```
К сожалению, все посты, созданные через API, будут иметь картинку-плейсхолдер, я не знаю как это исправить(

## Удаление поста (только для локалки)
Чтобы удалить пост, нужно отправить запрос на удаление на адрес http://127.0.0.1:8000/api/posts/id/password, где id - айди поcта, passsword - пароль от аккаунта, написавшего этот пост. Пример:
```shell
    from requests import delete

    delete("http://127.0.0.1:8000/api/posts/5/qwerty").json()
```

## Получение информации о всех постах
Чтобы получить информацию обо всех постах, сделайте get запрос на адрес https://newgramm.pythonanywhere.com/api/posts. В итоге будет получен json такого формата:
```shell
{
    "posts":
    [   
        {
            "id": 0,
            "description": "Описание поста 1",
            "likes": 1, 
            "publication_date": "2022-03-28 20:52:11",
            "user_id": 1,
            "themes": "1,2,3,5,7"
        },
        {
            "id": 1,
            "description": "Описание поста 2",
            "likes": 5, 
            "publication_date": "2022-03-29 15:33:51",
            "user_id": 2,
            "themes": "4,6,10,"
        },
        ...
    ]
}
```
Пример запроса:
```shell
    from requests import get

    get("https://newgramm.pythonanywhere.com/api/posts").json()
```

## Получение информации о посте
Чтобы получить информацию о конкретном посте, нужно сделать get запрос на адрес https://newgramm.pythonanywhere.com/api/posts/id, где id - айди поста. В итоге будет получен такой json-файл:
```shell
{
    "post":
    {
        "id": 1,
        "description": "Описание поста",
        "likes": 5, 
        "publication_date": "2022-03-29 15:33:51",
        "user_id": 2,
        "themes": "4,6,10,"
    }
}
```
Пример запроса:
```shell
    from requests import get

    get("https://newgramm.pythonanywhere.com/api/posts/1").json()
```

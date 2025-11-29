# Yatube API
REST API для социальной сети блогов Yatube. Позволяет создавать посты, комментарии, подписываться на авторов и управлять контентом через API.

### Описание
Yatube API предоставляет интерфейс для работы с социальной сетью блогов. API поддерживает:

* Создание и управление постами
* Комментирование постов
* Подписки на авторов
* Группировку постов
* JWT аутентификацию
* Пагинацию и поиск

### Как запустить проект

Клонировать репозиторий и перейти в него в командной строке:

```
git clone https://github.com/yandex-praktikum/kittygram.git
```

```
cd kittygram
```

Cоздать и активировать виртуальное окружение:

```
python3 -m venv env
```

```
source env/bin/activate
```

Установить зависимости из файла requirements.txt:

```
python3 -m pip install --upgrade pip
```

```
pip install -r requirements.txt
```

Выполнить миграции:

```
python3 manage.py migrate
```

Запустить проект:

```
python3 manage.py runserver
```

### Примеры запросов к API

Создание публикации

```
POST http://127.0.0.1:8000/api/v1/posts/
```

```
{
"text": "string",
"image": "string",
"group": 0
}
```

Результат

```
{
"id": 0,
"author": "string",
"text": "string",
"pub_date": "2019-08-24T14:15:22Z",
"image": "string",
"group": 0
}
```

Получение публикации

```
GET http://127.0.0.1:8000/api/v1/posts/{id}/
```

Результат

```
{
"id": 0,
"author": "string",
"text": "string",
"pub_date": "2019-08-24T14:15:22Z",
"image": "string",
"group": 0
}
```
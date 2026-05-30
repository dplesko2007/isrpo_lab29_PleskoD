# Лабораторная работа №29: REST API — контроллеры и маршруты

## Основная информация

**ФИО:** Плеско Д. Д.  
**Группа:** ИСП-231  
**Дата:** 30.05.2026

## Краткое описание работы

В данной лабораторной работе изучены:
- Принципы архитектуры REST и что делает API «RESTful»
- Создание контроллера с полным набором CRUD-маршрутов
- Разница между Minimal API и Controller-based API
- Тестирование API через Swagger UI и REST Client в VS Code
- Правильные HTTP-статусы и формат ответов
- Настройка CORS для работы с фронтендом

## Структура проекта

```
Lab29_RestAPI/
├── TaskApi/
│   ├── Controllers/
│   │   └── TasksController.cs
│   ├── Models/
│   │   ├── TaskItem.cs
│   │   ├── CreateTaskDto.cs
│   │   └── UpdateTaskDto.cs
│   ├── Properties/
│   │   └── launchSettings.json
│   ├── Program.cs
│   ├── TaskApi.csproj
│   └── requests.http
├── img/
└── README.md
```

## Список реализованных маршрутов

| Метод | URL | Описание | Код ответа |
|-------|-----|----------|------------|
| GET | /api/tasks | Получить все задачи (с фильтром ?completed=) | 200 |
| GET | /api/tasks/{id} | Получить задачу по id | 200 / 404 |
| POST | /api/tasks | Создать новую задачу | 201 / 400 |
| PUT | /api/tasks/{id} | Обновить задачу целиком | 200 / 404 |
| DELETE | /api/tasks/{id} | Удалить задачу | 204 / 404 |
| PATCH | /api/tasks/{id}/complete | Переключить статус выполнения | 200 / 404 |
| GET | /api/tasks/search?query= | Поиск по заголовку и описанию | 200 / 400 |
| GET | /api/tasks/priority/{level} | Фильтр по приоритету | 200 / 400 |
| GET | /api/tasks/stats | Статистика по задачам | 200 |
| GET | /api/tasks/sorted?by=&desc= | Отсортированный список | 200 |

## Итоговая таблица: ASP.NET Core Controller-based API

| Аспект | ASP.NET Core Controllers |
|--------|--------------------------|
| Маршруты | [HttpGet] атрибут над методом |
| Группировка маршрутов | Класс-контроллер |
| Базовый URL | [Route("api/[controller]")] |
| Параметр пути | (int id) — параметр метода |
| Параметр запроса | [FromQuery] bool? completed |
| Тело запроса | [FromBody] CreateTaskDto dto |
| Ответ 200 | return Ok(data) |
| Ответ 201 | return CreatedAtAction(...) |
| Ответ 404 | return NotFound(...) |
| Ответ 204 | return NoContent() |
| Типизация данных | Строгая (C#) |
| Документация | Swagger — устанавливается отдельно |

## Главные выводы

1. REST — не протокол, а архитектурный стиль. Те же принципы работают
   с любым языком и фреймворком.
2. Контроллер в ASP.NET Core = Router в Express, только с автоматической
   документацией и строгой типизацией.
3. DTO защищает API от некорректных данных: клиент передаёт только то,
   что сервер разрешает принять.
4. Swagger UI позволяет тестировать API без Postman и без написания
   тестового JavaScript-кода.
5. Правильные HTTP-статусы — часть «контракта» API. Клиент должен
   понимать, что произошло, по коду ответа.
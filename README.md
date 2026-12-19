# cities-client

Навчальний проєкт (IT STEP). Пліс Владислав, група П45.

Консольний клієнт на C# надсилає назву міста на PHP-сторінку сайту, яка записує її в таблицю MySQL, а потім отримує й виводить усі міста з бази.

## Сайт

http://dddasddddd.atwebpages.com

- `POST /upload.php` — приймає JSON-масив назв міст, наприклад `["Одеса"]`, і додає їх у таблицю `City`. Відповідь: `Міста успішно додано!`
- `GET /get_cities.php` — повертає JSON-масив усіх міст.

## Запуск клієнта

З встановленим .NET SDK 9:

```
cd Client
dotnet run
```

Через Docker:

```
docker run -it --rm -v "${PWD}/Client:/app" -w /app mcr.microsoft.com/dotnet/sdk:9.0 dotnet run
```

Програма запитує назву міста, надсилає його на `upload.php`, потім робить запит до `get_cities.php` і виводить «Список усіх міст».

## PHP-файли

Папка `php/`:

- `db_connect.php.example` — шаблон підключення до MySQL із заглушками. На хостингу його потрібно скопіювати як `db_connect.php` і вписати свої дані. Справжній `db_connect.php` у репозиторії не зберігається (див. `.gitignore`).
- `upload.php` — читає JSON з тіла запиту й додає кожне місто в таблицю `City`.
- `get_cities.php` — читає назви з таблиці `City` й повертає їх у форматі JSON.

Усі три файли завантажуються в одну папку сайту на хостингу.

## Таблиця City

```sql
CREATE TABLE City (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL
) DEFAULT CHARSET=utf8mb4;
```

| Поле | Тип | Опис |
|------|-----|------|
| id | INT, AUTO_INCREMENT, PRIMARY KEY | ідентифікатор |
| name | VARCHAR(100), NOT NULL | назва міста |

## Скріншоти

Консоль клієнта з вводом міста та списком усіх міст:

![Консоль клієнта](screenshots/console.png)

Таблиця `City` у phpMyAdmin із записами:

![Таблиця City](screenshots/phpmyadmin.png)

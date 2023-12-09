**Hello! There are only 2 documentations here so far in Russian and English.**

**But soon Documentation in Ukrainian and Belarusian will appear here.**

***

# Документация на Русском Языке для Algo Async Api

> Внимание: Описание Атрибутов, Получаемых через HTTP-Запросы Создаются Авторами Библиотеки и могут не являться Истинными!

> Если вы - Куратор, Учитель, Программист или кто-то ещё, кто работал над REST API Algoritmika и увидели несостыковку или неправильное обозначение, или хотите просто дополнить Документацию Создайте здесь тогда ваше сообщение: [Create Message](https://github.com/Vadim-Khristenko/algo_async_api/issues/new)

> Название Некоторых Атрибутов может быть Помечено, как: `NF` - Это означает что название не точное или не существует.

***

## Быстрый Старт.

```python
import asyncio
from algo_async_api.algo_api import AsyncSession as api

login = "Ваш Логин"
password = "Ваш Пароль"

async def main():
    session = await api.create(login, password)
    check = await session.my_profile()
    print(check.first_name)
    print(check.last_name)
    await session.close()

if __name__ == "__main__":
    asyncio.run(main())
```

## Разбор Быстрого Старта

### import

```python
import asyncio
import algo_async_api as api
```

**В Данном отрывке мы Импортируем 2 Библиотеки**

Библиотека Asyncio для запуска Функции `async def main()`

А также мы импортируем AsyncSession из algo_async_api.algo_api как api для более удобного взаимодействия.

После того как мы сделали `from algo_async_api.algo_api import AsyncSession as api` Теперь Мы можем использовать вместо данного метода `algo_async_api.AsyncSession.func` более краткий и удобный в понимании `api.func`

### Переменные

```python
login = "Ваш Логин"
password = "Ваш Пароль"
```

**В Данном Отрывке кода Мы устанавливаем значение Вашего Логина и Пароля для Авторизации на algoritmika.org**

```python
session = await api.create(login, password)
check = await session.my_profile()
```

**Здесь мы Создаём Сессию `session` которую Далее мы будем использовать для Взаимодействия с Алгоритмикой.**

**После того, как мы создали объект `session` мы создаём объект `check`, который получит Информацию о Профиле Аккаунта через который мы вошли при помощи функции `my_profile`.**

> Заметьте Мы используем не просто функцию `my_profile`, а используем `await session.my_profile`!

### print

```python
print(check.first_name)
print(check.last_name)
```

**Здесь мы Получаем из check нужные нам Имя и Фамилию.**
> Подробнее что мы можем получить из `my_profile` [здесь]()

### end

```python
await session.close()
```

**Здесь мы закрываем Сессию и Код заканчивается.**

***

## Полный метод: `algo_async_api.algo_api.AsyncSession` | Краткий метод: `api`

### Входные Аргументы:

| Имя | Тип | Описание |
|-----|-----|-----|
| `login` | `str` | Ваш логин на Платформе Algoritmika. |
| `password` | `str` | Ваш пароль на Платформе Algoritmika. |

### Атрибуты:

| Имя | Тип | Описание |
|-----|-----|-----|
| `login_name` | `str` | Последний Логин на Платформе Algoritmika. |
| `password` | `str` | Последний Пароль на Платформе Algoritmika. |
| `id` | `int` / `None` | ID пользователя на платформе.<br>`None`, если вы не вошли в систему. |
| `session` | `aiohttp.ClientSession()` / `None` | Сессия пользователя на платформе.<br>`None`, если вы не вошли в систему. |
> При изменении логина или пароля напрямую вы останетесь на том же аккаунте, на который входили. То, есть если измените Логин или Пароль во время выполнения кода.


***


# English Documentation for Algo Async Api

> Attention: Descriptions of attributes obtained through HTTP requests are created by the authors of the library and may not be accurate!

> If you are a curator, teacher, programmer, or anyone who has worked on the Algoritmika REST API and noticed a discrepancy or incorrect labeling, or if you just want to add to the documentation, create your message here: [Create Message](https://github.com/Vadim-Khristenko/algo_async_api/issues/new)

> Some attribute names may be marked as: `NF` - This means that the name is not exact or does not exist.

***

## Quick Start

```python
import asyncio
from algo_async_api.algo_api import AsyncSession as api

login = "Your Login"
password = "Your Password"

async def main():
    session = await api.create(login, password)
    check = await session.my_profile()
    print(check.first_name)
    print(check.last_name)
    await session.close()

if __name__ == "__main__":
    asyncio.run(main())
```

## Quick Start Breakdown

### import

```python
import asyncio
import algo_async_api as api
```

**In this snippet, we import 2 libraries:**

The Asyncio library for running the `async def main()` function.

We also import AsyncSession from algo_async_api.algo_api as api for more convenient interaction. After doing `from algo_async_api.algo_api import AsyncSession as api`, we can use the shorter and more understandable `api.func` instead of `algo_async_api.AsyncSession.func`.

### Variables

```python
login = "Your Login"
password = "Your Password"
```

**In this code snippet, we set the values of your login and password for authorization on algoritmika.org.**

```python
session = await api.create(login, password)
check = await session.my_profile()
```

**Here, we create a session `session` that we will use to interact with Algoritmika. After creating the `session` object, we create the `check` object, which will get information about the profile of the account through which we logged in using the `my_profile` function.**

> Note: We use not just the `my_profile` function but `await session.my_profile`!

### print

```python
print(check.first_name)
print(check.last_name)
```

**Here, we retrieve the desired first name and last name from `check`.**
> Learn more about what we can get from `my_profile` [here]()

### end

```python
await session.close()
```

**Here, we close the session, and the code ends.**

***
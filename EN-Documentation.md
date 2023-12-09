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

## Full Method: `algo_async_api.algo_api.AsyncSession` | Short Method: `api`

### Input Arguments:

| Name | Type | Description |
|-----|-----|-----|
| `login` | `str` | Your login on the Algoritmika platform. |
| `password` | `str` | Your password on the Algoritmika platform. |

### Attributes:

| Name | Type | Description |
|-----|-----|-----|
| `login_name` | `str` | The last login on the Algoritmika platform. |
| `password` | `str` | The last password on the Algoritmika platform. |
| `id` | `int` / `None` | User ID on the platform.<br>`None` if you are not logged in. |
| `session` | `aiohttp.ClientSession()` / `None` | User session on the platform.<br>`None` if you are not logged in. |
> Changing the login or password directly will keep you on the same account you logged into. That is, if you change the login or password during code execution.

### Available Methods | Functions:

#### `create(login: str, password: str)`
**Performs authorization on the Algoritmika platform.**

> If you are already logged into the account, it will raise an `AsyncAlreadyLoggedIn` error.

You can call the function in several ways:

```python
# Simple Way
import asyncio
from algo_async_api.algo_api import AsyncSession as api

login = "Your Login"
password = "Your Password"

async def main():
    session = await api.create(login, password)

if __name__ == "__main__":
    asyncio.run(main())
```

```python
# Complex Way
import asyncio
import algo_async_api

login = "Your Login"
password = "Your Password"

async def main():
    session = await algo_async_api.algo_api.AsyncSession.create(login, password)

if __name__ == "__main__":
    asyncio.run(main())
```
***
# Frontend Routes

## Public Routes
| Path                      | Details                                       |
|---------------------------|-----------------------------------------------|
| `/`                       | homepage with random products                 |
| `/search?searchTerm=____` | search page listing results from search query |
| `/:category`              | list products in `category`                   |

## Authorize Routes
_not accessible if logged in_

| Path            | Details                     |
|-----------------|-----------------------------|
| `/login`        | log in page                 |
| `/signup`       | sign up page                |

## Protected Routes
_accessible only if logged in_

| Path               | Details                          |
|--------------------|----------------------------------|
| `/user/profile`    | shows logged in user information |
| `/items/following` | lists items bid on and watching  |
| `/items/purchases` | lists purchased items            |
| `/items/selling`   | lists items user has for sale    |
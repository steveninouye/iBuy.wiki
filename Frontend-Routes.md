# Frontend Routes

## Public Routes
| Path                      | Details                                       |
|---------------------------|-----------------------------------------------|
| `/`                       | Homepage with random products                 |
| `/search?searchTerm=____` | Search Page listing results from search query |
| `/:category`              | List products in `category`                   |

## Authorize Routes
| Path            | Details                     |
|-----------------|-----------------------------|
| `/login`        | Log In Page                 |
| `/signup`       | Sign Up Page                |

## Protected Routes
| Path               | Details                          |
|--------------------|----------------------------------|
| `/user/profile`    | Shows Logged In User information |
| `/items/following` | Lists items bid on and watching  |
| `/items/purchases` | Lists purchased items            |
| `/items/selling`   | Lists items user has for sale    |
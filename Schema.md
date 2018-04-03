[![](https://i.imgur.com/YEFO3R9.png)](https://camo.githubusercontent.com/d8ed8e59d2b1d310eb9ff79f039d249493d4542c/68747470733a2f2f692e696d6775722e636f6d2f5945464f3352392e706e67)

# Database Schema 

## `users`
| column name | data type | details |
|---|:---:|:---:|
|`id`| integer | not_null PK |
|`first_name`| string| not_null|
|`last_name`| string| not_null|
|`email` |string | not_null unique|
| `buying_power`| integer | not_null |
| `password_digest`|string| not_null unique|
|`session_token`| string| not_null|
* index on `email, unique: true`
* index on `session_token, unique: true`

## `portfolios`
| column name | data type | details |
|---|:---:|:---:|
|`id`| integer | not_null PK | 
|`user_id`| integer | FK >- User.id not_null |
| `value` | float | not_null  |
| `holdings` | object | not_null|
* `user_id` references `users`
* index on `user_id`

*** can probably delete `value` since it will be calculated with `holdings`? holdings is an object where keys are asset_ids and values are number of assets held. 

## `watchlists`
| column name | data type | details |
|---|:---:|:---:|
| `id` | integer | not_null PK |
| `user_id` | integer | FK >- User.id not_null |
| `asset_id`| array |FK >- Asset.id not_null |
* `user_id` references `users`
* `asset_id` references `assets`
* index on `user_id`
* index on `asset_id`

## `fills`
| column name | data type | details |
|---|:---:|:---:|
| `id`| integer | not_null PK |
| `asset_id`| integer | FK >- Asset.id |
| `portfolio_id` | integer | FK >- Portfolio.id |
| `price` |float| not_null |
| `size`| integer| not_null|
| `side`| string | not_null |
| `timestamp`| timestamp | not_null |
* `portfolio_id` references `portfolios`
* `asset_id` references `assets`
* index on `asset_id`
* index on `portfolio_id`

## `assets`
| column name | data type | details |
|---|:---:|:---:|
| `id` | integer | not_null PK | 
| `symbol` | string | not_null unique|
| `name` | string | not_null|
| `description` |string |
| `ceo`| string| |
| `num_employees` |integer |  |
| `year_founded` |integer | |
| `headquarters` |string | |
| `latestPrice`| float| not_null |

# **Bonus - !WIP**

## Collections 
Collections are essentially "tags," which can be used to display asset index pages. 

### CollectionJoin
* id PK int 
* asset_id 
* collection_id

### Collection
* id PK int 
* name string 

## PriceHistory 
While the final details of these tables are to be determined, I've noted a few important items to track in order to display live charts. 

### HistoricalPrice (five minute intervals)
Used to populate 1D/1W charts.

### HistoricalPrice (daily intervals)
Used to populate 1M/3M/1Y charts. 

### HistoricalPrice (weekly intervals)
Used to populate 5Y chart. 


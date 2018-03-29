# Schema Information


[![](https://i.imgur.com/3sTztl7.png)](https://camo.githubusercontent.com/0eb8bbe904c22277b08e1896e37202f408c8dfd6/68747470733a2f2f692e696d6775722e636f6d2f7a6f65674573422e706e67)

User
-
id PK int
first_name string
last_name string
email string
buying_power int 
password_digest string
session_token string

Asset
- 
id PK int
symbol string 
name string 
description string 
ceo string 
industry string 
num_employees int 
year_founded int 
hq_location string 
watchlist_id int FK >- Watchlist.id
collection_id int FK >- Collection.id

DailySharePriceHistory 
- 
id PK int
asset_id FK >- Asset.id
price float 
daily_timestamp timestamp

Watchlist 
- 
id PK int
user_id int FK >- User.id

Portfolio
-
id PK int 
user_id int FK >- User.id
value int

Share
- 
id PK int 
asset_id FK >- Asset.id
portfolio_id int FK >- Portfolio.id
latestPrice float 

Collection
-
id PK int 
name string 
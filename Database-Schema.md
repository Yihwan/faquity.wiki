# Schema Information

![](https://i.imgur.com/zoegEsB.png)

## User 

* id PK int FK >- Share.user_id
* first_name string
* last_name string
* email string
* buying_power int 
* password_digest string
* session_token string

## Asset

* id PK int FK >- Price.asset_id
* symbol string 
* name string 
* description string 
* ceo string 
* industry string 
* num_employees int 
* year_founded int 
* headquarters string 
* collection_id int FK >- Collection.id

## Price

* id PK int 
* asset_id 
* price float 
* timestamp timestamp

## Watchlist

* id PK int 
* user_id int FK >- User.id

## Portfolio

* id PK int 
* user_id int FK >- User.id

## Share 

* id PK int 
* asset_id FK >- Asset.id
* user_id
* watchlist_id int FK >- Watchlist.id
* portfolio_id int FK >- Portfolio.id

## Collection

* id PK int 
* name string 
## Frontend Routes 
* `/login`
* `/signup`
* `/dashboard` - homepage: portfolio performance chart, portfolio, watchlist 
* `/assets/:symbol` - asset detail page 
* BONUS: `/collections/:collectionName` - named collection index 
* BONUS: `/assets` - potential "all assets index view," separate from "collections"

## API Endpoints
### `users`
* `POST /api/users` - sign up 
* `PATCH /api/users/:id` - update user information, most often a user's "buying power" 

### `assets`
* `GET /api/assets/:symbol or :id` - returns a single asset 
* BONUS: `get /api/assets` - to populate possible "all assets index view," separate from "collections"

### `watchlists`
* `GET /api/watchlists/:id` - gets a user's watchlist
* `PATCH /api/watchlists/:id` - updates a user's watchlist  

### `portfolios`
* `GET /api/portfolios/:id` - gets a user's portfolio
* `PATCH /api/portfolios/:id` - updates a user's portfolio

### `collections`
* BONUS: `GET /api/collection/:name` - gets a collection to display as an index

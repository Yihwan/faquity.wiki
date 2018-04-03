## HTML 
* `GET /StaticPagesController#root`

## Frontend Routes 
* `/login`
* `/signup`
* `/dashboard` - homepage: portfolio performance chart, portfolio, watchlist 
* `/assets/:symbol` - asset detail page 
* BONUS: `/collections/:collection_name` - named collection index 
* BONUS: `/assets` - potential "all assets index view," separate from "collections"

## API Endpoints
### `users`
* `POST /api/users` - sign up 
* `PATCH /api/users/:id` - updates user information, most often a user's "buying power" (may need to leave this out due to security concerns?)

### `sessions`
* `POST /api/session` sign up or login 
* `DELETE /api/session` logout

### `assets`
* `GET /api/assets/:id` - returns a single asset 
* `GET /api/assets/search?:query=query_val` - searches assets 
* BONUS: `get /api/assets` - to populate possible "all assets index view," separate from "collections"

### `watchlists`
* `GET /api/watchlists/:watchlist_id` - gets a user's watchlist
* `DELETE /api/watchlists/:watchlist_id` - removes an asset from watchlist
* `POST /api/watchlists/:watchlist_id` - adds an asset to watchlist 

### `portfolios`
* `GET /api/portfolios/:portfolio_id` - gets a user's portfolio
* `PATCH /api/portfolios/:portfolio_id` - updates a user's portfolio

### `fills`
* `GET /api/fills` - gets entire orderbook
* `GET /api/fills/:fill_id` - gets a single order 
* `POST /api/fills` - places a new order 

### `collections`
* BONUS: `GET /api/collection/:name` - gets a collection to display as an index

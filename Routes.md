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
* `PATCH /api/users/:id` - updates user information, most often a user's "buying power" (may need to leave this out due to security concerns?)

### `sessions`
* `POST /api/session` sign up or login 
* `DELETE /api/session` logout

### `assets`
* `GET /api/assets/:symbol or :id` - returns a single asset 
* BONUS: `get /api/assets` - to populate possible "all assets index view," separate from "collections"

### `watchlists`
* `GET /api/watchlists/:watchlistId` - gets a user's watchlist
* `PATCH /api/watchlists/:watchlistId` - updates a user's watchlist  

### `portfolios`
* `GET /api/portfolios/:portfolioId` - gets a user's portfolio
* `PATCH /api/portfolios/:portfolioId` - updates a user's portfolio

### `fills`
* `GET /api/fills` - gets entire orderbook
* `GET /api/fills/:fillId` - gets a single order 
* `POST /api/fills` - places a new order 

### `collections`
* BONUS: `GET /api/collection/:name` - gets a collection to display as an index

## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### stocks
* GET /api/assets - gets all stocks with names beginning with the input text
* GET /api/assets/:name - get stock with the given name
### watched_item
* GET /api/watched_items - gets the watched stocks of the current user only
* POST /api/watched_items - adds new stock to the user's watchlist
* DELETE /api/watched_items - removes a stock to the user's watchlist
### portfolio_actions
* GET /api/portfolio_actions - gets the portfolio stocks of the current user only
* POST /api/portfolio_actions - adds new stock to the user's portfolio
* DELETE /api/portfolio_actions - removes a stock to the user's portfolio
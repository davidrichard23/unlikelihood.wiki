## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### stocks
* GET /api/stocks - gets all stocks with names beginning with the input text
* GET /api/stocks/:name - get stock with the given name
### watches
* GET /api/watches - gets the watched stocks of the current user only
* POST /api/watches - adds new stock to the user's watchlist
* DELETE /api/watches - removes a stock to the user's watchlist
### portfolios
* GET /api/portfolios - gets the portfolio stocks of the current user only
* POST /api/portfolios - adds new stock to the user's portfolio
* PATCH /api/portfolios - updates existing stock in the user's portfolio
* DELETE /api/portfolios - removes a stock to the user's portfolio
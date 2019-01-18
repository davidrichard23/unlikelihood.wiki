Our components are organized as follows:

* Root
    * App
        * NavBar
        * (main component goes here)

The following routes, defined in App, will render components between NavBar and Footer.

* /
    * Splash if not logged in
    * Dashboard if logged in
* /login
    * SessionForm
* /signup
    * SessionForm
* /portfolio/new
    * PortfolioForm
* /portfolio/edit
    * PortfolioForm
* /stocks/:name
    * StockShow

Search is a dynamic dropdown on the dashboard which doesn't need a route

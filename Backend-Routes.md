## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* POST /api/users - user signup

### session 
* POST /api/session - user login
* DELETE /api/session - user logout

### stocks 
* GET /api/stocks - index: get all stock owned by the logged in user
* GET /api/stocks/:id - show: get the individual stock with the matching id
* POST /api/stocks - add a new stock 
* PATCH /api/stocks/:id - edit/update (purchase or sell) users stock
* DELETE /api/stocks/:id - if the user sold all of the stock

* I think that the pathway is this:
  * Draw a root in the routes file to match an HTTP request to a controller action (declaring a restful resource will draw some routes for you).
  * The controller action will be automatically linked to a view with the right name (e.g. pages/index for PagesController#index) - no need to explicitly load an erb file.

## Root

* In `config/routes.rb`, inside the block, use `root to: 'nameofyourroute` to set the view that will be shown when the user visits '/'.
  * e.g. `root to: 'pages#index'` will map to the index method of a PagesController (which I think is automatically/implicitly defined), which will look for `app/views/pages/index.html.erb` and render it.

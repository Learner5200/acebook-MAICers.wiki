* I think that the pathway is this:
  * Draw a root in the routes file to match an HTTP request to a controller action (declaring a restful resource, e.g. `resources :posts` will draw some standard routes for you automatically).
  * The controller action will be automatically linked to a view with the right name (e.g. pages/index for PagesController#index) - no need to explicitly load an erb file. It will match any '[action_name].html.erb' in this way.
  * If you do want to do it explicitly, use e.g. `render "edit"` (if it's governed by the same controller/resource), or `render "products/edit"` (if it's governened by another).
  * In fact, Rails is so clever that you don't even need an explicit #index method in the controller - if you have a '/index' view, it will just take you there.

## Root

* In `config/routes.rb`, inside the block, use `root to: 'nameofyourroute` to set the view that will be shown when the user visits '/'.
  * e.g. `root to: 'pages#index'` will map to the index method of a PagesController (which I think is automatically/implicitly defined), which will look for `app/views/pages/index.html.erb` and render it.
  * but you need to make a controller method if you want any logic, instance variables, etc.


For more info, see: 

https://guides.rubyonrails.org/routing.html
https://guides.rubyonrails.org/layouts_and_rendering.html#rendering-by-default-convention-over-configuration-in-action
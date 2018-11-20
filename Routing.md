## Root

* In `config/routes.rb`, inside the block, use `root to: 'nameofyourroute` to set the view that will be shown when the user visits '/'.
  * e.g. `root to: 'pages#index'` will map to the index method of a PagesController (which I think is automatically/implicitly defined), which will look for `app/views/pages/index.html.erb` and render it.

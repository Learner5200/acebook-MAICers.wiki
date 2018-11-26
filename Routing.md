### Basics

* I think that the pathway is this:
  * Draw a route in the routes file to match an HTTP request to a controller action (declaring a restful resource, e.g. `resources :posts` will draw some standard routes for you automatically).
  * The controller action will be automatically linked to a view with the right name (e.g. pages/index for PagesController#index) - no need to explicitly load an erb file. It will match any '[action_name].html.erb' in this way.
  * If you do want to do it explicitly, use e.g. `render "edit"` (if it's governed by the same controller/resource), or `render "products/edit"` (if it's governened by another).
  * In fact, Rails is so clever that you don't even need an explicit #index method in the controller - if you have a '/index' view, it will just take you there.

### Root

* In `config/routes.rb`, inside the block, use `root to: 'nameofyourroute` to set the view that will be shown when the user visits '/'.
  * e.g. `root to: 'pages#index'` will map to the index method of a PagesController (which I think is automatically/implicitly defined), which will look for `app/views/pages/index.html.erb` and render it.
  * but you need to make a controller method if you want any logic, instance variables, etc.

### Nested routing
* Some resources are naturally children of others: e.g. posts and comments.
* to represent this, write:
```
resources :posts do
  resources :comments
end

```
* This will make normal routes for posts, and routes for comments on a particular post (`/posts/:post_id/comments`, etc.)
* If you want to add the same kind of nested resource for different parents, can make a **concern** and include it like so to automatically generate the nested routes

```
concern :commentable do
  resources :comments
end

resources :messages, concerns: :commentable
```

### Redirection

* Can redirect any path to another using the `redirect` helper:

```
get '/stories', to: redirect("/articles")
```

### Helper methods/useful shortcuts

* Can use helpers like posts_path, new_post_path etc. as variables corresponding to the routes for the posts index, or the new article form, respectively.
  * To access a specific post (to view, edit, delete, etc), you must pass its id (post_path(:id)), or the object itself (post_path(@post)).
  * You can also just redirect_to @post, and Rails will take you to the show page for that post's id.
* When routes are nested, you must concatenate the names of the resources, and give the id of the parent resource, e.g. 'article_posts_path(:article_id)', or 'edit_article_post_path(:article_id, :post_id)'.


For more info, see: 

https://guides.rubyonrails.org/routing.html
https://guides.rubyonrails.org/layouts_and_rendering.html#rendering-by-default-convention-over-configuration-in-action


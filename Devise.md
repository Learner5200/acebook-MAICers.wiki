* Devise is a gem to handle all of the user sign up, sign in, authentication, etc. It has lots of sub-modules to handle different features you might want to implement related to this.

* To get it up and running, run:

`rails generate devise:install` to install devise, and see some instructions for configuring Devise.

`rails generate devise [name of your model]` to create a model (if it doesn't already exist) and configure it with the default Devise modules. It also configures your `routes` file to point to the Devise controller.

`rails db:migrate`

* Devise will give you lots of helper methods to use, including `current_user`, `user_session`, `user_signed_in?`, etc)


See here for more info: https://github.com/plataformatec/devise#getting-started

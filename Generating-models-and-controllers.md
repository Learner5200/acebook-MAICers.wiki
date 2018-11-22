## Generating a model

* Rails can generate a model with attributes (table columns), associations, etc all in one go:

```
bin/rails generate model Comment commenter:string body:text article:references
```

* This command creates a model with a belongs_to association, and a migration with a body column, a foreign key to the article table, and timestamps.

## Generating a controller

* Generate a controller with the controller's name, and any methods it may have
```
bin/rails generate controller Greetings hello
```

Further information: https://guides.rubyonrails.org/getting_started.html#generating-a-model
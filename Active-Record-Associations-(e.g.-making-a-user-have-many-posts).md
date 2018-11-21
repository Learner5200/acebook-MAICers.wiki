## One to Many

It's as simple as adding a few lines in the model. Here's a simple example with authors and books:

```

class Author < ApplicationRecord
  has_many :books, dependent: :destroy
end
 
class Book < ApplicationRecord
  belongs_to :author
end
```
* Make sure your tables have the relevant keys (e.g. author_id for books - I think it is quite strict about naming them this way, too)
  * In the migration table, can have `add_foreign_key :authors` - it's not strictly necessary, but can help ensure referential integrity.
* Rails will now automatically maintain primary key-foreign key information between instances of these models:
  * You can now create books of an author: `@book = @author.books.create(other_parameters: other_values)
  * You can now destroy an author and all its books in one fell swoop: `@author.destroy`

## Others

**Rails has six types of association:**
* belongs_to :author    (it must be singular!!!)
* has_one :author
* has_many :authors
* has_many :authors :through :bridgetable
  * this is important to set up many to many relationships. 
* has_one :through
* has_and_belongs_to_many



## More information

https://guides.rubyonrails.org/association_basics.html
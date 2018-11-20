Run the below commands to setup database using migrations:

- brew services start postgres
- brew services restart postgres
- db:setup

How to create a new migration:

- bin/rails g migration migration-name
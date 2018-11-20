* Can use **partials** to save repetition in views.
* A partial is an erb file named with an underscore (e.g. '_form.html.erb')
  * You can load that bit of erb in the middle of any erb file by rendering it without the underscore: `<%= render 'form %>`
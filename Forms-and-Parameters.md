### Parameters

* The name/id of the form inputs determine the structure of the resulting params hash:
  * `<input name = 'client'>` will add {client: value} to the params hash at the top level, like normal.
  * `<input name = 'client[phone]'>` will add a hash called client to the top level: {client: {phone: value}}
  * Can keep nesting like this.
  * Adding `<input name = 'addresses[]'>` will add a key whose value is an array with the given value. You can have multiple inputs named in the same way to fill out the same array.

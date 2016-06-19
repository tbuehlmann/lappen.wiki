The Kaminari Filter enables the user to paginate the scope. This works as follows:

```ruby
class ProductFilterStack < Lappen::FilterStack
  use Lappen::Filters::Kaminari
end
```

The Filter looks for a "page" attribute in the params, which defaults to `Kaminari.config.param_name`, which defaults to `:page`. The Filter also looks for a "per" attribute in the params, which defaults to `:per` and for a "padding" attribute that defaults to `:padding`. Paginating works like this:

```ruby
params = {page: '2', per: '5', padding: '1'}
products = ProductFilterStack.perform(Product.all, params)
```

This behaviour can be changed when providing a `:page_key`, `:per_key` and/or a `:padding_key` option to the Filter Stack:

```ruby
class ProductFilterStack < Lappen::FilterStack
  use Lappen::Filters::Kaminari, page_key: :seite, per_key: :pro, padding_key: :fuellung
end
```

## Implementation

The Filter uses Kaminari's ActiveRecord Scopes.

```ruby
params = {page: '2', per: '5', padding: '1'}
products = ProductFilterStack.perform(Product.all, params)
```

effectively calls:

```ruby
Product.page('2').per('5').padding('1')
```

## Meta Information

The Filter will add Meta information when being called. Using the example above, the following Meta information will be added:

```ruby
{pagination: {page: 2, per: 5, padding: 1}}
```
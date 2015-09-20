The Comparable Filter enables the user to apply minimum and maximum limits on specific attributes. Let's assume the following model and its attributes:

```
Product
  price:      integer
  created_at: datetime
```

You can then decide what attributes are comparable by adding them as arguments to the Filter Stack. The following Filter Stack lets the user filter the `price` and `created_at` attributes:

```ruby
class ProductFilterStack < Lappen::FilterStack
  use Lappen::Filters::Comparable, :price, :created_at
end
```

The Filter can be called with keys defined above, having `_min` and/or `_max` appended:

```ruby
params = {price_min: '500', price_max: '2500', created_at_min: Datetime.new(2015, 1, 31)}
products = ProductFilterStack.perform(Product.all, params)
```

The Filter uses Rails' (or rather: Arel's) greater/less than or equal logic, so it will work for various input types like `String`, `Integer`, `Datetime` and others.

## Using a custom Parser

TODO.
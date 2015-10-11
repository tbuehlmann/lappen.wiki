The Equal Filter enables the user to filter the scope using exact values. Let's assume the following model and its attributes:

```
Product
  id:    integer
  title: string
```

You can then decide what attributes are filterable by adding them as arguments to the Filter Stack. The following Filter Stack lets the user filter the `id` and `title` attributes:

```ruby
class ProductFilterStack < Lappen::FilterStack
  use Lappen::Filters::Equal, :id, :title
end
```

The Filter looks for attributes in a `filter` subhash of params per default:

```ruby
params = {'filter' => {title: 'Raiders of the Lost Ark DVD'}}
products = ProductFilterStack.perform(Product.all, params)
```

This behaviour can be changed when providing a `filter_key` option to the Filter Stack:

```ruby
class ProductFilterStack < Lappen::FilterStack
  use Lappen::Filters::Equal, :id, :price, :title, filter_key: :custom_filter_key
end
```

When providing `false` as `filter_key`, the Filter searches for filterable attributes on the Hash's top level.

## Filterable Values

Values of the following kinds are respected when using the Equal Filter:

```ruby
String
Symbol
NilClass
Numeric
TrueClass
FalseClass
Date
Time
```

## Implementation

The Filter uses Rails' (or rather: Arel's) equal logic, so it will work for various input types like `String`, `Integer` and others. It's also possible to provide an Array with various values. As long as all elements of that array are filterable values, the Filter will apply. Example:

```ruby
params = {'filter' => {id: [1,2,3]}
products = ProductFilterStack.perform(Product.all, params)
```

This generated query is equal to

```ruby
Product.where(id: [1,2,3])
```
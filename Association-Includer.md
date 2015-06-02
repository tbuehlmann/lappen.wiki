The Association Includer includes associated records into the scope. Let's assume the following relationships:

```ruby
Product.has_many :reviews
Product.has_many :images
```

You can then decide what associations are always included into the scope by adding them as arguments to the Filter Stack. The following Filter Stack will include `reviews` and `images`:

```ruby
class ProductFilterStack < Lappen::FilterStack
  use AssociationIncluder, :reviews, :images
end
```

Calling `ProductFilterStack.perform(Product.all)` will be equal to calling `Product.includes(:reviews, :images)`.
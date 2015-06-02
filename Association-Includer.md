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

The Filter Stack will then call `.includes(:reviews, :images)` on the provided scope.

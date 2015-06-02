The Association Embedder enables the user to include associated records into the scope. Let's assume the following relationships:

```ruby
Product.has_many :reviews
Product.has_many :images
Product.has_many :tags
```

You can then decide what associations are allowed to be included into the scope by adding them as arguments to the Filter Stack. The following Filter Stack lets the user include `reviews` and `images`, but not `tags`:

```ruby
class ProductFilterStack < Lappen::FilterStack
  use AssociationEmbedder, :reviews, :images
end
```

The Filter can be called with an `include` params key and works with an Array or a comma separated String:

```ruby
params = {include: ['reviews', 'images']}
products = ProductFilterStack.perform(Product.all, params)
```

… respectively:

```ruby
params = {include: 'reviews,images'}
products = ProductFilterStack.perform(Product.all, params)
```

The include key and delimiter can be changed, though:

```ruby
class ProductFilterStack < Lappen::FilterStack
  use AssociationEmbedder, :reviews, :images, delimiter: ';', include_key: :embed
end
```
The Association Embedder uses the [[Association Includer|Association-Includer]] under the hood. It supports direct associations, nested associations are not supported.
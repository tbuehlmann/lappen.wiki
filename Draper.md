All the Draper Filter does is calling `decorate` on the scope in order to decorate it using the [Draper](https://github.com/drapergem/draper) library.

Remember that calling `decorate` on a scope returns a Decorator object on which you can't call any Relation methods like `where`. That's the reason why this Filter should be called last. Example:

```ruby
class ProductFilterStack < Lappen::FilterStack
  use Lappen::Filters::Comparable, :price
  use Lappen::Filters::Draper
end
```
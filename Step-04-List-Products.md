## Step 4 - List Products

1. Create new action `indexAction()` in `ProductController`:

```php
/**
 * @Route("/product")
 */
public function indexAction()
{
    // TODO: Fetch products
    $products = [];

    return $this->render(
        'Product/index.html.twig',
        ['products' => $products]
    );
}
```
3. Create new view in `Resources/views/Product/create.html.twig`:

```twig
{% extends 'base.html.twig' %}

{% block body %}
    <h1>Creating new product</h1>

    <form class="form-vertical" action="/product/create" method="post">
        <div class="form-group">
            <input name="name" type="text" class="form-control" placeholder="Name">
        </div>
        <div class="form-group">
            <div class="input-group">
                <input name="price" type="number" class="form-control" placeholder="Price">
                <div class="input-group-addon">kn</div>
            </div>
        </div>
        <div class="form-group">
            <textarea name="description" class="form-control" placeholder="Description"></textarea>
        </div>
        <div class="form-group">
            <button type="submit" class="btn btn-default">Create</button>
        </div>
    </form>
{% endblock %}
```

### Goal

If you done everything properly, you should be able to create new products.

### Extra Credit

* Add basic data validation.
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
2. Fix `TODO` in the code by getting product repository and using it to fetch all products.
3. Create new view in `Resources/views/Product/index.html.twig`:

```twig
{% extends 'base.html.twig' %}

{% block body %}
    <h1>Products</h1>

    <table class="table table-bordered">
        <thead>
            <tr>
                <th>Name</th>
                <th>Price</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            {% for product in products %}
                <tr>
                    <td>Foo</td>
                    <td>33 kn</td>
                    <td>Lorem ipsum</td>
                </tr>
            {% endfor %}
        </tbody>
    </table>
{% endblock %}
```
4. Replace dummy data with real product data.

### Goal

If you done everything properly, you should be able to list existing products.

### Extra Credit

* Order products by name.

### Help

Stuck? See [help](https://github.com/umpirsky/phpsummercamp-doctrine/wiki/Help) to easily switch to the next step.
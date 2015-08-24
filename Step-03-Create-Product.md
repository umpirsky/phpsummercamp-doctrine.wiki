## Step 3 - Create Product

1. Create a new controller in `AppBundle/Controller/ProductController.php`.
2. Create new action `createAction()` in `ProductController`:

```php
<?php

namespace AppBundle\Controller;

use AppBundle\Entity\Product;
use Sensio\Bundle\FrameworkExtraBundle\Configuration\Route;
use Symfony\Bundle\FrameworkBundle\Controller\Controller;
use Symfony\Component\HttpFoundation\Request;

class ProductController extends Controller
{
    /**
     * @Route("/product/create")
     */
    public function createAction(Request $request)
    {
        if ($request->isMethod('POST')) {
            // TODO: Create product

            return $this->redirect('/');
        }

        return $this->render('Product/create.html.twig');
    }
}
```
3. Fix `TODO` in the code by instantiating new `Product`, set data and persist.
4. Create new view in `Resources/views/Product/create.html.twig`:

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

### Help

Stuck? See [help](https://github.com/umpirsky/phpsummercamp-doctrine/wiki/Help) to easily switch to the next step.
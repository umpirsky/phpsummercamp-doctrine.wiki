## Step 5 - Adding new Field to Entity

1. Add `createdAt` field to `Product` entity.
2. Set default value in `Product` entity constructor.
3. Update schema with `doctrine:schema:update` command.
4. Create some products on `/product/create` page.
5. Render `product.createdAt` in `Resources/views/Product/index.html.twig`.

### Goal

If you done everything properly, you should see product creation times in the list.

### Extra Credit

* Handle different timezones.

### Help

Stuck? See [help](https://github.com/umpirsky/phpsummercamp-doctrine/wiki/Help) to easily switch to the next step.
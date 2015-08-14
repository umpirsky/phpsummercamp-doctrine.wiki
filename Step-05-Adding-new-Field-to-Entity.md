## Step 5 - Adding new Field to Entity

1. Add `createdAt` field to `Product` entity.
2. Update schema with `doctrine:schema:update` command.
3. Create some products on `/product/create` page.
4. Render `product.createdAt` in `Resources/views/Product/index.html.twig`.

### Goal

If you done everything properly, you should see product creation times in the list.

### Extra Credit

* Add `updatedAt` field to `Product` entity.

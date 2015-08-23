## Step 13 - Data Fixtures

1. Register the Bundle `DoctrineFixturesBundle` in `AppKernel.php`.
2. Create `AppBundle/DataFixtures/ORM/LoadProductData.php` to load product data.
3. Test it out with `doctrine:fixtures:load` command.
4. Create `AppBundle/DataFixtures/ORM/LoadCategoryData.php` to load category data.
5. Update `LoadProductData` to reference categories.
6. Load fixtures again with `doctrine:fixtures:load` command.

### Goal

Have handy data fixtures in place.

### Extra Credit

Generate interestnig product descriptions with [Faker](https://github.com/fzaninotto/Faker).

### Help

Stuck? See [help](https://github.com/umpirsky/phpsummercamp-doctrine/wiki/Help) to easily switch to the next step.
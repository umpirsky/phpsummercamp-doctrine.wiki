## Step 2 - First Entity

1. Create a new `Product` entity in `AppBundle/Entity/Product.php`:

```php
<?php

namespace AppBundle\Entity;

use Doctrine\ORM\Mapping as ORM;

/**
 * @ORM\Entity
 */
class Product
{
    /**
     * @ORM\Column(type="integer")
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    public $id;

    /**
     * @ORM\Column(type="string")
     */
    public $name;

    /**
     * @ORM\Column(type="decimal", scale=2)
     */
    public $price;

    /**
     * @ORM\Column(type="text")
     */
    public $description;
}
```
[Annotations reference](http://doctrine-orm.readthedocs.org/en/latest/reference/annotations-reference.html) is your friend. ;)

2. Create schema with `doctrine:schema:create` command.

### Goal

Schema with `Product` table created.

### Extra Credit

* Define name and description field length.
* Make table name lowercase: `product`.
* Change the default column/table naming to automatically be underscored (so extra credit it is actually a homework). :laughing:

### Help

Stuck? See [help](https://github.com/umpirsky/phpsummercamp-doctrine/wiki/Help) to easily switch to the next step.
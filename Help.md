### Are you stuck and not ready for the next step?

http://nooooooooooooooo.com

Actually, no problem! You can just skip up to the starting point of whatever
we're working on right now.

For example, if you get stuck on "Step 3 - Create Product", you can just
move to the `step03-create-product` branch and keep coding along with us
on the next step (all explained below).

### How to switch to a step?

First, find out which step you want to switch to. Then, run the following
command, replacing `step03-create-product` with the name of the branch
from below. NOTE: this will delete any work you've done and move you to
**our** version of the fresh branch.

The first command removes all your work and the second command actually
switches you to the new starting point.

```bash
git clean -f && git reset HEAD . && git checkout . && git clean -fd
git checkout -b working origin/step03-create-product
```

The word `working` can actually be anything. If you already have a `working`
branch, just change this to anything else, like `i-luv-bananas`.

### Which step to switch to?

| If we're starting this step       | Switch to this branch             |
| --------------------------------- | --------------------------------- |
| Step 1 Project Setup              | step01-project-setup              |
| Step 2 First Entity               | step02-first-entity               |
| Step 3 Create Product             | step03-create-product             |
| Step 4 List Products              | step04-list-products              |
| Step 5 Adding new Field to Entity | step05-adding-new-field-to-entity |
| Step 6 Category Entity            | step06-category-entity            |
| Step 7 First Relationship         | step07-first-relation             |
| Step 8 Optimize Queries           | step08-optimize-queries           |
| Step 9 More Queries               | step09-more-queries               |
| Step 10 Repository Class          | step10-repository-class           |
| Step 11 DQL                       | step11-dql                        |
| Step 12 Update Product            | step12-update-product             |
| Step 13 Data Fixtures             | step13-data-fixtures              |
| Step 14 Database Migrations       | step14-database-migrations        |
| Step 15 Events                    | step15-events                     |
| Step 16 Caching                   | step16-caching                    |
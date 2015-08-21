## Step 13 - Database Migrations

1. Register the Bundle `DoctrineMigrationsBundle` in `AppKernel.php`.
2. Add `updatedAt` field to `Product` entity.
3. Generate migration with `doctrine:migrations:diff` command.
4. Execute newly created migration with `doctrine:migrations:execute` command.

### Goal

Master database migrations.

### Extra credit

Set `updatedAt` from database migration to current time.
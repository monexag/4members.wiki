_**--- TO DO: THIS WHOLE PAGE NEEDS TO BE REWRITTEN!!! ---**_

This cook book provides check lists and recipes for common repetitive tasks. Over time,
may be some of them may be replaced by generators.

#### Quick Links

- [Create Data Access Methods for New Database Tables](#create-data-access-methods-for-new-database-tables)

## Create Data Access Methods for New Database Tables

_**Note**: All replacements are case-sensitive!_

1.  Copy file `Role.js -> Table.js` in `server/src/models`

    - `Role -> Table`

2.  Copy file `RolesHelpers.js -> tableHelpers.js` in `server/src/db`

    - `RolesHelpers -> TablesHelpers`
    - `roles -> tables`
    - `role`-> `table`
    - `Role -> Table`

3.  Copy file `RolesController.js -> NewTableNameController.js` in `server/src/controllers`

    - `RolesHelpers -> TablesHelpers`
    - `RolesController -> TablesController`
    - `role`-> `table`
    - `Role`-> `Table`

4.  Copy file `seed_roles.js -> seed_tables.js` in `server/seed`

    - `RolesHelpers -> TablesHelpers`
    - `roles -> tables`
    - `Roles -> Tables`
    - `Role -> Table`
    - `role -> table`

5.  Copy file `roles.json -> tables.json` in `server/seed` and adjust seed data

6.  Copy `roles` lines in `server/seed/index.js` and rename according to new table's name

7.  Copy file `test_roles.js -> test_tables.js` in `server/test/integration`

    - `roles -> tables`
    - `Roles -> Tables`
    - `Role -> Table`
    - `role -> table`

8.  Copy `roles` section in `server/src/routes.js` (careful just replace in copied section not
    in the whole file)

        - `roles`-> `tables`
        - `RolesController`-> `TablesController`

9.  Copy `require` line in `server/src/routes.js`

    - `RolesController`-> `TablesController`

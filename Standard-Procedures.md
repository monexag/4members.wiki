_**--- TO DO: THIS WHOLE PAGE NEEDS TO BE REWRITTEN!!! ---**_

Standard procedures give a quick overview of common and repetitive tasks.

_**Note**: For some of the tasks there are generators and tools (like `knex` and `faker`
for example). If they can actually make our lives easier, just go ahead and drop us a line,
we'd appreciate it._

#### Quick Links

- [Implementing Data Access Methods for New Tables](#implementing-data-access-methods-for-new-tables)
- [Structure of the Standard HTTP Response](#structure-of-the-standard-http-response)
- [Integration Testing of Data Access Mehtods](#integration-testing-of-data-access-mehtods)
- [Populating Tables with Seed Data](#populating-tables-with-seed-data)
- [Use of Debugging Utility debug](#use-of-debugging-utility-debug)
- [Set Up Testing with a Test Database](#set-up-testing-with-a-test-database)
- [Authentication](#authentication)

## Implementing Data Access Methods for New Tables

If you don't need all the details, these are the steps in short:

- Create file `ct_xxxxxxx.sql` in folder `server/db` where xxxxxxxx equals the table's name.
- Add the `drop table / create table` statements for that table.
- Include the script in `master.sql`.
- Run the shell script to recreate all db objects including the new table `bash ct_db_4members.sh`.
- Create file `xxxxxxxHelpers.js` in `server/src/db` and implement the table access methods:
  - getAll()
  - get(id)
  - insert(id, ..., active)
  - update(id, ..., active)
  - deleteAll() (_**NOTE**: just used for testing_)
  - delete(id)
- Implement further methods, if there is a business need.
- Create file `xxxxxxxxController.js` for your new table in directory `server/src/controllers`,
  and implement the controller methods called by the router.
- Create file `xxxxxxxxPolicy.js` in directory `server/src/policies` if applicable.
- Add the corresponding routes to file `server/routes.js`.
- Then add seed data and according load method.
- Create integration tests.

And here are the steps in more detail...

1.  Go to directory `4members/db/` and create a file according to the following naming convention `ct_tablename.sql`, where `ct_` is short for `create`.

2.  Fill `ct_tablename.sql` according to the following template. Most tables will have an `id` as primary
    key. Column `active` indicates if a record is active or inactive. Remember, often records can not
    be deleted because there are referential constraints. In this case records are just inactivated.
    Adjust and enter columns as required:

        ```
        drop table tablename cascade;
        create table tablename
        {
            id interger  primary key,
            ....
            ....
            active       boolean
        };
        grant select, insert, update on table tablename to public;
        ```

        _**Note**: We've avoided columns `created_at` and `updated_at` on purpose. After over 30 years
        of experience with relational database applications, we've rarely found a business case where
        they were actually needed. Most of the time they just ended up consuming database resources._

3)  Include the newly created script `ct_tablename.sql` into the master script `master.sql`.

    _**Note**: Respect dependencies. Put scripts that reference foreign keys,
    after scripts that create the referenced objects._

    ```
    /* This master sql script file is used to create all 4members database
    objects in dependable order */
    \i ct_access_codes.sql
    \i ct_roles.sql
    \i ct_roles_access_codes.sql  /* references tables roles and access_codes */
    \i ct_users.sql
    \i ct_users_roles.sql         /* references tables users and roles */
    \i ct_tablename.sql
    ```

4)  In order to create the new table, you can either re-create the whole database:

    ```
    bash ct_db_4members.sh
    ```

    Or run the `master.sql` script via `psql` to (re-)create all objects of the database.
    Or just run `ct_tablename.sql` to create table `tablename` via `psql`.

    _**Note**: Be careful, this script drops the whole database and recreates it.
    All data in the database is lost. **DO NOT APPLY IN A PRODUCTION ENVIRONMENT!**_

5)  In _pgAdmin_ you can check if your table has been successfully created. You find your
    table following pgAdmin's tree structure:

        ```
        /PostgreSQL/Databases/4members/Schemas/public/Tables
        ```

6)  Create table access methods. Start by creating a `TableNameHelpers.js` file in directory `server/src/db`,
    and implement the standard CRUD methods for the API based on the folloowing mapping:

        HTTP Method and Endpoint          | Javascript Methods mapped in file `TableNameHelpers.js`
        --------------------------------- | -------------------------------------------------------
        GET /api/version/tablename        | getAll() {...}
        GET /api/version/tablename/:id    | get(id) {...}
        POST /api/version/tablename       | insert(id, ..., active) {...}
        PUT /api/version/tablename/:id    | update(id, ..., active) {...}
        DELETE /api/version/tablename     | deleteAll() {...}
        DELETE /api/version/tablename/:id | delete(id) {...}

        _**Note**: Although `DeleteAll()` is usually not a method used by the client, it comes in
        handy when setting up integration and unit tests to clear off seed data. When called by the
        client a http status of 405 (method not allowed) should be returned!_

7)  Extend `TableNameHelpers.js` with all the specific methods used to satisfy the
    business requirements. Here are some examples just to mention a few:

        ```
        findByName(name)                // returns records with the given name in the
                                        // respective column (search requirement)

        findTransactionPostings(taId)   // returns all postings of transaction taId
        ```

        _**Note**: Take care of handling omitted parameters and possible defaults, as well as
        plausibility checks._

        Allways return the follwoing return object:

        ```
        {
            status : "success",
            data   : [{obj1, ...}]
        }
        ```

        or

        ```
        {
            status : "error",
            code:  : "error code..."
            message: "error message..."
            detail : "error detail..."
        }
        ```

        _**Note**: `code` and `detail` may be omitted, if not applicable. But `status` and `message` must
        be provided._

        _**Note**: In case of `success` returning a single object, data returns an array with a single
        object at position 1._

8)  Create file `TableNameController.js` for your new table in directory `server/src/controllers`,
    and implement the controller methods called by the router. Here's a sample to handle http
    request `GET /:id` for table `roles`:

    `async get (req, res) { debugGet('INPUT: req.params=%o, req.body=%o, req.query=%o', req.params, req.body, req.query) var retObj = {} const result = await RolesHelpers.get(req.params.id) if (result.status==='error') { res.status(404).send(result) debugGet('RETURNS: error=%o', result) } else { res.status(200).send(result) debugGet('RETURNS: %o', result) } },`

        _**Note**: Also, check out the standard procedure for debug statements on this page._

9)  Create file `TableNamePolicy.js` in directory `server/src/policies` if applicable, and
    add it to the `routes.js` file in the next step. Authentication is a good example to be
    handled there.

10) Add the corresponding routes to file `server/routes.js`. Here are some examples of
    table `roles`:

        ```
        ...
        app.get('/api/v0.01/roles',
            SampleControllerPolicyToBeAddedHere(),
            RolesController.getAll)

        app.get('/api/v0.01/roles/:id',
            RolesController.get)

        app.post('/api/v0.01/roles',
            RolesController.insert)
        ...
        ```

## Structure of the Standard HTTP Response

The API endpoints will allways return data in the following structure, if not mentioned
otherwise.

The body of the response will return an object with property `status` which is either
`"success"` to indicate successful completion of the request or `"error"` to indicate
unsuccessful completion. In case of success a second property `data` is returned, that
contains the requested data, mostly database records, arranged in an array of objects
as follows:

```
{
    status : "success",
    data   : [{obj1, ...}]
}
```

_**Note**: Also a single object will be returned in an array, an array of a single
object ([obj])._

In case of an error at least additional property `message` is returned that contains
the error message. Properties `code` and `detail` may provide an error code and
detailed information about the error, but are only supported, where appropriate:

```
{
    status : "error",
    code:  : "error code..."
    message: "error message..."
    detail : "error detail..."
}
```

Now it's time to create the integration and unit tests for your newly created helper
methods.

## Integration Testing of Data Access Mehtods

Tests are implemented using [mocha](https://mochajs.org/) and [chai](http://www.chaijs.com/). The
BDD approach is implemented using the should assert style of chai.

1.  Go to directory `server/test/integration` and create file `test_TableName.js` and implement the
    tests for the http endpoints. Here's an example of `test_roles.js` for http request `GET /api/v0.01/roles`:

        ```
        process.env.NODE_ENV = 'test'

        const seed_roles = require('../../seed/seed_roles')
        const chai = require('chai');
        const should = chai.should();
        const chaiHttp = require('chai-http');
        chai.use(chaiHttp);
        const server = require('../../src/app');

        describe('routes : /api/v0.01/roles', function() {

          beforeEach( async function() {
            await seed_roles.loadRoles();
            // done();
          });

          afterEach(function(done) {
            done();
          });

          describe('GET /api/v0.01/roles', () => {
            it('should respond with all roles', (done) => {
              chai.request(server)
              .get('/api/v0.01/roles')
              .end((err, res) => {
                // there should be no errors
                should.not.exist(err);
                // there should be a 200 status code
                res.status.should.equal(200);
                // the response should be JSON
                res.type.should.equal('application/json');
                // the JSON response body should have a
                // key-value pair of {"status": "success"}
                res.body.status.should.eql('success');
                // the JSON response body should have a
                // key-value pair of {"data": [3 role objects]}
                res.body.data.length.should.eql(3);
                // the first object in the data array should
                // have the right keys
                res.body.data[0].should.include.keys(
                  'id', 'name', 'dsc', 'active'
                );
                done();
              });
            });
          });
        });
        ```

        _**Note**: `process.env.NODE_ENV = 'test'` is inserted on top to suppress that the
        the test output is messed up with log statements._

        _**Note**: The server (app) is exported in `app.js` with `module.exports = app.listen(config.port)`
        so that tests may run properly, or you'll get an error message._

        _**Note**: Seed methods in `beforeEach()`, explained below, are used to clear and populate the database for testing._

2.  Run the Tests from the `server` directory:

    ```
    npm test
    ```

    or with debugging activated (see use of debug statemens below):

    ```
    DEBUG="4members*" npm test
    ```

    _**Note**: However, this will mess up your test output._

    The test procedures will output something like this:

    ```
    Server started on port 8081
    ```


      routes : /api/v0.01/roles
        GET /api/v0.01/roles
          ✓ should respond with all roles
        GET /api/v0.01/roles/:id
          ✓ should respond with a single role
          ✓ should throw an error if the role id is null
          ✓ should throw an error if the role is not found


      4 passing (149ms)
    ```

## Populating Tables with Seed Data

1.  In the `server/seed` directory create a file `tablename.json`. In this
    json file create an array of table rows (objects) to populate your table.
    Here's an example for table `roles`:

        ```
        [
            {
                "id"     : 1,
                "name"   : "admin",
                "dsc"    : "can create/enable/disable users and their privileges",
                "active" : true
            },
            {
                "id"     : 2,
                "name"   : "superuser",
                "dsc"    : "can create/update/delete code tables and customization parameters",
                "active" : true
            },
            {
                "id"     : 3,
                "name"   : "user",
                "dsc"    : "regular user of the application",
                "active" : true
            }
        ]
        ````

        _**Note**: If `id` is not provided, 4member's API will automatically create a unique `id`
        for each record. If `active` is not provided, `active` defaults to `true`!_

        _**Note**: We recommend using [faker](https://github.com/marak/Faker.js/) to generate
        (fake) seed data where appropriate._

2.  Create file `seed_TableName.js` in folder `seed` and create a method `loadTableName()`. Here's
    an example of `seed_roles.js`:

        ```
        const roles = require('./roles.json')
        const RolesHelpers = require('../src/db/RolesHelpers')
        const debugLoadRoles = require('debug')('4members.seed_roles.loadRoles')

        module.exports = {
          async loadRoles() {
            debugLoadRoles('INPUT: (none)')
            await RolesHelpers.deleteAll()
            for (var i=0; i<roles.length; i++) {
              try {
                const res = await RolesHelpers.insert(roles[i].id, roles[i].name, roles[i].dsc, roles[i].active)
                if (res.error) {
                  debugLoadRoles('RETURNS: %o', res.error)
                } else {
                  debugLoadRoles('RETURNS: "success"')
                }
              } catch(e) {
                console.log(e.stack)
              }
            }
          }
        }
        ```

        _**Note**: Use of debug statements will be explained below._

        _**Note**: `deleteAll()` helper method is used to clear off table `roles`. Helper
        method `insert()` is used to populate the table._

        _**Note**: Method `loadRoles()` will be called in `beforeEach()` hook of the integration
        tests._

3.  Add your `loadTableName()` method to file `server/seed/index.js`. Here's an example of
    `loadRoles()`:

        ```
        (async () => {
            const seed_roles = require('./seed_roles')
            await seed_roles.loadRoles()
        })().catch(e => console.error(e.stack))
        ```

4.  Call `npm run seed` from the `server` directory to populate your tables:

    ```
    npm run seed
    ```

## Use of Debugging Utility debug

Debugging utility [debug](https://github.com/visionmedia/debug) is used to provide
in-depth information of app _4members_.

With `debug` an environment variable `DEBUG` is used to define the scope of debugging,
if set up accordingly. With the follwoing approach debugging is applied to the whole
_4members_ app, to a specific module of the app or to a specific method of a module.

All debug statements start with the identifier `"4members"`. Thus, if environment
variable is set `DEBUG="4members*"`, all the debug statements of the whole app will be
output.

Debug statements of a specific module start with the identifier `"4members.specificModule"`.
Thus, if environment variable is set to `DEBUG="4members.specificModule*"`, all debug
statements of this spefic module are output.

Debug statements of a specific method start with the identifier `"4members.specificModule.specificMethod"`.
Thus, if environment variable is set to `DEBUG="4members.specificModule.specificMethod*"`,
only debug statements of this specific method are output.

Here's an example of the definition of debugging "functions" (`const`) of module `RoleHelpers`:

```
const debug = require('debug')('4members.RolesHelpers')
const debugGet = require('debug')('4members.RolesHelpers.get')
```

Function `debug()` is then used in the context of the module `RoleHelpers` and
function `debugGet()` is used in the context of function `get()` of this module.
For example:

```
async get (id) {
    debugGet('INPUT: id=%d', id)
    ....
}
```

To apply the scope of debugging to a specific method, start the server with:

```
DEBUG="4members.specificModule.specificMethod*" npm start
```

To apply the scope of debugging to the whole app _4members_ in test runs:

```
DEBUG="4members*" npm test
```

## Set Up Testing with a Test Database

In order to test the application, we strongly encourage the use of a test database.
The following steps will guide you in the process of setting up a test database.

## Authentication

Every access to the API needs authentication. When the user registers or logs in a token
is returned. Every consequent api call must provide this bearer token (`Bearer <token>`) in the
`authorization` header of the http request. The token is verified by a corresponding express
middleware. Here's an example of querying all users:

```
  app.get('/api/v0.01/users',
    AuthenticationHelpers.verifyToken,
    UsersController.getAll)
```

`AuthenticationHelpers.verifyToken()` verifies the token and puts it into `req`, so that it
can be used by subsequent methods. An error message is sent back, if the token can not be
verified.

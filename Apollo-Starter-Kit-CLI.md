# Apollo Universal Starter Kit CLI

We encourage you to modularize your Apollo Universal Starter Kit-based applications. It's best to design each
application module as a decoupled chunk of functionality to make sure that deleting this module won't affect the other 
parts of the application.

To help you create and delete new application modules, the starter kit comes with a custom Command Line Interface (CLI).

You can view the help guide on using the CLI with by running:

```bash
yarn cli
```

In the command line, you'll see how to use the CLI, the available commands, and the optional parameters, which you can
pass to the commands:

```bash
yarn cli

$ node tools/cli

   cli 1.0.0 - Full info: https://github.com/sysgears/apollo-universal-starter-kit/wiki/Apollo-Starter-Kit-CLI

   USAGE

     cli <command> [options]

   COMMANDS

     addmodule <moduleName> [location]                  Create a new Module.
     addcrud <moduleName> [location] [tablePrefix]      Create a new Module with CRUD
     deletemodule <moduleName> [location]               Delete a Module
     help <command>                                     Display help for a specific command

   GLOBAL OPTIONS

     -h, --help         Display help                                      
     -V, --version      Display version                                   
     --no-color         Disable colors                                    
     --quiet            Quiet mode - only displays warn and error messages
     -v, --verbose      Verbose mode - will also output debug messages    

Done in 0.94s.
```

## Basic Scaffolding with `addmodule`

You can generate a feature module using the following command:

```bash
yarn cli addmodule Order
```

The `addmodule` command will create all the files for a new application module `Order` for both the client and the
server applications. Note that `addmodule` (unlike [`addcrud`](#creating-crud-modules-with-addcrud)) only creates
_empty files without the actual implementation_ of the CREATE, READ, UPDATE, and DELETE (CRUD) functionality.

You can consider a module generated with `addmodule` as an empty template without any functionality.

You'll see the following output after the generation of the module is completed:

```bash
# The output
yarn run v1.9.4
$ node tools/cli addmodule Order
Copying client files…
✔ The client files have been copied!
✔ Module for client successfully created!
Copying server files…
✔ The server files have been copied!
✔ Module for server successfully created!
Done in 11.15s.
```

The CLI will generate the following files for the server under the directory `packages/server/src/modules/Order/`:

```
packages/server/src/modules/Order/
├── __tests__
    └── Order.spec.ts              # a simple test
├── index.ts                       # a basic file with imported schema, resolvers, and global Feature
├── resolvers.ts                   # GraphQL resolvers
├── schema.graphql                 # a GraphQL schema
└── sql.ts                         # a Knex connector
```

The CLI will generate the following files for the client under the directory `packages/client/src/modules/Order/`:

```
packages/client/src/modules/Order/
├── __tests__
    └── Order.spec.ts                    # a simple test
├── components                           # basic components for the React Native app and for web app
    ├── OrderView.native.tsx             # a basic React Native View component
    └── OrderView.tsx                    # a basic web application View component
├── containers                           # stores containers for the Order
    └── Order.tsx                        # a basic container for OrderView component
├── graphql                              # stores GraphQL queris
    └── OrderQuery.graphql               # a basic GraphQL query for Order
├── locales                              # default localizations
    ├── en                               # English localization
        └── translations.json            # JSON with English translations
    └── ru                               # Russian localization
        └── translations.json            # JSON with Russian translations
    └── index.js                         # a utility JavaScript file    
├── index.native.tsx                     # a default React Native app file
└── index.tsx                            # a default web application file
```

The generated module is also imported into the `packages/server/src/modules/index.ts` file.

## Deleting Features with `deletemodule`

If you need to delete an existing module, run:

```bash
yarn cli deletemodule <moduleName>
```

You'll see the following confirmation in the command line:

```bash
yarn run v1.9.4
$ node tools/cli deletemodule Order
Deleting client files…
✔ Module for client successfully deleted!
Deleting server files…
✔ Module for server successfully deleted!
Done in 3.89s.
```

You can use this command to delete any standard module that Apollo Universal Starter Kit comes with.

## Creating CRUD Modules with `addcrud`

The `addcrud` command is similar to `addmodule` in that it also generates application modules. But `addcrud` does much
more than just creates a module template you can use to build new functionality from scratch. The modules generated by
`addcrud` are fully prepared to perform CRUD operations.

`addcrud` does the following:

* It generates all the application module files, including the following key files:
  * A **GraphQL schema**, provides automatically generated GraphQL types and fields for each kind of operation you can
  perform on the newly created module
  * A **domain schema**, implements the pattern for corporate applications [Domain Schema]
  * **Resolvers**, contain the queries, mutations, and subscriptions to perform all kinds of CRUD operations on the 
  entity
* It creates `sql.ts` to provide the methods to query the database
* It creates the migrations (adds new tables) and seeds (adds the sample data) for the new entity you create

The key difference between `addcrud` and [`addmodule`](#basic-scaffolding-with-addmodule) is that with `addcrud` you get
an application module that you can test immediately by sending GraphQL queries to the server, whereas with modules
generated by `addmodule` you only get a template and you need to manually write all the queries, mutations, schemas, and
so on.

You can generate a new application module with `addcrud` using the following command:

```bash
yarn cli addcrud Order
```

The command line will show the following output:

```bash
$ node tools/cli addcrud Order
Copying server files…
✔ The server files have been copied!
Copying database files...
✔ The database files have been copied!
✔ Module for server successfully created!
Done in 1.86s.
```

`addcrud` creates new server modules with the following structure under `packages/server/src/modules/ModuleName`:

```
packages/server/src/modules/Order
├── __tests__
    └── Order.spec.ts           # a simple test
├── index.ts                    # creates a new server module with the schema, entity, and resolvers
├── resolvers.ts                # GraphQL resolvers
├── schema.graphql              # a GraphQL schema
├── schema.js                   # a Domain Schema entity
└── sql.ts                      # a Knex connector
```

The created files for the Order module:

* `resolvers`, contain the GraphQL queries to get an order, a list of orders, or a paginated result with orders.
* `schema.js`, contains a schema generated with [Domain Schema] (to create, update, and sort items)

Besides generating the actual module files, the `addcrud` command will also add a migration and a seed in the
`packages/server/src/database/migrations/` and `packages/server/src/database/seeds` directories respectively:

* `packages/server/src/database/migrations/1542808346607_ModuleName.js`
* `packages/server/src/database/seeds/1542808346607_ModuleName.js`

To test the modules generated with `addcrud`:

1. Run the Apollo Universal Starter Kit project with `yarn watch`
2. Follow to the [GraphiQL page]
3. Run your requests and mutations against the module.

### Using Optional Parameters with CLI Commands

You can pass an optional parameter to the `addmodule` and `deletemodule` commands (not to `addcrud`). If you want to
generate only a client-side or only a server-side module, pass the parameter `client` or `server` respectively when
running the command.

For example, the following command will generate the module `Carrot` only for the client-side React application:

```bash
yarn cli addmodule Carrot client
```

Similarly, you can generate only a server-side module with `yarn cli addmodule Carrot server`.

Using such options with `deletemodule` will delete the module on the client or server depending on what you passed as a
parameter.

## Running CLI with Options (Flags)

To see the CLI help, run one of the following commands:

```bash
yarn cli
yarn cli -h
yarn cli --help
```

To view the current CLI version, run `yarn cli` with capitalized `-V` or `--version` parameter:

```bash
yarn cli -V
yarn cli --version
```

The output generated by the CLI is colored by default. You can turn off the colors by running the CLI with `--no-color`:

```bash
yarn cli --no-color
```

To hide warnings and error messages when you're using the CLI, run the CLI with the `--quiet` option:

```bash
yarn cli --quiet
```

To view the debug messages when using the CLI, run `cli` with the lowercase `-v` or `--verbose` option:

```bash
yarn cli -v
yarn cli --verbose
```

[graphiql page]: http://localhost:3000/graphiql
[domain schema]: https://github.com/sysgears/domain-schema
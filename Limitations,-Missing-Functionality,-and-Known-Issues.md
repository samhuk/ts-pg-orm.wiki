This page is for listing the current limitations and known issues with ts-pg-orm.

# Missing Functionality
1. No support for transactions.
2. For many-to-many relations, a join table store is created for these to create and delete rows, however as of writing (v4.1) they are currently quite simple, with only create and delete functionality.
3. When one has a many-to-many-to-many relation structure (this is usually found in user <-> user group <-> permission systems), `getSingle` and `getMutliple` don't have an ability to traverse the "middle" data format and, for example "find all of the permissions of a user". This requires complexity that would be undesirable. Currently, this SQL must be manually created using the type-enforced SQL info that is available for your data formats.

# Limitations
1. `getSingle` and `getMultiple` are limited to 3 levels of related data nesting in the Typescript types [0]. Deeper nesting will still execute nominally, but the Typescript linting will fail (i.e. complain) beyond 3 levels.

# Known Issues
1. `updateSingle` and `deleteSingle` have no way of limiting the number of rows affected. This is due to PostgreSQL not having `LIMIT` support for `UPDATE` and `DELETE` statements. Work will be undertaken to find a way to do this.

[0] This is due to performance issues that the Typescript compiler typically has with complex recursive types.
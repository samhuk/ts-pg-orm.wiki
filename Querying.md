This section describes how one can use stores to make simple or complex queries.

# Simple

This section includes examples of simple queries that do not ask for related data.

## Examples

Get a single user (with only "name" and "email" fields) that have the name "User 1":

```Typescript
import { Operator } from '@samhuk/data-filter/dist/types'

const user = await stores.user.get({
  fields: ['name', 'email'],
  filter: {
    field: 'name', op: Operator.EQUALS, val: 'User 1',
  },
})
```

Get a single user with the name "User 1" or email "user1@email.com":

```Typescript
import { DataFilterLogic, Operator } from '@samhuk/data-filter/dist/types'

const user = await stores.user.get({
  filter: {
    logic: DataFilterLogic.OR,
    nodes: [
      { field: 'name', op: Operator.EQUALS, val: 'User 1' },
      { field: 'email', op: Operator.EQUALS, val: 'user1@email.com' },
    ],
  },
})
```

Get the latest 5 users with names like "User*":

```Typescript
import { SortingDirection } from '@samhuk/data-query/dist/sorting/types'
import { Operator } from '@samhuk/data-filter/dist/types'

const users = await stores.user.getMany({
  query: {
    filter: {
      field: 'name', op: Operator.LIKE, val: 'User%',
    },
    page: 1,
    pageSize: 5,
    sorting: [{ field: 'dateCreated', dir: SortingDirection.DESC }],
  },
})
```

# Complex

This section includes examples of more complex queries, involving related data, paging on related data, and so on.

## Example

Get the city of the user with id 5:

```Typescript
import { Operator } from '@samhuk/data-filter/dist/types'

const result = await stores.user.get({
  fields: [],
  filter: {
    field: 'id', op: Operator.EQUALS, val: 5,
  },
  relations: {
    userAddress: { fields: ['city'] }
  },
})
const city = result?.userAddress?.city
```

Get the user with id 5, with their personal address, their 5 latest undeleted articles, and each article with their thumbnail image credit:

```Typescript
const result = await stores.user.get({
  filter: {
    field: 'id', op: Operator.EQUALS, val: 5,
  },
  relations: {
    userAddress: {
      filter: { field: 'type', op: Operator.EQUALS, val: 'personal' }
    },
    articles: {
      query: {
        filter: { field: 'dateDeleted', op: Operator.EQUALS, val: null },
        page: 1,
        pageSize: 5,
        sorting: [{ field: 'dateCreated', dir: SortingDirection.DESC }]
      },
      relations: {
        thumbnailImage: {
          fields: ['credit']
        }
      }
    }
  },
})
```
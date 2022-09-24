This guide will walk you through creating a `TsPgOrm` instance and data stores for a simple two-object app. For this example, we will call it the "User Article API".

# Prerequisites

[node and npm](https://nodejs.org/en/download/)

# Installing

`npm i --save ts-pg-orm @samhuk/data-filter @samhuk/data-query`

# Configuration

## Defining Objects

In ts-pg-orm, we define what our objects are via **Data Formats**. To create these, we create **Data Format Declarations** (DFD). For our User Article API, we will want to create two DFDs: A "user" and an "article".

Our User DFD can be defined like this:

```typescript
import { createDataFormatDeclaration } from 'ts-pg-orm/dist/dataFormat'
import { BASE_ENTITY_FIELDS, COMMON_FIELDS } from 'ts-pg-orm/dist/dataFormat/common'

const USER_DFD = createDataFormatDeclaration({
  name: 'user',
  fields: [
    ...BASE_ENTITY_FIELDS,
    COMMON_FIELDS.name50,
    { name: 'email', dataType: DataType.STRING, dataSubType: StringDataSubType.VARYING_LENGTH, maxLength: 100 },
    { name: 'passwordHash', dataType: DataType.STRING, dataSubType: StringDataSubType.FIXED_LENGTH, length: 64 },
  ],
} as const)
```

Our Article DFD can be defined like this:

```typescript
const ARTICLE_DFD = createDataFormatDeclaration({
  name: 'article',
  fields: [
    ...BASE_ENTITY_FIELDS,
    { name: 'title', dataType: DataType.STRING, dataSubType: StringDataSubType.VARYING_LENGTH, maxLength: 100 },
    { name: 'creatorUserId', dataType: DataType.NUMBER, dataSubType: NumberDataSubType.INTEGER },
    { name: 'body', dataType: DataType.STRING, dataSubType: StringDataSubType.VARYING_LENGTH, maxLength: 5000},
  ],
} as const)
```

## Creating the `TsPgOrm` Instance

We need to load in our two DFDs and define any **Relations** between them. In this case, they have one relation: Articles have a `creatorUserId` field that will relate to one User. We achieve this like this:

```typescript
import { createTsPgOrm } from 'ts-pg-orm'
import { RelationType } from 'ts-pg-orm/dist/relations/types'

const ORM = createTsPgOrm()
  .loadDataFormats([USER_DFD, ARTICLE_DFD] as const)
  .loadRelations(dfs => [
    {
      type: RelationType.ONE_TO_MANY,
      fromOneField: dfs.user.fieldRefs.id,
      toManyField: dfs.article.fieldRefs.creatorUserId,
    },
  ] as const)
```

Here we have created the `TsPgOrm` ORM instance, loading in our DFDs defined earlier and defining a "one-to-many" relation from a User to an Article. This is because a User can create (relate to) *many* Articles, however an Article can only be created by (relate to) *one* User.

## Connecting and Provisioning

Before using the `TsPgOrm` instance, it needs to connect to a PostgreSQL database. ts-pg-orm uses `simple-pg-client` to achieve this. After connecting to the database, we can proceed with creating our data stores. This can be done like this (in this example we will use async/await):

```typescript
import { createConsoleLogEventHandlers } from 'simple-pg-client'

const createOrmStores = async () => {
  await ORM.initDbClient({
    host: 'localhost',
    port: 5432,
    user: 'postgres',
    password: 'postgres',
    db: 'ts-pg-orm-test',
    createDbIfNotExists: true,
    extensions: ['uuid-ossp'],
    events: {
      ...createConsoleLogEventHandlers(),
    },
  })

  const stores = await ORM.createStores({ unprovisionStores: true })
  return stores
}
```

This will use `simple-pg-client` to connect to the defined PostgreSQL server, create the defined database if it doesn't already exist, and then create all of the required tables for the data stores. We have returned `stores`, which is an object containing all of the stores, named according to the loaded Data Format Declarations.

# Using Data Stores

Now that we have created our `TsPgOrm` instance, connected it, and provisioned it, we can now use it to perform CRUD operations!

## Creating Records

```typescript
const user1 = await stores.user.create({ name: 'User 1', email: 'user1@email.com', passwordHash: '123' })
const article1 = await stores.article.create({ title: 'Article 1', creatorUserId: user1.id, body: 'lorum ipsum' })
```

## Getting Records

```typescript
import { Operator } from '@samhuk/data-filter/dist/types'
import { SortingDirection } from '@samhuk/data-query/dist/sorting/types'

const userWithTheirArticles = stores.user.get({
  fields: ['uuid', 'name', 'email', 'dateCreated'],
  filter: { field: 'dateDeleted', op: Operator.EQUALS, val: null },
  relations: {
    articles: {
      query: {
        filter: { field: 'dateDeleted', op: Operator.EQUALS, val: null },
        page: 1,
        pageSize: 10,
        sorting: [{ field: 'dateCreated', dir: SortingDirection.DESC }],
      },
      fields: ['uuid', 'dateCreated', 'title'],
    },
  },
})
```

## Updating Records

```typescript
await stores.user.update({
  record: { name: 'not User 1 anymore' },
  query: {
    filter: { field: 'id', op: Operator.EQUALS, val: 1 },
  },
  return: 'first',
})
```

## Deleting Records

```typescript
await stores.user.delete({
  query: {
    filter: { field: 'id', op: Operator.EQUALS, val: 1 },
  },
  return: 'first',
})
```

# Creating Types

ts-pg-orm allows us to define record types from our Data Format Declarations, using a collection of generic types, like so:

```typescript
import { ToRecord, CreateRecordOptions } from 'ts-pg-orm/dist/dataFormat/types'

type UserRecord = ToRecord<typeof USER_DFD>
/*
type UserRecord = {
    dateDeleted?: string;
    id: number;
    uuid: string;
    dateCreated: string;
    name: string;
    email: string;
    passwordHash: string;
}
*/
type CreateUserRecordOptions = CreateRecordOptions<typeof USER_DFD>
type ArticleRecord = ToRecord<typeof ARTICLE_DFD>
type CreateArticleRecordOptions = CreateRecordOptions<typeof ARTICLE_DFD>
```
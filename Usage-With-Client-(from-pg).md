If you already have a connected and ready-to-use `Client` instance (from the `pg` npm package), or don't want to create your own instance of `SimplePgClient` (from the `simple-pg-client` npm package) to give to your `TsPgOrm` instance, one can alternatively give `TsPgOrm` a `Client` instance directly.

```typescript
import { Client } from 'pg'
import { createTsPgOrm } from 'ts-pg-orm'

const client = new Client(...)

// ...
// client connection logic
// ...

const ORM = createTsPgOrm()
  .loadDataFormats([...])
  .loadRelations(dfs => [...])

ORM.setDbClientByClient({ client })
```
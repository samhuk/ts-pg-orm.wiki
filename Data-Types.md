# Data Types

This section describes the available data types and sub-types of ts-pg-orm, and provides some examples of each.

There are 5 available data types: [Number](https://github.com/samhuk/ts-pg-orm/wiki/API#number), [String](https://github.com/samhuk/ts-pg-orm/wiki/API#string), [Boolean](https://github.com/samhuk/ts-pg-orm/wiki/API#boolean), [Epoch](https://github.com/samhuk/ts-pg-orm/wiki/API#epoch), [JSON](
https://github.com/samhuk/ts-pg-orm/wiki/API#json). Each of these have their own sub-types.

## Number

### Serial

#### Examples

```Typescript
id: { type: DataType.NUM, subType: NumSubType.SERIAL }
```

### Integer

#### Examples

```Typescript
creatorUserId: { type: DataType.NUM, subType: NumSubType.INT },
```

### Real

#### Examples

```Typescript
popularity: { type: DataType.NUM, subType: NumSubType.REAL },
```


### Integer Enum

#### Examples

```Typescript
enum TShirtSizes { S, M, L }

size: { type: DataType.NUM, subType: NumSubType.INT_ENUM, default: TShirtSizes.M },
```

## String

### Fixed-length

#### Examples

```Typescript
passwordHash: { type: DataType.STR, subType: StrSubType.FIXED_LENGTH, len: 64 },
```

### Varying-length

#### Examples

```Typescript
name: { type: DataType.STR, subType: StrSubType.VAR_LENGTH, maxLen: 50 },
```

### UUID v4

#### Examples

```Typescript
uuid: { type: DataType.STR, subType: StrSubType.UUID_V4, autoGenerate: true },
```

### String Enum

#### Examples

```Typescript
enum TShirtSizes { S = 'small', M = 'medium', L = 'large' }

size: { type: DataType.STR, subType: StrSubType.ENUM, default: TShirtSizes.M },
```

## Boolean

### Examples

```Typescript
verified: { type: DataType.BOOL },
```

## Epoch

### Date-time with timezone

#### Examples

Typical "date created" field:

```Typescript
dateCreated: { type: DataType.EPOCH, subType: EpochSubType.DATE_TIME_WITH_TIMEZONE, defaultToCurrentEpoch: true },
```

Typical "date deleted" field:

```Typescript
dateDeleted: { type: DataType.EPOCH, subType: EpochSubType.DATE_TIME_WITH_TIMEZONE, allowNull: true, excludeFromCreateOptions: true },
```

## JSON

### Array

#### Examples

```Typescript
recipeSteps: { type: DataType.JSON, subType: JsonSubType.ARRAY, default: null as ({ durationMins: number, body: string })[] },
```

### Array

#### Examples

```Typescript
prefs: { type: DataType.JSON, subType: JsonSubType.OBJECT, default: null as ({ darkMode: boolean })[] },
```
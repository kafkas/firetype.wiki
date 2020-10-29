### [FTCollectionModel](../core/src/FTCollectionModel.ts)

Represents the data model for a specific collection and its subcollections. You don't need to import `FTCollectionModel` and use it in your code. Instead you need to make sure that your collection models have the same shape as `FTCollectionModel`.

#### Properties:

- `model`: Contains the raw and processed models.
  - `raw`: The shape of the documents belonging to this collection.
  - `processed`: The processed model. You may find it helpful to use a class but any object type would work.
- `readonlyFields` (optional): An object type whose keys are the field names in the raw model that are read-only for clients and values are `true`. You can mark fields as read-only in Firestore Security rules. Since the Admin SDK bypasses security rules this field has no effect when used with `@firetype/server`.
- `sub` (optional): Contains the collection models for all subcollections keyed by their actual keys on Firestore.

#### Definition:

```ts
interface FTCollectionModel {
  model: {
    raw: FTDocumentData;
    processed: unknown;
  };
  readonlyFields?: {
    [field: string]: true;
  };
  sub?: {
    [collectionKey: string]: FTCollectionModel;
  };
}
```

### [FTFirestoreModel](../core/src/FTFirestoreModel.ts)

Represents the data model for the entire Firestore database. As with `FTCollectionModel` you don't need to import `FTFirestoreModel` and use it in your code. Instead you need to make sure that your Firestore model has the same shape as `FTFirestoreModel`.

#### Properties:

A key for each collection at the root level, with each key mapped to a `FTCollectionModel`.

#### Definition:

```ts
interface FTFirestoreModel {
  [collectionKey: string]: FTCollectionModel;
}
```

### [FTFirestore](src/firestore/FTFirestore.ts)

Allows you to create an object through which you can read and write to your well-typed documents and collections. You need to create only one `FTFirestore` instance and use it throughout your application.

```ts
constructor(describer, app)
```

```ts
collection(key)
```
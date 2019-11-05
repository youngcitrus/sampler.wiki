## Component Hierarchy
```javascript
Root
  App
    Nav Bar
    Main Content
    Footer
```
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.


`/`
  * `Home`

`/login`
  * `SessionForm`

`/signup`
  * `SessionForm`

`/samplePacks/:samplePackId`
  * `SamplePackShow`

`/collections`
  * `CollectionsIndex`

`/collections/:collectionId`
  * `CollectionShow`

`/collections/new`
* `CreateCollectionForm`

`/collections/:collectionId/edit`
* `EditCollectionForm`


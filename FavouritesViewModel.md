# FavouritesViewModel

``` swift
class FavouritesViewModel 
```

## Inheritance

[`GIFCollectionVMProtocol`](./GIFCollectionVMProtocol)

## Initializers

### `init(favouriteService:)`

``` swift
init(favouriteService: GIFFavouritesInterface) 
```

## Properties

### `favouriteService`

``` swift
var favouriteService: GIFFavouritesInterface
```

### `dataSource`

``` swift
var dataSource: GIFUIModel 
```

## Methods

### `fetchFavourites(withCompletion:)`

``` swift
func fetchFavourites(withCompletion completion: () -> ()) 
```

### `getDataSource()`

``` swift
func getDataSource() -> GIFUIModel 
```

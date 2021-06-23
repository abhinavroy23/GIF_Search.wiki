# GIFFavouritesService

This service implements file system

``` swift
struct GIFFavouritesService 
```

## Inheritance

`GIFFavouritesInterface`

## Initializers

### `init(cachingService:)`

``` swift
init(cachingService: GIFCachingInterface) 
```

## Properties

### `cachingService`

``` swift
let cachingService: GIFCachingInterface
```

## Methods

### `addToFavourite(image:url:)`

``` swift
func addToFavourite(image: UIImage, url: URL) 
```

### `removeFromFavourite(url:)`

``` swift
func removeFromFavourite(url: URL) 
```

### `getAllCachingKeys()`

``` swift
func getAllCachingKeys() -> [URL] 
```

### `existsInFavourites(url:)`

``` swift
func existsInFavourites(url: URL) -> Bool 
```

### `getImage(forUrl:completion:)`

``` swift
func getImage(forUrl url: URL, completion: @escaping (_ image: UIImage?) -> ()) 
```

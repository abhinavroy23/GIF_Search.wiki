# GIFMockCachingService

``` swift
struct GIFMockCachingService: GIFCachingInterface 
```

## Inheritance

`GIFCachingInterface`

## Methods

### `getCachedImage(forUrl:withCompletion:)`

``` swift
func getCachedImage(forUrl url: URL, withCompletion completion: @escaping (UIImage?) -> ()) 
```

### `store(image:forUrl:)`

``` swift
func store(image: UIImage, forUrl url: URL) 
```

### `remove(forUrl:)`

``` swift
func remove(forUrl url: URL) 
```

### `getCachedImageFromDisk(forUrl:withCompletion:)`

``` swift
func getCachedImageFromDisk(forUrl url: URL, withCompletion completion: @escaping (UIImage?) -> ()) 
```

### `storeInDisk(image:forUrl:)`

``` swift
func storeInDisk(image: UIImage, forUrl url: URL) 
```

### `removeFromDisk(forUrl:)`

``` swift
func removeFromDisk(forUrl url: URL) 
```

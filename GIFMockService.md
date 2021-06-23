# GIFMockService

``` swift
struct GIFMockService: GIFInterface 
```

## Inheritance

`GIFInterface`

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

### `setGif(onImageView:withUrl:placeholderImage:completion:)`

``` swift
func setGif(onImageView imageView: UIImageView, withUrl url: URL, placeholderImage: UIImage?, completion: @escaping () -> ()) 
```

### `setGif(onImageView:withData:completion:)`

``` swift
func setGif(onImageView imageView: UIImageView, withData data: Data, completion: @escaping ()->()) 
```

### `setGif(onImageView:withName:inBundle:completion:)`

``` swift
func setGif(onImageView imageView: UIImageView, withName name: String, inBundle bundle: Bundle?, completion: @escaping ()->()) 
```

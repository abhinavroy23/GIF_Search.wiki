# GIFService

``` swift
struct GIFService: GIFInterface 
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
let cachingService : GIFCachingInterface
```

## Methods

### `setGif(onImageView:withUrl:placeholderImage:completion:)`

Method to set GIF on a image View

``` swift
func setGif(onImageView imageView: UIImageView, withUrl url: URL, placeholderImage: UIImage?, completion: @escaping ()->()) 
```

#### Parameters

  - imageView: imageView on which the GIF needs to be shown
  - url: URL for the image

### `setGif(onImageView:withData:completion:)`

Method to set GIF on a image View

``` swift
func setGif(onImageView imageView: UIImageView, withData data: Data, completion: @escaping ()->()) 
```

#### Parameters

  - imageView: imageView on which the GIF needs to be shown
  - data: NSData for the image

### `setGif(onImageView:withName:inBundle:completion:)`

Method to set GIF on image view

``` swift
func setGif(onImageView imageView: UIImageView, withName name: String, inBundle bundle: Bundle?, completion: @escaping ()->()) 
```

#### Parameters

  - imageView: imageView on which the GIF needs to be shown
  - name: name of the image file
  - bundle: Bundle from which the image needs to be rendered

# GIFUIModel

``` swift
struct GIFUIModel 
```

## Initializers

### `init()`

Empty initializer

``` swift
init() 
```

### `init(gifDataModel:)`

Initailizer for GIFUIModel - for trending & search

``` swift
init(gifDataModel: GIFMResponse) 
```

### `init(withGifUrls:)`

Initiazer for GIFUIModel - for favourites

``` swift
init(withGifUrls gifUrls: [String]) 
```

## Properties

### `gifs`

``` swift
var gifs: [GIFUIResult] 
```

### `offset`

``` swift
var offset: Int = 1
```

### `limit`

``` swift
var limit: Int = 20
```

## Methods

### `updateModel(withDataModel:)`

Function to update data model with more pagination data

``` swift
mutating func updateModel(withDataModel gifDataModel: GIFMResponse) 
```

### `flush()`

``` swift
mutating func flush() 
```

# GIFAPIRequest

``` swift
enum GIFAPIRequest: Request 
```

## Inheritance

`Request`

## Enumeration Cases

### `trendingGifs`

``` swift
case trendingGifs(offset: Int, limit: Int)
```

### `searchGifs`

``` swift
case searchGifs(searchQuery: String, offset: Int, limit: Int)
```

## Properties

### `url`

Provide `URL` for each request

``` swift
var url: URL? 
```

### `header`

Provide `Header` for each request

``` swift
var header: [String : String]? 
```

### `body`

Provide `Reuqest Body` for each request

``` swift
var body: [String : AnyHashable]? 
```

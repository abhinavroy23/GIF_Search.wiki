# GIFAPIMockClient

``` swift
struct GIFAPIMockClient: GIFAPIInterface 
```

## Inheritance

[`GIFAPIInterface`](./GIFAPIInterface)

## Methods

### `fetchTrendingGifs(offset:limit:completion:)`

``` swift
func fetchTrendingGifs(offset: Int, limit: Int, completion: @escaping (Result<GIFMResponse>) -> ()) 
```

### `searchGifs(searchQuery:offset:limit:completion:)`

``` swift
func searchGifs(searchQuery: String, offset: Int, limit: Int, completion: @escaping (Result<GIFMResponse>) -> ()) 
```

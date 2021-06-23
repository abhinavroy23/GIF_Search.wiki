# GIFAPIService

``` swift
struct GIFAPIService: GIFAPIInterface 
```

## Inheritance

[`GIFAPIInterface`](./GIFAPIInterface)

## Initializers

### `init(networkService:)`

``` swift
init(networkService: NetworkInterface) 
```

## Properties

### `networkService`

``` swift
var networkService: NetworkInterface
```

## Methods

### `fetchTrendingGifs(offset:limit:completion:)`

Fetch Trending GIFs

``` swift
func fetchTrendingGifs(offset: Int, limit: Int, completion: @escaping (Result<GIFMResponse>) -> ()) 
```

#### Parameters

  - offset: offset for pagination
  - limit: limit for pagination
  - completion: completion handler for response

### `searchGifs(searchQuery:offset:limit:completion:)`

Fetch GIFs as per the search query

``` swift
func searchGifs(searchQuery: String, offset: Int, limit: Int, completion: @escaping (Result<GIFMResponse>) -> ()) 
```

#### Parameters

  - searchQuery: query for the search
  - offset: offset for pagination
  - limit: limit for pagination
  - completion: completion handler for response

# HomeViewModel

``` swift
class HomeViewModel 
```

## Inheritance

[`GIFCollectionVMProtocol`](./GIFCollectionVMProtocol)

## Nested Type Aliases

### `UICompletion`

``` swift
typealias UICompletion = (_ sucess: Bool, _ error: Error?) -> ()
```

## Initializers

### `init(apiService:)`

``` swift
init(apiService: GIFAPIInterface) 
```

## Properties

### `gifApiService`

Capabilities

``` swift
let gifApiService: GIFAPIInterface
```

### `trendingDataSource`

data source

``` swift
var trendingDataSource: GIFUIModel 
```

### `searchDataSource`

``` swift
var searchDataSource: GIFUIModel 
```

### `isSearchActive`

instance variables

``` swift
var isSearchActive: Bool = false
```

## Methods

### `getDataSource()`

``` swift
func getDataSource() -> GIFUIModel 
```

### `fetchTrending(initialFetch:withCompletion:)`

``` swift
func fetchTrending(initialFetch: Bool, withCompletion completion: @escaping UICompletion) 
```

### `fetchSearchResults(initialFetch:forQuery:withCompletion:)`

``` swift
func fetchSearchResults(initialFetch: Bool, forQuery query: String, withCompletion completion: @escaping UICompletion) 
```

# HomeViewController

``` swift
class HomeViewController: UIViewController 
```

## Inheritance

[`GIFCollectionViewHandlerDelegate`](./GIFCollectionViewHandlerDelegate), `UISearchBarDelegate`, `UIViewController`

## Properties

### `searchBar`

``` swift
@IBOutlet var searchBar: UISearchBar!
```

### `collectionView`

``` swift
@IBOutlet weak var collectionView: UICollectionView!
```

### `loader`

``` swift
@IBOutlet weak var loader: SDAnimatedImageView! 
```

### `loaderHeightContraint`

``` swift
@IBOutlet weak var loaderHeightContraint: NSLayoutConstraint!
```

### `infinityLoader`

``` swift
@IBOutlet weak var infinityLoader: SDAnimatedImageView! 
```

### `infinityLoaderHeightConstraint`

``` swift
@IBOutlet weak var infinityLoaderHeightConstraint: NSLayoutConstraint!
```

### `cancelBarButton`

``` swift
@IBOutlet weak var cancelBarButton: UIBarButtonItem!
```

### `collectionHandler`

``` swift
var collectionHandler: GIFCollectionViewHandler!
```

### `viewModel`

ViewModel

``` swift
var viewModel: HomeViewModel!
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `viewWillAppear(_:)`

``` swift
override func viewWillAppear(_ animated: Bool) 
```

### `fetchTrending(initialFetch:completion:)`

``` swift
func fetchTrending(initialFetch: Bool, completion: (()->())? = nil) 
```

### `fetchSearchResults(initialFetch:forQuery:completion:)`

``` swift
func fetchSearchResults(initialFetch: Bool, forQuery query: String, completion: (()->())? = nil) 
```

### `searchBarSearchButtonClicked(_:)`

``` swift
func searchBarSearchButtonClicked(_ searchBar: UISearchBar) 
```

### `searchBarTextDidBeginEditing(_:)`

``` swift
func searchBarTextDidBeginEditing(_ searchBar: UISearchBar) 
```

### `cancelButton()`

``` swift
@objc func cancelButton() 
```

### `didTapGIF(withUIModel:)`

``` swift
func didTapGIF(withUIModel uiModel: GIFUIResult) 
```

### `fetchNextBatch()`

``` swift
func fetchNextBatch() 
```

### `showCellError(errorMessage:)`

``` swift
func showCellError(errorMessage: String) 
```

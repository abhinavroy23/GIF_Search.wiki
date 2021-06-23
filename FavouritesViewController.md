# FavouritesViewController

``` swift
class FavouritesViewController: UIViewController 
```

## Inheritance

[`GIFCollectionViewHandlerDelegate`](./GIFCollectionViewHandlerDelegate), `UIViewController`

## Properties

### `collectionView`

``` swift
@IBOutlet weak var collectionView: UICollectionView!
```

### `viewModel`

ViewModel

``` swift
var viewModel: FavouritesViewModel!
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

### `fetchFavourites(completionHandler:)`

``` swift
func fetchFavourites(completionHandler completion: (()->())? = nil) 
```

### `didTapGIF(withUIModel:)`

``` swift
func didTapGIF(withUIModel uiModel: GIFUIResult) 
```

### `showCellError(errorMessage:)`

``` swift
func showCellError(errorMessage: String) 
```

### `fetchNextBatch()`

``` swift
func fetchNextBatch() 
```

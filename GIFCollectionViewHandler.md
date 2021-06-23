# GIFCollectionViewHandler

``` swift
class GIFCollectionViewHandler: NSObject 
```

## Inheritance

[`GIFCellDelegate`](./GIFCellDelegate), `NSObject`, `UICollectionViewDataSource`, `UICollectionViewDelegate`, `UICollectionViewDelegateFlowLayout`

## Initializers

### `init(collectionView:gifService:favouriteService:viewModel:delegate:)`

``` swift
init(collectionView: UICollectionView, gifService: GIFInterface, favouriteService: GIFFavouritesInterface, viewModel: GIFCollectionVMProtocol, delegate: GIFCollectionViewHandlerDelegate) 
```

## Properties

### `collectionView`

``` swift
var collectionView: UICollectionView
```

### `gifService`

``` swift
var gifService: GIFInterface
```

### `favouriteService`

``` swift
var favouriteService: GIFFavouritesInterface
```

### `viewModel`

``` swift
var viewModel: GIFCollectionVMProtocol
```

### `delegate`

``` swift
weak var delegate: GIFCollectionViewHandlerDelegate?
```

## Methods

### `reloadCollectionView()`

``` swift
func reloadCollectionView() 
```

### `collectionView(_:numberOfItemsInSection:)`

``` swift
func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int 
```

### `collectionView(_:cellForItemAt:)`

``` swift
func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell 
```

### `collectionView(_:layout:sizeForItemAt:)`

``` swift
func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize 
```

### `collectionView(_:layout:insetForSectionAt:)`

``` swift
func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, insetForSectionAt section: Int) -> UIEdgeInsets 
```

### `collectionView(_:willDisplay:forItemAt:)`

``` swift
func collectionView(_ collectionView: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt indexPath: IndexPath) 
```

### `collectionView(_:didSelectItemAt:)`

``` swift
func collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath) 
```

### `didSelectFavourite(forIndexPath:andImage:cell:)`

``` swift
func didSelectFavourite(forIndexPath indexPath: IndexPath, andImage image: UIImage, cell: GIFCell) 
```

### `showCellError(errorString:)`

``` swift
func showCellError(errorString: String) 
```

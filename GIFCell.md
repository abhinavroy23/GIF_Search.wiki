# GIFCell

``` swift
class GIFCell: UICollectionViewCell 
```

## Inheritance

`UICollectionViewCell`

## Properties

### `gifImageView`

``` swift
@IBOutlet weak var gifImageView: SDAnimatedImageView!
```

### `favouriteButton`

``` swift
@IBOutlet weak var favouriteButton: UIButton!
```

### `delegate`

``` swift
weak var delegate: GIFCellDelegate?
```

## Methods

### `favouriteAction(_:)`

``` swift
@IBAction func favouriteAction(_ sender: Any) 
```

### `awakeFromNib()`

``` swift
override func awakeFromNib() 
```

### `prepareForReuse()`

``` swift
override func prepareForReuse() 
```

### `configureCell(withUrl:gifService:delegate:indexPath:)`

``` swift
func configureCell(withUrl url: URL,
                     gifService: GIFInterface,
                     delegate: GIFCellDelegate?,
                     indexPath: IndexPath) 
```

### `toggleFavourite(show:)`

``` swift
func toggleFavourite(show: Bool) 
```

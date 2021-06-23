# DetailsViewController

``` swift
class DetailsViewController: UIViewController 
```

## Inheritance

`UIViewController`

## Properties

### `imageView`

``` swift
@IBOutlet weak var imageView: SDAnimatedImageView!
```

### `clipboardLabel`

``` swift
@IBOutlet weak var clipboardLabel: UILabel!
```

## Methods

### `instance(gifService:gifUIModel:)`

Instantiate view controller with parameters

``` swift
class func instance(gifService: GIFInterface, gifUIModel: GIFUIResult) -> DetailsViewController 
```

#### Parameters

  - gifService: GIFService to display & Handle GIFs
  - gifUIModel: GIFUIModel that contains GIF Data

#### Returns

DetailsViewController instance

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `copyButton(_:)`

Copy button action

``` swift
@IBAction func copyButton(_ sender: Any) 
```

### `whatsappButton(_:)`

Whatsapp action

``` swift
@IBAction func whatsappButton(_ sender: Any) 
```

### `shareButton(_:)`

Share Button action

``` swift
@IBAction func shareButton(_ sender: Any) 
```

### `backAction(_:)`

Back action

``` swift
@IBAction func backAction(_ sender: Any) 
```

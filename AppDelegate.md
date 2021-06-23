# AppDelegate

``` swift
@main
class AppDelegate: UIResponder, UIApplicationDelegate 
```

## Inheritance

`UIApplicationDelegate`, `UIResponder`

## Properties

### `persistentContainer`

``` swift
lazy var persistentContainer: NSPersistentContainer 
```

## Methods

### `application(_:didFinishLaunchingWithOptions:)`

``` swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool 
```

### `application(_:configurationForConnecting:options:)`

``` swift
func application(_ application: UIApplication, configurationForConnecting connectingSceneSession: UISceneSession, options: UIScene.ConnectionOptions) -> UISceneConfiguration 
```

### `application(_:didDiscardSceneSessions:)`

``` swift
func application(_ application: UIApplication, didDiscardSceneSessions sceneSessions: Set<UISceneSession>) 
```

### `saveContext()`

``` swift
func saveContext () 
```

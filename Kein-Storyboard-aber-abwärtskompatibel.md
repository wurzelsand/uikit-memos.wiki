# Kein Storyboard aber abwärtskompatibel

## Aufgabe

Ich verzichte auf das *Storyboard*, möchte aber, dass sowohl die neueren Szenen unterstützt werden als auch ältere Versionen ohne Szenen.

## Ausführung

* **Info.plist**: Lösche *Storyboard Name | Main* (versteckt unter *Application Scene Manifest*)

* **Info.plist**: Lösche *Main storyboard file base name*

**AppDelegate.swift**:

```swift
import UIKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?)
    -> Bool {
        if #available(iOS 13, *) {
            return true
        }
        window = UIWindow()
        window?.makeKeyAndVisible()
        let viewController = ViewController()
        window?.rootViewController = viewController
        return true
    }

    // MARK: UISceneSession Lifecycle

    @available(iOS 13, *)
    func application(
        _ application: UIApplication,
        configurationForConnecting connectingSceneSession: UISceneSession,
        options: UIScene.ConnectionOptions)
    -> UISceneConfiguration {
        return UISceneConfiguration(name: "Default Configuration",
                                    sessionRole: connectingSceneSession.role)
    }
}
```

**SceneDelegate.swift**:

```swift
import UIKit

@available(iOS 13, *)
class SceneDelegate: UIResponder, UIWindowSceneDelegate {

    var window: UIWindow?

    func scene(_ scene: UIScene,
               willConnectTo session: UISceneSession,
               options connectionOptions: UIScene.ConnectionOptions)
    {
        guard let windowScene = (scene as? UIWindowScene) else { return }
        window = UIWindow(windowScene: windowScene)
        let viewController = ViewController()
        window?.rootViewController = viewController
        window?.makeKeyAndVisible()
    }
}
```

**ViewController.swift**:

```swift
import UIKit

class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .yellow
    }
}
```
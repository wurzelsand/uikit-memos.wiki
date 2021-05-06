# Blue square on iPad - UIView einbetten

## Aufgabe

<a><img src="images/blue-square-on-ipad.png" width=400></a>

Ich möchte ein `UIView` namens `contentView` hinzufügen, das einfach so groß ist wie die *SafeArea*. In ihm möchte ich ein `UIView` namens `SquareView` einbetten (so groß wie `contentView`) und in ihm soll ein quadratförmiges `UIView` eingebettet sein. Dieses quadratförmige `UIView` soll möglichst viel Platz ausfüllen. Es soll immer seine Farbe von Blau nach Grün und umgekehrt wechseln, wenn es angeklickt wird.

### Themen

* Constraints mit einigen Extensions.
* `addGestureRecognizer` und Weiterleitung von Ereignissen an den `ViewController`.
* Ableitung eines `UIViews`


## Ausführung

* Wir löschen das Storyboard.

```swift
import UIKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions:
                        [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        if #available(iOS 13, *) { return true}
        window = UIWindow()
        window?.makeKeyAndVisible()
        return true
    }
    
    @available(iOS 13, *)
    func application(_ application: UIApplication,
                     configurationForConnecting connectingSceneSession: UISceneSession,
                     options: UIScene.ConnectionOptions) -> UISceneConfiguration {
        return UISceneConfiguration(name: "Default Configuration",
                                    sessionRole: connectingSceneSession.role)
    }
}

@available(iOS 13, *)
class SceneDelegate: UIResponder, UIWindowSceneDelegate {

    var window: UIWindow?

    func scene(_ scene: UIScene,
               willConnectTo session: UISceneSession,
               options connectionOptions: UIScene.ConnectionOptions) {
        guard let scene = (scene as? UIWindowScene) else { return }
        window = UIWindow(windowScene: scene)
        let viewController = ViewController()
        window?.rootViewController = viewController
        window?.makeKeyAndVisible()
    }
}

extension UIView {
    func constrainEqual(to: AnyObject,
                        _ attribute: NSLayoutConstraint.Attribute,
                        multiplier: CGFloat = 1,
                        constant: CGFloat = .zero) {
        NSLayoutConstraint.activate([
            NSLayoutConstraint(item: self,
                               attribute: attribute,
                               relatedBy: .equal,
                               toItem: to,
                               attribute: attribute,
                               multiplier: multiplier,
                               constant: constant)
        ])
    }
    
    func constrainEdges(to view: AnyObject) {
        constrainEqual(to: view, .top)
        constrainEqual(to: view, .bottom)
        constrainEqual(to: view, .left)
        constrainEqual(to: view, .right)
    }
}

class ViewController: UIViewController {
    
    let contentView = UIView()

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .red
        view.addSubview(contentView)
        contentView.translatesAutoresizingMaskIntoConstraints = false
        contentView.constrainEdges(to: view.safeAreaLayoutGuide)
        contentView.backgroundColor = .yellow
        let squareView = SquareView(color: .blue, tapped: changeColor(of:))
        contentView.addSubview(squareView)
        squareView.translatesAutoresizingMaskIntoConstraints = false
        squareView.constrainEdges(to: contentView)
    }
    
    func changeColor(of square: SquareView) {
        if square.color == .blue {
            square.color = .green
        } else {
            square.color = .blue
        }
    }
}

class SquareView: UIView {
    let view: UIView
    var color: UIColor = .clear {
        didSet {
            view.backgroundColor = color
        }
    }
    var widthConstraint: NSLayoutConstraint
    var heightConstraint: NSLayoutConstraint
    let tapped: (SquareView) -> Void
    
    init(color: UIColor, tapped: @escaping (SquareView) -> Void) {
        defer {
            self.color = color
        }
        self.tapped = tapped
        view = UIView()
        widthConstraint = NSLayoutConstraint()
        heightConstraint = NSLayoutConstraint()
        super.init(frame: .zero)
        backgroundColor = .clear
        addSubview(view)
        widthConstraint = view.widthAnchor.constraint(equalToConstant: .zero)
        heightConstraint = view.heightAnchor.constraint(equalToConstant: .zero)
        view.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            view.topAnchor.constraint(equalTo: topAnchor),
            view.leftAnchor.constraint(equalTo: leftAnchor),
            heightConstraint,
            widthConstraint
        ])
        view.addGestureRecognizer(UITapGestureRecognizer(target: self, action: #selector(tapped(gesture:))))
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func layoutSubviews() {
        super.layoutSubviews()
        
        let length: CGFloat
        if bounds.width < bounds.height {
            length = bounds.width
        } else {
            length = bounds.height
        }
        widthConstraint.constant = length
        heightConstraint.constant = length
    }
    
    @objc func tapped(gesture: UITapGestureRecognizer) {
        self.tapped(self)
    }
}
```
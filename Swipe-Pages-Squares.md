# Swipe Pages Squares

## Aufgabe

<a><img src="images/uicollectionview-ipad.gif"></a>

Auf jeder Seite soll oben ein möglichst großes Quadrat in den Farben Rot, Gelb und Grün erscheinen.
* Sämtliche Größenänderungen durch Drehen des iPads oder durch Anwenden eines Splitscreens sollen eine Größenanpassung des Quadrats bewirken. 
* Ein Klick auf ein Quadrat soll bewirken, dass seine Farbe mit der Farbe seines nachfolgenden Quadrats vertauscht wird.

## Ausführung

* Zunächst entferne ich das Storyboard.

**AppDelegate.swift**:

```swift
import UIKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions
                        launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        if #available(iOS 13, *) {
            return true
        }
        window = UIWindow()
        window?.makeKeyAndVisible()
        
        let layout = UICollectionViewFlowLayout()
        layout.scrollDirection = .horizontal
        let viewController = SwipingViewController(collectionViewLayout: layout)
        window?.rootViewController = viewController
        return true
    }

    // MARK: UISceneSession Lifecycle

    @available(iOS 13, *)
    func application(_ application: UIApplication,
                     configurationForConnecting connectingSceneSession: UISceneSession,
                     options: UIScene.ConnectionOptions) -> UISceneConfiguration {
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
               options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = (scene as? UIWindowScene) else { return }
        window = UIWindow(windowScene: windowScene)
        
        let layout = UICollectionViewFlowLayout()
        layout.scrollDirection = .horizontal
        let viewController = SwipingViewController(collectionViewLayout: layout)
        window?.rootViewController = viewController
        window?.makeKeyAndVisible()
    }
}
```

**AnchorIdentifier**:

```swift
enum AnchorIdentifier {
    case widthAnchor
    case heightAnchor
    case topAnchor
    case bottomAnchor
    case leftAnchor
    case rightAnchor
    case centerXAnchor
    case centerYAnchor
}
```

**PageSettings.swift**:

```swift
import UIKit

/**
 Every page (=GameCell) should store its state, to make reconstruction possible.
 */
struct PageSettings {
    var squareColor: UIColor
    // ...
    
    init(squareColor: UIColor = .clear) {
        self.squareColor = squareColor
        // ...
    }
}
```

**SwipingViewController.swift**:

```swift
import UIKit

class SwipingViewController: UICollectionViewController,
                             UICollectionViewDelegateFlowLayout {

    var allSettings: [PageSettings] = [.init(squareColor: .red),
                                       .init(squareColor: .green),
                                       .init(squareColor: .blue)]

    override func viewDidLoad() {
        super.viewDidLoad()
        guard let collectionView = collectionView else { return }
        collectionView.backgroundColor = .gray
        collectionView.isPagingEnabled = true
        collectionView.register(GameCell.self, forCellWithReuseIdentifier: "game")
    }
    
    override func collectionView(_ collectionView: UICollectionView,
                                 cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        guard let gameCell = collectionView.dequeueReusableCell(
                withReuseIdentifier: "game", for: indexPath) as? GameCell else {
            fatalError()
        }
        gameCell.settings = allSettings[indexPath.item]
        gameCell.index = indexPath.item
        gameCell.swipingViewController = self
        return gameCell
    }
    
    override func numberOfSections(in collectionView: UICollectionView) -> Int {
        return 1
    }
    
    func collectionView(_ collectionView: UICollectionView,
                        layout collectionViewLayout: UICollectionViewLayout,
                        minimumLineSpacingForSectionAt section: Int) -> CGFloat {
        return .zero
    }
    
    override func collectionView(_ collectionView: UICollectionView,
                                 numberOfItemsInSection section: Int) -> Int {
        return allSettings.count
    }
    
    func collectionView(_ collectionView: UICollectionView,
                        layout collectionViewLayout: UICollectionViewLayout,
                        sizeForItemAt indexPath: IndexPath) -> CGSize {
        return view.safeAreaLayoutGuide.layoutFrame.size
    }
    
    override func viewWillTransition(to size: CGSize,
                                     with coordinator: UIViewControllerTransitionCoordinator) {
        super.viewWillTransition(to: size, with: coordinator)
        collectionViewLayout.invalidateLayout()
        guard let cell = self.collectionView.visibleCells.first,
              let indexPath = self.collectionView.indexPath(for: cell) else {
            return
        }
        coordinator.animate(alongsideTransition: nil) { _ in
                self.collectionView.scrollToItem(at: indexPath,
                                                 at: .centeredHorizontally, // any desired
                                                 animated: false)
        }
    }
    
    /// Swap color of tapped cell with color of its succeeding cell
    func squareTapped(cell: GameCell) {
        guard let initialColor = cell.settings?.squareColor,
              let indexOfCurrentCell = cell.index else {
            return
        }
        let indexOfNextCell = (indexOfCurrentCell + 1) % allSettings.count
        allSettings[indexOfCurrentCell].squareColor = allSettings[indexOfNextCell].squareColor
        allSettings[indexOfNextCell].squareColor = initialColor
        collectionView.reloadData()
    }
}
```

**GameCell.swift**:

```swift
import UIKit

class GameCell: UICollectionViewCell {
    var settings: PageSettings?
    var index: Int?
    var swipingViewController: SwipingViewController?
    
    private lazy var square: Square = Square(superView: contentView)
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        square.view.addGestureRecognizer(
            UITapGestureRecognizer(target: self, action: #selector(tapped(tapGesture:))))
        contentView.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            contentView.topAnchor.constraint(equalTo: safeAreaLayoutGuide.topAnchor),
            contentView.bottomAnchor.constraint(equalTo: safeAreaLayoutGuide.bottomAnchor),
            contentView.leftAnchor.constraint(equalTo: safeAreaLayoutGuide.leftAnchor),
            contentView.rightAnchor.constraint(equalTo: safeAreaLayoutGuide.rightAnchor)
        ])
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    @objc func tapped(tapGesture: UITapGestureRecognizer) {
        swipingViewController?.squareTapped(cell: self)
    }
    
    func update() {
        if let settings = settings {
            square.update(backgroundColor: settings.squareColor)
        }
    }
    
    override func layoutSubviews() {
        super.layoutSubviews()
        update()
    }
    
    func setConstraintsOfContentView() {
        contentView.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            contentView.topAnchor.constraint(equalTo: topAnchor),
            contentView.leftAnchor.constraint(equalTo: leftAnchor),
        ])
    }
}
```

**Square.swift**:

```swift
import UIKit

class Square {
    let view = UIView()
    let superview: UIView
    private var constraints: [AnchorIdentifier: NSLayoutConstraint] = [:]
    
    init(superView: UIView) {
        self.superview = superView
        superView.addSubview(view)
        initialConstraints()
    }
    
    private func initialConstraints() {
        view.translatesAutoresizingMaskIntoConstraints = false
        constraints[.leftAnchor] = view.leftAnchor.constraint(
            equalTo: superview.leftAnchor)
        constraints[.topAnchor] = view.topAnchor.constraint(
            equalTo: superview.topAnchor)
        constraints[.widthAnchor] = view.widthAnchor.constraint(equalToConstant: .zero)
        constraints[.heightAnchor] = view.heightAnchor.constraint(equalToConstant: .zero)
        NSLayoutConstraint.activate(Array(constraints.values))
    }
    
    func update(backgroundColor: UIColor) {
        view.backgroundColor = backgroundColor
        
        let shortSide: CGFloat
        if superview.bounds.width < superview.bounds.height {
            shortSide = superview.bounds.width
        } else {
            shortSide = superview.bounds.height
        }
        constraints[.widthAnchor]?.constant = shortSide
        constraints[.heightAnchor]?.constant = shortSide
    }
}
```


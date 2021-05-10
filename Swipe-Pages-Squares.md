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

**ConstraintsHelper.swift**:

```swift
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
```

**GameSettings.swift**:

```swift
/**
 Every page (=GameCell) should store its state, to make reconstruction possible.
 */
struct GameSettings {
    
    struct Square {
        var color: UIColor
        let tapped: ((Int) -> Void)
    }
    
    var square: Square
    
    init(square: Square) {
        self.square = square
    }
}
```

**SwipingViewController.swift**:

```swift
class SwipingViewController: UICollectionViewController,
                             UICollectionViewDelegateFlowLayout {

    var gameSettings: [GameSettings] = []
    
    override init(collectionViewLayout layout: UICollectionViewLayout) {
        super.init(collectionViewLayout: layout)
        gameSettings = [
            .init(square: .init(color: .red, tapped: squareTapped(index:))),
            .init(square: .init(color: .green, tapped: squareTapped(index:))),
            .init(square: .init(color: .blue, tapped: squareTapped(index:)))
        ]
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func viewDidLoad() {
        super.viewDidLoad()
        guard let collectionView = collectionView else { return }
        collectionView.translatesAutoresizingMaskIntoConstraints = false
        collectionView.constrainEdges(to: view.safeAreaLayoutGuide)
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
        gameCell.index = indexPath.item
        gameCell.settings = gameSettings[indexPath.item]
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
        return gameSettings.count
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
                                                 animated: true)
        }
    }
    
    /// Swap color of tapped cell with color of its succeeding cell
    func squareTapped(index: Int) {
        let currentColor = gameSettings[index].square.color
        let indexOfNextCell = (index + 1) % gameSettings.count
        gameSettings[index].square.color = gameSettings[indexOfNextCell].square.color
        gameSettings[indexOfNextCell].square.color = currentColor
        collectionView.reloadData()
    }
}
```

**GameCell.swift**:

```swift
class GameCell: UICollectionViewCell {
    var index: Int?
    var settings: GameSettings? {
        didSet {
            guard let settings = settings else { return }
            
            squareView.index = index
            squareView.color = settings.square.color
            squareView.tapped = settings.square.tapped
        }
    }
    
    private var squareView = SquareView()
    private var squareWidthConstraint: NSLayoutConstraint
    private var squareHeightConstraint: NSLayoutConstraint
        
    override init(frame: CGRect) {
        squareWidthConstraint = squareView.widthAnchor.constraint(equalToConstant: .zero)
        squareHeightConstraint = squareView.heightAnchor.constraint(equalToConstant: .zero)
        super.init(frame: frame)
        contentView.addSubview(squareView)
        squareView.translatesAutoresizingMaskIntoConstraints = false
        squareView.constrainEqual(to: contentView, .top)
        squareView.constrainEqual(to: contentView, .left)
        NSLayoutConstraint.activate([squareWidthConstraint, squareHeightConstraint])
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func layoutSubviews() {
        super.layoutSubviews()
        let shortSide: CGFloat
        if contentView.bounds.width < contentView.bounds.height {
            shortSide = contentView.bounds.width
        } else {
            shortSide = contentView.bounds.height
        }
        squareWidthConstraint.constant = shortSide
        squareHeightConstraint.constant = shortSide
    }
}
```

**SquareView.swift**:

```swift
class SquareView: UIView {
    private let squareView = UIView()
    private let label = UILabel()
    
    var index: Int?
    var tapped: ((Int) -> Void)?
    var color: UIColor? {
        didSet {
            squareView.backgroundColor = color
        }
    }
    
    init() {
        super.init(frame: .zero)
        backgroundColor = .clear
        addSubview(squareView)
        squareView.translatesAutoresizingMaskIntoConstraints = false
        squareView.constrainEdges(to: self)
        squareView.addGestureRecognizer(UITapGestureRecognizer(target: self,
                                                               action: #selector(tapped(gesture:))))
        squareView.addSubview(label)
        label.translatesAutoresizingMaskIntoConstraints = false
        label.constrainEqual(to: squareView, .centerX)
        label.constrainEqual(to: squareView, .centerY)
        label.text = "Square"
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    @objc func tapped(gesture: UITapGestureRecognizer) {
        if let index = index {
            tapped?(index)
        }
    }
}
```


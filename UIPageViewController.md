# UIPageViewController

## Aufgabe

Im Portrait-Modus soll horizontal, im Landscape-Modus vertikal gescrollt werden.

<a><img src="images/pageviewcontroller.gif" width=400></a>

## Ausführung

**Extensions.swift:**

```swift
import UIKit

public extension UIView {
    func constrainEqual(to: AnyObject,
                        _ attribute: NSLayoutConstraint.Attribute,
                        multiplier: CGFloat = 1,
                        constant: CGFloat = .zero) -> NSLayoutConstraint
    {
        NSLayoutConstraint(item: self,
                           attribute: attribute,
                           relatedBy: .equal,
                           toItem: to,
                           attribute: attribute,
                           multiplier: multiplier,
                           constant: constant)
    }
    
    func constrainEdges(to view: AnyObject) -> [NSLayoutConstraint] {
        [
            constrainEqual(to: view, .top),
            constrainEqual(to: view, .bottom),
            constrainEqual(to: view, .left),
            constrainEqual(to: view, .right),
        ]
    }
}

enum LayoutOrientation {
    case landscape
    case portrait
}

extension CGRect {
    var layoutOrientation: LayoutOrientation {
        size.width > size.height ? .landscape : .portrait
    }
}
```

**PageTextViewController:**

```swift
import UIKit

enum Page: Int, CaseIterable {
    case pageZero = 0
    case pageOne
    case pageTwo
    case pageThree
    
    var text: String {
        switch self {
        case .pageZero:
            return "Page 0"
        case .pageOne:
            return "Page 1"
        case .pageTwo:
            return "Page 2"
        case .pageThree:
            return "Page 3"
        }
    }
    
    var index: Int {
        self.rawValue
    }
}

class PageTextViewController: UIViewController {
    let label = UILabel()
    let index: Int
    
    init(page: Page) {
        self.index = page.index
        self.label.text = page.text
        super.init(nibName: nil, bundle: nil)
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .yellow
        label.textAlignment = .center
        view.addSubview(label)
        label.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate(label.constrainEdges(to: view))
    }
}
```

**ViewController.swift:**

```swift
import UIKit

class ViewController: UIViewController {
    let horizontalPageController = UIPageViewController(transitionStyle: .scroll, navigationOrientation: .horizontal)
    let verticalPageController = UIPageViewController(transitionStyle: .scroll, navigationOrientation: .vertical)
    let pages = Page.allCases

    override func viewDidLoad() {
        super.viewDidLoad()
        self.view.backgroundColor = .red
        self.setupPageController(horizontalPageController)
        self.setupPageController(verticalPageController)
        self.updateScrollDirection()
    }
    
    private func setupPageController(_ pageController: UIPageViewController) {
        pageController.dataSource = self
        pageController.view.backgroundColor = .blue
        pageController.view.translatesAutoresizingMaskIntoConstraints = false
        addChild(pageController)
        view.addSubview(pageController.view)
        NSLayoutConstraint.activate(pageController.view.constrainEdges(to: view.safeAreaLayoutGuide))
    }
    
    override func viewWillTransition(to size: CGSize, with coordinator: UIViewControllerTransitionCoordinator) {
        super.viewWillTransition(to: size, with: coordinator)
        coordinator.animate(alongsideTransition: nil) { _ in
            self.updateScrollDirection()
        }
    }
    
    private func updateScrollDirection() {
        if view.safeAreaLayoutGuide.layoutFrame.layoutOrientation == .landscape {
            let currentIndex = (horizontalPageController.viewControllers?.first as? PageTextViewController)?.index ?? 0
            view.bringSubviewToFront(verticalPageController.view)
            verticalPageController.setViewControllers([PageTextViewController(page: pages[currentIndex])], direction: .forward, animated: true)
        } else {
            let currentIndex = (verticalPageController.viewControllers?.first as? PageTextViewController)?.index ?? 0
            view.bringSubviewToFront(horizontalPageController.view)
            horizontalPageController.setViewControllers([PageTextViewController(page: pages[currentIndex])], direction: .forward, animated: true)
        }
    }
}

extension ViewController: UIPageViewControllerDataSource {
    func pageViewController(_ pageViewController: UIPageViewController,
                            viewControllerBefore viewController: UIViewController) -> UIViewController?
    {
        guard let currentViewController = viewController as? PageTextViewController else {
            return nil
        }
        
        var index = currentViewController.index
        
        index -= 1
        
        if index < 0 {
            return nil
        }
        
        return PageTextViewController(page: pages[index])
    }
    
    func pageViewController(_ pageViewController: UIPageViewController,
                            viewControllerAfter viewController: UIViewController) -> UIViewController?
    {
        guard let currentViewController = viewController as? PageTextViewController else {
            return nil
        }
        
        var index = currentViewController.index
        
        index += 1
        
        if index >= pages.count {
            return nil
        }
        
        return PageTextViewController(page: pages[index])
    }
    
    func presentationCount(for pageViewController: UIPageViewController) -> Int {
        return pages.count
    }
    
    func presentationIndex(for pageViewController: UIPageViewController) -> Int {
        if let page = pageViewController.viewControllers?.first as? PageTextViewController {
            return page.index
        }
        return 0
    }
}
```

## Anmerkungen

* Ich habe keine Möglichkeit gefunden, die `navigationOrientation` eines `UIPageViewControllers` zu ändern, wenn sich die Ausrichtung des Bildschirms ändert. Daher habe ich zwei `UIPageViewController` instanziert. Beim Ändern der Ausrichtung des Bildschirms, wechsle ich zwischen den beiden *PageControllern*, indem ich das `UIView` des entsprechenden *PageControllers* in den Vordergrund schiebe. `updateScrollDirection` setzt dabei jedesmal den Index neu, so dass immer der aktuelle `PageTextViewController` angezeigt wird.

* Die Zeile `addChild(pageController)` ist nicht zwingend nötig. Alleine durch `view.addSubview(pageController.view)` wird er sichtbar. Die Zeile bewirkt einfach nur, dass beim Ändern der Bildschirmausrichtung nicht nur der *ViewController* sondern auch dessen *pageController* informiert werden.

* Die Methoden `presentationCount` und `presentationIndex` werden nur benötigt, damit im Portrait-Modus unten kleine Kreise anzeigen, an welcher Position sich der aktuelle *ViewController* befindet.
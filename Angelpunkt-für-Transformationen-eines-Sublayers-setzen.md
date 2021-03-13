# Angelpunkt für Transformationen eines Sublayers setzen

## Aufgabe

<a><img src="images/sublayer-origin.svg" width=300></a>

Erstelle eine abgeleitete `UIView`-Klasse. Male ein Quadrat nicht direkt auf das *Layer* des *Views* sondern auf ein *Sublayer*. Verschiebe und rotiere anschließend das *Sublayer*. Zuvor soll aber die Mitte des Views als Angelpunkt gesetzt werden.

## Ausführung

```swift
import UIKit

class MyView: UIView {
    
    override func draw(_ rect: CGRect) {
        layer.backgroundColor = UIColor.white.cgColor
        let sublayer = CAShapeLayer()
        sublayer.backgroundColor = UIColor.yellow.withAlphaComponent(0.5).cgColor
        sublayer.bounds = rect
        sublayer.anchorPoint = CGPoint(x: 0.5, y: 0.5)
        sublayer.position = CGPoint(x: rect.width / 2, y: rect.height / 2)
        sublayer.setAffineTransform(
            CGAffineTransform(translationX: 150, y: 100)
                .concatenating(CGAffineTransform(rotationAngle: .pi / 6)))
        sublayer.fillColor = UIColor.red.cgColor
        sublayer.path =
            UIBezierPath(rect: CGRect(x: 0, y: 0, width: 100, height: 100)).cgPath
        layer.addSublayer(sublayer)
    }
}

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .lightGray
        let myView = MyView(frame: CGRect(x: 0, y: 0, width: 400, height: 600))
        myView.center = view.center
        view.addSubview(myView)
    }
}
```

## Anmerkungen

```swift
sublayer.bounds = rect
sublayer.anchorPoint = CGPoint(x: 0.5, y: 0.5)
sublayer.position = CGPoint(x: rect.width / 2, y: rect.height / 2)
```

1. Die Größe des *Sublayers* wird auf die Größe des *Views* (`rect`) gesetzt.
2. Der Angelpunkt soll sich in der Mitte des *Layers* befinden (in Prozent).
3. Die Position des Angelpunkts relativ zu seinem übergeordneten *Layer*: Die Mitte des *Views*.

## Link

[apple.com/archive/CoreAnimationBasics](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreAnimation_guide/CoreAnimationBasics/CoreAnimationBasics.html)

# Schiefes Koordinatensystem nach Rotation

## Aufgabe

<a><img src="images/skew-coordinates.png" width=300></a>

Platziere ein `UIView` in der Größe des *SafeAreas* auf dem Bildschirm. In ihm soll sich die Zeichnung eines Quadrats befinden, das einmal ohne Skalierung seines Kontexts um 30º (entspricht -30º in UIKit) gedreht werden soll und einmal um 30º gedreht wird nachdem die X-Achse des Kontexts um 50% skaliert wurde. Wir beobachten, dass das Koordinatensystem schief ist, wenn eine der Achsen vorher skaliert wurde. Warum ist es so?

## Ausführung und Erklärung

```swift
import UIKit

class CanvasView: UIView {
    let rectangle = CGRect(x: 0, y: 0, width: 200, height: 200)

    override func draw(_ rect: CGRect) {
        guard let ctx = UIGraphicsGetCurrentContext() else { return }
        UIColor.lightGray.set()
        ctx.fill(rect)

        ctx.translateBy(x: 100, y: 200)
        ctx.saveGState()
        ctx.rotate(by: -.pi / 6)
        UIColor.blue.set()
        ctx.fill(rectangle)
        
        ctx.restoreGState()
        ctx.scaleBy(x: 0.5, y: 1)
        ctx.rotate(by: -.pi / 6)
        UIColor.red.withAlphaComponent(0.75).set()
        ctx.fill(rectangle)
    }

}

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        let canvasView = CanvasView(
            frame: UIApplication.shared.windows[0].safeAreaLayoutGuide.layoutFrame)
        view.addSubview(canvasView)
    }
}
```

Rotation um 30º ohne vorherige Skalierung eines der Achsen:

<a><img src="images/skew-coordinates-1.svg" width=500></a>

Rotation um 30º mit vorheriger Skalierung der X-Achse um 50%:

<a><img src="images/skew-coordinates-2.svg" width=500></a>

Die Werte in Klammern geben die Maße in Bezug zum unskalierten Koordinatensystem wieder.
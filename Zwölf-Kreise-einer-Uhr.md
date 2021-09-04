# Zwölf Kreise einer Uhr

## Aufgabe

<a><img src="images/twelve-circles.png" width=300></a>

Zeichne in einem möglichst großen Quadrat zwölf möglichst große Zifferblätter einer Uhr.

## Ausführung

Zunächst brauche ich eine Formel, um aus dem Radius des umschließenden Kreises den Radius der zwölf kleinen Kreise zu ermitteln:

<a><img src="images/clock-formula.svg" width=300></a>

```swift
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        let clock = TwelveCirclesUIView()
        view.addSubview(clock)
        
        clock.translatesAutoresizingMaskIntoConstraints = false
        let length = min(view.safeAreaLayoutGuide.layoutFrame.width,
                         view.safeAreaLayoutGuide.layoutFrame.height)
        NSLayoutConstraint.activate([
            clock.widthAnchor.constraint(equalToConstant: length),
            clock.heightAnchor.constraint(equalToConstant: length),
            clock.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            clock.leftAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leftAnchor)
        ])
    }
}

class TwelveCirclesUIView: UIView {
    override func draw(_ rect: CGRect) {
        guard let context = UIGraphicsGetCurrentContext() else {
            fatalError("Could not get current UIGraphicsContext")
        }
        
        context.setFillColor(UIColor.yellow.cgColor)
        context.fill(rect)
        
        context.setFillColor(UIColor.blue.cgColor)
        let encasingRadius = rect.width / 2
        let radius = encasingRadius / (sqrt(6) + sqrt(2) + 1)
        drawTwelveCircles(around: CGPoint(x: rect.midX, y: rect.midY), encasingRadius: encasingRadius, radius: radius, context: context)
    }
    
    func drawTwelveCircles(around center: CGPoint, encasingRadius: CGFloat, radius: CGFloat, context: CGContext) {
        let unitCircle: [(x: CGFloat, y: CGFloat)] = [
            (1 / 2, -sqrt(3) / 2),  // 300º =  1 o'clock
            (sqrt(3) / 2, -1 / 2),  // 330º =  2 o'clock
            (1, 0),                 //   0º =  3 o'clock
            (sqrt(3) / 2, 1 / 2),   //  30º =  4 o'clock
            (1 / 2, sqrt(3) / 2),   //  60º =  5 o'clock
            (0, 1),                 //  90º =  6 o'clock
            (-1 / 2, sqrt(3) / 2),  // 120º =  7 o'clock
            (-sqrt(3) / 2, 1 / 2),  // 150º =  8 o'clock
            (-1, 0),                // 180º =  9 o'clock
            (-sqrt(3) / 2, -1 / 2), // 210º = 10 o'clock
            (-1 / 2, -sqrt(3) / 2), // 240º = 11 o'clock
            (0, -1),                // 270º = 12 o'clock
        ]
        let scale = encasingRadius - radius
        for point in unitCircle {
            let x = scale * point.x + center.x
            let y = scale * point.y + center.y
            drawCircle(center: CGPoint(x: x, y: y), radius: radius, context: context)
        }
    }
    
    func drawCircle(center: CGPoint, radius: CGFloat, context: CGContext) {
        let circleBounds = CGRect(x: center.x - radius,
                                  y: center.y - radius,
                                  width: 2 * radius,
                                  height: 2 * radius)
        context.fillEllipse(in: circleBounds)
    }
}
```
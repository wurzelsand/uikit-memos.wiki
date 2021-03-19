# Eigene UIGestureRecognizer

## Aufgabe

<a><img src="images/my-own-gesture-recognizer.png" width=300></a>

Zunächst leiten wir eine Klasse von `UIView` ab die in ihrer `draw`-Methode einen roten Kreis auf einen transparenten Hintergrund malt. Wir instanzieren ein Objekt dieser Klasse und ordnen dieser Instanz einen `UIGestureRecognizer` zu:

* Wird der rote Kreis berührt beginnt die Geste.
* Wird der rote Kreis vorübergehend verlassen, geschieht nichts besonderes.
* Wird die Berührung gelöst während sich der Finger auf dem roten Kreis befand, ist die Geste damit beendet.
* Wird die Berührung gelöst und der Finger befand sich außerhalb des Kreises, wird die Geste damit abgebrochen aber nicht "vollendet".

## Ausführung

```swift
import UIKit
import UIKit.UIGestureRecognizerSubclass

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .blue
        let wheel = WheelView(frame: CGRect(x: 0, y: 0, width: 200, height: 200))
        wheel.transform = CGAffineTransform(scaleX: 0.8, y: 1)
        wheel.center = view.center
        wheel.addGestureRecognizer(
            MyTapGestureRecognizer(target: self,
                                   action: #selector(tapped(tapGesture:))))
        view.addSubview(wheel)
    }
    
    @objc func tapped(tapGesture: MyTapGestureRecognizer) {
        switch tapGesture.state {
        case .began:
            print("began")
        case .ended:
            print("ended")
        case .cancelled:
            print("cancelled")
        case .changed:
            print("changed")
        default:
            print("default")
        }
    }
}

class WheelView: UIView {
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        backgroundColor = .clear
        isUserInteractionEnabled = true // already default
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func draw(_ rect: CGRect) {
        guard let context = UIGraphicsGetCurrentContext() else {
            fatalError("Could not get current UIGraphicsContext")
        }
        UIColor.red.setFill()
        context.fillEllipse(in: rect)
    }
    
    override func point(inside point: CGPoint, with event: UIEvent?) -> Bool {
        let ellipse = UIBezierPath(ovalIn: bounds)
        return ellipse.contains(point)
    }
}

class MyTapGestureRecognizer: UIGestureRecognizer {
    
    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent) {
        super.touchesBegan(touches, with: event)
        state = .began
    }
    
    override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent) {
        super.touchesEnded(touches, with: event)
        if let view = view,
           let position = touches.first?.location(in: view) {
            if view.point(inside: position, with: event) {
                state = .ended
                return
            }
        }
        state = .cancelled
    }
}
```

## Anmerkungen:

* Sobald im `UIGestureRecognizer` die Eigenschaft `state` auf `.began` gesetzt wird - und erst dann - ändert sich `state` selbstständig bei *Touch-Events*. So wird bei einer Bewegung z.B. `state` auf `.changed` gesetzt, auch wenn wir die Methode `touchesMoved` nicht überschrieben haben und daher `state` nicht explizit gesetzt haben.


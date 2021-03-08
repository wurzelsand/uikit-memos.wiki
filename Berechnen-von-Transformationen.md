# Berechnen von Transformationen

## Aufgabe:

<a><img src="images/six-transformations.png" width=300></a>

Gegeben sind zwei Transformations-Matrizen:

```swift
extension CATransform3D {
    static func +(left: CATransform3D, right: CATransform3D) -> CATransform3D {
        CATransform3DConcat(left, right)
    }
}

class ViewController: UIViewController {
    
    var quad = UIView(frame: CGRect(x: 0, y: 0, width: 100, height: 150))
    
    let firstTransformation =
        CATransform3DMakeScale(0.5, 0.75, 1) +
        CATransform3DMakeRotation(.pi / 6, 0, 0, 1) +
        CATransform3DMakeTranslation(100, 150, 0)
    
    let secondTransformation =
        CATransform3DMakeTranslation(50, -250, 0) +
        CATransform3DMakeScale(0.75, 1.5, 1) +
        CATransform3DMakeRotation(-.pi / 4, 0, 0, 1)

    ...
}
```

<table>
  <tbody>
    <tr>
      <td>m11: 0.43301270189221935</td>
      <td>m12: 0.24999999999999997</td>
      <td>m13: 0.0</td>
      <td>m14: 0.0</td>
    </tr>
    <tr>
      <td>m21: -0.37499999999999994</td>
      <td>m22: 0.649519052838329</td>
      <td>m23: 0.0</td>
      <td>m24: 0.0</td>
    </tr>
    <tr>
      <td>m31: 0.0</td>
      <td>m32: 0.0</td>
      <td>m33: 1.0</td>
      <td>m34: 0.0</td>
    </tr>
    <tr>
      <td>m41: 100.0</td>
      <td>m42: 150.0</td>
      <td>m43: 0.0</td>
      <td>m44: 1.0</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td>m11: 0.5303300858899107</td>
      <td>m12: -0.5303300858899106</td>
      <td>m13: 0.0</td>
      <td>m14: 0.0</td>
    </tr>
    <tr>
      <td>m21: 1.0606601717798212</td>
      <td>m22: 1.0606601717798214</td>
      <td>m23: 0.0</td>
      <td>m24: 0.0</td>
    </tr>
    <tr>
      <td>m31: 0.0</td>
      <td>m32: 0.0</td>
      <td>m33: 1.0</td>
      <td>m34: 0.0</td>
    </tr>
    <tr>
      <td>m41: -238.64853865045978</td>
      <td>m42: -291.6815472394509</td>
      <td>m43: 0.0</td>
      <td>m44: 1.0</td>
    </tr>
  </tbody>
</table>

Die Matrizen sollen nacheinander auf ein grünes Rechteck, dargestellt mit einem *UIView* der Größe 100x150 points, angewendet werden. Das grüne Rechteck befindet sich ursprünglich zentriert auf einem 428x926 points großen Bildschirm (iPhone 12 Pro Max). Berechne den oberen linken Punkt des grünen Rechtecks nach den Transformierungen als Koordinaten des übergeordneten *UIViews*. Zeichne an der berechneten Stelle einen roten Punkt. War die Berechnung richtig, sollte sich der rote Punkt auf der linken oberen Ecke des transformierten Rechtecks befinden.

## Ausführung

Zunächst multiplizieren wir beide Matrizen. 

Als Erinnerung zur Matrizen-Multiplikation:

* Die Matrizen-Multiplikation ist **nicht** kommutativ, das heißt die Reihenfolge spielt eine Rolle.

* Um z.B. den Wert für die 2. Zeile, 3. Spalte zu berechnen, werden alle Werte aus der **2. Zeile der linken Matrix** mit den entsprechenden Werten der **3. Spalte der rechten Matrix** multipliziert. Die ermittelten Produkte werden addiert und ergeben den gewünschten Wert:

    ```python
    Ergebnis.m23 = Links.m21 * Rechts.m13 + Links.m22 * Rechts.m23 + Links.m23 * Rechts.m33 + Links.m24 * Rechts.m43 
    ```

In unserem Fall erhalten wir folgende Matrix:

<table>
  <tbody>
    <tr>
      <td>m11: 0.49480470633087825</td>
      <td>m12: 0.035525379559032344</td>
      <td>m13: 0.0</td>
      <td>m14: 0.0</td>
    </tr>
    <tr>
      <td>m21: 0.4900452079490523</td>
      <td>m22: 0.8877927723664853</td>
      <td>m23: 0.0</td>
      <td>m24: 0.0</td>
    </tr>
    <tr>
      <td>m31: 0.0</td>
      <td>m32: 0.0</td>
      <td>m33: 1.0</td>
      <td>m34: 0.0</td>
    </tr>
    <tr>
      <td>m41: -26.516504294495547</td>
      <td>m42: -185.61553006146875</td>
      <td>m43: 0.0</td>
      <td>m44: 1.0</td>
    </tr>
  </tbody>
</table>

Um nun den Punkt der oberen linken Ecke des transformierten Rechtecks zu berechnen, multiplizieren wir den Vektor zu jenem Punkt mit der Transformations-Matrix. **Wichtig: Der Ursprung des Koordinatensystems ist die Mitte des Views, dessen Layer wir transformieren.**

In unserem Fall wäre die linke obere Ecke der Punkt [-50, -75] im Koordinatensystems unseres grünen Rechtecks, als Matrix: [-50, -75, 0, 1]. Die Matrix eines Vektors ist im *UIKit* **keine** vertikale 4x1-Matrix mit einer Spalte sondern eine horizontale 1x4-Matrix mit einer Reihe. Daher wird eine einfache Verschiebung eines Vektors mit den ersten drei Werten der untersten Reihe erreicht (nicht wie in OpenGL mit den drei ersten Werten der rechten Spalte).

Wir rechnen also [-50, -75, 0, 1] * Matrix = [-88.0101302072, -253.9762569669, 0, 1]

Der letzte Wert in der Matrix ist eine "1". Man nennt ihn auch den "w"-Wert. Wenn er nicht "1" ist, müssen alle Komponenten des Vektors durch diesen "w"-Wert geteilt werden.

Wir addieren noch den Vector zum Ursprung des Koordinatensystems:

[-88.0101302072, -253.9762569669] + [214, 463] = [125.9898697928, 209.0237430331]

```swift
import UIKit

class ViewController: UIViewController {
    
    var quad = UIView(frame: CGRect(x: 0, y: 0, width: 100, height: 150))
    
    let firstTransformation =
        CATransform3DMakeScale(0.5, 0.75, 1) +
        CATransform3DMakeRotation(.pi / 6, 0, 0, 1) +
        CATransform3DMakeTranslation(100, 150, 0)
    
    let secondTransformation =
        CATransform3DMakeTranslation(50, -250, 0) +
        CATransform3DMakeScale(0.75, 1.5, 1) +
        CATransform3DMakeRotation(-.pi / 4, 0, 0, 1)

    override func viewDidLoad() {
        super.viewDidLoad()
        quad.backgroundColor = .green
        view.addSubview(quad)
        quad.center = view.center
        quad.layer.transform = firstTransformation + secondTransformation
        drawPoint(CGPoint(x: 125.9898697928, y: 209.0237430331))
    }
    
    func drawPoint(_ point: CGPoint, color: UIColor = .red) {
        let pointView = UIView(frame: CGRect(x: 0, y: 0, width: 3, height: 3))
        pointView.backgroundColor = color
        pointView.center = point
        view.addSubview(pointView)
    }
}

extension CATransform3D {
    static func +(left: CATransform3D, right: CATransform3D) -> CATransform3D {
        CATransform3DConcat(left, right)
    }
}
```

<a><img src="images/multitransformations.svg" width=400></a>

## Anmerkungen

* Der Ursprung des Koordinatensystems bleibt während aller Transformationen gleich. Er ist der Angelpunkt für Rotationen und Skalierungen!

Man könnte eine Multiplikation von Matrizen selbst implementieren, wobei dies bereits `CATransform3DConcat()` tut:

```swift
extension CATransform3D {
    private var rows: [[CGFloat]] {
        [[m11, m12, m13, m14],
         [m21, m22, m23, m24],
         [m31, m32, m33, m34],
         [m41, m42, m43, m44]]
    }

    private var columns: [[CGFloat]] {
        [[m11, m21, m31, m41],
         [m12, m22, m32, m42],
         [m13, m23, m33, m43],
         [m14, m24, m34, m44]]
    }

    private static var values: [[WritableKeyPath<CATransform3D, CGFloat>]] {
        [[\.m11, \.m12, \.m13, \.m14],
         [\.m21, \.m22, \.m23, \.m24],
         [\.m31, \.m32, \.m33, \.m34],
         [\.m41, \.m42, \.m43, \.m44]]
    }

    static func *(left: CATransform3D, right: CATransform3D) -> CATransform3D {
        var transformation = CATransform3DIdentity
        for row in 0...3 {
            for column in 0...3 {
                transformation[keyPath: values[row][column]] =
                    left.rows[row] * right.columns[column]
            }
        }
        return transformation
    }
}

extension Array where Element == CGFloat {
    static func *(row: [Element], column: [Element]) -> Element {
        var sum: CGFloat = .zero
        for i in 0..<Swift.min(row.count, column.count) {
            sum += row[i] * column[i]
        }
        return sum
    }
}
```

Um einen Punkt zu transformieren könnten wir eine eigene Extension schreiben:

```swift
extension CGPoint {
    func applying(_ transform: CATransform3D) -> CGPoint {
        let w = x * transform.m14 + y * transform.m24 + transform.m44
        let newX = (x * transform.m11 + y * transform.m21 + transform.m41) / w
        let newY = (x * transform.m12 + y * transform.m22 + transform.m42) / w
        return CGPoint(x: newX, y: newY)
    }
}
```

Eine derartige Extension gibt es bereits für `CGAffineTransformation`.

Um alle Eckpunkte in den Koordinaten seines Superviews zu ermitteln:

```swift
extension UIView {
    private func pointInSuperviewCoordinates(_ point: CGPoint) -> CGPoint {
        // convert point to its own coordinates
        let viewCoordinates = CGPoint(x: point.x - center.x,
                                      y: point.y - center.y)
        let transformedPoint = viewCoordinates.applying(transform)
        // convert point to its superviews coordinates
        let superviewCoordinates = CGPoint(x: transformedPoint.x + center.x,
                                           y: transformedPoint.y + center.y)
        return superviewCoordinates
    }

    var topLeftCorner: CGPoint {
        return pointInSuperviewCoordinates(CGPoint(x: center.x - bounds.width / 2,
                                                   y: center.y - bounds.height / 2))
    }

    var topRightCorner: CGPoint {
        return pointInSuperviewCoordinates(CGPoint(x: center.x + bounds.width / 2,
                                                   y: center.y - bounds.height / 2))
    }

    var bottomLeftCorner: CGPoint {
        return pointInSuperviewCoordinates(CGPoint(x: center.x - bounds.width / 2,
                                                   y: center.y + bounds.height / 2))
    }

    var bottomRightCorner: CGPoint {
        return pointInSuperviewCoordinates(CGPoint(x: center.x + bounds.width / 2,
                                                   y: center.y + bounds.height / 2))
    }
}
```

* Die Eigenschaft `frame` ändert sich während der Transformierungen. Es ist das kleinste Rechteck, das das *UIView* umschließt, angegeben in den Koordinaten seines *Superviews*. Die Eigenschaften `center` und `bounds`, ebenfalls in den Koordinaten seines *Superviews*, ändern sich hingegen nicht.

* siehe (open.gl/transformations)[https://open.gl/transformations]

# Get pixel color during animation

## Aufgabe

<a><img src="images/get-pixel-color.gif"></a>

Erstelle auf einem blauen Hintergrund ein `UIView` in der Form eines roten Rechtecks und lasse es rotieren. Wenn eine Stelle auf dem Bildschirm berührt wird, sollen die RGBA-Komponenten des entsprechenden Pixels ausgegeben werden. Wird also das rote Rechteck getroffen, soll `1 0 0 1` ausgegeben werden.

## Ausführung

```swift
class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .blue
        let rotatingRect = UIView(frame: CGRect(x: 0, y: 0, width: 50, height: 200))
        rotatingRect.backgroundColor = .red
        rotatingRect.center = view.center
        view.addSubview(rotatingRect)
        rotate(rotatingRect)
    }
    
    func rotate(_ rotatingView: UIView) {
        let animation = CABasicAnimation(keyPath: "transform.rotation")
        animation.fromValue = 0
        animation.toValue = 2 * CGFloat.pi
        animation.duration = 4
        CATransaction.begin()
        CATransaction.setCompletionBlock {
            self.rotate(rotatingView)
        }
        rotatingView.layer.add(animation, forKey: "rotation")
        CATransaction.commit()
    }
    
    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        if let point = touches.first?.location(in: view) {
            guard let pixelColor = view.layer.presentation()?.getPixelColor(at: point) else {
                return
            }
            var red: CGFloat = 0
            var green:CGFloat = 0
            var blue: CGFloat = 0
            var alpha: CGFloat = 0
            pixelColor.getRed(&red, green: &green, blue: &blue, alpha: &alpha)
            print(red, green, blue, alpha)
        }
    }
}

extension CALayer {
    /// get pixel color of layer or its top most sublayer
    func getPixelColor(at point: CGPoint) -> UIColor {
        var pixel: [CUnsignedChar] = [0, 0, 0, 0]
        let colorSpace = CGColorSpaceCreateDeviceRGB()
        let bitmapInfo = CGBitmapInfo(rawValue: CGImageAlphaInfo.premultipliedLast.rawValue)
        guard let context =
                CGContext(data: &pixel,
                          width: 1,
                          height: 1,
                          bitsPerComponent: 8,
                          bytesPerRow: 4,
                          space: colorSpace,
                          bitmapInfo: bitmapInfo.rawValue) else {
            fatalError("Could not create CGContext")
        }
        context.translateBy(x: -point.x, y: -point.y)
        render(in: context)
        let color = UIColor(red: CGFloat(pixel[0]) / 255,
                            green: CGFloat(pixel[1]) / 255,
                            blue: CGFloat(pixel[2]) / 255,
                            alpha: CGFloat(pixel[3]) / 255)
        return color
    }
}
```

## Anmerkungen

Die `getPixelColor`-Extension wurde für `CALayer` angefertigt, nicht für ein `UIView` oder `UIImageView`. Das hat den Vorteil, dass wir auch Animationen über ein *Presentation*-Layer behandeln können.
# Button anpassen

## Aufgabe

<a><img src="images/rounded-button.gif" width=300></a>

Ich leite `UIButton` so ab, dass ich farbige, gerundete Buttons erhalte, die während des Drückens auf 90 Prozent skaliert sind.

## Ausführung

### Version 1

```swift
import UIKit

class RoundedTextButton: UIButton {
    private let touchScale = CGAffineTransform(scaleX: 0.9, y: 0.9)
    
    init(frame: CGRect, string: String, font: UIFont, backgroundColor: UIColor, foregroundColor: UIColor) {
        super.init(frame: frame)
        self.backgroundColor = backgroundColor
        self.layer.cornerRadius = self.bounds.height / 2
        self.clipsToBounds = true

        self.setAttributedTitle(
            NSAttributedString(
                string: string,
                attributes: [
                    NSAttributedString.Key.font: font,
                    NSAttributedString.Key.foregroundColor: foregroundColor]),
            for: .normal)
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        super.touchesBegan(touches, with: event)
        transform = touchScale
    }
    
    override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?) {
        super.touchesEnded(touches, with: event)
        transform = .identity
    }
    
    override func touchesCancelled(_ touches: Set<UITouch>, with event: UIEvent?) {
        super.touchesCancelled(touches, with: event)
        transform = .identity
    }
    
    override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) {
        super.touchesMoved(touches, with: event)
        guard let location = touches.first?.location(in: self) else { return }
        if point(inside: location, with: event) {
            transform = touchScale
        } else {
            transform = .identity
        }
    }
}
```

```swift
import UIKit

class ViewController: UIViewController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        let button = RoundedTextButton(
            frame: CGRect(x: 0, y: 0, width: 300, height: 100),
            string: "Button",
            font: UIFont(name: "ChalkboardSE-Bold", size: 70)!,
            backgroundColor: .green,
            foregroundColor: .blue)
        view.addSubview(button)
        button.center = view.center
        button.addTarget(self, action: #selector(buttonTouched), for: .touchUpInside)
    }
    
    @objc func buttonTouched(sender: RoundedTextButton) {
        if sender.backgroundColor == .green {
            sender.backgroundColor = .yellow
        } else {
            sender.backgroundColor = .green
        }
    }
}
```

## Anmerkungen

In Wirklichkeit habe ich nicht

```swift
self.setAttributedTitle(
    NSAttributedString(
        string: string,
        attributes: [
            NSAttributedString.Key.font: font,
            NSAttributedString.Key.foregroundColor: foregroundColor]),
    for: .normal)
```

oder

```swift
self.setTitle(string, for: .normal)
self.setTitleColor(foregroundColor, for: .normal)
self.titleLabel?.font = font
```

verwendet, sondern [createImage](https://github.com/wurzelsand/uikit-memos/wiki/String-als-Bild-ohne-R%C3%A4nder)

```swift
let image = createImage(string: string, font: font, foregroundColor: foregroundColor)
self.setImage(image, for: .normal)
```

Dann ist der Text exakt so zentriert, dass der Mittelpunkt des Text-Rechtecks mit dem Mittelpunkt des Views zusammenfällt.

### Version 2

Es gibt noch ein paar Probleme:

* `.addTarget(..., .touchUpInside)` ruft auch dann seine zugeordnete Funktion auf, wenn die Berührung mit einem bestimmten Abstand zum Button beendet wird. Die Skalierung des Buttons wird bisher aber bereits dann beendet, wenn die Berührung die Grenzen des Buttons verlässt.

* Wenn sich die Größe meines Buttons durch `Constraints` verändert, werden die Rundungen des Buttons bisher nicht wieder neu berechnet.

*ViewController.swift:*

```swift
class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        let button = RoundedTextButton(
            title: "Button",
            font: UIFont(name: "ChalkboardSE-Bold", size: 80)!,
            backgroundColor: .green,
            foregroundColor: .blue)
        view.addSubview(button)
        button.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            button.widthAnchor.constraint(equalToConstant: 300),
            button.heightAnchor.constraint(equalToConstant: 100),
            button.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            button.centerYAnchor.constraint(equalTo: view.centerYAnchor)
        ])
        button.addTarget(self, action: #selector(buttonTouched), for: .touchUpInside)
    }
    
    @objc func buttonTouched(sender: RoundedTextButton) {
        if sender.backgroundColor == .green {
            sender.backgroundColor = .yellow
        } else {
            sender.backgroundColor = .green
        }
    }
}
```

*RoundedTextButton.swift:*

```swift
class RoundedTextButton: UIControl {
    private let touchScale = CGAffineTransform(scaleX: 0.9, y: 0.9)
    private let control = UIControl()
    private(set) var title: String
    private(set) var font: UIFont
    private(set) var foregroundColor: UIColor
    private let imageLayer = CALayer()
    
    func setTitle(_ title: String, font: UIFont, foregroundColor: UIColor) {
        self.title = title
        self.font = font
        self.foregroundColor = foregroundColor
        if let image = createImage(
            string: title, font: font, foregroundColor: foregroundColor)
        {
            let imageRect = CGRect(origin: .zero, size: image.size)
            imageLayer.anchorPoint = CGPoint(x: 0.5, y: 0.5 )
            imageLayer.position = CGPoint(x: bounds.width / 2, y: bounds.height / 2)
            CATransaction.begin()
            CATransaction.setDisableActions(true) // *
            imageLayer.bounds = imageRect
            imageLayer.contents = image.cgImage
            CATransaction.commit()
        }
    }
    
    init(title: String, font: UIFont, backgroundColor: UIColor, foregroundColor: UIColor) {
        self.title = title
        self.font = font
        self.foregroundColor = foregroundColor
        super.init(frame: .zero)
        self.layer.addSublayer(imageLayer)
        self.backgroundColor = backgroundColor
        self.clipsToBounds = true
        self.contentMode = .center
        self.isUserInteractionEnabled = true
        self.setTitle(title, font: font, foregroundColor: foregroundColor)
        
        self.addTarget(self, action: #selector(setScaled), for: .touchDragEnter)
        self.addTarget(self, action: #selector(setScaled), for: .touchDown)
        self.addTarget(self, action: #selector(setUnscaled), for: .touchDragExit)
        self.addTarget(self, action: #selector(setUnscaled), for: .touchUpInside)
        self.addTarget(self, action: #selector(setUnscaled), for: .touchCancel)
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func layoutSubviews() {
        super.layoutSubviews()
        imageLayer.position = CGPoint(x: bounds.width / 2, y: bounds.height / 2)
        layer.cornerRadius = bounds.height / 2
    }
    
    @objc func setUnscaled() {
        transform = .identity
    }
    
    @objc func setScaled() {
        transform = touchScale
    }
}
```

*StringToImage.swift:*

```swift
/**
 Create a UIImage without margins, or centered if size explicitly defined.
 - Parameter string: Single line of text.
 - Parameter font: Font for `string`
 - Parameter size: If defined, the image is centered within `size`. Otherwise the image is cropped to fit its text.
 - Returns: Text as image.
 */
public func createImage(string: String, font: UIFont, foregroundColor: UIColor = .black, shadow: NSShadow? = nil, size: CGSize? = nil) -> UIImage? {
    var attributes: [NSAttributedString.Key: Any] = [
        .font: font,
        .foregroundColor: foregroundColor,
    ]
    if let shadow = shadow {
        attributes[.shadow] = shadow
    }
    let attributedString = NSAttributedString(string: string, attributes: attributes)
    return createImage(with: attributedString, size: size)
}

/**
 - Parameter text: Single line of `NSAttributedString` or
 `NSMutableAttributedString`. May consists of variously formatted words.
 */
public func createImage(with text: NSAttributedString, size: CGSize? = nil) -> UIImage? {
    var measurings = TextMeasurings(singleLine: text)
    if let size = size {
        measurings.canvas.size = size
    }
    UIGraphicsBeginImageContext(measurings.canvas.size)
    guard let context = UIGraphicsGetCurrentContext() else { return nil }
    measurings.flipCanvasVertical(context: context)
    guard let _ = try? measurings.drawToCanvasCenter(in: context) else { return nil }
    let image = UIGraphicsGetImageFromCurrentImageContext()
    UIGraphicsEndImageContext()
    if size == nil {
        let croppingBounds = measurings.croppingBounds
        let croppedImage = image?.cgImage?.cropping(to: croppingBounds)
        return croppedImage.map { UIImage(cgImage: $0) }
    }
    return image
}

private struct TextMeasurings {
    private struct FrameError: Error {}
    
    private var text = NSAttributedString()
    private var textBounds = CGRect()
    var canvas = CGRect()
    
    init(singleLine: NSAttributedString) {
        self.text = singleLine
        self.textBounds = self.text.boundingRect(
            with: .zero,
            options: NSStringDrawingOptions.usesLineFragmentOrigin,
            context: nil)
        self.increaseTextBoundsForSpecialFonts()
        self.canvas.size = self.textBounds.size
    }
    
    /// Fonts like Zapfino need some extra space
    private mutating func increaseTextBoundsForSpecialFonts() {
        // trial and error:
        textBounds.size.width += textBounds.height
        textBounds.size.height *= 1.5
    }
    
    func flipCanvasVertical(context: CGContext) {
        context.textMatrix = .identity
        context.translateBy(x: 0, y: canvas.height)
        context.scaleBy(x: 1, y: -1)
    }
    
    mutating func drawToCanvasCenter(in context: CGContext) throws {
        context.addRect(textBounds)
        let ctFrame = createCTFrame()
        try moveToCanvasCenter(context, ctFrame)
        CTFrameDraw(ctFrame, context)
    }
    
    private func createCTFrame() -> CTFrame {
        let framesetter = CTFramesetterCreateWithAttributedString(text)
        let path = CGMutablePath()
        path.addRect(textBounds)
        let ctFrame = CTFramesetterCreateFrame(framesetter, CFRange(), path, nil)
        return ctFrame
    }
    
    private mutating func moveToCanvasCenter(_ context: CGContext, _ ctFrame: CTFrame) throws {
        try shrinkTextBounds(context, ctFrame)
        let dx = canvas.midX - textBounds.midX
        let dy = canvas.midY - textBounds.midY
        context.translateBy(x: dx, y: dy)
    }
    
    private mutating func shrinkTextBounds(_ context: CGContext, _ ctFrame: CTFrame) throws {
        guard let lines = CTFrameGetLines(ctFrame) as? [CTLine],
              let firstLine = lines.first else { throw FrameError() }
        let textBoundsRelatedToLineOrigin = CTLineGetImageBounds(firstLine, context)
//            CTLineGetBoundsWithOptions(firstLine,
//                                       CTLineBoundsOptions.useGlyphPathBounds)
        var origins = [CGPoint](repeating: .zero, count: lines.count)
        CTFrameGetLineOrigins(ctFrame, CFRange(), &origins)
        guard let firstOrigin = origins.first else { throw FrameError() }
        textBounds = CGRect(
            x: firstOrigin.x + textBoundsRelatedToLineOrigin.origin.x,
            y: firstOrigin.y + textBoundsRelatedToLineOrigin.origin.y,
            width: textBoundsRelatedToLineOrigin.width,
            height: textBoundsRelatedToLineOrigin.height)
    }
    
    var croppingBounds: CGRect {
        CGRect(x: (canvas.width - textBounds.width) / 2,
               y: (canvas.height - textBounds.height) / 2,
               width: textBounds.width,
               height: textBounds.height)
    }
}
```

## Anmerkungen

* `CATransaction.setDisableActions(true)` deaktiviert Animationen. Ansonsten würden Änderungen des Titels animiert werden.
# Button anpassen

## Aufgabe

<a><img src="images/rounded-button.gif" width=300></a>

Ich leite `UIButton` so ab, dass ich farbige, gerundete Buttons erhalte, die während des Drückens auf 90 Prozent skaliert sind.

## Ausführung

```swift
import UIKit

class RoundedTextButton: UIButton {
    private let touchScale = CGAffineTransform(scaleX: 0.9, y: 0.9)
    
    init(frame: CGRect, string: String, font: UIFont, backgroundColor: UIColor, foregroundColor: UIColor) {
        super.init(frame: frame)
        self.backgroundColor = backgroundColor
        self.layer.cornerRadius = 0.5 * self.bounds.size.height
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
    var button: UIButton!

    override func viewDidLoad() {
        super.viewDidLoad()
        button = RoundedTextButton(
            frame: CGRect(x: 0, y: 0, width: 300, height: 100),
            string: "Button",
            font: UIFont(name: "ChalkboardSE-Bold", size: 70)!,
            backgroundColor: .green,
            foregroundColor: .blue)
        view.addSubview(button)
        button.center = view.center
        button.addTarget(self, action: #selector(buttonTouched), for: .touchUpInside)
    }
    
    @objc func buttonTouched() {
        if button.backgroundColor == .green {
            button.backgroundColor = .yellow
        } else {
            button.backgroundColor = .green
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
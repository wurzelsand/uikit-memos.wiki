# Sechs Buttons und zwei Layouts

## Aufgabe

<a><img src="images/six-buttons-portrait.png" height=300><a>
<a><img src="images/six-buttons-landscape.png" width=300></a>

## Ausführung

```swift
class ViewController: UIViewController {
    enum LayoutOrientation {
        case horizontal
        case vertical
    }

    var sixButtons = [UIButton]()
    let verticalStackView = UIStackView()
    var horizontalStackViews = [UIStackView]()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        view.addSubview(verticalStackView)
        verticalStackView.axis = .vertical
        verticalStackView.alignment = .fill
        verticalStackView.distribution = .fillEqually
        verticalStackView.spacing = 10
        
        for i in 1...6 {
            let button = UIButton()
            button.setTitle("Button \(i)", for: .normal)
            button.setTitleColor(.black, for: .normal)
            button.backgroundColor = .yellow
            button.addTarget(self,
                             action: #selector(toggleBackgroundColor(button:)),
                             for: .touchUpInside)
            sixButtons.append(button)
        }
        
        verticalStackView.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            verticalStackView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            verticalStackView.leftAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leftAnchor),
            verticalStackView.bottomAnchor.constraint(equalTo: view.safeAreaLayoutGuide.bottomAnchor),
            verticalStackView.rightAnchor.constraint(equalTo: view.safeAreaLayoutGuide.rightAnchor)
        ])
                
        let numberOfButtonPairs = (sixButtons.count + 1) / 2
        for _ in 0..<numberOfButtonPairs {
            let stackView = UIStackView()
            stackView.axis = .horizontal
            stackView.alignment = .fill
            stackView.distribution = .fillEqually
            stackView.spacing = 10
            horizontalStackViews.append(stackView)
        }
        updateLayout()
    }
    
    var layoutOrientation: LayoutOrientation {
        if view.bounds.height > view.bounds.width {
            return .vertical
        } else {
            return .horizontal
        }
    }

    override func viewDidLayoutSubviews() {
        super.viewDidLayoutSubviews()
        updateLayout()
    }
    
    func updateLayout() {
        for subview in verticalStackView.subviews {
            subview.removeFromSuperview()
        }
        if layoutOrientation == .horizontal {
            updateHorizontalLayout()
        } else {
            updateVerticalLayout()
        }
    }
    
    func updateVerticalLayout() {
        for subview in verticalStackView.subviews {
            subview.removeFromSuperview()
        }
        for button in sixButtons {
            verticalStackView.addArrangedSubview(button)
        }
    }
    
    func updateHorizontalLayout() {
        var index = -1
        for (idx, button) in sixButtons.enumerated() {
            if idx.isMultiple(of: 2) {
                index += 1
                verticalStackView.addArrangedSubview(horizontalStackViews[index])
            }
            let horizontalStack = horizontalStackViews[index]
            horizontalStack.addArrangedSubview(button)
        }
    }
    
    @objc func toggleBackgroundColor(button: UIButton) {
        let color1: UIColor = .green
        let color2: UIColor = .yellow
        if button.backgroundColor == color1 {
            button.backgroundColor = color2
        } else {
            button.backgroundColor = color1
        }
    }

}
```
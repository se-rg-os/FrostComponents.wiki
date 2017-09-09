Some applications need alerts with messages to use custom style, e.g. font, background color, even rounded corners. `FRAlert` allows to customise these values. 

Note: `FRAlert` depends on `FRButton` and has it as internal dependency.

Actions/Buttons are built in a way to mimic similar UI/behavior as native UIAlert has:
- if there is only 1 button, it will be displayed in will width
- if there are 2 buttons, they will be displayed next to each other horizontally
- if there are 3 or more buttons, they will be displayed in vertical stack

## FRAlertViewStyle

`FRAlertViewStyle` allows to specify:

- `titleFont`: custom font to use for title (default is `UIFont.boldSystemFont(ofSize: UIFont.labelFontSize)`)
- `messageFont`: custom font to use for message (default is `UIFont.systemFont(ofSize: UIFont.smallSystemFontSize)`)
- `titleColor`: optional title color (default is black)
- `messageColor`: optional message color (default is black)
- `cornerRadius`: corner radius for alert view (default is `12.0`)
- `separatorColor`: color of separator between actions/buttons (default is `UIColor.lightGray`)
- `backgroundColor`: background color for whole alert view (default is nil and alert has blurred background)

Example: 

```swift
let alertStyle = FRAlertViewStyle(
    titleFont: nil,
    messageFont: nil,
    titleColor: UIColor.frostBlue(),
    messageColor: UIColor.frostPurple(),            
    cornerRadius: 20.0,
    separatorColor: UIColor.frostOrange(),
    backgroundColor: UIColor.frostGreen()
)
```

## FRAlertViewAction

`FRAlertViewAction` allows to add stylized action/button to the alert with specifying:

- `title`: title for action
- `titleColor`: color for title
- `font`: font for title
- `action`: optional `FRButtonAction` callback which will be executed when button is tapped

Example: 

```swift
let action = FRAlertViewAction(
    title: "Button 1", 
    titleColor:UIColor.frostPurple(), 
    titleFont:UIFont.boldSystemFont(ofSize: UIFont.buttonFontSize), 
    action: {_ in print("Hello")})
```

## FRAlertViewHelper

`FRAlertViewHelper` allows to handle alert presentation and avoid using FRAlertView directly.

Usage is very simple:

```swift
//specify alertStyle
let alertStyle = ... 

//init actions
let action1 = ... 
let action2 = ...
let action3 = ...

FRAlertViewHelper.show(
    in: self, //self is UIViewController instance
    style: alertStyle,
    title: "Your title here",
    message: "Your message here",
    actions: action1, action2, action3
)
```

## Demo images

One button, simple layout:
```swift
let alertStyle = FRAlertViewStyle(
    titleFont: nil,
    messageFont: nil,
    titleColor: UIColor.frostBlue(),
    messageColor: UIColor.frostPurple())

FRAlertViewHelper.show(in: self,
                        style: alertStyle,
                        title: title,
                        message: message,
                        actions:
    FRAlertViewAction(title: "OK", titleColor:UIColor.frostPurple(), titleFont:UIFont.boldSystemFont(ofSize: UIFont.buttonFontSize), action: nil))

```
![Example_FRAlert_01](https://github.com/sergii-frost/FrostComponents/blob/master/Assets/Example_FRAlert_01.png)


Two buttons:
```swift
let alertButtonAction: FRButtonAction = {alertButton in print("\(alertButton.currentTitle ?? "") was tapped")}
FRAlertViewHelper.show(in: self,
                        style: nil,
                        title: "Like emojis?",
                        message: "If there are only 2 buttons, they are placed next to each other. \n⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️⚔️",
                        actions:
    FRAlertViewAction(title: "⚔️", titleColor:UIColor.frostPurple(), titleFont:UIFont.boldSystemFont(ofSize: UIFont.buttonFontSize), action: alertButtonAction),
    FRAlertViewAction(title: "🛡", titleColor:UIColor.frostPurple(), titleFont:UIFont.boldSystemFont(ofSize: UIFont.buttonFontSize), action: alertButtonAction))
```
![Example_FRAlert_02](https://github.com/sergii-frost/FrostComponents/blob/master/Assets/Example_FRAlert_02.png)

Three buttons of different style:
```swift
let alertButtonAction: FRButtonAction = {alertButton in print("\(alertButton.currentTitle ?? "") was tapped")}
let alertStyle = FRAlertViewStyle(
    titleFont: nil,
    messageFont: nil,
    titleColor: UIColor.frostBlue(),
    messageColor: UIColor.frostPurple(),            
    cornerRadius: 20.0,
    separatorColor: UIColor.frostOrange(),
    backgroundColor: UIColor.frostGreen()
)

FRAlertViewHelper.show(in: self,
                        style: alertStyle,
                        title: "3 styled buttons",
                        message: "Alert itself can by styled as well. \nEach button can have it's own style, its own action, any of them will dismiss alert",
                        actions:
    FRAlertViewAction(title: "Button 1", titleColor:UIColor.frostPurple(), titleFont:UIFont.boldSystemFont(ofSize: UIFont.buttonFontSize), action: alertButtonAction),
    FRAlertViewAction(title: "Button 2", titleColor:UIColor.frostOrange(), titleFont:UIFont.italicSystemFont(ofSize: UIFont.labelFontSize), action: alertButtonAction),
    FRAlertViewAction(title: "Button 3", titleColor:UIColor.frostBlue(), titleFont:UIFont.systemFont(ofSize: UIFont.smallSystemFontSize), action: alertButtonAction)
    )
```
![Example_FRAlert_03](https://github.com/sergii-frost/FrostComponents/blob/master/Assets/Example_FRAlert_03.png)

## Best Practices

In order to keep your project not so tight to a specific tool, it is better to have an abstraction layer between custom UI component and your project code. 

Some advices how this can be achieved:

- create your own `XXAlerter` class which will specify default styles for alert, actions etc
- use `FRAlertViewHelper` in that `XXAlerter`
- access `XXAlerter` from your view controllers.

Example of implementation:

```swift
// MARK: - Style for actions
public enum XXAlertActionStyle {
    case normal
    case cancel
    case destructive
    
    public func titleColor() -> UIColor {
        //return your custom colors here
        switch self {
        case .normal:
            return UIColor.green
        case .cancel:
            return UIColor.orange
        case .destructive:
            return UIColor.red
        }
    }
    
    public func titleFont() -> UIFont? {
        //return your custom font here, different to different styles if needed
        return UIFont.boldSystemFont(ofSize: UIFont.buttonFontSize)
    }
}

// MARK: - Wrapper for action
public struct XXAlertAction {
    var title: String
    var style: XXAlertActionStyle
    var action: FRButtonAction?
}

public class XXAlerter {
    
    fileprivate static let kDefaultAlertStyle: FRAlertViewStyle = {
        return FRAlertViewStyle(
            titleFont: //your custom title font here
            messageFont: //your custom message font here
            titleColor: //your custom title color here
            messageColor: //your custom message color here
        )
    }()

    private init() {
        //Avoid instantiation
    }

    public static func show(in viewController: UIViewController, title: String?, message: String?, actions: XXAlertAction...) {
        let frActions = actions.map { (action: XXAlertAction) -> FRAlertViewAction in
            return FRAlertViewAction(
                title: action.title,
                titleColor: action.style.titleColor(),
                titleFont: action.style.titleFont(),
                action: action.action)
        }
        FRAlertViewHelper.show(in: viewController, style: kAlertStyle, title: title, message: message, actions: frActions)
    }
}

//Further usage in your view controllers:
//e.g. Logout alert:
XXAlerter.show(
    in: self,
    title: "Logout",
    message: "Are you sure you want to logout?",
    actions:
        XXAlertAction(title: "ALERT_CANCEL_ACTION".localized, style: .cancel, action: nil),
        XXAlertAction(title: "ALERT_LOGOUT_ACTION".localized, style: .normal, action: {_ in /*Do what you need for logout*/})
)
```
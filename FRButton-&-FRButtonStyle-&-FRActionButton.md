Quite often there is a need in customising buttons.

## FRButton

`FRButton` provides additional properties which can be changed set both programmatically and in Interface Builder (including direct preview of changes):

- `borderWidth`: 0.0 to not show border at all, other `CGFloat` value to show border
- `borderColor`: `UIColor` for button border
- `cornerRadius`: 0.0 to have rect button, other `CGFloat` value for corresponding corner radius

In addition optional colors can be set for different states:

- `normalColor` for `.normal` state
- `disabledColor` for `.disabled` state
- `selectedColor` for `.selected` state
- `highlightedColor` for `.highlighted` state

----

## FRButtonStyle

To make it even easier to set up whole button style and make it even reusable there is `FRButtonStyle` structure which allows to create structure and set it to the button (or group of buttons):

```
let button = FRButton(...)
let buttonStyle = FRButtonStyle(
            titleColor: UIColor.white,
            borderColor: UIColor.frostBlue(),
            borderWidth: 1.0,
            cornerRadius: 6.0,
            normalColor: UIColor.frostBlue(),
            disabledColor: UIColor.lightGray,
            selectedColor: UIColor.frostBlue(),
            highlightedColor: UIColor.frostBlue()
        )

button.style = buttonStyle
```

To make easier to reuse different "global" styles in the project you can create helper class like where all the styles can be predefined:

```
public class FRButtonStyles {
    private init() {
        //Avoid instantiation
    }
    
    static let blue: FRButtonStyle = {
        return FRButtonStyle(
            titleColor: UIColor.white,
            borderColor: UIColor.blue(),
            borderWidth: 1.0,
            cornerRadius: 6.0,
            normalColor: UIColor.blue(),
            disabledColor: UIColor.lightGray,
            selectedColor: UIColor.blue(),
            highlightedColor: UIColor.blue()
        )
    }()
    
    static let greenNoBackground: FRButtonStyle = {
        return FRButtonStyle(
            titleColor: UIColor.green(),
            borderColor: UIColor.green(),
            borderWidth: 1.0,
            cornerRadius: 6.0
        )
    }()
}

//later usage:
blueButton.style = FRButtonStyles.blue
greenButton.style = FRButtonStyles. greenNoBackground
```

You can find more code in Example project.

----

## FRActionButton

It is not always useful or even possible setting action to UIButton via `addTarget(...`.

`FRActionButton` (extends `FRButton`) allows to add closures for `touchDown`, `touchUp`, `touchExit` events:

```
button.touchDownAction = {button in print("touchDownAction")}
button.touchUpAction = {button in print("touchUpAction")}
button.touchExitAction = {button in print("touchExitAction")}
```

![FRButton Example](https://github.com/sergii-frost/FrostComponents/blob/master/Assets/Example_FRButton.png)
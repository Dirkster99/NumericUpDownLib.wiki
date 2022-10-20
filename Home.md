The control library in this project implements a number of .Net data type specific controls:
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/ByteUpDown.cs">Byte</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/DecimalUpDown.cs">Decimal</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/DoubleUpDown.cs">Double</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/FloatUpDown.cs">Float</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/LongUpDown.cs">Long</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/NumericUpDown.cs">int</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/SByteUpDown.cs">SByte</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/ShortUpDown.cs">Short</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/UIntegerUpDown.cs">uint</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/ULongUpDown.cs">ULong</a>
- <a href="https://github.com/Dirkster99/NumericUpDownLib/tree/master/source/NumericUpDownLib/UShortUpDown.cs">UShort</a>

Each of these controls implements the properties below (where *T* is the data type listed above):

## IsMouseDragEnabled

```C#
bool IsMouseDragEnabled { get; set; }
```

Gets/sets whether the mouse can be used to increment/decrement the displayed
value be dragging the mouse over the control.

See also [#2](https://github.com/Dirkster99/NumericUpDownLib/issues/2).

## CanMouseDrag

Gets/sets whether small/large step sizes can be incremented/decremented
both with vertical/horizontal mouse drag moves or,
whether only horizontal or only vertical mouse drag moves can
incremented/decremented only in small or only in large values.

Possible Values are:
- `VerticalOnly`  
  - A value can be incremented/decremented in small steps using vertical mouse drag moves only.

- `HorizontalOnly`
  - A value can be incremented/decremented in large steps using horizontal mouse drag moves only.

- `VerticalHorizontal`  
  - A value can be incremented/decremented in small steps or large steps using vertical or horizontal mouse drag moves at the same time.

See also [#7](https://github.com/Dirkster99/NumericUpDownLib/issues/7).

## Command and CommandParameter Binding
```C#
ICommand Command { get; set; }
object CommandParameter  { get; set; }
```

Gets/Sets a command that can be invoked when a up/down button is clicked.

## IsIncDecButtonsVisible

```C#
bool IsIncDecButtonsVisible { get; set; }
```

Gets/sets whether the Increment or Decrement button is currently visible or not.

## MouseWheelAccelaratorKey

```C#
ModifierKeys MouseWheelAccelaratorKey { get; set; }
```

Gets/sets the accelerator key of type
[ModifierKeys](https://docs.microsoft.com/en-us/dotnet/api/system.windows.input.modifierkeys)
that can be pressed on the keyboard during mouse wheel scrolling over the control.
Pressing the mousewheel accelerator key results in using `LargeStepSize` property
as base of increment/decrement steps, while otherwise the `StepSize`
property is applied as base of increments/decrement steps.

## LargeStepSize

```C#
<T> LargeStepSize { get; set; }
```

Implements an abstract place holder for a dependency property that should be
implemented in a deriving class. The place holder is necessary here because the
default value (usually greater than 1) cannot be formulated with {T}. Gets or
sets a large step size (actual distance) of increment or decrement step. This
value should be greater than 1 but at least 1.

## StepSize

```C#
<T> StepSize { get; set; }
```

Gets or sets the step size (actual distance) of increment or decrement step.
This value should at least be 1 or greater and is used whenever the control
performs a small increment or decrement of the current value.

## SelectAllTextOnFocus

```C#
bool SelectAllTextOnFocus { get; set; }
```

Gets/sets a dependency property to determine whether all text in the textbox
should be selected on textbox focus or not.

## IsReadOnly

```C#
bool IsReadOnly { get; set; }
```

Determines whether the textbox portion of the control is editable (requires additional
check of bounds) or not.

## NumberStyle

```C#
NumberStyles NumberStyle { get; set; }
```

Gets/sets the allowed [style](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles)
of a number entered and displayed in the textbox.

## FormatString

```C#
string FormatString { get; set; }
```

Gets/sets a .Net [FormatString](https://docs.microsoft.com/en-us/dotnet/api/system.string.format)
that is applied to the textbox text portion of the up down control.

## IsDisplayLengthFixed

```C#
bool IsDisplayLengthFixed { get; set; }
```

Gets/sets whether the textbox portion of the numeric up down control can go grow
and shrink with its input or whether it should stay with a fixed width.

## DisplayLength

```C#
byte DisplayLength { get; set; }
```

Gets/sets the number of characters to display in the textbox portion of the AbstractBaseUpDown
control.

## MaxValue

```C#
<T> MaxValue { get; set; }
```

Get/set dependency property to define the maximum legal value.

## MinValue

```C#
<T> MinValue { get; set; }
```

Get/set dependency property to define the minimum legal value.

## Value

```C#
<T> Value { get; set; }
```

Gets or sets the value assigned to the control.

## WaterMark
Gets/sets the watermark style of a number entered and displayed in the textbox.

```C#
string WaterMark { get; set; }
```

Verify this feature by opening up one of the demo applications (eg.: [PercentageUpDownDemo.xaml](https://github.com/Dirkster99/NumericUpDownLib/blob/master/source/Demo/UpDownDemoLib/Views/PercentageUpDownDemo.xaml) and add a Watermark string binding:
![image](https://user-images.githubusercontent.com/2129700/197030571-e7e0a4be-20b3-4e72-8f07-224e2efb3ff8.png)

Start the test application and verify the expectation that the Watermark is shown when the user deletes the complete textbox content:
![image](https://user-images.githubusercontent.com/2129700/197031256-64564726-3ac6-4812-b976-538083f0db76.png)



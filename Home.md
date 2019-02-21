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

## IsReadOnly

`bool IsReadOnly { get; set; }`

Determines whether the textbox portion of the control is editable (requires additional
check of bounds) or not.

## NumberStyle

`NumberStyles NumberStyle { get; set; }`

Gets/sets the allowed style of a number entered and displayed in the textbox.

## IsMouseDragEnabled

`bool IsMouseDragEnabled { get; set; }`

Gets/sets whether the mouse can be used to increment/decrement the displayed
value be dragging the mouse over the control.
See also https://github.com/Dirkster99/NumericUpDownLib/issues/2

## MouseWheelAccelaratorKey

`ModifierKeys MouseWheelAccelaratorKey { get; set; }`

Gets/sets the accelerator key of type System.Windows.Input.ModifierKeys that
can be pressed on the keyboard during mouse wheel scrolling over the control.
Pressing the mousewheel accelerator key results in using NumericUpDownLib.Base.AbstractBaseUpDown`1.LargeStepSize
as base of increment/decrement steps, while otherwise the NumericUpDownLib.Base.AbstractBaseUpDown`1.StepSize
property is applied as base of increments/decrement steps.

## SelectAllTextOnFocus

`bool SelectAllTextOnFocus { get; set; }`

Gets/sets a dependency property to determine whether all text in the textbox
should be selected on textbox focus or not.

## FormatString

`string FormatString { get; set; }`

Gets/sets a .Net FormatString that is applied to the textbox text portion of
the up down control.

## IsDisplayLengthFixed

`bool IsDisplayLengthFixed { get; set; }`

Gets/sets whether the textbox portion of the numeric up down control can go grow
and shrink with its input or whether it should stay with a fixed width.

## DisplayLength

`byte DisplayLength { get; set; }`

Gets/sets the number of characters to display in the textbox portion of the AbstractBaseUpDown
control.

## LargeStepSize

```C#
<T> LargeStepSize { get; set; }
```

Implements an abstract place holder for a dependency property that should be
implemented in a deriving class. The place holder is necessary here because the
default value (usually greater than 1) cannot be formulated with {T}. Gets or
sets a large step size (actual distance) of increment or decrement step. This
value should be greater than 1 but at least 1.

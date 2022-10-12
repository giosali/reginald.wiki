**Reginald** is an application launcher and general productivity application designed for Windows 10 and Windows 11.

This documentation is intended to help users using **Reginald**.

## Keywords

### `clear clipboard`

<sup><b>Type: Input</b></sup>

Empties the entirety of Reginald's clipboard.

#### Key

`clear clipboard`

#### Remarks

This will not empty Windows's clipboard.

### `empty recycle bin`

<sup><b>Type: Input</b></sup>

Empties the Recycle Bin.

> __Note__
>
> There's a possibility that **Reginald** may not be able to empty the Recycle Bin because the Recycle Bin contains items that were moved there from a protected folder such as `Program Files`.

#### Key

`empty recycle bin`

### `forcequit`

<sup><b>Type: Key Input</b></sup>

Forcibly quits applications that contain a top-level window without prompting to save unsaved progress.

#### Key

`forcequit`

#### Input

The name of an application.

### `quit`

<sup><b>Type: Key input</b></sup>

Exits out of applications that contain a top-level window.

#### Key

`quit`

#### Input

The name of an application.

### `timer`

<sup><b>Type: Key input</b></sup>

Sets a timer that will trigger a notification after a given amount of time.

#### Key

`timer`

#### Input

The input uses the following the order:

> hours minutes seconds message

It's forgiving and flexible. Here's some examples of some valid inputs:

<div align="center">

| Input | Action |
| :---- | :----- |
| 2hrs 30minutes Go to meeting | Sends a notification in 1 hour and 30 minutes with the caption "Go to meeting" |
| 30 secs Drink water | Sends a notification in 30 seconds with the caption "Drink water" |
| 30m Take out laundry | Sends a notification in 30 minutes with the caption "Take out laundry" |

</div>

Here's some ways you can express time units:

<div align="center">

| Time Unit | Matches |
| :-------- | :------ |
| Hour | hour, hours, hr, hrs, h |
| Minute | minute, minutes, min, mins, m |
| Second | second, seconds, sec, secs, s |

</div>

### `timers`

<sup><b>Type: Input</b></sup>

The `timers` keyword shows a list of active [`timer`](#timer)'s.

#### Key

`timers`

### Remarks

If you press and hold the <kbd>Alt</kbd> key while one of the timers is selected, the caption will be replaced with a message stating that you can cancel the timer by pressing the <kbd>Enter</kbd> key.
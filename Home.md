**Reginald** is an application launcher and general productivity application designed for Windows 10 and Windows 11.

This documentation is intended to help users using **Reginald**.

## Keywords

### `timer`

<sup><b>Type: Key input</b></sup>

The `timer` keyword allows you to set a timer that will trigger a notification after a given amount of time.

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
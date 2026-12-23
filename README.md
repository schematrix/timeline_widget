<h1 align="center">Timeline Widget</h1>

<p align="center">
  Your tasks on one winding line, from the past into the future.<br>
  An iPhone Home Screen widget that reads a Google Sheet.
</p>

<p align="center">
  <img src="assets/preview.png" width="360" alt="Timeline Widget, large size">
</p>

<p align="center">
  <sub>Preview with sample tasks. The widget's own labels are in Turkish.</sub>
</p>

---

## Why

A list tells you what to do. It does not tell you where you stand.

This widget draws your tasks as stops on a single hand-drawn line. What is behind you sits on one side, what is coming sits on the other, and a red dot marks today. A payment, a meeting or a holiday that is getting close is visible at a glance.

You never tap the widget to manage tasks. You type them into a sheet, and the widget only reads.

## Features

- **One line, three colors.** Past stops are peach, upcoming stops are sky blue, today is red.
- **Shared days.** Tasks on the same day share one stop and are listed under it.
- **Six months each way.** Step back and forward with the arrows. One button returns to today.
- **Repeating tasks.** Mark a row as weekly, monthly or yearly and the widget fills in the rest.
- **Holidays.** Turkey's public and religious holidays appear on their own, each with a small drawing.
- **Waiting tasks.** A dotted ring shows how many tasks still have no date.
- **One tap to edit.** Tapping the widget opens the sheet.

## Requirements

- iPhone or iPad on iOS 26.4 or later
- The latest Claude app and a Claude account
- A Google account
- Google Sheets and Google Drive connected in Claude

The widget runs inside the Claude app. It is not a standalone app.

## Install

One file, one message. Claude does the rest.

1. Download [`timeline-widget-package.md`](timeline-widget-package.md) to your iPhone (open it, then tap the download button).
2. In Claude, connect Google Sheets and Google Drive.
3. Start a new chat in Claude, attach the file and send this.

```
Set up the widget in this file for me.
```

Claude creates your sheet, points the widget at it and installs it. Then:

4. Tap the widget's card in the chat. Tap Review or Allow if it asks.
5. Touch and hold the Home Screen, tap Edit, Add Widget, Claude, and add "Widgets".
6. Touch and hold the new widget, tap Edit Widget and choose "İş Çizelgesi".

> This install path has not been tried on a second account yet. If Claude gets stuck, show it the error message as it is.

## The sheet

Everything happens in the sheet. Row order does not matter, the widget sorts by date.

| Column | What to enter |
|---|---|
| **Tarih** (date) | Double-click and pick a day. Leave it empty and the task waits without a date. |
| **İş** (task) | A short name. This is what the widget shows. |
| **Tekrar** (repeat) | `Tek sefer` once, `Her hafta` weekly, `Her ay` monthly, `Her yıl` yearly. Empty means once. |
| **Not** (note) | Anything you like. The widget does not show it. |

A repeating task starts on the date you enter. A change in the sheet reaches the widget in about half an hour, or at once when you tap refresh.

## Good to know

- Open the Claude app at least once a week. After seven days without it the widget stops getting new data.
- Religious holiday dates are built in through 2027. For later years, add a row named `Kurban Bayramı` or `Ramazan Bayramı` and the same drawing appears.
- The widget expects the tab to be named `İşler` and the first header to be `Tarih`. Do not rename them.
- To change the widget, go back to the chat where you installed it and tell Claude what you want.

## Files

| File | Purpose |
|---|---|
| `timeline-widget-package.md` | Everything in one file. This is the only file you need to install |
| `widget.js` | The widget's code |
| `widget.json` | Its settings and permissions |
| `template.csv` | An empty sheet to start from |

The three files below the package are the same content, kept apart for reading and editing.

---

<p align="center"><sub>Made by Schematrix</sub></p>

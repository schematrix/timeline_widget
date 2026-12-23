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

Claude does the setup for you. There is no code to write.

1. Download `widget.js`, `widget.json` and `template.csv`.
2. Connect Google Sheets and Google Drive in Claude.
3. Start a new chat in Claude, attach the three files and paste this.

```
Set up an iPhone Home Screen widget for me from the attached files.

1. Create a Google Sheets file named "İş Çizelgesi" in my Google Drive.
   Name its tab "İşler". Fill it with the rows of the attached template.csv.
   The columns are Tarih, İş, Tekrar, Not, in that order. Keep these names.
   Format the Tarih column as a date shown as day.month.year (05.01.2027).
   Add a dropdown to the Tekrar column with these options:
   Tek sefer, Her hafta, Her ay, Her yıl.
2. In widget.js, replace TABLO_KIMLIGINI_BURAYA_YAZ with the ID of that new
   sheet. Change nothing else in the code.
3. Install widget.js and widget.json as an iPhone widget.
   Keep its look and its behavior exactly as they are.
```

4. When Claude is done, open that chat in the Claude app on your iPhone.
5. Tap the widget's card. Tap Review or Allow if it asks.
6. Touch and hold the Home Screen, tap Edit, Add Widget, Claude, and add "Widgets".
7. Touch and hold the new widget, tap Edit Widget and choose "İş Çizelgesi".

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
| `widget.js` | The widget's code |
| `widget.json` | Its settings and permissions |
| `template.csv` | An empty sheet to start from |

---

<p align="center"><sub>Made by Schematrix</sub></p>

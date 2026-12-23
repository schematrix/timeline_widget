<h1 align="center">Timeline Widget</h1>

<p align="center">
  Your tasks on one winding line.<br>
  An iPhone widget that reads a Google Sheet.
</p>

<p align="center">
  <img src="assets/preview.png" width="340" alt="Timeline Widget">
</p>

<p align="center">
  🟠 past &nbsp;·&nbsp; 🔴 today &nbsp;·&nbsp; 🔵 upcoming
</p>

---

### Install

1. Download [`timeline-widget-package.md`](timeline-widget-package.md)
2. Connect Google Sheets and Google Drive in Claude
3. Attach the file to a new chat and send

```
Set up the widget in this file for me.
```

4. Add it to your Home Screen

### Use

After setup you never talk to Claude again. Open the sheet, add a row, done.

<p align="center">
  <img src="assets/sheet.png" width="560" alt="The Google Sheet behind the widget">
</p>

| Column | What to type |
|---|---|
| `Tarih` | the date. Leave it empty and the task waits in the counter, top left |
| `İş` | a short task name |
| `Tekrar` | `Her hafta`, `Her ay` or `Her yıl` for repeating tasks |
| `Not` | anything. The widget ignores it |

Tap the widget to open the sheet.

### Needs

iOS 26.4 · Claude app · Google account

---

<p align="center"><sub>MIT · Schematrix</sub></p>

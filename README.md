# TPC-Appointment-Widget

# SeatStamp

A check-in and check-out widget for Jotform, built for a college testing center.

Staff pick their initials, tap the green dot to check a student in and the red dot to check them out. The widget stamps the date, the time, and who did it, and can assign seats, track allowed time, and remind staff what to collect.

**Live file:** https://theyodacoder.github.io/TPC-Appointment-Widget/tpc-checkin-checkout-widget.html

Opened on its own, that page runs in preview mode with sample data. It does not connect to any form.

## What it does

- Check-in and check-out with the staff member's initials recorded on each
- Seat assignment from a color-coded map: green is available, red is taken, yellow has 10 minutes or less left
- Move a seat, release an empty seat, or use a taken seat anyway, with each change logged
- Allowed time, time left, and over-time shown in hours and minutes
- Check-out reminders driven by another field or another form, such as "Collect notes"
- Edit or clear a time stamp from the options on each dot
- Saves as one line, as separate fields, or both
- Works on the form and in Jotform Tables (open the cell with a double-click or Enter)

## Setup

1. **Host the file.** This repo is served by GitHub Pages from the `main` branch.
2. **Register the widget** in Jotform (Widgets, then Add New Widget):
   - Widget Type: iFrame Widget
   - Widget iFrame URL: the live file address above
   - Size: 700 wide by 300 high
   - A Widget Icon is required, or the form will not save
3. **Add the settings below as parameters** on the widget. The names must match exactly.
4. **Add the widget to a form** from the Widgets list and fill in its settings.

## Settings

Everything except basic check-in, check-out, and the seat step stays off until it is filled in.

| Setting | What it does | Example |
|---|---|---|
| `staffNames` | Initials buttons shown to everyone | `JB, RW, JM` |
| `allowOther` | Let staff type initials that are not on the list | `Yes` |
| `seats` | Seat list. Blank uses the built-in room. `off` turns seats off | `1-59, 1T-12T` |
| `seatField` | ID number of the form's own seat field, kept in step with moves | `14` |
| `timeField` | Field holding the allowed minutes. Turns on time left and over-time | `other:Length of Test` |
| `notesField` | Field whose text is shown after the allowed time | `other:Instructions` |
| `outRules` | Check-out reminders, one per line: `field \| text to find \| message` | `other:Instructions \| Collect Notes \| Collect the student's notes` |
| `lookupFormId` | ID of another form to read from | |
| `lookupMatch` | How a student is matched to that form: `field here = field there` | `8 = CRN` |
| `saveMode` | `line`, `columns`, or `both` | `both` |
| `columns` | Which field gets which piece, one per line: `piece = field ID` | `inTime = 21` |
| `unlockHours` | How long the key stays unlocked after the PIN | `8` |
| `apiBase` | Only for accounts on a different Jotform API address | |
| `debug` | `Yes` shows what each field returned, for setting up | `Yes` |

A field name that starts with `other:` is read from the matched entry on the other form. Anything else is read from the form the widget is on.

Pieces available for `columns`: `inTime`, `inBy`, `outTime`, `outBy`, `totalMin`, `seat`, `moved`, `allowedMin`, `overMin`, `notes`, `override`, `released`.

## What gets saved

The widget's field holds one line, for example:

```
IN: 12/14/2026 10:16 AM by JB | OUT: 12/14/2026 11:02 AM by RW | TOTAL: 46 min | SEAT: 14 | ALLOWED: 120 min
```

Other parts appear when they apply: `MOVED`, `OVERRIDE`, `RELEASED`, `OVER`, and the notes text.

## The API key

Reading another form, checking which seats are in use, and checking out or moving another student all need a Jotform API key.

- The key is entered in the widget's own Settings panel on each device. It is never stored in this repo, in the form, or in the widget's address.
- It is encrypted with a PIN before it is saved in the browser. The PIN is not stored.
- A read-only key is enough for lookups and the seat check. Checking out or moving another student needs a key that can edit entries.
- While the key is unlocked, the browser sends it to Jotform with each request, so anyone with developer tools on that unlocked computer could see it. Use a strong passphrase and keep the form staff-only.

## Updating

Replace `tpc-checkin-checkout-widget.html` in this repo with the new version and commit. GitHub Pages publishes it in a minute or two, and every form using the widget picks it up. A hard refresh may be needed to see it.

The Jotform widget registration only needs editing when a new setting is added.

## Limits to know about

- Reading and writing other form fields uses Jotform widget functions that Jotform does not document, so they could change.
- Times come from the clock of the device doing the check-in.
- The seat check only counts students checked in today with this widget.
- The room map is built into the file. Changing the room layout means editing the seat positions near `MAP_SEATS`.
- Do not commit keys, form IDs, or student information to this repo. It is public.

## Credit

Made by Justin B.

---

# Linked system widgets (new version)

Two more widgets for the linked instructor and student system. SeatStamp above is unchanged.

| File | Who uses it | Live address |
|---|---|---|
| `tpc-appointment-widget.html` | Students, inside the Student appointment form | https://theyodacoder.github.io/TPC-Appointment-Widget/tpc-appointment-widget.html |
| `tpc-checkin-widget.html` | Front desk staff, opened as its own page | https://theyodacoder.github.io/TPC-Appointment-Widget/tpc-checkin-widget.html |

Opened on their own, both run on sample data and connect to nothing.

## Appointment widget

Register it in Jotform as an iFrame Widget with one parameter:

| Setting | What it does |
|---|---|
| `backendUrl` | The link script's web app URL. Without it the widget stays on sample data. |

The student types their email and Class Number, sees only the exams their instructor made available, and picks a day and start time with a free seat for the whole exam.

## Front desk check-in screen

Open the live address, enter your own Jotform API key and a PIN, then fill in Settings (staff initials, link script web app URL, staff key). The key is encrypted with the PIN and kept only in that browser.

It handles the day's appointments, QR code check-in and check-out, seat assignment, Staff Assisted bookings, paper exam filing and pickup, the roster by instructor, and instructor sign-in codes.

The link script (`Code.gs`, `QR.gs`, `Portal.html`) lives in Google Apps Script, not in this repo.

### Self check-in kiosk

`tpc-kiosk.html` is a full-screen page for a kiosk at the TPC entrance. Students scan the QR code from their confirmation email, or type their student email, and check themselves in.

- It talks only to the link script, using the kiosk key (Script Property `TPC_KIOSK_KEY`). No Jotform API key or staff key goes on the kiosk.
- First run: open `tpc-kiosk.html?setup=1` and enter the link script address and the kiosk key.
- Opened without setup, or with `?demo=1`, it runs on sample data.

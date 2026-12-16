# Network Map Builder

Draws a job's controller network loops by hand, from an EBO export. It reads every controller under each automation server, then you drag them into the order they're cabled. The result is a metro-style line diagram per loop that you can download and hand off.

It's one HTML file (`index.html`) and works offline once opened. Your export never leaves your device.

> In development. Not tested on a job yet.

## How it differs from Network Map
- **Network Map** runs a scan kit on a laptop plugged into the controller network and works the cable order out from RSTP.
- **Network Map Builder** needs only an EBO export. You supply the order from what you know or see in the field (drawings, walking the cable, port labels).

Use the builder when you can't scan, or to record the order you found.

## 1. Import the export
1. In EBO WorkStation, export the automation server (or just its IP / MS/TP networks) to XML. Exports from EBO 5.0 to 7.x work.
2. Tap **Import export (.xml)**, or drag the file onto the page. You can pick several files at once.

Each automation server gets its own tab. Controllers are anything directly under an IP or MS/TP network: MP, RP, SE8000 and other BACnet devices. The model comes from the controller type (custom types show the base model). The room comes from the controller's note.

The page opens with sample data so you can try it first. Importing replaces the sample.

## 2. Build the loops
- **Not placed** (left) lists every controller not yet on a loop. Filter by name, model or room.
- **Add** puts one controller at the end of the active loop. **Add N shown to Loop 1** adds every controller the filter shows, in name order.
- Drag a controller from the list onto the diagram to drop it at a spot. Drag a station along the line to reorder it. Drag it back to the list to unplace it. On a phone, drag by the ⋮⋮ grip.
- **Add loop** starts another loop (each gets its own colour). Pick a loop's chip to make it active.
- **Wiring**: **Ring** draws the dashed return from the last controller back to the AS; **Daisy chain** leaves the end open.
- **Reverse order** and **Sort by name** act on the active loop.

Click (or tap) a station to open its panel:
- **Make start** / **Make end** moves it to the front or back of its loop.
- **Move earlier** / **Move later**, or move it to another loop.
- **Field notes**: port, switch, IP, where the cable runs. These go into the CSV.

**Add controller by hand** adds one the export doesn't have (a switch, a third-party device). Name it in its panel.

**Undo** (or Ctrl+Z) steps back through your last 60 changes.

## 3. Re-import a newer export
Import the newer export of the same server. Your order is kept, new controllers land in **Not placed**, and any that aren't in the new export are flagged red with a dashed ring ("not in latest export"). Those can then be deleted from their panel.

## 4. Save and hand off
| Button | What you get |
|---|---|
| **Download diagram (SVG)** | The active server's loops as a picture. Opens in any browser; insert it into Word or Visio. |
| **Download list (CSV)** | Every server: loop, wiring, position, start/end, controller, model, network, room, field notes. Unplaced controllers are listed last. |
| **Back up job (JSON)** | The whole job. **Load backup** opens it on another device. |

The job saves in this browser on this device as you work. **New job** starts empty. Use the JSON backup to move a job or share it; only one job is kept in the browser at a time.

## Notes
- The tool started as a Claude artifact. There, jobs also save to a shared list everyone with the link can open. That shared save only works inside Claude; on this site the job stays in your browser.

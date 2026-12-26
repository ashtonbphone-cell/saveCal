# saveCal — GTA VI Mobile Save Editor for Xbox Series X|S

**Created by Ashton** · [@ashtonbphone-cell](https://github.com/ashtonbphone-cell)

I built saveCal so you can make quick changes to your GTA VI Story Mode save from your phone. It runs inside [ViceExchange](https://vice.exchange/), which handles Xbox sign-in, save access and cloud transfers.

## What you can do

- Restore health and refill armour.
- Refuel eligible vehicles.
- Reveal the map and max out the relationship score.
- Check total funds, chapter, story completion and vehicle count. These four stats are read-only in saveCal.

## Install on your phone

1. Open [ViceExchange](https://vice.exchange/) in your mobile browser.
2. Go to **Settings → Developer Mode**.
3. Paste the repository name below and tap **Inspect app**.

   ```text
   ashtonbphone-cell/saveCal
   ```

4. Review the permissions and tap **Install on this device**.
5. Open a compatible Xbox Story Mode save and find **saveCal** in **All apps** or search for `savecal.vice` in **ViceNet**.

## Before you send a save

Keep a backup. Stage one change at a time and check **Your changes** in ViceExchange. Quit GTA VI completely, including Quick Resume, and let Xbox sync before sending. Use an empty slot if available so you keep the original.

**Testing status** — The [app file](vice.app.json) passed the ViceExchange format validator. I haven’t confirmed a full transfer and reload on Xbox yet.

For single-player Story Mode only. saveCal is an independent community app.

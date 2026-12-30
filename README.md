# PocketIdol

Scan K-pop photocards, album versions and lightsticks, then see what you own and what your collection is worth.

## Install on Windows

Download the **x64 setup.exe** from the [latest release](https://github.com/ShadowHexYT/PocketIdol-releases/releases/latest) or install PocketIdol from FrozenKingdom. If you already use PocketIdol 0.3.0 or later, open Settings and choose **Check for updates**. This repository distributes the Windows installer.

## Add your collection

- Open an album to mark cards by hand or use **Live scan** to scan cards, binder pages, album barcodes and saved cover art. Choose a group under **Search in** to narrow suggestions.
- For a single photocard, keep all four corners in the guide. Live scan straightens the picture and checks at least two camera frames before adding a copy automatically. **Space** captures one frame for you to review. To add a duplicate, clear the guide for about half a second or choose **Scan this again** and confirm.
- Matching needs a picture of the exact print. Use **Scan library** to load a PocketIdol album pack exported with pictures. Library matches always wait for confirmation. Choose **Add one** to save just that card. A miss lets you retry or search the checklist by hand. **Use a photo instead** keeps your filter.
- Choose **Albums & merch** and then **Lightsticks** for the group checklist. Scan a box, link a new barcode or add an upright reference photo in **Edit**. Confirm the model before adding an unboxed lightstick.
- Track duplicates, wishlists, trades and sales. Use **Just checks** to check a trade without adding a copy. Camera frames are discarded after matching.

## Scan straight to your PC

This requires **Windows 0.7.0** and a separately installed **PocketIdol for iPhone 0.5.0** or newer. The Windows download does not include an iPhone app.

1. Connect both devices to the same private home network. Your PC can use Ethernet while the phone uses Wi-Fi.
2. On Windows, choose **Scan to PC** beside Scan (**iPhone** in Vault Ledger). Select your home connection and choose **Start session**. If Windows asks, allow access on your private home network.
3. On iPhone, tap **Scan to PC** on Home or in the scanner. Scan the code within two minutes. Allow Camera and Local Network access. Keep the code private and pair only with your own PC.
4. Choose a group or scan an album barcode to narrow the card search. Hold one full card inside the guide or tap **Review now**. You can also scan a lightstick box, match a saved cover or lightstick picture, or choose **Search PC**.
5. Pick the exact item. Enter the price paid for this copy and a value per copy if you want. Tap **Add one to PC**. You can open a recent scan on Windows to edit it or undo a copy.

The PC compares the guide image in memory against its own catalog and scan library. Only confirmed copies go into the PC collection. The iPhone’s separate collection stays unchanged. **Read PC prices** shows saved amounts. Search stores and refresh tracked prices on the PC.

You can close the Windows panel and keep browsing. Choose **Disconnect iPhone** on the PC or close Scan to PC on the phone to end the session. Each code pairs one phone. If a save was interrupted, pair with the same PC to check the receipt. If pairing fails, check the selected network and iPhone permissions, then start a new session. Guest networks can block connections between devices.

## Track prices

Open **Collection value** to see copies, costs, prices and totals by item or group. Open any item to record what you paid per copy. When you move or sell a duplicate, the oldest copy in that status goes first.

Use **Find prices** to search Hallyu Superstore, Music Plaza and Choice Music LA. Check the exact member, edition or model and choose **Track price**. **Refresh prices** checks tracked listings only when you tap it. Store searches send your search words to the stores. Photos and purchase costs stay local.

The estimate uses your value first, then the median of available asking prices, then your average recorded sale. **Market only** shows just the asking prices. Prices exclude tax and shipping. Totals use the selected currency without conversion. Unpriced items stay visible and do not count toward the estimate.

## Export or back up your collection

From **Collection value**, choose **Export CSV** for a spreadsheet of everything you own and your wishlist. Filters do not limit the export. Each row shows copies by status, costs, saved asking and sale prices, value per copy and the total for that item in the selected currency. A blank price means unknown. In Scan to PC, the iPhone’s **Export CSV** shares the PC’s spreadsheet.

Choose **Full backup** on the device holding the collection for a restorable `.pocketidol` file with pictures, costs and history. You can also create or restore a backup in Settings. Restoring replaces the collection on that device. Use version 0.4.0 or later to restore a backup made with this release. Scan library packs stay separate. Keep the original packs if you plan to move them.

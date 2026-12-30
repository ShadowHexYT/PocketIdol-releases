# PocketIdol

Scan K-pop photocards, album versions and lightsticks, then see what you own and what your collection is worth.

## Install on Windows

Download the **x64 setup.exe** from the [latest release](https://github.com/ShadowHexYT/PocketIdol-releases/releases/latest) or install PocketIdol from FrozenKingdom. If you already use PocketIdol 0.3.0 or later, open Settings and choose **Check for updates**. This repository distributes the Windows installer.

## Add your collection

- Open an album to mark cards by hand or use **Live scan** to scan cards, binder pages, album barcodes and saved cover art. Choose a group under **Search in** to narrow suggestions.
- Keep all four corners in the guide. **Automatic** checks steady frames. Use **On demand** or press **Space** for immediate review. Automatic additions require a strong catalog match across different frames. To add a duplicate, clear the guide for about half a second or choose **Scan this again** and confirm.
- Check how many cards in the selection have pictures. If the exact print is missing, open **Scan library** and load an album pack exported with pictures. A library result always waits for confirmation. Choose **Add one** to save just that card. **Use a photo instead** keeps your group filter.
- After a miss, check for glare, move back slightly to focus or choose **Find manually**. If you identify a card yourself, you can let PocketIdol remember its print for next time. The choice starts off every time. A matching signature stays on this device. Remembered results always ask for confirmation. **Scan library → Remembered prints → Forget** removes a signature without changing your inventory.
- Choose **Albums & merch** and then **Lightsticks** for the group checklist. Scan a box, link a new barcode or add an upright reference photo in **Edit**. Confirm the model before adding an unboxed lightstick.
- Track duplicates, wishlists, trades and sales. Use **Just checks** to check a trade without adding a copy. Camera frames are discarded after matching.

## Scan straight to your PC

Use **PocketIdol 0.9.0 or newer on both devices**. Install the iPhone app separately. The Windows download does not include an iPhone app.

1. Connect both devices to the same private home network. Your PC can use Ethernet while the phone uses Wi-Fi.
2. On Windows, choose **Scan to PC** beside Scan (**iPhone** in Vault Ledger). Select your home connection and choose **Start session**. If Windows asks, allow access on your private home network.
3. On iPhone, tap **Scan to PC** on Home or in the scanner. Scan the code within two minutes. Allow Camera and Local Network access. Keep the code private and pair only with your own PC.
4. Choose a group or scan an album barcode to narrow the search. Use **Auto** to read steady cards or **Manual** to tap **Review now**. Tap **Review** for the first result or **See all** for alternatives. You can also scan an album cover, lightstick or box. If the PC doesn’t recognize a barcode, choose the exact item and decide whether to link the code.
5. Enter what you paid for this copy or your estimated value per copy, then tap **Add one to PC**. **Undo** reverses the latest eligible copy in the session. If you’ve already moved or sold it, check the history on the PC.
6. For a missing picture, use **Review now** and **Search PC**. **Remember this print on PC** saves a signature only when you switch it on for that scan. Undoing a copy keeps any barcode or signature you chose to save.

The PC compares the guide image in memory against its own catalog and scan library. Only confirmed copies go into the PC collection. The iPhone’s separate collection stays unchanged. **Read PC prices** shows saved amounts. Search stores and refresh tracked prices on the PC.

You can close the Windows panel and keep browsing. Choose **Disconnect iPhone** on the PC or close Scan to PC on the phone to end the session. Each code pairs one phone. If the connection drops during a save or undo, pair with the same PC again before retrying. PocketIdol checks the receipt even after you close and reopen the phone app. If pairing fails, check the selected network and iPhone permissions, then start a new session. Guest networks can block connections between devices.

## Find a card or finish a set

- In **Binders**, create a binder with 4, 9 or 12 pockets per page. Select a page and an empty pocket, then choose **Place** for the copy you want. You can move it between binders. Clearing a pocket leaves the copy in your inventory.
- Open **Sets** and choose **By set**, **By album** or **By member**. Open a missing card or add the missing cards to your wishlist. A unit appears under each member, but counts once in overall progress. Duplicates never increase completion.

## Track prices

Open **Collection value** to see copies, costs, prices and totals by item or group. Open any item to record what you paid per copy. When you move or sell a duplicate, the oldest copy in that status goes first.

Select an item’s total to see its price and purchase history. Check **Unpriced**, **Missing cost**, **Duplicates** or **30+ days since check** to find items that need attention. **Recent additions and scan sessions** lets you revisit a batch.

The estimated gain or loss compares copies with both a known cost and a value. All-time spending includes known costs for past purchases, even after a sale. Duplicate value counts the priced copies after the first one of each item.

Use **Find prices** to search Hallyu Superstore, Music Plaza and Choice Music LA. Check the exact member, edition or model and choose **Track price**. **Refresh prices** checks tracked listings only when you tap it. Store searches send your search words to the stores. Photos and purchase costs stay local.

The estimate uses your value first, then the median of available asking prices, then your average recorded sale. **Market only** shows just the asking prices. Prices exclude tax and shipping. Totals use the selected currency without conversion. Unpriced items stay visible and do not count toward the estimate.

## Export or back up your collection

From **Collection value**, choose **Export CSV** for a spreadsheet of everything you own and your wishlist. Filters do not limit the export. Each row shows copies by status, costs, saved asking and sale prices, value per copy and the total for that item in the selected currency. A blank price means unknown. In Scan to PC, the iPhone’s **Export CSV** shares the PC’s spreadsheet.

Choose **Export copies** for one spreadsheet row per purchase, including past purchases, individual costs and binder locations.

Choose **Full backup** on the device holding the collection for a restorable `.pocketidol` file with pictures, costs and history. You can also create or restore a backup in Settings. Restoring replaces the collection on that device. Use version 0.9.0 or newer to restore backups from this release. Scan library packs and remembered signatures stay separate. Keep the original packs to move them.

**Daily backups** are off by default. Turn them on in Settings for up to three recent copies on this device. PocketIdol saves changes at most once a day while open. Review the date and contents before restoring. Keep a separate full backup somewhere safe in case you lose the device.

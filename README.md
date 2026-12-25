# Muhammad Ehtasham Azhar

I’m a software engineer in Karachi, Pakistan. I build [Cherry Spot](https://github.com/Ehtasham24/cherrySpot-releases) to move fixes between Git branches and [POS](https://github.com/Ehtasham24/POS) to keep shops selling when the internet goes down.

[LinkedIn](https://www.linkedin.com/in/muhammad-ehtasham-909204126/) · [Email](mailto:muhammad.ehtasham.azhar@gmail.com) · Open to collaboration

## 🍒 [Cherry Spot](https://github.com/Ehtasham24/cherrySpot-releases)

**[45+ releases](https://github.com/Ehtasham24/cherrySpot-releases/releases) · 1,800+ downloads** · `Rust` `Tauri` `TypeScript`

**One fix needs to reach two branches. Only one requires review.**

Find the commits by ticket ID and select both branches in Cherry Spot. The desktop app shows you what will happen on each branch, then cherry-picks the fix onto `staging` and opens a pull request for `live`.

[Download for Windows or Linux](https://github.com/Ehtasham24/cherrySpot-releases/releases/latest) · [Features](https://github.com/Ehtasham24/cherrySpot-releases#features)

![Cherry Spot filtering the POS commit history by author and date, with the selected change visible in the diff](https://raw.githubusercontent.com/Ehtasham24/cherrySpot-releases/f9644d796f3fea318449085b9c83ce16bb3a2bab/assets/screenshots/author-date-filter.png)

*Using Cherry Spot to review [my storage quota fix in POS](https://github.com/Ehtasham24/POS/commit/0ec50b912f4e6d962172bec2865786c31619ca6d).*

## [POS](https://github.com/Ehtasham24/POS) · Offline-first checkout

`Node.js` `PostgreSQL` `React`

**What happens when two offline registers sell the last item?**

Both registers show `0` locally. Syncing those counts would hide the shortage, so I designed each register to send its change in stock. The server records both sales and every register shows `−1` after sync.

[Sync logic](https://github.com/Ehtasham24/POS/blob/6f8abae0d47a50996bdf2785c33ec84225865326/ExpressBackend/Sevices/syncService.js#L234-L257) · [Two-register test](https://github.com/Ehtasham24/POS/blob/6f8abae0d47a50996bdf2785c33ec84225865326/device/scripts/sync-test.js#L134-L141) · [Recovery test](https://github.com/Ehtasham24/POS/blob/6f8abae0d47a50996bdf2785c33ec84225865326/device/scripts/sync-test.js#L162-L170)

## Other projects

- **[PropChain](https://github.com/Ehtasham24/PropChain)** · A real estate prototype where one [Solidity transaction](https://github.com/Ehtasham24/PropChain/blob/62da10abd85b56bfebde69ab732c14a677f75cb8/contracts/RealEstate.sol#L555-L576) pays the seller and updates the ownership history.
- **[MediChain](https://github.com/Ehtasham24/MediChain)** · A medicine supply chain prototype with [contract tests](https://github.com/Ehtasham24/MediChain/blob/c99ab7957bac8b3caaf8b336d32eb3af53a4de16/test/Medisecure.test.js#L63-L110) for orders that exceed available stock.

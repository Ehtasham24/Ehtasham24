<picture>
  <source media="(max-width: 575px)" srcset="./assets/intro-mobile.svg">
  <img width="100%" src="./assets/intro.svg" alt="Muhammad Ehtasham Azhar · Software engineer in Karachi, Pakistan · I build Git tools and offline checkout software.">
</picture>

<p align="center"><a href="https://www.linkedin.com/in/muhammad-ehtasham-909204126/"><b>LinkedIn</b></a> &nbsp; · &nbsp; <a href="mailto:muhammad.ehtasham.azhar@gmail.com"><b>Email</b></a> &nbsp; · &nbsp; Open to collaboration</p>

## What I’ve built

🍒 **[Cherry Spot](https://github.com/Ehtasham24/cherrySpot-releases)** · **1,800+ downloads** · [45+ releases](https://github.com/Ehtasham24/cherrySpot-releases/releases)

A desktop Git client that moves one fix across branches. Select the commits once to cherry-pick them onto `staging` and open a pull request for `live`.

[Windows & Linux ↓](https://github.com/Ehtasham24/cherrySpot-releases/releases/latest) · `Rust` `Tauri` `TypeScript`

| Project | What it does |
| :--- | :--- |
| **[POS](https://github.com/Ehtasham24/POS)** | Syncs offline sales across a shop’s registers. &nbsp; `Node.js` `PostgreSQL` `React` |
| **[PropChain](https://github.com/Ehtasham24/PropChain)** | Records [property transfers](https://github.com/Ehtasham24/PropChain/blob/62da10abd85b56bfebde69ab732c14a677f75cb8/contracts/RealEstate.sol#L555-L576) on Ethereum. &nbsp; `Solidity` `Next.js` `NestJS` |
| **[MediChain](https://github.com/Ehtasham24/MediChain)** | Tracks medicine stock and [distributor orders](https://github.com/Ehtasham24/MediChain/blob/c99ab7957bac8b3caaf8b336d32eb3af53a4de16/test/Medisecure.test.js#L63-L110). &nbsp; `Solidity` `React` |
| **[API starter](https://github.com/Ehtasham24/Express-Boilerplate)** | Adds API versioning and shared error handling. &nbsp; `Express 5` `MongoDB` |

## Inside the checkout system

<details>
<summary><b>What if two offline registers sell the last item?</b></summary>

Both registers show `0`. Syncing those counts would hide the shortage. I made each register send the change in stock, so the server records both sales and all registers show `−1` after sync.

[Sync logic](https://github.com/Ehtasham24/POS/blob/6f8abae0d47a50996bdf2785c33ec84225865326/ExpressBackend/Sevices/syncService.js#L234-L257) · [Two-register test](https://github.com/Ehtasham24/POS/blob/6f8abae0d47a50996bdf2785c33ec84225865326/device/scripts/sync-test.js#L134-L141)

</details>

<details>
<summary><b>Can a sale survive an app crash?</b></summary>

I wrote a test that repeatedly kills the register process mid-sale. After each restart, it checks that every confirmed sale survived and that the stock count still matches what was sold.

[Crash test](https://github.com/Ehtasham24/POS/blob/6f8abae0d47a50996bdf2785c33ec84225865326/device/scripts/power-cut.js) · [Recovery before sync](https://github.com/Ehtasham24/POS/blob/6f8abae0d47a50996bdf2785c33ec84225865326/device/scripts/sync-test.js#L162-L170)

</details>

<details>
<summary><b>How do I keep shops separate in one database?</b></summary>

I created a test shop with deliberately overlapping data. The test makes requests as each shop and checks that neither one can see the other’s records.

[Shop isolation test](https://github.com/Ehtasham24/POS/blob/6f8abae0d47a50996bdf2785c33ec84225865326/ExpressBackend/scripts/verify-shop-isolation.js)

</details>

## One project inside another

Here’s Cherry Spot showing [my storage quota fix in POS](https://github.com/Ehtasham24/POS/commit/0ec50b912f4e6d962172bec2865786c31619ca6d). Filtering by author and date narrows the history to the commits I want to review.

![Cherry Spot showing a POS commit and its diff](https://raw.githubusercontent.com/Ehtasham24/cherrySpot-releases/f9644d796f3fea318449085b9c83ce16bb3a2bab/assets/screenshots/author-date-filter.png)

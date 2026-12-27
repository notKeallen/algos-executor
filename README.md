# Algo trading platform, executor

A small service that a customer runs on their own server. It holds the customer's exchange keys, reads target positions from our platform and places the orders.

Built by **Nemanja Maslaković** (team lead and software architect) and a small team.

**The source code is private.** I am glad to walk you through it on a call: [nemanja-maslakovic.vercel.app](https://nemanja-maslakovic.vercel.app)

**Stack:** Python · Docker · pytest

## What it does

- **Keys never leave the customer.** They sit in an encrypted vault on the customer's server.
- **It trades the difference.** Target positions are compared with the real account, and only the difference is ordered.
- **It survives a restart in the middle of a position.** Every order is written down before it is sent, so a crash never sends the same order twice.
- **Setup in the browser.** Exchanges, shares, limits and licence keys, without a hosting dashboard.
- **No strategy inside.** The package cannot contain strategy code, and the build checks that.

So far it has been tested against simulated exchanges only.

## The rest of the platform

- [Algo trading platform](https://github.com/notKeallen/algoback)
- [Customer portal](https://github.com/notKeallen/algofront)

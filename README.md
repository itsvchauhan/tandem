<p align="center">
  <img src="docs/animations/banner.svg" alt="Transfers from both countries meet in the middle. 60 is paid locally on each side and only 40 crosses the border as USDC." width="100%">
</p>

<p align="center">
  <a href="https://tandem-c0xe.onrender.com/"><b>Try it live</b></a> ·
  <a href="https://www.youtube.com/watch?v=CfVpqylcWQw"><b>Watch the demo</b></a>
</p>

<p align="center"><sub>A prototype on Stellar's test network: no real money moves.</sub></p>

**Tandem makes sending money abroad cheaper.** It finds people sending money in opposite directions, pays each of them from money that is already in the right country, and only sends the difference across the border.

**Top 8 of 60 teams** at the Waterloo Velocity Blockchain Innovation Challenge, built by a team.

## Watch it work

<a href="https://www.youtube.com/watch?v=CfVpqylcWQw"><img src="docs/screenshots/video.jpg" alt="Play the Tandem demo video on YouTube" width="100%"></a>

## The problem

Moving money between countries is fast. Turning cash into digital money and back again is what costs the most, and people sending small amounts often feel it most.

The fee on the Stellar network itself is tiny (a fraction of a cent, and transfers settle in about 5 seconds). The real hurdles are around it: setting up a wallet, then paying to turn cash into digital money and back again.

Our first route is the UAE to the Philippines. About 975,000 Filipinos live in the UAE, which sends about 4.6% of the Philippines' cash remittances ($35.63 billion in total in 2025), or roughly $1.6 billion a year.

Tandem avoids most of that by matching people sending money in opposite directions:

<img src="docs/animations/matching-map.svg" alt="On a world map, a transfer of 100 from the UAE to the Philippines finds an opposite transfer of 60. Each recipient gets 60 from money already in their country, and only 40 crosses the border." width="100%">

## The app

**Send money.** Pick the two countries and an amount. Before you send, the app shows how much can be matched right now, how much would cross the border, and the fees.

<img src="docs/screenshots/send.png" alt="The Send money screen with 45 of 50 dollars matched locally and 5 crossing on Stellar" width="100%">

**Follow your transfer.** The receipt shows each match as it happens and how long is left to find more.

<p align="center"><img src="docs/screenshots/receipt.png" alt="A transfer receipt: 45 dollars matched with two people, 5 still waiting" width="70%"></p>

**See every order.** Live orders shows what is waiting, matched and settled.

<img src="docs/screenshots/live-orders.png" alt="The Live Orders screen with totals and a list of orders" width="100%">

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/my-transfers.png" alt="My transfers, showing where the sent money went" width="100%"><br><sub>My transfers: your own sending and receiving</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/history.png" alt="Transaction history across all country pairs" width="100%"><br><sub>Transaction history: every match across all countries</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/calculator.png" alt="The cost calculator comparing Tandem with other ways to send" width="100%"><br><sub>Calculator: compare the cost with other ways to send</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/demo-tests.png" alt="Four guided demos and random tests" width="100%"><br><sub>Demo & tests: guided demos and random tests</sub></td>
  </tr>
</table>

**Cash out nearby.** After receiving, you can look up places near you to turn digital money into cash.

<sub>Screenshots are from a local run of the app with sandbox accounts and example transfers.</sub>

## How it works

**1. You choose how long you can wait.** A longer wait gives Tandem more time to find someone sending the other way.

<img src="docs/animations/timer.svg" alt="Example: sending 100 right away means all 100 crosses the border. Waiting 30 minutes leaves 30. Waiting an hour leaves only 10." width="100%">

**2. Tandem matches your transfer.** Older transfers go first, and a transfer can be split across several matches.

<img src="docs/animations/matching.svg" alt="A new transfer of 100 is matched with waiting transfers of 40 and 50, oldest first. 90 is paid locally and only 10 crosses the border." width="100%">

**3. Only the leftover crosses the border.** It travels as USDC, a digital dollar, on the Stellar network. A smart contract prevents double payments and keeps settlement records. Nobody needs a crypto wallet.

Matching runs inside a single database transaction, so two transfers can't claim the same money. Both senders need enough in their linked account to cover the whole transfer, and the matched part is taken as soon as it matches. A failed payout on Stellar is retried up to three times, and the contract settles each order only once. Local bank payments are simulated in this prototype, so it doesn't yet handle one of them failing halfway.

**4. Three countries can work together.** If someone in the United States is paying Canada and someone in Canada is paying Kenya, Tandem can turn that into one transfer from the United States to Kenya. That new transfer isn't chained again, so a route has one hop at most.

<img src="docs/animations/three-countries-map.svg" alt="World map: a transfer of 50 from the United States to Canada and one of 50 from Canada to Kenya. The Canadian side is paid inside Canada, so one transfer goes from the United States to Kenya." width="100%">

## What this saves

Matched money skips both conversions and never crosses the border.

```mermaid
flowchart TB
  subgraph before["Without Tandem (per transfer)"]
    direction LR
    A1["Sender X<br/>AED cash"] --> A2["Cash → digital<br/>Fee"] --> A3["Stellar<br/>Cheap, fast"] --> A4["Digital → cash<br/>Fee"] --> A5["Receiver Y<br/>PHP cash"]
  end
  subgraph after["With Tandem (fully matched)"]
    direction LR
    B1["Sender X"] --> B2["Local transfer"] --> B3["Receiver W"]
    C1["Sender Z"] --> C2["Local transfer"] --> C3["Receiver Y"]
  end
  before ~~~ after

  classDef fee fill:#FAECE7,stroke:#993C1D,color:#712B13
  classDef neutral fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  classDef local fill:#E1F5EE,stroke:#0F6E56,color:#085041
  class A2,A4 fee
  class A1,A3,A5,B1,B3,C1,C3 neutral
  class B2,C2 local
```

Two opposite transfers without Tandem cost four conversion fees and two border crossings. With a full match, there are no conversion fees and no border crossing, only local transfer fees.

### Best, middle, and worst case

| Case | What happens |
| --- | --- |
| **Worst case (same as before)** | No matches, which is likely in heavily one-directional corridors. The whole amount crosses the border as USDC and pays both conversion fees. |
| **Middle case (partial savings)** | The matched part is paid with local transfers and skips conversion. Only the remainder crosses the border as USDC, paying conversion fees to anchors (local partners that switch between cash and digital currency) at each end. |
| **Best case (full savings)** | A full match means the international transfer is supported entirely by domestic transfers, with cheaper domestic fees. |

### Savings or speed

You set the timer. A longer wait lets more matches form, so less has to be sent on Stellar. Designing that control was one of the harder parts of the project, along with testing on a live test network.

## What I worked on

- **Transfer matching:** wrote the Python algorithms that route transfers between two and three countries ([`backend/matching.py`](backend/matching.py))
- **Smart contracts:** designed the contract, written for Soroban (Stellar's smart contract platform), that sends the leftover money as crypto ([`soroban/`](soroban))
- **Full stack:** refined the React front end so it sends data to and from the SQL database
- **Testing:** wrote 4 randomized transaction tests and ran them 50 times to check transfers on Stellar's test network

Together, this made a peer-to-peer remittance app that cuts international transfer fees by 5%.

## Quality

579 automated tests cover the server and matching, and 11 more cover the smart contract. Randomized tests also run the matcher on hundreds of random order books. They check that no money is created or lost in any country, and that simple two and three country cases send only the minimum across borders. Everything runs on a test network, so no real money is involved.

## What's next

- **An API** so money transfer operators (MTOs), agencies and apps can add matching to their existing transfers.
- **Partnerships** with banks, fintechs and mobile money providers, so people don't have to change how they send money.
- **Anchor integrations** so linked accounts can switch between cash and digital currency when a transfer is sent.
- **Business transfers** in bulk and in both directions, which also give retail transfers more to match with.

<details>
<summary><b>Business model</b></summary>
<br>

Tandem works best at scale, because more transfers in both directions means more matches. Businesses that send large, frequent batches in both directions of a corridor add volume to both sides. That lets more retail transfers be matched instantly, with no cross-border settlement or FX conversion.

- **Staying funded.** We sell first to MTOs and agencies, as an aggregator and netting layer. They already have customers and licenses, so we skip retail acquisition costs. A small per-transaction or SaaS fee brings in revenue from the first deal, and a few anchor clients can cover our runway.
- **How users benefit.** Lower fees, better exchange rates, and faster transfers, with no crypto wallet required. Every new user, in either direction, improves matching for everyone else.
- **How agencies and anchors benefit.** They cut pre-funding and FX costs and improve their liquidity. They can pass the savings on as cheaper transfers or earn a share of the fees, and they keep their brand and customers. In return, they provide transaction volume, local payout, and compliance coverage.

</details>

## Built with

React, Tailwind CSS, Python, FastAPI, SQLite, and a smart contract written in Rust on Stellar.

<details>
<summary><b>Run it yourself</b></summary>
<br>

You need Python 3, Node.js, Rust and the [Stellar CLI](https://developers.stellar.org/docs/tools/cli).

```bash
npm run setup             # install the Python and front end packages
npm run deploy:contract   # deploy your own testnet contract and save its keys to .env.local
npm run setup:treasury    # create the test account that supplies USDC for payouts
npm run dev               # open http://localhost:3000
```

Keep `.env.local` private and never commit it. After that, `npm test` runs the Python tests and `npm run test:contract` runs the smart contract tests. [docs/TESTING.md](docs/TESTING.md) shows how to check real transfers on testnet.

</details>

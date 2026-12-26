<p align="center">
  <img src="docs/animations/banner.svg" alt="Transfers from both countries meet in the middle. 60 is paid locally on each side and only 40 crosses the border as USDC." width="100%">
</p>

<p align="center">
  <a href="https://tandem-c0xe.onrender.com/"><b>Try it live</b></a> ·
  <a href="https://www.youtube.com/watch?v=CfVpqylcWQw"><b>Watch the demo</b></a>
</p>

<p align="center"><sub>A prototype on Stellar's test network: no real money moves.</sub></p>

**Tandem makes sending money abroad cheaper.** It finds people sending money in opposite directions, pays each of them from money that is already in the right country, and only sends the difference across the border.

**Top 8 of 60 teams** at the Waterloo Velocity Blockchain Innovation Challenge.

## Watch it work

<a href="https://www.youtube.com/watch?v=CfVpqylcWQw"><img src="docs/screenshots/video.jpg" alt="Play the Tandem demo video on YouTube" width="100%"></a>

## The problem

Moving money across a border on the Stellar network takes seconds and costs a fraction of a cent. Turning cash into digital money and back again is what costs the most, and people sending small amounts often feel it most.

Our first route is the UAE to the Philippines, worth roughly $1.6 billion a year (about 4.6% of the Philippines' $35.63 billion in cash remittances in 2025).

<img src="docs/animations/matching-map.svg" alt="On a world map, a transfer of 100 from the UAE to the Philippines finds an opposite transfer of 60. Each recipient gets 60 from money already in their country, and only 40 crosses the border." width="100%">

## The app

**Send money.** Before you send, the app shows how much can be matched right now, how much would cross the border, and the fees.

<img src="docs/screenshots/send.png" alt="The Send money screen with 45 of 50 dollars matched locally and 5 crossing on Stellar" width="100%">

**Follow your transfer.** The receipt shows each match as it happens and how long is left to find more.

<p align="center"><img src="docs/screenshots/receipt.png" alt="A transfer receipt: 45 dollars matched with two people, 5 still waiting" width="70%"></p>

**See every order,** whether it is waiting, matched or settled.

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

<sub>Screenshots are from a local run of the app with sandbox accounts and example transfers.</sub>

## How it works

**1. You choose how long you can wait.** A longer wait finds more matches, so less has to cross the border.

<img src="docs/animations/timer.svg" alt="Example: sending 100 right away means all 100 crosses the border. Waiting 30 minutes leaves 30. Waiting an hour leaves only 10." width="100%">

**2. Tandem matches your transfer.** Older transfers go first, and a transfer can be split across several matches.

<img src="docs/animations/matching.svg" alt="A new transfer of 100 is matched with waiting transfers of 40 and 50, oldest first. 90 is paid locally and only 10 crosses the border." width="100%">

**3. Only the leftover crosses the border.** It travels as USDC, a digital dollar, on the Stellar network. Nobody needs a crypto wallet.

**4. Every transfer is counted once.** Matching runs in a single database transaction, so two transfers can't claim the same money, and the smart contract settles each order only once. Failed Stellar payouts are retried up to three times. Local bank payments are simulated in this prototype, so it doesn't yet handle one of them failing halfway.

**5. Three countries can work together.** If someone in the United States is paying Canada and someone in Canada is paying Kenya, Tandem can turn that into one transfer from the United States to Kenya.

<img src="docs/animations/three-countries-map.svg" alt="World map: a transfer of 50 from the United States to Canada and one of 50 from Canada to Kenya. The Canadian side is paid inside Canada, so one transfer goes from the United States to Kenya." width="100%">

## What this saves

Two opposite transfers normally pay four conversion fees and cross the border twice. Fully matched, they pay only local transfer fees. With a partial match, only the leftover pays for conversion, and with no match the cost is the same as before.

Our team's own estimate is that Tandem cuts international transfer fees by 5%.

## What I worked on

I built the backend, the matching and the integration that makes the app work from end to end. My teammates made the original front end.

- **Matching:** wrote the Python algorithms that route transfers between two and three countries ([`backend/matching.py`](backend/matching.py))
- **Smart contract:** designed the contract that sends the leftover money as crypto, written for Soroban, Stellar's smart contract platform ([`soroban/`](soroban))
- **Integration:** connected the React front end to the server, the SQL database and Stellar's test network
- **Testing:** wrote 4 randomized transaction tests and ran them 50 times on Stellar's test network. Another 579 automated tests cover the server and matching, and 11 cover the contract.

## What's next

- **An API** so money transfer companies and apps can add matching to their existing transfers. They already have the customers and licences, and a small fee per transaction would fund Tandem.
- **Cash partners** so linked accounts can switch between cash and digital currency when a transfer is sent.
- **Business transfers** in bulk and in both directions, which give everyone more to match with.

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

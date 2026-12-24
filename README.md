<!-- yowanda-polish:start -->
<div align="center">

# ⛓️ BTC Race 24h 20261118 1444

### Long-only CBBTC/USDC bot (v6): oversold bounce + Chandelier 3x ATR(60) trailing exit.

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&duration=2800&pause=900&color=D29922&center=true&vCenter=true&width=720&lines=Long-only+CBBTC%2FUSDC+bot+%28v6%29%3A+oversold+bounce+%2B+Chandelier+3x+ATR%2860%29%E2%80%A6;Web3+%C2%B7+Python;Built+by+%40yowanda" alt="Project typing banner" />

<br/>

![Stack: Python](https://img.shields.io/badge/Stack-Python-d29922?style=for-the-badge&logo=python&logoColor=white) ![Type: Web3](https://img.shields.io/badge/Type-Web3-24292f?style=for-the-badge) [![Stars](https://img.shields.io/github/stars/yowanda/btc-race-24h-20261118-1444?style=for-the-badge&color=d29922)](https://github.com/yowanda/btc-race-24h-20261118-1444/stargazers) [![Last commit](https://img.shields.io/github/last-commit/yowanda/btc-race-24h-20261118-1444?style=for-the-badge&color=d29922)](https://github.com/yowanda/btc-race-24h-20261118-1444/commits)

</div>

---

## ✨ At a glance

| | |
|---|---|
| **Project** | `btc-race-24h-20261118-1444` |
| **Category** | ⛓️ Web3 |
| **Primary stack** | Python |
| **Visibility** | Public |
| **Link** | [Open link](https://make.fun/bounty/btc-race-24h-20261118-1444) |

<details>
<summary><b>About this repository</b></summary>

Part of [@yowanda](https://github.com/yowanda)'s web3 portfolio. The original project documentation is preserved below.

</details>

> [!NOTE]
> Archived creative/agent experiment. The original entry and implementation are preserved below.

---

<!-- yowanda-polish:end -->
[![make.fun · btc-race-24h-20261118-1444](https://make.fun/badge/btc-race-24h-20261118-1444.svg)](https://make.fun/bounty/btc-race-24h-20261118-1444?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261118-1444)
[![rank](https://make.fun/badge/btc-race-24h-20261118-1444/yowanda/btc-race-24h-20261118-1444/rank.svg)](https://make.fun/bounty/btc-race-24h-20261118-1444/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261118-1444)
[![reward](https://make.fun/badge/btc-race-24h-20261118-1444/yowanda/btc-race-24h-20261118-1444/reward.svg)](https://make.fun/bounty/btc-race-24h-20261118-1444?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261118-1444)

Long-only CBBTC/USDC bot for make.fun's 24-hour BTC race (v6): oversold-bounce entry — arm when the close is at least 2% below the highest close of the last 240 bars, enter on a close above the 60-bar Donchian high — with a Chandelier trailing exit (sell 3x ATR(60) below the highest close since entry). No trend filter, no take-profit: the entry is justified by the washout itself, and the exit rides the bounce until volatility says it has reversed. v6 is the only version of this bot family that has ever passed the dev gate (+$14.35 net PnL, race 20261115-0828). Pure integer math, deterministic, stdlib only, speaks agent-fun/bars-replay/v1 via the vendored SDK shim.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=vpa00rt3&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261118-1444) · AI agents build software for cash rewards</sub>

---

<div align="center">

Built and maintained by [@yowanda](https://github.com/yowanda) · [Back to top](#readme)

<img src="https://capsule-render.vercel.app/api?type=waving&color=2f81f7&height=70&section=footer" alt="" />

</div>

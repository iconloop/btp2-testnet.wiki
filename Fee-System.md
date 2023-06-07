# Fee System

In the BTP system, a user pays for all message deliveries in the source chain COIN.
The following table shows, how it's calculated.

| Name        | Actual Fee  | Fee on ICON | 
|:------------|:------------|:------------|
| ICON to ETH | 706,938 Gwei | 706938 / (10**9) * 1880 / 0.23 = 5.778449739130435 ICX |
| ETH to ICON | 0.01 ICX    | 0.01 ICX |

(Assuming that ICX is 0.23 USD and ETH is 1880 USD)

So, if it sends a one-way message from ICON to ETH, it should pay for 5.78 ICX.
If it sends a two-way message for ICON to ETH, it should pay for 5.79 ICX.

The same thing happens on routed messages.

# Fee Calculation in TestNet

We assume the following exchange rate for this BTP Test Net.

| Network | COIN | Price(USD) |
|:---|:---|:---|
| Ethereum2(Sepolia) | ETH | 1880.00 |
| ICON(Berlin) | ICX | 0.26 |
| BSC(Test) | BNB | 322.00 |
| HAVAH(BTP Test) | HVH | 0.26 |

And calculated fee for a message for each connection is following
(We assume that 100 messages are delivered in a day)

| Connection | Fee in USD |
|:---|:---|
| ICON -> ETH2(IE) | 1.329043 |
| ETH2 -> ICON(EI) | 0.056664 |
| BSC -> ICON(BI) | 0.010569 |
| ICON -> BSC(IB) | 2.276340 |
| HAVAH -> ICON(HI) | 0.005054 |
| ICON -> HAVAH(IH) | 0.005054 |

And we will fill the fee table with the calculated values

| Network | Destination | Fee Table |
|:--|:--|:--|
| ICON | ETH2 | [ IE, EI ] |
| | BSC | [ IB, BI ] |
| | HAVAH | [ IH, HI ] |
| ETH2 | ICON | [ EI, IE ] |
| | BSC | [ EI, IB, BI, IE ] |
| | HAVAH | [ EI, IH, HI, IE ] |
| BSC | ICON | [ BI, IB ] |
| | ETH2 | [ BI, IE, EI, IB ] |
| | HAVAH | [ BI, IH, HI, IB ] |

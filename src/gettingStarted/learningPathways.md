# Learning pathways

This site has a lot of content, and it isn't all meant to be read in order. This page gives you a route through it based on **where you are now** and **what you want to do**.

Each article has a difficulty tag:

| Tag | Meaning |
|---|---|
| 🟢 **Beginner** | No coding needed, or very light coding |
| 🟡 **Intermediate** | Comfortable with Python or R and pandas |
| 🔴 **Advanced** | Comfortable with Flumine, streaming data, and larger code bases |
| ⚪ **Concept** | Ideas and principles, no code |
| 🕰️ **Legacy** | Older content, kept for reference |

!!! note "Difficulty tags are editorial judgements"
    Tags reflect how each article was framed at the time of review. If you find one is too hard or too easy, let us know at automation@betfair.com.au.

---

## Which pathway is for me?

```mermaid
flowchart TD
    A{What is your goal?}
    A -->|Understand betting on the Exchange| P1[Pathway 1:<br/>Exchange foundations]
    A -->|Connect to the API| P2[Pathway 2:<br/>First API connection]
    A -->|Build and test a model| P3[Pathway 3:<br/>Modelling]
    A -->|Automate betting| P4[Pathway 4:<br/>Automation]
    A -->|Work with historical data| P5[Pathway 5:<br/>Data]
    A -->|Understand market behaviour| P6[Pathway 6:<br/>Market analysis]
    A -->|Look after my decisions| P7[Pathway 7:<br/>Mental game]
```

Pathways 2, 3 and 4 link together, because most people do them in that order. A full beginner to bot journey is mapped at the bottom of this page.

---

## Pathway 1: Exchange foundations

*For anyone new to the Exchange. No code.*

| Step | Article | Level |
|---|---|---|
| 1 | [Getting Started with Betfair](../gettingStarted/betfairHowTo.md) | 🟢 |
| 2 | [Betting Glossary](../gettingStarted/bettingGlossary.md) | 🟢 |
| 3 | [Value and Odds](../gettingStarted/valueAndOdds.md) | 🟢 |
| 4 | [Commission and Charges](../gettingStarted/commission.md) | 🟢 |
| 5 | [Staking Methods and Bankroll Management](../gettingStarted/stakingMethods.md) | 🟡 |
| 6 | [Cashback 2nd Markets](../gettingStarted/2ndPlaceVoid.md) | 🟡 |
| 7 | [Exactas and Quinella](../gettingStarted/exactaQuinella.md) | 🟡 |

**You're ready to move on when** you can explain back versus lay, work out the liability on a lay bet, and say what commission applies to a market.

---

## Pathway 2: First API connection

*For people who want to talk to the Exchange from code.*

| Step | Article | Level |
|---|---|---|
| 1 | [Your first 60 minutes with the Betfair API](../api/firstSixtyMinutes.md) | 🟢 |
| 2 | [API access map: keys, certificates and login](../api/apiAccessMap.md) | 🟢 |
| 3 | [How to access the Betfair API](../api/apiappkey.md) | 🟢 |
| 4 | [Creating certificates with OpenSSL](../api/apiCertificatesOpenSSL.md) | 🟡 |
| 5 | [Understanding the Betfair data model](../api/apiDataModel.md) | 🟡 |
| 6 | [Betfair API Tutorial (Python)](../api/apiPythontutorial.md) or [(R)]../(api/apiRtutorial.md) 🕰️ | 🟡 |
| 7 | [Placing, replacing and cancelling orders](../api/apiPlacingOrders.md) | 🟡 |
| 8 | [Streaming API fundamentals](../api/apiStreamingFundamentals.md) | 🟡 |
| Any time | [Troubleshooting the Betfair API](../api/apiTroubleshooting.md) | 🟢 |
| Any time | [API resources](../api/apiResources.md) | 🟢 |

**You're ready to move on when** you can log in without a browser, fetch prices for a race, and place and cancel a minimum-stake order that doesn't match.

---

## Pathway 3: Modelling

*For people who want to build a prediction model.*

| Step | Article | Level |
|---|---|---|
| 1 | [Introduction to Modelling](../modelling/howToModel.md) | 🟢 |
| 2 | [Pricing Data Sources](../modelling/dataSources.md) | 🟢 |
| 3 | [Cloud vs Local Machines](../modelling/cloudOrLocalMachine.md) | ⚪ |
| 4 | [Golden Rules of Automation](../tutorials/goldenRulesOfAutomation.md) (read for leakage and overfitting) | ⚪ |
| 5 | Pick a sport below | |

### Choose a sport

| Sport | Start here | Then |
|---|---|---|
| **AFL** | [Player Disposal Lines](../modelling/AFLPlayerDisposalsTutorial.md) 🟡 | [Betting Player Disposal Markets](../modelling/AFLPlayerDisposalsFlumine.md) 🔴, [How a Data Scientist Models the Brownlow](../modelling/modellingTheBrownlowMedal.md) ⚪, [Monte Carlo Simulations](../modelling/monteCarloSimulations.md) 🟡 |
| **Greyhounds** | [Greyhound Topaz API (Python)](../modelling/topazTutorial.md) 🔴 | Legacy: [FastTrack](../modelling/fasttrackTutorial.md), [Greyhound Modelling](../modelling/greyhoundModellingPython.md) 🕰️ (deprecated) |
| **Soccer** | [Building a Soccer Bot - Part 1](../modelling/howToBuildASoccerBotPartI.md) 🟡 | [Part 2](../modelling/howToBuildASoccerBotPartII.md) 🔴, [Part 3](../modelling/howToBuildASoccerBotPartIII.md) 🔴 |
| **Tennis** | [How to Model the Australian Open](../modelling/howToModelTheAusOpen.md) 🕰️ ⚪ | [R](../modelling/AusOpenRTutorial.md) or [Python](../modelling/AusOpenPythonTutorial.md) 🕰️ 🟡 |
| **Racing (ratings)** | [Back testing ratings in Python](../tutorials/backtestingRatingsTutorial.md) 🟡 | [Hub Predictions Model](../tutorials/hubPredictionsModel.md) 🟢 |

**You're ready to move on when** you have a model that beats a simple baseline on data it has never seen, and you can explain why.

---

## Pathway 4: Automation

*For people who want a bot placing bets.*

| Step | Article | Level |
|---|---|---|
| 1 | Complete Pathway 2 first | |
| 2 | [Golden Rules of Automation](../tutorials/goldenRulesOfAutomation.md) | ⚪ |
| 3 | [How to Automate - Part 1](../tutorials/How_to_Automate_1.md) | 🟡 |
| 4 | [How to Automate - Part 2](../tutorials/How_to_Automate_2.md) | 🟡 |
| 5 | [How to Automate - Part 3](../tutorials/How_to_Automate_3.md) | 🟡 |
| 6 | [Betting with Excel Files](../tutorials/bettingWithCSVFiles.md) (a gentler alternative to Parts 2 and 3) | 🟡 |
| 7 | [How to Automate - Part 4](../tutorials/How_to_Automate_4.md) | 🔴 |
| 8 | [Flumine Results to CSV Files](../tutorials/resultsLoggingTutorial.md) | 🔴 |
| 9 | [How to Automate - Part 5](../tutorials/How_to_Automate_5.md) (simulation) | 🔴 |
| 10 | [Flumine Simulations](../tutorials/flumineSimulations.md) | 🔴 |
| 11 | [Safeguards: kill switches and exposure limits](../tutorials/productionSafeguards.md) | 🔴 |
| 12 | [Paper trading and a staged go-live plan](../tutorials/paperTradingGoLive.md) | 🔴 |

!!! warning "Don't skip steps 11 and 12"
    They are the difference between a bot that is tested and one that is merely written.

**You're ready to go live when** you have completed the go or no-go checklist in the staged go-live article.

---

## Pathway 5: Data

*For people who want to analyse historical prices.*

| Step | Article | Level |
|---|---|---|
| 1 | [CSV Files](../data/dataListing.md) (quickest way to start) | 🟢 |
| 2 | [Historic Data Site](../data/usingHistoricDataSite.md) | 🟢 |
| 3 | [Pricing Data Sources](../modelling/dataSources.md) | 🟢 |
| 4 | [Making Sense of the Stream Files]../(data/historicStreamFiles.md) | 🟡 |
| 5 | [Processing TAR Files Efficiently](../data/processingTarFiles101.md) | 🟡 |
| 6 | [Converting JSON Stream Data to CSV](../data/jsonToCsvRevisited.md) | 🟡 |

**You're ready to move on when** you can load a day of market data and plot a price over time.

---

## Pathway 6: Market analysis

*For people who want to understand how prices form and move.*

| Step | Article | Level |
|---|---|---|
| 1 | [Value and Odds](../gettingStarted/valueAndOdds.md) | 🟢 |
| 2 | Complete Pathway 5, steps 1 to 4 | |
| 3 | [Understanding Market Formation and Price Movement](../tutorials/analysingAndPredictingMarketMovements.md) | 🔴 |
| 4 | [Understanding BSP and Market Efficiency](../tutorials/analysingAndPredictingBSP.md) | 🔴 |
| 5 | [Automated Betting Angles in Python](../tutorials/automatedBettingAnglesTutorial.md) | 🟡 |

---

## Pathway 7: Mental game

*For anyone who bets. Worth reading **before** you automate.*

Read in order. The series is by Jared Tendler, a mental game coach.

| Step | Article |
|---|---|
| 1 | [Intro](../mentalGame/intro.md) |
| 2 | [The Role of Emotions in Wagering](../mentalGame/roleOfEmotions.md) |
| 3 | [Map Your Emotions](../mentalGame/mapYourEmotions.md) |
| 4 | [Handling Variance](../mentalGame/handlingBadVariance.md) |
| 5 | [Win By Being Great At Losing](../mentalGame/winbyBeingGreatatLosing.md) |
| 6 | [Correcting Your Emotions](../mentalGame/correctingyouremotions.md) |
| 7 | [Responsible Gambling](../mentalGame/responsibleGambling.md) |
| 8 | [Maximize Your Learning with the Inchworm Concept](../mentalGame/InchwormConcept.md) |
| 9 | [The High Cost of High Expectations](../mentalGame/HighExpectations.md) |
| 10 | [Tapping Your Intuition](../mentalGame/TappingYourIntuition.md) |

!!! note "If gambling is causing you harm"
    Support is available. In Australia, Gambling Help Online (1800 858 858) offers free and confidential support, and BetStop is the national self-exclusion register. Betfair also offers account tools such as deposit limits and time-outs.

---

## The full journey: from beginner to live bot

A typical order if you are starting from nothing and want an automated strategy.

```mermaid
flowchart LR
    A[Pathway 1<br/>Exchange foundations] --> B[Pathway 7<br/>Mental game intro]
    B --> C[Pathway 2<br/>First API connection]
    C --> D[Pathway 5<br/>Data basics]
    D --> E[Pathway 3<br/>Modelling]
    E --> F[Pathway 4<br/>Automation]
    F --> G[Staged go-live]
```

| Phase | Typical focus | Rough guide |
|---|---|---|
| Learn the Exchange | Pathway 1 | Days |
| Connect | Pathway 2 | A few days to a couple of weeks |
| Understand data | Pathway 5 | A week or two |
| Build a model | Pathway 3 | Weeks to months |
| Automate and test | Pathway 4 | Weeks to months |
| Staged go-live | Final two articles of Pathway 4 | Weeks, because the stages need real-time data |

These durations are rough guides only. They vary a lot with experience.

---

## Shortcuts for common situations

| If you are... | Start with |
|---|---|
| A punter curious about the Exchange | Pathway 1, then the Mental Game |
| A developer who knows nothing about betting | Pathway 1 first, then Pathway 2 |
| A data scientist who knows nothing about Betfair | [Pricing Data Sources](../modelling/dataSources.md), Pathway 5, then Pathway 2 |
| Experienced in another exchange or market | [Golden Rules of Automation](../tutorials/goldenRulesOfAutomation.md), Pathway 2, then Pathway 4 |
| Taking part in a datathon | [Introduction to Modelling](../modelling/howToModel.md), then the Pathway 3 sport you need |
| Stuck on an API error | [Troubleshooting the Betfair API](../api/apiTroubleshooting.md) |

## Help and community

- Australian customers can email automation@betfair.com.au.
- The community Discord ("betfair quants") is linked from the home page.
- Datathon questions: datathon@betfair.com.au.
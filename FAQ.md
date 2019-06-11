**Q. Is this a replacement for RiskCOM?**

A. Not at all. This is a very lightweight excel add-in which just receives streaming data from your FusionInvest client. All the heavy calculations are still done entirely by the client.

---

**Q. Are you sure it's not the same as RiskCOM? RiskCOM used to crash my Excel!**

A. Yes, I promise it is not RiskCOM. Feel free the look at the source code! [https://github.com/RXDSolutions/FusionLink](https://github.com/RXDSolutions/FusionLink)

---

**Q. Ok, I'm convinced this is not RiskCOM. Will this crash my Excel?**

A. No. I promise it will not crash your Excel, we love Excel possibly more than you do and treat Excel (and your spreadsheets) with the respect it deserves!. 

---

**Q. Will this slow down my Excel?**

A. Not at all. The underlying technology is the RTD functionality that has been in Excel since 2002. See [https://support.microsoft.com/en-gb/help/289150/how-to-set-up-and-use-the-rtd-function-in-excel](https://support.microsoft.com/en-gb/help/289150/how-to-set-up-and-use-the-rtd-function-in-excel). The RTD Excel interface is used widely across the financial industry and in particular on trading desks. It is the exact same technology Bloomberg uses to implement BDP real time streaming.

---

**Q. Will this slow down my FusionInvest client?**

A. This depends. The process of streaming the numbers out of the FusionInvest client takes very little time. In our testing of several thousand data points streaming takes under a second when the client performs a consolidation or calculation.

FusionLink also needs to perform a compute (F9) of all portfolios that are subscribed to in Excel via the [[Get-Portfolio-Value]] or [[Get-Position-Value]] whether or not they are currently displayed on the screen. The impact on your FusionInvest client entirely depends on your portfolios.

There are ways to optimize this using the Automatic Preference computing options. See [[Refresh Options]] for further details.

---

**Q. Can you tell me what FusionLink is in under 5 seconds?**

A. Bloomberg BDP for FusionInvest portfolio data.
# Description

Returns a table array of position ids (MVTIDENT) under the given portfolio (includes positions in all sub portfolios). By default only includes open positions.

# Syntax

GETPOSITIONS(portfolio_id, include_all_positions)

The GETPOSITIONS function has the following arguments

* **portfolio_id** Required. The Id of the portfolio.
* **include_all_positions** Optional. Whether to return all (including closed) positions in the portfolio.

# Example

| Formula  | Result |
| ------------- | ------------- |
| =GETPOSITIONS(12345)  | An array of open position ids (MVTIDENT) |
| =GETPOSITIONS(12345, TRUE)  | An array of open & closed position ids (MVTIDENT) |

# Demo

![Get Positions Demo](images/GetPositionsDemo.gif)
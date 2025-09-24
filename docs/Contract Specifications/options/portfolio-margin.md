---
title: Portfolio Margin
excerpt: ''
deprecated: false
hidden: false
link:
  new_tab: true
  url: >-
    https://docs.google.com/document/d/1Ho-6kpF0e03-i1ApWEtx5aTTujxDUgn17bUNhkRdT0o/edit?usp=sharing
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Aevo’s portfolio margin provides lower margin requirements and increased leverage for traders who maintain a balanced portfolio of hedged positions. It is calculated based on a risk model which evaluates margin based on the aggregated positions of the account instead of on the individual contract level.

I. PORTFOLIO MARGIN CALCULATION

Portfolio margin consists of 2 components: scenario margin and floor margin.

SCENARIO MARGIN represents the core risk of an account’s portfolio by simulating its potential profit and loss under multiple hypothetical market conditions. Aevo evaluates this margin based on 15 scenarios. Each scenario assumes an up/down movement in either the price of the underlying and/or the option volatility. The scenarios are listed below.

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Scenario
      </th>

      <th>
        % of Max. Spot Movement
      </th>

      <th>
        % of Max IV Shift
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        1
      </td>

      <td>
        Up 100%
      </td>

      <td>
        Up 100%
      </td>
    </tr>

    <tr>
      <td>
        2
      </td>

      <td>
        Up 100%
      </td>

      <td>
        Unchanged
      </td>
    </tr>

    <tr>
      <td>
        3
      </td>

      <td>
        Up 100%
      </td>

      <td>
        Down 100%
      </td>
    </tr>

    <tr>
      <td>
        4
      </td>

      <td>
        Up 50%
      </td>

      <td>
        Up 100%
      </td>
    </tr>

    <tr>
      <td>
        5
      </td>

      <td>
        Up 50%
      </td>

      <td>
        Unchanged
      </td>
    </tr>

    <tr>
      <td>
        6
      </td>

      <td>
        Up 50%
      </td>

      <td>
        Down 100%
      </td>
    </tr>

    <tr>
      <td>
        7
      </td>

      <td>
        Unchanged
      </td>

      <td>
        Up 100%
      </td>
    </tr>

    <tr>
      <td>
        8
      </td>

      <td>
        Unchanged
      </td>

      <td>
        Unchanged
      </td>
    </tr>

    <tr>
      <td>
        9
      </td>

      <td>
        Unchanged
      </td>

      <td>
        Down 100%
      </td>
    </tr>

    <tr>
      <td>
        10
      </td>

      <td>
        Down 50%
      </td>

      <td>
        Up 100%
      </td>
    </tr>

    <tr>
      <td>
        11
      </td>

      <td>
        Down 50%
      </td>

      <td>
        Unchanged
      </td>
    </tr>

    <tr>
      <td>
        12
      </td>

      <td>
        Down 50%
      </td>

      <td>
        Down 100%
      </td>
    </tr>

    <tr>
      <td>
        13
      </td>

      <td>
        Down 100%
      </td>

      <td>
        Up 100%
      </td>
    </tr>

    <tr>
      <td>
        14
      </td>

      <td>
        Down 100%
      </td>

      <td>
        Unchanged
      </td>
    </tr>

    <tr>
      <td>
        15
      </td>

      <td>
        Down 100%
      </td>

      <td>
        Down 100%
      </td>
    </tr>
  </tbody>
</Table>

The Max. Spot Movement and Max. Volatility Shift are risk parameters which will be set by Aevo’s team. These parameters will be set to the following numbers during the initial phase for ETH.

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Parameter
      </th>

      <th>
        Max. Move
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Max. Spot Movement Up
      </td>

      <td>
        20%
      </td>
    </tr>

    <tr>
      <td>
        Max. Spot Movement Down
      </td>

      <td>
        20%
      </td>
    </tr>

    <tr>
      <td>
        Max. IV Shift Up
      </td>

      <td>
        50%
      </td>
    </tr>

    <tr>
      <td>
        Max. IV Shift Down
      </td>

      <td>
        25%
      </td>
    </tr>
  </tbody>
</Table>

Spot movements are percent movements where we increase or decrease the current observed spot price by the given magnitude. For example, if spot price currently sits at $1,400, we will run scenarios where spot price increases by 20% to $1,680 and spot price decreases by 20% to $1,120, among other scenarios.

On the other hand, IV shifts are parallel shifts where we add or subtract the current observed IV with the shift magnitude. For example, for an option which has a current IV of 60%, we will run scenarios where the IV for this option shifts up by 50% (the Max. IV Shift Up) to 110% and shifts down by 25% (the Max.IV Shift Down) to 35%. The parameters above will be assessed periodically by Aevo’s team and can be changed in the future. 

**FLOOR MARGIN** ensures a minimum coverage for the account’s portfolio. It’s calculated using the following formula. 

`Floor Margin = Net Short Exposure(Option) * Unit Floor Margin`

The floor margin is equal to the sum of net exposure for a given option strike in the account’s portfolio times the Unit Floor Margin. The Unit Floor Margin is a risk parameter set by Aevo’s team. This parameter will be set to 0.01 ETH. This will be assessed periodically by Aevo’s team and can be changed in the future. To provide a better understanding of how net short exposure is calculated, an example is given below.

#### Example 1.1 (Short Strangle)

Account holds the following positions:\
1x ETH-26AUG22-1500-C Short (IV: 50%, Mark Price: $17.04)\
1x ETH-26AUG22-1100-P Short (IV: 50%, Mark Price: $10.54)

Market condition:\
Current date: 29 July 2022 (Days to Expiry: 1 month)\
Current spot price: $1,300

Portfolio Margin:

Scenario\
Spot Movement %\
IV Shift %\
Call Option P\&L\
Put Option P\&L\
Total P\&L\
1\
+20% (= 100% *20%)\
+50% (= 100%* 50%)\
-$182.79\
-$7.26\
-$190.06\
2\
+20%\
Unchanged\
-$100.42\
$10.20\
-$90.22\
3\
+20%\
-25% (= 100% *-25%)\
-$61.46\
$10.54\
-$50.92\
4\
+10% (= 50%* 20%)\
+50%\
-$111.34\
-$21.24\
-$132.58\
5\
+10%\
Unchanged\
-$33.23\
$8.60\
-$24.64\
6\
+10%\
-25%\
$2.67\
$10.54\
$13.21\
7\
Unchanged\
+50%\
-$56.76\
-$44.75\
-$101.52\
8\
Unchanged\
Unchanged\
$2.31\
$1.38\
$3.69\
9\
Unchanged\
-25%\
$16.71\
$10.32\
$27.04\
10\
-10%\
+50%\
-$19.43\
-$82.54\
-$101.97\
11\
-10%\
Unchanged\
$14.75\
-$23.22\
-$8.47\
12\
-10%\
-25%\
$17.40\
$2.52\
$19.92\
13\
-20%\
+50%\
$2.48\
-$139.71\
-$137.22\
14\
-20%\
Unchanged\
$17.18\
-$83.30\
-$66.12\
15\
-20%\
-25%\
$17.40\
-$58.20\
-$40.80

Scenario Margin =$190.06\
Floor Margin =20.01 ETH = 2(0.01$1,300) =$26\
Maintenance Portfolio Margin = $216.06\
Initial Portfolio Margin = $216.06 1.25 = $270.07

Margin requirement under a regular margin account :\
Maintenance Normal Margin =OptionrkPrice(Option) + 10%Spot) Quantity(Option)] 
= \
\= \[(17.04 + 0.10$1,300)1] +\[(10.04 + 0.10$1,300)1]\
\= $287.08\
Initial Normal Margin = $287.08 1.25 = $358.85

Example 1.2 (Bull Spread)\
Account holds the following positions:\
1x ETH-26AUG22-1500-C Long (IV: 50%, Mark Price: $15.09)\
1x ETH-26AUG22-1700-C Short (IV: 70%, Mark Price: $10.92)

Market condition:\
Current date: 29 July 2022 (Days to Expiry: 1 month)\
Current spot price: $1,300

Portfolio Margin:

Scenario\
Spot Movement %\
IV Shift %\
1500 Call P\&L\
1700 Call P\&L\
Total P\&L\
1\
+20% (= 100% *20%)\
+50% (= 100%* 50%)\
$185.10\
-$141.30\
$43.80\
2\
+20%\
Unchanged\
$102.73\
-$57.08\
$45.65\
3\
+20%\
-25% (= 100% *-25%)\
$63.76\
-$18.57\
$45.20\
4\
+10% (= 50%* 20%)\
+50%\
$113.65\
-$87.66\
$25.99\
5\
+10%\
Unchanged\
$35.54\
-$19.80\
$15.74\
6\
+10%\
-25%\
-$0.36\
$3.61\
$3.24\
7\
Unchanged\
+50%\
$59.07\
-$47.25\
$11.82\
8\
Unchanged\
Unchanged\
$0.00\
$0.00\
$0.00\
9\
Unchanged\
-25%\
-$14.41\
$9.88\
-$4.52\
10\
-10%\
+50%\
$21.74\
-$19.46\
$2.28\
11\
-10%\
Unchanged\
-$12.44\
$8.11\
-$4.33\
12\
-10%\
-25%\
-$15.09\
$10.85\
-$4.24\
13\
-20%\
+50%\
-$0.17\
-$2.55\
-$2.72\
14\
-20%\
Unchanged\
-$14.87\
$10.46\
-$4.42\
15\
-20%\
-25%\
-$15.09\
$10.92\
-$4.17

Scenario Margin =$4.52\
Floor Margin =10.01 ETH = 1(0.01$1,300) =$13\
Maintenance Portfolio Margin = $17.52\
Initial Portfolio Margin = $17.52 1.25 = $21.90

Margin requirement under a regular margin account :\
Maintenance Normal Margin =OptionrkPrice(Option) + 10%Spot) Quantity(Option)] 
= \
\= \[(10.92 + 0.10$1,300)1]\
\= $140.92\
Initial Normal Margin = $140.92 1.25 = $176.15

II. OPEN ORDERS UNDER PORTFOLIO MARGIN

Unlike with a regular margin account, open orders in portfolio margin do not impact the current margin requirements. However, there is a safeguard in place to prevent users’ accounts from being put at risk when their orders are filled. This safeguard is performed by the portfolio manager risk engine whose primary objectives are:

To reject new orders if the initial margin requirement is larger than the current account’s value &\
To cancel existing orders that would instantly result in a maintenance margin breach when filled through real-time monitoring

To evaluate the margin requirement of an order, the risk engine creates an augmented portfolio, a hypothetical portfolio consisting of all of the account’s current position plus the order being assessed. This allows the risk engine to assess the impact of the order onto the portfolio margin in the event it is filled. If the margin requirement of the augmented portfolio exceeds the account’s current value, the order will be rejected or removed. It is important to note that each order is assessed in isolation to other orders. Which means we only assess the individual impact of each order to the portfolio margin, not all of them as a whole.

To illustrate how the above works, we have provided the following examples.

Example 2.1 (New Orders)\
Account currently holds the following positions (these are the same positions as the ones in Example 1.2):\
1x ETH-26AUG22-1500-C Long (IV: 50%, Mark Price: $15.09)\
1x ETH-26AUG22-1700-C Short (IV: 70%, Mark Price: $10.92)

Account’s current balance: $95.83

Market condition:\
Current date: 29 July 2022 (Days to Expiry: 1 month)\
Current spot price: $1,300

Current Portfolio Margin (for detailed calculations, check Example 1.2):\
Scenario Margin =$4.52\
Floor Margin =10.01 ETH = 1(0.01$1,300) =$13\
Maintenance Portfolio Margin = $17.52\
Initial Portfolio Margin = $17.52 1.25 = $21.90

In this example, let’s assume that this particular account is attempting to open a new order with the following specifications:\
1x ETH-30SEP22-1100-P Long (IV: 50%, Mark Price: $60.79)

In this case, the risk engine will create an augmented portfolio with the following positions and evaluate the portfolio margin:\
1x ETH-26AUG22-1500-C Long (IV: 50%, Mark Price: $15.09)\
1x ETH-26AUG22-1700-C Short (IV: 70%, Mark Price: $10.92)\
1x ETH-30SEP22-1100-P Long (IV: 50%, Mark Price: $60.79)

Augmented Portfolio’s Portfolio Margin:

Scenario\
Spot Movement %\
IV Shift %\
1500 26AUG22 Call P\&L\
1700 26AUG22 Call P\&L\
1100 30SEP22 Put P\&L\
Total P\&L\
1\
+20% (= 100% *20%)\
+50% (= 100%* 50%)\
$185.10\
-$141.30\
$30.77\
$74.57\
2\
+20%\
Unchanged\
$102.73\
-$57.08\
-$39.63\
$6.02\
3\
+20%\
-25% (= 100% *-25%)\
$63.76\
-$18.57\
-$57.87\
-$12.67\
4\
+10% (= 50%* 20%)\
+50%\
$113.65\
-$87.66\
$56.00\
$81.99\
5\
+10%\
Unchanged\
$35.54\
-$19.80\
-$24.54\
-$8.80\
6\
+10%\
-25%\
-$0.36\
$3.61\
-$52.29\
-$49.04\
7\
Unchanged\
+50%\
$59.07\
-$47.25\
$88.26\
$100.08\
8\
Unchanged\
Unchanged\
$0.00\
$0.00\
$0.00\
$0.00\
9\
Unchanged\
-25%\
-$14.41\
$9.88\
-$38.14\
-$42.66\
10\
-10%\
+50%\
$21.74\
-$19.46\
$129.30\
$131.58\
11\
-10%\
Unchanged\
-$12.44\
$8.11\
$38.35\
$34.02\
12\
-10%\
-25%\
-$15.09\
$10.85\
-$6.72\
-$10.96\
13\
-20%\
+50%\
-$0.17\
-$2.55\
$181.14\
$178.42\
14\
-20%\
Unchanged\
-$14.87\
$10.46\
$95.19\
$90.77\
15\
-20%\
-25%\
-$15.09\
$10.92\
$52.44\
$48.27

Scenario Margin =$49.50\
Floor Margin =10.01 ETH = 1(0.01$1,300) =$13\
Maintenance Portfolio Margin of the Augmented Portfolio = $62.50\
Initial Portfolio Margin of the Augmented Portfolio = $62.50 1.25 = $78.13

In this case, since the total account’s value ($95.83) is larger than the initial portfolio margin of the augmented portfolio ($78.13), the order will pass the risk engine check.

It is important to note that this process is done for incoming order in isolation. For example, if the account submits another order in addition to the September put (1x ETH-30SEP22-1100-P Long), the augmented portfolio will only include the current’s position (1x ETH-26AUG22-1500-C Long and 1x ETH-26AUG22-1700-C Short) and the new order only. It will not consider other open orders under the account.

Example 2.1 (Cancellation of Existing Orders)\
Account currently holds the following positions (these are the same positions as the ones in Example 1.2):\
1x ETH-26AUG22-1500-C Long (IV: 50%, Mark Price: $15.09)\
1x ETH-26AUG22-1700-C Short (IV: 70%, Mark Price: $10.92)

Account’s current balance: $95.83

Current market condition:\
Current date: 29 July 2022 (Days to Expiry: 1 month)\
Current spot price: $1,300

Current Portfolio Margin (for detailed calculations, check Example 1.2):\
Scenario Margin =$4.52\
Floor Margin =10.01 ETH = 1(0.01$1,300) =$13\
Maintenance Portfolio Margin = $17.52

Account’s current open order:\
1x ETH-30SEP22-1100-P Long (IV: 50%, Mark Price: $60.79)

In this example, let’s assume that market conditions changed such that:\
the IV of the ETH-26AUG22-1700-C shifts to 120%\
the IV of the ETH-30SEP22-1100-P shifts to 150%

The risk engine will create the following augmented portfolio:\
1x ETH-26AUG22-1500-C Long (IV: 50%, Mark Price: $15.09)\
1x ETH-26AUG22-1700-C Short (IV: 120%, Mark Price: $58.17)\
1x ETH-30SEP22-1100-P Long (IV: 150%, Mark Price: $203.70)

Augmented Portfolio’s Portfolio Margin:

Scenario\
Spot Movement %\
IV Shift %\
1500 26AUG22 Call P\&L\
1700 26AUG22 Call P\&L\
1100 30SEP22 Put P\&L\
Total P\&L\
1\
+20% (= 100% *20%)\
+50% (= 100%* 50%)\
$185.10\
-$180.15\
$29.61\
$34.56\
2\
+20%\
Unchanged\
$102.73\
-$94.05\
-$60.68\
-$51.99\
3\
+20%\
-25% (= 100% *-25%)\
$63.76\
-$51.40\
-$103.83\
-$91.46\
4\
+10% (= 50%* 20%)\
+50%\
$113.65\
-$117.12\
$57.75\
$54.28\
5\
+10%\
Unchanged\
$35.54\
-$40.40\
-$33.24\
-$38.10\
6\
+10%\
-25%\
-$0.36\
-$4.50\
-$78.09\
-$82.95\
7\
Unchanged\
+50%\
$59.07\
-$64.00\
$90.26\
$85.33\
8\
Unchanged\
Unchanged\
$0.00\
$0.00\
$0.00\
$0.00\
9\
Unchanged\
-25%\
-$14.41\
$26.95\
-$45.56\
-$33.01\
10\
-10%\
+50%\
$21.74\
-$21.26\
$127.94\
$128.41\
11\
-10%\
Unchanged\
-$12.44\
$27.79\
$40.29\
$55.65\
12\
-10%\
-25%\
-$15.09\
$45.23\
-$4.57\
$25.58\
13\
-20%\
+50%\
-$0.17\
$11.05\
$171.79\
$182.66\
14\
-20%\
Unchanged\
-$14.87\
$44.71\
$89.10\
$118.94\
15\
-20%\
-25%\
-$15.09\
$54.00\
$46.76\
$85.67

Scenario Margin =$91.56\
Floor Margin =10.01 ETH = 1(0.01$1,300) =$13\
Maintenance Portfolio Margin of the Augmented Portfolio = $104.64

In this case, since the total account’s value ($95.83) is smaller than the maintenance portfolio margin of the augmented portfolio ($104.64), the order will be removed by the risk engine.

Similar to how new orders are handled, the risk engine also evaluates each open order in isolation.

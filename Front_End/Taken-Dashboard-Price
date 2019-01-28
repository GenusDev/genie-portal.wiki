Design:

<img src="https://github.com/GenusDev/genusdev-assets/blob/master/Product_ui_mockups_design/tokenDashboard/tokenDashboardPrice-all.png" alt="mockup" style="width:180px; display: inline-block; margin-left:4px; float:right "/>



The main graph demonstrates the performance of the investment over time as a function of the token price, shares in circulation, total market cap and earnings. The price is the key line, the circle itself is the earnings made to date, with the shadow thickness of the line ideally being the earnings over time. The market cap is the height of the bar, and the width is the number of shares. This makes visual sense because the market cap is price times the quantity of shares. The clearing price feed won’t be dynamic until secondary markets are active. For now it will need to be updated at regular intervals based on valuations proposed or earnings made to date. We could potentially build the price as a function of the price of ether used for the transfers on the blockchain, by doing chain analysis. As of now the algorithm for setting the price will be as follows:



                        $$Earnings2Date + dcf(projectedCashFlows) * \#ofShares$$



The price will be a function of earnings made to date + future cash flows, discounted by a reasonable factor, all divided by the number of shares outstanding. This will need to be a calculation that is updated as earnings growth is reported and as new tokens and projects are issued. Even when secondary markets are active, it will be wise to offer a suggested price.



 𐤳 Getting the dashboard to work with real inputted data
as of now the data is using fake data, and will need to be switched out with real data



Data Toggle: The token dashboard will change when logged in by highlighting the specific performance of the user’s interest stake. The user can alternate between the user and overall stake interface settings.
When logged out, the graph will display the total account data across all users


<img src="https://github.com/GenusDev/genusdev-assets/blob/master/Product_ui_mockups_design/tokenDashboard/tokenDashboardPrice-user.png" alt="mockup" style="width:180px; display: inline-block; margin-left:4px; float:right "/>
<img src="https://github.com/GenusDev/genusdev-assets/blob/master/Product_ui_mockups_design/tokenDashboard/tokenDashboardPrice-user2.png" alt="mockup" style="width:180px; display: inline-block; margin-left:4px; float:right "/>









NB: For now the portal will only utilize one central developer token. In the future different developers will be able to create and trade their own developer-specific token.



𐤳 Future Implementations:
For now the ‘logged out’ data will be example ‘totalDate’ in the util file. In the future, we will have to add all users’ data from the blockchain.
All data (price, earnings, balance, tokens) is pulled from the ‘token_data_util.js’ file until we implement user data from the blockchain.
Add transition of 'all' to 'user' (the point where the user started their investment)



𐤳 Bugs:
The ‘this’ in ‘d3.mouse(this)’ becomes bound to the class TokenGraph, causing it to break. We need to find a way to either change the binding of this for the ‘rect’ or change the binding of ‘this.x.’
Fixed: Assigned the rect overlay to a this variable and added in place of the previous d3.mouse(this).

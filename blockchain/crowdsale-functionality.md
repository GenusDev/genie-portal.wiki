

# PitchProject
Each issuance will track pitched projects in an event.

Hash structure created with each project pitched. A hash is created both for voting for and against  (two hashes). That is saved onChain to be references for voting purposes later. We the eth-sig util for signing hashes. See Voting section for more details.

https://medium.com/zastrin/how-to-save-your-ethereum-dapp-users-from-paying-gas-for-transactions-abd72f15e14d



[ ] Business Plan a requirement (100$)
Business Plan required for each proposal
Every site proposal adds 6 months to the refundable timeline


* takes in name, cap required, valuation, lat, lng
* Token distribution
  - the developer should receive the amount of tokens proportional to the cap required
  - the contract should receive the amount of tokens proportional to the valuation - cap required
* totalValuation should increase by the valuation of the project
* doomsday shouldbe extended by 90 days
* length of project addresses should increment by one
* project with the last address in the array should have all the correct attributes

# buyTokensAndVote
* takes in projectVotedForId in addition to msg.sender and msg.value
* should revert if the project corresponding to the passed projectId is not open
* investor list length should increase by one when its not already on the list. otherwise, it should stay the same.


# ActivateProject
* Projects pitched without a capital requirement are deployed and activated immediately upon mount. The tokens associated with these projects are given to the developer, who may distribute them as they choose fit.
* On each vote, projects are compared and the project with the most votes is identified. When that project has reached its capital requirement, it activates.


# Buying/Creating Tokens
* Initial issuance Token / Primary market distribution
* Tokens are created as they are purchased
* There is no set limit to the number of tokens available.
* The limit to how many are purchasable for any one project is set by the funding goal.
* transfer of equity
* allow for vesting - create way of distributing tokens
* approvals will trigger in the designated time period (6 months), only the wallet owner can confirm approvals
* create two vested or not status
* if not vested, no payments will be sent, approvals will trigger at the designated time period. If approvals not confirmed in first month, tokens are revoked.

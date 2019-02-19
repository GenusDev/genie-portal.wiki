* Goes through stages
1) A product is activated
2) a certain number of inactive tokens are converted into a pending status. BAsed on teh valuation of the project that was activated. To activate pending tokens, you have to pass in an address for each investor into a function that activates pending tokens they own. In order to find the number of pending tokens they have, they do so by taking the difference how many inactive tokens they have relative to the total inactive tokens. Take that percentage or ratio, and you apply it to the total pending tokens for everyone. 

(bug)
If you increase the number of inactive tokens before you activate their pending tokens,. it will find the wrong ratio, because the ratio we want has to be the ratio at the time that those tokens became pending. What was happening was that we were pitching more projects, which was giving more inactive tokens to the developer without first activating their pending tokens. It was trying to subtract away too many tokens from the pending activations, (going under zero) and thus reverting. 

Activate tokens for a specific address 
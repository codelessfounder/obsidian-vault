
Mid will be illegal as of Jan 2026 
Disco is unfinished, but I created some cool table games
Offering a B2B discount service to merchants is illegal because it constitutes gambling 
Creating a shopify widget to offer discounts through games is a viable option, but has been done before. 

Hypedrop makes a tonne of money through shit games and 
Lotteries for small, niche products that people actually can relate to (Cost of living) is still a good idea 
The two currency model still works overseas 
Being able to give people discounts on things by playing games they're buying is still a good idea 


Trends

everyone uses AI now. its not new. 
Australia is tightening its gambling statute for the first time in 25 years 
Prediction markets are very much accepted 



A site where two people play a game against each other to win money off the other person to get a discount on the item they're buying. 


 What I'm interested in:

users playing games for the chance to win discounts on items they're buying 
Users playing against other users in zero sum games to win "discounts" on items off of each other
Offering a B2B service that lets merchants offer trade promotions to their customers. Merchant inventory will be the consideration for entry into the trade promotion. 


restraints/conditions:
1. Location agnostic (AU/US/Europe not an issue)
2. Standalone webapp preferred
3. Ideally not classified as an online casino that needs casino licences, but not opposed - would just need to budget for costs etc. Ideally fall into trade promotion or prediction market regulation. 

-> 

product:
- B2B service for merchants 
- Pooled trade promotion
- Gamified checkout (b2b conversion and retention SaaS - "gamified promotional discounting with automated AMOE & permit compliance")
- a lightweight **checkout modal/redirect** using payment authorization holds (authorizing the full cart amount, running the discount game, and capturing only the discounted final amount).
- prize pool value and entry dates will be capped (max prize pool in aus without licence is 3000 in ACT, 5000 in SA and 10000 in NSW)
- Users checkout with Disco to be entered into a prize draw to get their basket for free. Users can enter as many times as they like by doing more checkouts.
	- there can be many winners in one draw. For example, if the prize pool is $1000 but the merchant AOV is $100, then there can be 10 winners selected at a certain time. 
	- merchants can have prize pools over the course of the night, when they know they'll have X number orders to cover the prize pool. 
	- Disco handles the reveal that occurs when the user enters at checkout.
	- the more the user purchases, the more they can win back. E.g. if a user has a $200 
	- basket, their win will be $200, versus if they only ordered $100 of items. 
	- Disco will handle reveal for the customers 
	- The more entries, the more boxes to reveal. 


User flow:
1. customer adds $100 hoodie to their checkout 
2. customer enters their shipping details and payment method
3. customer clicks branded Disco widget "Play to Pay: 1 in 6 Chance of getting this item for free"
4. Disco triggers a payment gateway (likely Stripe) authorisation hold for $100 on the customer's card. 
5. Customer is redirected to the Disco Modal
6. Customer is prompted to open a Disco mystery box to reveal their outcome
7. Customer sees the outcome of the trade promotion 
	1. Customer loses. Stripe captures $100/ Standard receipt for $100 hoodie. Order sent to fulfilment
	2. Customer wins. Stripe voids the the $100 authorisation. Customer is not charged. Order sent to fulfilment. Receipt shows $100 item + $100 promotional prize discount. Prize pool UI drops from 10 to 9. 


Conditions:
1. Games must not mimic casino style games. In SA, instant win/break-open games may be illegal
2. Refunds privileges are still retained by the customer under ACL (for faulty goods, not change of mind)
	1. T&Cs should state that if an item entered into a trade promotion is returned for a change-of-mind refund, the promotional entry is voided (preventing people from buying 6 hoodies, winning 1 free, and returning the other 5 for cash)




revenue model:
1. SaaS
	1. tier one: small brands running campaigns under the permit threshold
	2. tier two: multi-SKU campaigns, A/B odds testing
	3. tier three: ???
2. Performance based (%)
	1. 1.5-2.5% of GMV (see ShopXR business model)
	2. NB: frame this fee as *software usage fee*, NOT a "cut of the prize pool"
3. Flat fee (for merchants whose prize pools exceed state permit thresholds)
	1. service to cover gov filing fees, lodge trade promotion permits, manager official redraws for unclaimed prizes, maintain statutory



---
competitors:

https://shopxr.org/
https://www.komo.tech/
https://gleam.io/?via=2718623&gad_source=1&gad_campaignid=24451222253&gbraid=0AAAABDRRyLCdDRuLiOwuwr-GdmUFul0ZO&gclid=Cj0KCQiArNTYBhCTARIsAFDons-Y_5wUqZ0C3LMbCY9NZkAxHwKsq34jDcqTXw3u4IDjF203LKdCUxcaAuH-EALw_wcB
https://www.viralsweep.com/
https://www.shortstack.com/


---

moat:

1. Disco is the automated legal & permit engine for promotional commerce 
2. Disco's network of hundreds of merchants allow pooling of promotional inventory and ad spend
3. Disco improves checkout conversion by matching win odds and payment methods to each shopper, handling debit cards, buy now pay later, and fraud checks without hurting store margins. Over time, its network learns which buyers need an incentive and blocks serial returners, beating basic discount codes and simple spin-to-win apps so stores stay on the platform.




https://www.reddit.com/r/cheapflights/comments/1t3bcgg/is_there_an_aiwebsite_that_takes_in/



---

subject line 
PS line (enter space enter space) if you are interested, would love to see how this works. 

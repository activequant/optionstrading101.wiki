 # Get option chain 
1. Underlying needs to be defined -> contract definition
2. Get option chain for that underlying

![](https://raw.githubusercontent.com/activequant/optionstrading101/main/images/image001.png)

3. Data will come back like this
![](https://raw.githubusercontent.com/activequant/optionstrading101/main/images/image002.png)

# Request market data snapshots 

4. Then request market data for underlying
5. Then construct contracts and for every contract, request market data.

![](https://raw.githubusercontent.com/activequant/optionstrading101/main/images/image004.jpg)

 # Process further in infra. 

6. Per incoming snapshot - send out a quote ..
7. Another component listens on the quote channel.
8. For every incoming quote, it checks if it's for an option instrument. If so, it checks if it has an underlying price. If so, it calculates greeks and Implied Vol.
9. Publishes full option data as a new container into some kafka channel
10. Vue.js frontend listens on kafka channel 
11. Need a recorder for this option data …
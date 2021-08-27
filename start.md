 # Get option chain 
* Underlying needs to be defined -> contract definition -> need to pick instrument. 
* Get option chain for that underlying

![](https://raw.githubusercontent.com/activequant/optionstrading101/main/images/image001.png)

* Data will come back like this
![](https://raw.githubusercontent.com/activequant/optionstrading101/main/images/image002.png)

* For every incoming definition, create instrument in DB (check if not there already) and also store underlying ID 

# Request market data snapshots 

* Then request market data for underlying instrument, so we have a ref point
* Then construct contracts for expiries and strikes and for every contract, request market data, ensure to set snapshot to True, so we don't have a feed but only a single snapshot.

![](https://raw.githubusercontent.com/activequant/optionstrading101/main/images/image004.jpg)

 # Process further in infra. 

* Per incoming snapshot - send out a quote ..
* Another component listens on the quote channel.
* For every incoming quote, it checks if it's for an option instrument. If so, it checks if it has an underlying price. If so, it calculates greeks and Implied Vol.
* Publishes full option data as a new container into some kafka channel
* Vue.js frontend listens on kafka channel 
* Need a recorder for this option data …
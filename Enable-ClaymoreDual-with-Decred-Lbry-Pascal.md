You can pass in the extra launch parameters and it will enable dual mining with the second algorithm of your choice: 
  - **-dual=Decred**
  - **-dual=Lbry**
  - **-dual=Pascal**

**But please do keep in mind** that there will be an additional 3rd party Claymore developer fee that is 2.0% and not 1.0% as it would be if you would not be using dual mode (mining only DaggerHashimoto). Also NHM will not show any stats regarding the second algorithm/coin, you will need to click **Check my stats online!** and there you will see what is the second algorithm stats. Also the estimated profit will differ since the second algorithm isn't taken into account.

**From ClaymoreDual v9.0 and up**

-dcri Decred/Siacoin/Lbry/Pascal intensity, or Ethereum fine-tuning value in ETH ASM mode. Default value is 30, you can adjust this value to get the best Decred/Siacoin/Lbry mining speed without reducing Ethereum mining speed.
You can also specify values for every card, for example "-dcri 30,100,50".
You can change the intensity in runtime with "+" and "-" keys and check current statistics with "s" key.
For example, by default (-dcri 30) 390 card shows 29MH/s for Ethereum and 440MH/s for Decred. Setting -dcri 70 causes 24MH/s for Ethereum and 850MH/s for Decred.
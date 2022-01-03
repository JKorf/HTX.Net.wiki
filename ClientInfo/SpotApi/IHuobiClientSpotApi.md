*[generated documentation]*  
`HuobiClient > SpotApi `  
*Spot API endpoints*
  
***
*Get the ISpotClient for this client. This is a common interface which allows for some basic operations without knowing any details of the exchange.*  
**ISpotClient ComonSpotClient { get; }**  
***
*Endpoints related to account settings, info or actions*  
**[IHuobiClientSpotApiAccount](https://github.com/JKorf/Huobi.Net/wiki/IHuobiClientSpotApiAccount) Account { get; }**  
***
*Endpoints related to retrieving market and system data*  
**[IHuobiClientSpotApiExchangeData](https://github.com/JKorf/Huobi.Net/wiki/IHuobiClientSpotApiExchangeData) ExchangeData { get; }**  
***
*Endpoints related to orders and trades*  
**[IHuobiClientSpotApiTrading](https://github.com/JKorf/Huobi.Net/wiki/IHuobiClientSpotApiTrading) Trading { get; }**  

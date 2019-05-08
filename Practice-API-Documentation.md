# Practice-API Documentation

Practice-Api has following functionalities fetching real-time Forex data, fetching latest economic event, login and sign up.

## Foreign Exchange Rates

Practice-Api provides a simple REST API with real-time exchange rates for 168 world currencies, delivering currency pairs in universally usable JSON format. Users may access real-time exchange rates using the Practice-API's t-equipments endpoint.Base currency is USD.
Exchange rate data is refreshed every 60 minutes in this version.
### Example API Request:
http://api.dev.arkenstone.ml/t-equipments
### Example API Response:
{
        "USDAUD": 1.278342,
        "USDEUR": 1.278342,
        "USDGBP": 0.908019,
        "USDPLN": 3.731504 ...
    }
## RealTime Single Foreign Exchange Rate
This endpoint returns the realtime exchange rate for any pair of digital currency (e.g., Bitcoin) or physical currency (e.g., USD) at the moment.
### Parameters
Parameters distinguished by "-" sign and first symbol is from_currency and the second symbol is to_currency parameter.
Parameters shall be given as their forex codes.
- **Required** _from_currency_ : The currency you would like to get the exchange rate for. It can either be a physical currency or digital/crypto currency.
- **Required** _to_currency_ : The destination currency for the exchange rate. It can either be a physical currency or digital/crypto currency. 
### Example API Request:
http://api.dev.arkenstone.ml/t-equipments/USD-BTC
### Example API Response:
{"rate":"USD/BTC","value":"0.00017213"}
### Supported Currency List
A full list of supported currencies can be accessed through the [link](https://github.com/bounswe/bounswe2019group4/wiki/Supported-Currency-List)

## Events

Practice-Api provides a simple REST API by delivering economic events as array in universally usable JSON format. Users may access latest events using the Practice-API's events/list endpoint.

### Example API Request:
http://api.dev.arkenstone.ml/events/list
### Example API Response:
[
       {"date":"2019-05-05T04:15:00",<br>
"country":"Egypt",<br> "eventName":"Emirates NBD PMI", <br>"signifanceLevel":1,<br>"actual":"50.8",<br>"previous":"49.9",<br>"forecast":""}
    ]

## Sign-Up

Practise-Api provides their users to register to our system. 

- **Required** _name_ : Name of user.
- **Required** _surname_ : Surname of user.
- **Required** _email_ : The email for registration, must be unique.
- **Required** _password_ : The password for security.
- **Required** _location_ : The location that you in.

### Example API Request:
**POST** to http://api.dev.arkenstone.ml/auth/signup<br>
<br>
Request.body {<br>
    **name**: 'ExampleName',<br>
    **surname**: 'ExampleSurname',<br>
    **email**: 'example@test.com',<br>
    **password**: 'examplepassword',<br>
    **location**: 'ExampleLocation',<br>
    **isTrader**: false<br>
}

### Example API Response:

{<br>
    **name**: 'ExampleName',<br>
    **surname**: 'ExampleSurname',<br>
    **email**: 'example@test.com',<br>
    **location**: 'ExampleLocation',<br>
    **isTrader**: false<br>
}

## Login

Practise-Api provides their users to login to our system. 

- **Required** _email_ : The registered email.
- **Required** _password_ : The registered password.

### Example API Request:
**POST** to http://api.dev.arkenstone.ml/auth/login<br>
<br>
Request.body {<br>
    **email**: 'example@test.com',<br>
    **password**: 'examplepassword',<br>
}<br>

### Example API Response:
{<br>
    **name**: 'ExampleName',<br>
    **surname**: 'ExampleSurname',<br>
    **email**: 'example@test.com',<br>
    **location**: 'ExampleLocation',<br>
    **isTrader**: false<br>
}

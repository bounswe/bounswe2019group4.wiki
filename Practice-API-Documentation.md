# Practice-API Documentation

Practice-Api has three functionalities fetching real-time Forex data , fetching latest economic events and Login/Sign up.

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
- **Required from_currency** : The currency you would like to get the exchange rate for. It can either be a physical currency or digital/crypto currency.
- **Required to_currency** : The destination currency for the exchange rate. It can either be a physical currency or digital/crypto currency. 
### Example API Request:
http://api.dev.arkenstone.ml/t-equipments/USD-BTC
### Example API Response:
{"rate":"USD/BTC","value":"0.00017213"}
## Supported Currency List
Code	|Name|
--|--|
AED|	United Arab Emirates Dirham
AFN|	Afghan Afghani
ALL|	Albanian Lek
AMD|	Armenian Dram
ANG|	Netherlands Antillean Guilder
AOA|	Angolan Kwanza
ARS|	Argentine Peso
AUD|	Australian Dollar
AWG|	Aruban Florin
AZN|	Azerbaijani Manat
BAM	|Bosnia-Herzegovina Convertible Mark
BBD	|Barbadian Dollar
BDT|	Bangladeshi Taka
BGN|	Bulgarian Lev
BHD|	Bahraini Dinar
BIF|	Burundian Franc
BMD|	Bermudan Dollar
BND|	Brunei Dollar
BOB|	Bolivian Boliviano
BRL|	Brazilian Real
BSD|	Bahamian Dollar
BTC|	Bitcoin
BTN|	Bhutanese Ngultrum
BWP|	Botswanan Pula
BYR|	Belarusian Ruble
BZD|	Belize Dollar
CAD|	Canadian Dollar
CDF|	Congolese Franc
CHF|	Swiss Franc
CLF|	Chilean Unit of Account (UF)
CLP|	Chilean Peso
CNY|	Chinese Yuan
COP|	Colombian Peso
CRC|	Costa Rican Colón
CUC|	Cuban Convertible Peso
CUP|	Cuban Peso
CVE|	Cape Verdean Escudo
CZK|	Czech Republic Koruna
DJF|	Djiboutian Franc
DKK|	Danish Krone
DOP|	Dominican Peso
DZD|	Algerian Dinar
EGP|	Egyptian Pound
ERN|	Eritrean Nakfa
ETB|	Ethiopian Birr
EUR|	Euro
FJD|	Fijian Dollar
FKP|	Falkland Islands Pound
GBP|	British Pound Sterling
GEL|	Georgian Lari
GGP|	Guernsey Pound
GHS|	Ghanaian Cedi
GIP|	Gibraltar Pound
GMD|	Gambian Dalasi
GNF|	Guinean Franc
GTQ|	Guatemalan Quetzal
GYD|	Guyanaese Dollar
HKD|	Hong Kong Dollar
HNL|	Honduran Lempira
HRK|	Croatian Kuna
HTG|	Haitian Gourde
HUF|	Hungarian Forint
IDR|	Indonesian Rupiah
ILS|	Israeli New Sheqel
IMP|	Manx pound
INR|	Indian Rupee
IQD|	Iraqi Dinar
IRR|	Iranian Rial
ISK|	Icelandic Króna
JEP|	Jersey Pound
JMD|	Jamaican Dollar
JOD|	Jordanian Dinar
JPY|	Japanese Yen
KES|	Kenyan Shilling
KGS|	Kyrgystani Som
KHR|	Cambodian Riel
KMF|	Comorian Franc
KPW|	North Korean Won
KRW|	South Korean Won
KWD|	Kuwaiti Dinar
KYD|	Cayman Islands Dollar
KZT|	Kazakhstani Tenge
LAK|	Laotian Kip
LBP|	Lebanese Pound
LKR|	Sri Lankan Rupee
LRD|	Liberian Dollar
LSL|	Lesotho Loti
LTL|	Lithuanian Litas
LVL|	Latvian Lats
LYD|	Libyan Dinar
MAD|	Moroccan Dirham
MDL|	Moldovan Leu
MGA|	Malagasy Ariary
MKD|	Macedonian Denar
MMK|	Myanma Kyat
MNT|	Mongolian Tugrik
MOP|	Macanese Pataca
MRO|	Mauritanian Ouguiya
MUR|	Mauritian Rupee
MVR|	Maldivian Rufiyaa
MWK|	Malawian Kwacha
MXN|	Mexican Peso
MYR|	Malaysian Ringgit
MZN|	Mozambican Metical
NAD|	Namibian Dollar
NGN|	Nigerian Naira
NIO|	Nicaraguan Córdoba
NOK|	Norwegian Krone
NPR|	Nepalese Rupee
NZD|	New Zealand Dollar
OMR|	Omani Rial
PAB|	Panamanian Balboa
PEN|	Peruvian Nuevo Sol
PGK|	Papua New Guinean Kina
PHP|	Philippine Peso
PKR|	Pakistani Rupee
PLN|	Polish Zloty
PYG|	Paraguayan Guarani
QAR|	Qatari Rial
RON|	Romanian Leu
RSD|	Serbian Dinar
RUB|	Russian Ruble
RWF|	Rwandan Franc
SAR|	Saudi Riyal
SBD|	Solomon Islands Dollar
SCR|	Seychellois Rupee
SDG|	Sudanese Pound
SEK|	Swedish Krona
SGD|	Singapore Dollar
SHP|	Saint Helena Pound
SLL|	Sierra Leonean Leone
SOS|	Somali Shilling
SRD|	Surinamese Dollar
STD|	São Tomé and Príncipe Dobra
SVC|	Salvadoran Colón
SYP|	Syrian Pound
SZL|	Swazi Lilangeni
THB|	Thai Baht
TJS|	Tajikistani Somoni
TMT|	Turkmenistani Manat
TND|	Tunisian Dinar
TOP|	Tongan Paʻanga
TRY|	Turkish Lira
TTD|	Trinidad and Tobago Dollar
TWD|	New Taiwan Dollar
TZS|	Tanzanian Shilling
UAH|	Ukrainian Hryvnia
UGX|	Ugandan Shilling
USD|	United States Dollar
UYU|	Uruguayan Peso
UZS|	Uzbekistan Som
VEF|	Venezuelan Bolívar Fuerte
VND|	Vietnamese Dong
VUV|	Vanuatu Vatu
WST|	Samoan Tala
XAF|	CFA Franc BEAC
XAG|	Silver (troy ounce)
XAU|	Gold (troy ounce)
XCD|	East Caribbean Dollar
XDR|	Special Drawing Rights
XOF|	CFA Franc BCEAO
XPF|	CFP Franc
YER|	Yemeni Rial
ZAR|	South African Rand
ZMW|	Zambian Kwacha
ZWL|	Zimbabwean Dollar

## Events

Practice-Api provides a simple REST API by delivering economic events as array in universally usable JSON format. Users may access latest events using the Practice-API's events/list endpoint.

### Example API Request:
http://api.dev.arkenstone.ml/events/list
### Example API Response:
[
       {"date":"2019-05-05T04:15:00",<br>
"country":"Egypt",<br> "eventName":"Emirates NBD PMI", <br>"signifanceLevel":1,<br>"actual":"50.8",<br>"previous":"49.9",<br>"forecast":""}
    ]

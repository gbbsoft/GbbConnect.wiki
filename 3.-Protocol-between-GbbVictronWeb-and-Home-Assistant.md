
##  Mqtt

GbbVictronWeb uses Mqtt protocol to receive orders from Home Assistant.

Order are send on <PlantId>/serverrequest. In Payload there is Json with data.

Response is return on <PlantId>/serverresponse. In Payload there is Json with data.

## Home Assistant (HA)

HA should:
* Connect to Mqtt with 
* Address: gbbconnect-mqtt.gbbsoft.pl
* Port: 8883
* User: Plant Id 
* Password: HA Token (not PLant Token!)
* UseTTL: true
* IgnoreCertificateChainErrors: true,
* Send orders to <PlantId>/serverrequest
* Listen for answers on <PlantId>/serverresponse

## Response with error

For every request there can be response with error:

{ Operation: “xxx”, Status: “ERROR”, ErrDesc: “<any description of error>”}

|Key | Type | Value|
|---|---|---|
|Operation | String | operation from request|
|Status | String | “ERROR”|
|ErrDesc | String | Any description of error for user.|

## Operation BatteryForecast_GetChartData

### Request from HA:

{ Operation: “BatteryForecast_GetChartData”}

|Key | Type | Value|
|---|---|---|
|Operation | String | “GetSOC”|

### Response from GbbConect

{ Operation: “BatteryForecast_GetChartData”, Status: “OK”, records: [ {Hour: 7, StartBattery_Perc: 13.5, ...}, ...]}

|Key | | Type | Value|
|---|---|---|---|
|Operation | | String | “GetSOC”|
|Status | | String | “OK”|
|records | | Table | |
| | Day | date |
| | Hour | Integer 0-23|
| | StartBattery_Perc | decimal |
| | StartBattery_kWh | decimal |
| | PVForecast_Perc | decimal, optional |
| | PVForecast_kWh | decimal, optional |
| | Loads_Perc | decimal, optional |
| | Loads_kWh | decimal, optional |
| | GridCharge_Perc | decimal, optional |
| | GridCharge_kWh | decimal, optional |
| | Discharge_Perc | decimal, optional |
| | Discharge_kWh | decimal, optional |
| | EndBattery_Perc | decimal |
| | EndBattery_kWh | decimal |
| | Profit_Amount | decimal, optional |
| | FromGrid_kWh | decimal, optional |
| | Purchase_Price | decimal, optional |
| | Purchase_Amount | decimal, optional |
| | ToGrid_kWh | decimal, optional |
| | Sale_Price | decimal, optional |
| | Sale_Amount | decimal, optional |
| | Consumption_kWh | decimal, optional |
| | Consumption_Price | decimal, optional |
| | Consumption_Amount | decimal, optional |


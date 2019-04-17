


#### URL
```GET /api/weather_predictions/day_weather```

#### REQUIRED PARAMETERS

|**Name**|**Value**|**Description**|
|-------|-------|-------|
|day |Integer| Número del día|

#### EXAMPLE

##### REQUEST
```/api/weather_predictions/day_weather?day=8 ```


##### RESPONSE
```json
{
  "status": "ok",
  "day": "8",
  "weather": "rainy"
}
```
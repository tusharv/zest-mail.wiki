# Weather Stack

[WeatherStack](https://weatherstack.com/) provides real-time & historical world weather data through API.

## Plan
Currently using free plan that provides 1000/m free calls, real-time weather information for location.

## API Documentation
API Documentation is available at https://weatherstack.com/documentation

## Sample call
**Call :** http://api.weatherstack.com/current?access_key=<<YOUR_ACCESS_KEY>>&query=Mumbai,%20India

**Response :**

```json
{
    "request": {
        "type": "City",
        "query": "Mumbai, India",
        "language": "en",
        "unit": "m"
    },
    "location": {
        "name": "Mumbai",
        "country": "India",
        "region": "Maharashtra",
        "lat": "18.975",
        "lon": "72.826",
        "timezone_id": "Asia/Kolkata",
        "localtime": "2020-10-12 22:18",
        "localtime_epoch": 1602541080,
        "utc_offset": "5.50"
    },
    "current": {
        "observation_time": "04:48 PM",
        "temperature": 30,
        "weather_code": 143,
        "weather_icons": [
            "https://assets.weatherstack.com/images/wsymbols01_png_64/wsymbol_0006_mist.png"
        ],
        "weather_descriptions": [
            "Haze"
        ],
        "wind_speed": 6,
        "wind_degree": 150,
        "wind_dir": "SSE",
        "pressure": 1003,
        "precip": 0,
        "humidity": 84,
        "cloudcover": 50,
        "feelslike": 35,
        "uv_index": 1,
        "visibility": 3,
        "is_day": "no"
    }
}
```

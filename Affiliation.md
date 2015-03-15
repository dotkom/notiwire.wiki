# Affiliation

### /api/affiliation/<affiliation>

#### Meeting

|Key|Value|Notes|Always shown|
|---|-----|-----|------------|


#### Servant

|Key|Value|Notes|Always shown|
|---|-----|-----|------------|

#### Coffee

|Key|Value|Notes|Always shown|
|---|-----|-----|------------|
|pots|int|Number of coffee pots brewed today|Yes|
|date|ISO 8601 datetime|Date of last brewed pot. Null if none|Yes|

#### Status

|Key|Value|Notes|Always shown|
|---|-----|-----|------------|
|status|true/false|Open or not|Yes|
|updated|ISO 8601 datetime|Last status update. Null if none|Yes|
Example: 

    {
        "meeting": {
            "message": "Ledig resten av dagen",
            "free": true,
            "meetings": [
                {
                    "summary": "appKom",
                    "start": {
                        "date": "2015-03-16T17:00:00.000Z",
                        "pretty": "18:00"
                    },
                    "end": {
                        "date": "2015-03-16T23:00:00.000Z",
                        "pretty": "00:00"
                    },
                    "pretty": "18:00-00:00",
                    "message": "18 - 24: appKom"
                }
            ]
        },
        "servant": {
            "responsible": true,
            "message": "Kjøkkenansvarlige: Kristine, Kristoffer, Lars G., Lars M.F.",
            "servants": [
                {
                    "summary": "Kjøkkenansvarlige: Kristine, Kristoffer, Lars G., Lars M.F.",
                    "start": {
                        "date": "2015-03-15T23:00:00.000Z",
                        "pretty": "00:00"
                    },
                    "end": {
                        "date": "2015-03-23T22:59:59.059Z",
                        "pretty": "Mandag"
                    },
                    "pretty": "00:00-Mandag"
                }
            ]
        },
        "coffee": {
            "date": null,
            "pots": 0
        },
        "status": {
            "status": null,
            "updated": null
        }
    }
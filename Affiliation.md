# Affiliation

### /api/affiliation/\<affiliation\>

**Note**: if an error happens then only the error message will be shown for that section.

***

#### Meeting

|Key|Value|Notes|Always shown*|
|---|-----|-----|------------|
|message|string|Current status.|Yes|
|free|boolean|No ongoing meeting|Yes|
|meetings|dict|See calendar dictionary|No|


#### Servant

|Key|Value|Notes|Always shown|
|---|-----|-----|------------|
|responsible|boolean|Any currently responsible servants|Yes|
|message|string|Servant name|Yes|
|servants|calendar dict|See calendar dictionary|No|


#### Coffee

|Key|Value|Notes|Always shown|
|---|-----|-----|------------|
|pots|int|Number of coffee pots brewed today|Yes|
|date|ISO 8601 datetime|Date of last brewed pot. `null` if none|Yes|

#### Status

|Key|Value|Notes|Always shown|
|---|-----|-----|------------|
|status|boolean|Open or not|Yes|
|updated|ISO 8601 datetime|Last status update. `null` if none|Yes|


***


##### Calendar dictionary

|Key|Value|Notes|Always shown|
|---|-----|-----|------------|
|summary|string|Summary taken from Google Calendar|Yes|
|start|dict|See date dictionary|Yes|
|start|dict|See date dictionary|Yes|
|pretty|string|`pretty` from start and end with a hyphen between|Yes|
|message|string|Pretty and summary together|Yes|

##### Date dictionary
|Key|Value|Notes|Always shown|
|---|-----|-----|------------|
|date|ISO 8601 datetime||Yes|
|pretty|string|Prettified version of the date|Yes|


***


### Example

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
            "message": "Christian Duvholt",
            "servants": [
                {
                    "summary": "Christian Duvholt",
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
            "date": "2015-03-15T23:18:51.558Z",
            "pots": 2
        },
        "status": {
            "status": true,
            "updated": "2015-03-15T23:18:41.233Z"
        }
    }

Missing some info:

    {
        "meeting": {
            "message": "Ledig resten av dagen",
            "free": true
        },
        "servant": {
            "responsible": false,
            "message": "Ingen ansvarlige nå"
        },    "servant": {
        "coffee": {
            "date": null,
            "pots": 0
        },
        "status": {
            "status": null,
            "updated": null
        }
    }



Error:

    {
        "meeting": {
            "message": "Ledig resten av dagen",
            "free": true
        },
        "servant": {
            "responsible": false,
            "message": "Ingen ansvarlige nå"
        },
        "coffee": {
            "error": "Manglende støtte"
        },
        "status": {
            "error": "Manglende støtte"
        }
    }
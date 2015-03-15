# Affiliation

### /api/affiliation/<affiliation>

Example: 

    {
        "meeting": {
            "message": "Ledig resten av dagen",
            "free": true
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
### POST /api/chronos/sync
Synchronizes the following data:
* New policy information
* Passed time
* Scores (risks, rankings)
* Future prediction

Chronos is the main game engine which governs gameplay-related communications between the server and the client.
#### Request

##### Sample

```javascript
{
  'date': 'YYYY-MM-DD',
  'newCosts': 10000,
  'predict': false,
  'policy': [
    {
      'plen': 1
      'p'
    }
  ]
}
```

#### Response

##### Sample

```javascript
{ 
  'date': 'YYYY-MM-DD' 
  'history': [ 
    { 
      'date': '2014-01-20', 
      'events': [ 
        { 
        'incdt_id': 5, 
        'cost': 2000 
        }
      ] 
    }, 
    { 
      'date': '2014-01-21', 
      events: [] 
    } 
  ], 
  'prophecy': [ 
    { 
      'date': '2014-02-05', 
       events: [ 
        { 
          'incdt_id': 1, 
          'cost': 7000000 
        }, 
        { 
          'incdt_id': 4, 
          'cost' 5000 
        }
      ] 
    },
    { 
      'date': '2014-02-07', 
      'events': [
        { 
          'incdt_id': 8, 
          'cost' 1000 
        }
      ] 
    } 
  ] 
}
```
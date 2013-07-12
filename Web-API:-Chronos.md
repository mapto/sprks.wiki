### POST /api/chronos/sync
Synchronizes the following data:
* Upload
  * Elapsed time
  * Interventions (on event trigger only)
  * Policy changes (on monthly syncs only)
* Download
  * Risks
  * Rankings
  * Prophesies

Chronos is the mechanism which governs gameplay-related communications between the server and the client. While its primary responsibility is to keep the client and server in sync, because all user inputs (interventions and policy changes) will result in new prophesy, such related communications will also piggyback on the same communication channel/API. See the [spec](/mapto/sprks/wiki/Chronos) for details.

#### Request
* initPolicy tells the server to dump the user's policies to the client to populate the client. In other words, setting this to true tells server to send a policy back.
* silentMode suppresses the 'calendar' attribute in the response.

##### Sample

```javascript
{
  'date': '2014-02-01',
  'newCosts': 10000,
  'silentMode': false,
  'initPolicy': true,
  'policyUpdate': [
    {
      'employee': ['executives', 'road'],
      'location': ['office', 'home'],
      'device': ['phone', 'desktop'],
      'policyDelta': {
       'pwpolicy': {'plen': 12, 'pdict': true},
      'passfaces': {},
       'biometric': {'bdata': 2}
      }
    },
    {
      'employee': ['office_worker', 'road_worker'],
      'location': ['office', 'public'],
      'device': ['desktop', 'laptop'],
      'policyDelta': {
       'pwpolicy': {'plen': 8
        'psets': 3},
       'passfaces': {'pdata':1},
       'biometric': {}
      }
    }],
  'intervention': [
    {
      'incidentId': 2,
      'action': 1
    },
    {
      'incidentId': 5,
      'action': 3
    }
}
```

#### Response

##### Sample

```javascript
{ 
  'date': 'YYYY-MM-DD',
  'policyAccept': true,
  'interventionAccept': true,
  'calendar': [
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
      'events': []
    },
    {
      'date': '2014-02-05',
       'events': [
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
  ],
  'policy': [
    {
      'employee': ['executives', 'road'],
      'location': ['office', 'home'],
      'device': ['phone', 'desktop'],
      'plen': 8,
      'psets': 2,
      'pdict': 0,
      'phist': 1,
      'prenew': 1,
      'pattempts': 0,
      'precovery': 1
    },
    {
      'employee': 'executive',
      'location': 'home',
      'device': 'mobile',
      ...
    },
    ...27 combinations of employee, location, device...
  }
}
```

```javascript
{
  'success': False,
  'messages': ['Unauthorized']
}
```
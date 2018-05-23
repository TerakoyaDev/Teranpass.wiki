## JSON scheme

```typescript
type Event = {
  "eventId": "string" // <- これがなかった (いやそうじゃない)
  "body" : "string",
  "date" : "string",
  "eventId" : "string",
  "location" : "string",
  "participants" : User[],
  "sponsor" : User, 
  "title" : "string"
}

type User = {
　　　　"joinEventList": Event[] // <- こうかな？
  "displayName" : "string",
  "email" : "string",
  "photoURL" : "string",
  "uid" : "string"
}

{
  "events" : {
    "eventId" : Event[] // <- Array
  },
  "users" : {
    "uid" : User,
    "uid" : User   // <- Arrayではない
  }
}
```

***ちょっと雑すぎたので以下の記述は忘れてください***

## JSON scheme

```typescript
type Event = {
  "body" : "string",
  "date" : "string",
  "eventId" : "string",
  "location" : "string",
  "participants" : User[],
  "sponsor" : User, 
  "title" : "string"
}

type User = {
  "displayName" : "string",
  "email" : "string",
  "photoURL" : "string",
  "uid" : "string"
}

{
  "events" : {
    "year" : {
      "month" : {
        "date" : {
          "eventId" : Event[] // <- Array
        }
      }
    }
  },
  "userHasEvents" : {
    "uid" : Event[], // <- Array
  },
  "users" : {
    "uid" : User,
    "uid" : User   // <- Arrayではない
  }
}
```

## DBへのアクセス

jsだと以下のような感じ

```typescript
// 参照取得
const ref = firebaseDb.ref(`/events/2018/5/25`)

ref.push({a: 1}) // events/2018/5/25/<hashkey>/a/1　という形でDBに入る

// 値取得
const val = (await firebaseDb.ref(`events`).once('value')).val();
```

## 実際に入っていたデータ

テストしたい場合は，各自のfirebase realtime databaseに以下のJSONをインポートするといいかも

テストだけなら [json-server](https://github.com/typicode/json-server)で良さそう

```json
{
  "events" : {
    "2018" : {
      "5" : {
        "25" : {
          "-LCyECD6MSLQxLfaksOS" : {
            "body" : "新",
            "date" : "2018/5/25 1:0",
            "eventId" : "-LCyECD6MSLQxLfaksOS",
            "location" : "新",
            "participants" : [ {
              "displayName" : "mitubaEX",
              "email" : "mitubaex@gmail.com",
              "photoURL" : "https://firebasestorage.googleapis.com/v0/b/teranpass.appspot.com/o/fRRFhcZhe5eZhtlKEUClnD58zcs1%2FC%3A%5Cfakepath%5Cmituba_huke.png?alt=media&token=cd9ccdbf-17db-4687-891a-369b148e065c",
              "uid" : "fRRFhcZhe5eZhtlKEUClnD58zcs1"
            }, {
              "displayName" : "other",
              "email" : "nakamurajun69@gmail.com",
              "photoURL" : "https://firebasestorage.googleapis.com/v0/b/teranpass.appspot.com/o/account-circle.png?alt=media&token=2c34cb44-a79e-4315-9f26-f868dfc0c550",
              "uid" : "tnGL76bFWFPqcx1J9fP9ZBQDww43"
            } ],
            "sponsor" : {
              "displayName" : "mitubaEX",
              "email" : "mitubaex@gmail.com",
              "photoURL" : "https://firebasestorage.googleapis.com/v0/b/teranpass.appspot.com/o/fRRFhcZhe5eZhtlKEUClnD58zcs1%2FC%3A%5Cfakepath%5Cmituba_huke.png?alt=media&token=cd9ccdbf-17db-4687-891a-369b148e065c",
              "uid" : "fRRFhcZhe5eZhtlKEUClnD58zcs1"
            },
            "title" : "新イベント"
          }
        }
      }
    }
  },
  "userHasEvents" : {
    "fRRFhcZhe5eZhtlKEUClnD58zcs1" : [ {
      "body" : "新",
      "date" : "2018/5/25 1:0",
      "eventId" : "-LCyECD6MSLQxLfaksOS",
      "location" : "新",
      "participants" : [ {
        "displayName" : "mitubaEX",
        "email" : "mitubaex@gmail.com",
        "photoURL" : "https://firebasestorage.googleapis.com/v0/b/teranpass.appspot.com/o/fRRFhcZhe5eZhtlKEUClnD58zcs1%2FC%3A%5Cfakepath%5Cmituba_huke.png?alt=media&token=cd9ccdbf-17db-4687-891a-369b148e065c",
        "uid" : "fRRFhcZhe5eZhtlKEUClnD58zcs1"
      } ],
      "sponsor" : {
        "displayName" : "mitubaEX",
        "email" : "mitubaex@gmail.com",
        "photoURL" : "https://firebasestorage.googleapis.com/v0/b/teranpass.appspot.com/o/fRRFhcZhe5eZhtlKEUClnD58zcs1%2FC%3A%5Cfakepath%5Cmituba_huke.png?alt=media&token=cd9ccdbf-17db-4687-891a-369b148e065c",
        "uid" : "fRRFhcZhe5eZhtlKEUClnD58zcs1"
      },
      "title" : "新イベント"
    } ],
    "tnGL76bFWFPqcx1J9fP9ZBQDww43" : [ {
      "body" : "新",
      "date" : "2018/5/25 1:0",
      "eventId" : "-LCyECD6MSLQxLfaksOS",
      "location" : "新",
      "participants" : [ {
        "displayName" : "mitubaEX",
        "email" : "mitubaex@gmail.com",
        "photoURL" : "https://firebasestorage.googleapis.com/v0/b/teranpass.appspot.com/o/fRRFhcZhe5eZhtlKEUClnD58zcs1%2FC%3A%5Cfakepath%5Cmituba_huke.png?alt=media&token=cd9ccdbf-17db-4687-891a-369b148e065c",
        "uid" : "fRRFhcZhe5eZhtlKEUClnD58zcs1"
      } ],
      "sponsor" : {
        "displayName" : "mitubaEX",
        "email" : "mitubaex@gmail.com",
        "photoURL" : "https://firebasestorage.googleapis.com/v0/b/teranpass.appspot.com/o/fRRFhcZhe5eZhtlKEUClnD58zcs1%2FC%3A%5Cfakepath%5Cmituba_huke.png?alt=media&token=cd9ccdbf-17db-4687-891a-369b148e065c",
        "uid" : "fRRFhcZhe5eZhtlKEUClnD58zcs1"
      },
      "title" : "新イベント"
    } ]
  },
  "users" : {
    "fRRFhcZhe5eZhtlKEUClnD58zcs1" : {
      "displayName" : "mitubaEX",
      "email" : "mitubaex@gmail.com",
      "photoURL" : "https://firebasestorage.googleapis.com/v0/b/teranpass.appspot.com/o/fRRFhcZhe5eZhtlKEUClnD58zcs1%2FC%3A%5Cfakepath%5Cmituba_huke.png?alt=media&token=cd9ccdbf-17db-4687-891a-369b148e065c",
      "uid" : "fRRFhcZhe5eZhtlKEUClnD58zcs1"
    },
    "tnGL76bFWFPqcx1J9fP9ZBQDww43" : {
      "displayName" : "other",
      "email" : "nakamurajun69@gmail.com",
      "photoURL" : "https://firebasestorage.googleapis.com/v0/b/teranpass.appspot.com/o/account-circle.png?alt=media&token=2c34cb44-a79e-4315-9f26-f868dfc0c550",
      "uid" : "tnGL76bFWFPqcx1J9fP9ZBQDww43"
    }
  }
}

```
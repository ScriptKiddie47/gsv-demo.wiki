#### 1 : showMeData/{TableName} - Fetches Table data , post 'showMeData' can be closely treated as a SQL query  [ SQL Injections are free 🤣  ]
`GET : http://localhost:8080/showMeData/SampleDataSet1_TBL`
```
[
    {
        "Item": "PENCIL",
        "UnitCost": "1.99",
        "Total": "189.05",
        "Region": "EAST",
        "Rep": "JONES",
        "Units": "95",
        "OrderDate": "44202"
    },
    {
        "Item": "PENCIL",
        "UnitCost": "4.99",
        "Total": "179.64000000000001",
        "Region": "CENTRAL",
        "Rep": "JARDINE",
        "Units": "36",
        "OrderDate": "44236"
    },
    {
        "Item": "PENCIL",
        "UnitCost": "2.99",
        "Total": "167.44",
        "Region": "WEST",
        "Rep": "SORVINO",
        "Units": "56",
        "OrderDate": "44270"
    }
]
```

#### 2 : getTablesMetaData - Fetches all table metadata

`GET : http://localhost:8080/getTablesMetaData`

```
[
    {
        "0": "SampleDataSet1_TBL",
        "1": "OrderDate",
        "2": "Region",
        "3": "Rep",
        "4": "Item",
        "5": "Units",
        "6": "UnitCost",
        "7": "Total"
    }
]
```
Two databases works in this project:
### 1. Room Database:
To store items with it's ordered counts.
> The Room persistence library provides an abstraction layer over SQLite to allow for more robust database access while harnessing the full power of SQLite.
> The library helps you create a cache of your app's data on a device that's running your app. This cache, which serves as your app's single source of truth, allows users to view a consistent copy of key information within your app, regardless of whether users have an internet connection.

The table structure of this database:

| #  |  Column name | Type   | Description |
| -- |  ----------- | ------ | ----------- |
| 1  |  id          | int    | The primary key(autoGenerate) of the table|
| 2  |  title       | String | Title of the item |
| 3  |  description | String | The description of the item |
| 4  |  count       | int    | Initialized with value of 0, when the user add item to cart it's been 1, then if he increased the count of the same item then this count will be incremented |
| 5  |  price       | double | The price of the item |
| 6  |  image       | int    | The image resource form drawables foulder |



### 2. Firebase Realtime Database:
To send the order to the sails manager, move the order to be in-process (make the bill and ship), then to delivery man,
after that to change the order state to be delivered when the user receive the item.  
> Store and sync data with our NoSQL cloud database. Data is synced across all clients in realtime, and remains available when your app goes offline.
> The Firebase Realtime Database is a cloud-hosted database. Data is stored as JSON and synchronized in realtime to every connected client. When you build cross-platform apps with our iOS, Android, and JavaScript SDKs, all of your clients share one Realtime Database instance and automatically receive updates with the newest data.




```
{
  "admin" : "+9647501234567", // admin of restorant application
  "orders" : { // orders node
    "auto_generated_order_id" : { // every time user send order, it will get a uniq id
      "location" : "Zakho", // user location enterd for this order
      "auto_generated_order_id" : "-Lckx_Uh31o2_vjB10h4", // same order id
      "orders" : { // items orderd in this order
        "item name or Id" : count,
        "another item name or Id" : count,
        }
    }
  },
  "users" : {
    "user_id" : {
      "orders" : {
        "auto_generated_order_id" : {
          "location" : "Zakho", // user location enterd for this order
          "auto_generated_order_id" : "-Lckx_Uh31o2_vjB10h4", // same order id
          "orders" : { // items orderd in this order
            "item name or Id" : count,
            "another item name or Id" : count,
            }
        }
      }
    }
  }
}
```


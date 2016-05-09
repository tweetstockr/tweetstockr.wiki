**GET stocks**
----
  Return a JSON with the current Stocks (aka Trending Topcis) and historical data. This is updated about once every minute.

* **URL**

  /stocks

* **Method:**

  `GET`

* **Success Response:**

    **Code:** 200 <br />
    **Content:** 
  ```javascript
  {
    "stocks": [
      { "name":"#MayThe4thBeWithYou",
        "price":9,
        "history":[
          { "price":9, "created_at":"2016-05-07T06:43:55.339Z" },
          { "price":2,"created_at":"2016-05-07T06:25:54.974Z" },
          { "price":7,"created_at":"2016-05-07T06:49:55.449Z" },
          { "price":3,"created_at":"2016-05-07T06:31:55.066Z" },
          { "price":4,"created_at":"2016-05-07T06:55:55.655Z" },
          { "price":8,"created_at":"2016-05-07T06:37:55.179Z" },
          { "price":4,"created_at":"2016-05-07T07:13:56.306Z" },
          { "price":4,"created_at":"2016-05-07T07:01:55.916Z" },
          { "price":10,"created_at":"2016-05-07T07:25:56.597Z" },
          { "price":3,"created_at":"2016-05-07T07:07:56.087Z "}
        ]
      },
      { ... }
    ]
  },
  ```

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/stocks",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
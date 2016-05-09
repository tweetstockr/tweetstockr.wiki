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
  [
    {
      "name":"The Great Christmas Tournament",
      "dateStart":"2015-12-24T00:00:00.000Z",
      "dateEnd":"2015-12-25T00:00:00.000Z",
      "available":false,
      "processed":true,
      "rewards":[
        { "tokens":100, "place":1 },
        { "tokens":50, "place":2 },
        { "tokens":20, "place":3 }
      ],
      "players":[
        { 
          "points":3029,
          "user": {
            "username":"raphaelgmelo",
            "name":"Raphael Melo",
            "tokens":50,
            "profile_image":"http://pbs.twimg.com/profile_images/1331178133/image.jpg",
            "profile_image_normal":"http://pbs.twimg.com/profile_images/1331178133/image_normal.jpg"
          }
        }
      ]
    }
  ]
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
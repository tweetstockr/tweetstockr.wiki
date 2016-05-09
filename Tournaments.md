**GET tournaments**
----
  Returns a JSON array with all the tournaments.

* **URL**

  /tournaments

* **Method:**

  `GET`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
  ```javascript
  [
    {
      "dateStart":"2016-04-27T03:00:00.000Z",
      "rewards":[
        { "tokens":100, "place":1 },
        { "tokens":50, "place":2 },
        { "tokens":20, "place":3 }
      ],
      "dateEnd":"2016-04-27T23:00:00.000Z",
      "name":"the test",
      "available":false,
      "processed":true,
      "players":[
        { "user": {
            "username":"raphaelgmelo",
            "name":"Raphael Melo",
            "tokens":0,
            "profile_image":"http://pbs.twimg.com/profile_images/1331178133/image.jpg",
            "profile_image_normal":"http://pbs.twimg.com/profile_images/1331178133/image_normal.jpg"
          },
          "points":-2
        }
      ]
    }
  ]
  ```

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/tournaments",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
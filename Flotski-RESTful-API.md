
# Login Service
* **URL**

  /login/

* **Methods**
  <details><summary>`POST` login</summary>
  <p>
   
  Request example
  ```json
     {
      "username": "user",
      "password": "pass"
      }

  ```
  Response examples
  * `200`
  * `403`
  ```json
      {
          "code": 403,
          "message": "ACCESS_FORBIDDEN"
      }
  ```
  </p>
  </details>

# Login Service
* **URL**

  /login/

* **Methods**
  * `POST` login
  
  Request example
  ```json
     {
      "username": "user",
      "password": "pass"
      }

  ```
  Response examples
  * `200`
  * `403`
  ```json
      {
          "code": 403,
          "message": "ACCESS_FORBIDDEN"
      }
  ```
 
 # Logout Service
 * **URL**
 
   /login/
 
 * **Methods**
   * `POST` login
   
   Request example
   ```json
      {
       "username": "user",
       "password": "pass"
       }
 
   ```
   Response examples
   * `200`
   * `403`
   ```json
       {
           "code": 403,
           "message": "ACCESS_FORBIDDEN"
       }
   ```
   
# User service
* **URL**
   
   /users/:id

* **Method**
   * `GET`
   Get specified user info
       
       Response examples:
       * `200`
       ```json
         {
             "id": "user_id",
             "username": "user",
             "description": "user description"
         }
        ```
        * `404` - user not found
        ```json
        {
           "code": 404,
           "message": "USER_NOT_FOUND"
        }
        ```
        * `503` - Internal server error
        ```json
        {
            "code": 503,
            "message": "INTERNAL_SERVER_ERROR"
        }
        ```
   * `POST`
   Create new user
       
       Request example (application/json):

           ```json
           {
               "username": "user",
               "password": "pass",
               "description": "?????"
           }
           ```
       
       Response examples:

       * `201` - created  
           ```json
           {
               "username": "user",
               "description": "???"
           }
           ```
       * `409` - user already exist
           ```json
           {
                "code": 409,
                "message": "USER_EXIST"
           }
           ```
       * `400` Bad request
           ```json
           {
               "code": 400,
               "message": "JSON_PARSE_ERROR"
           }
           ```
       * `503` Server error
           ```json
           {
               "code": 503,
               "message": "INTERNAL_SERVER_ERROR"    
           }
           ```
   * `PUT`
       Update existing user by id
   
       Request example (application/json):
       ```json
              {
                  "username": "user",
                  "description": "description"
              }
        ```

       Response examples:

       * `200` - user updated
           ```json
               {
                   "id": "user_id",
                   "username": "user",
                   "description": "user_description"
               }
            ```
       * `404` - user not found
           ```json
               {
                   "code": 404,
                   "message": "USER_NOT_FOUND"
               }
           ```
       * `503` - Internal Server Error
           ```json
               {
                   "code": 503,
                   "message": "INTERNAL_SERVER_ERROR"
               }
           ```
   * `DELETE`
   Delete existing user 

# Room service
* **URL**
   
   /rooms/:id

* **Method**
   * `GET`
   Return specified room info
   * `POST`
   Create new room ????
   * `PUT`
   Update existing room
   * `DELETE`
   Delete existing room ??? 


# Booking service
* **URL**
   
   /book/:id

* **Method**
   * `GET`
   Return specified booking info
   * `POST`
   Create new booking
   * `PUT`
   Update existing booking
   * `DELETE`
   Delete existing booking

# Guest service
* **URL**
   
   /guest/:id

* **Method**
   * `GET`
   Return specified guest info
   * `POST`
   Create new guest
   * `PUT`
   Update existing guest
   * `DELETE`
   Delete existing guest
 
    
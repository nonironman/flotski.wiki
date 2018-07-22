
# Login Service
* **URL**

  /login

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
 
 # Logout Service
 * **URL**
 
   /logout
 
 * **Methods**
     <details><summary>`POST` logout</summary>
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
   
# User service
* **URL**
   
   /users/:id

* **Methods**
   <details><summary>`GET`</summary>
   <p>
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
   </p>
   </details>
   <details><summary>`POST`</summary>
   <p>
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
   * `403` - user not found
        ```json
               {
                   "code": 403,
                   "message": "ACCESS_FORBIDDEN"
               }
        ```
   * `503` Server error
       ```json
       {
           "code": 503,
           "message": "INTERNAL_SERVER_ERROR"    
       }
       ```
    </p>
    </details>
    <details><summary>`PUT`</summary>
    <p>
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
   * `403` - user not found
        ```json
               {
                   "code": 403,
                   "message": "ACCESS_FORBIDDEN"
               }
        ```
   * `503` - Internal Server Error
       ```json
           {
               "code": 503,
               "message": "INTERNAL_SERVER_ERROR"
           }
       ```
    </p>
    </details>
  <details><summary>`DELETE`</summary>
  <p>
  DELETE user by id

  Response examples:

  * `200` - user deleted

  * `404` - user not found
      ```json
          {
              "code": 404,
              "message": "USER_NOT_FOUND"
          }
      ```
  * `403` - user not found
     ```json
            {
                "code": 403,
                "message": "ACCESS_FORBIDDEN"
            }
     ```
  * `503` - Internal Server Error
      ```json
          {
              "code": 503,
              "message": "INTERNAL_SERVER_ERROR"
          }
      ```
   </p>
   </details>
   
# Privileges service
* **URL**
  
  /privileges

  TODO
  
# Room service
* **URL**
   
   /rooms/:id

* **Methods**
   <details><summary>`GET`</summary>
   <p>
   Return specified room info
   </p>
   </details>
   <details><summary>`POST`</summary>
   <p>
   Create new room ????
   </p>
   </details>
   <details><summary>`PUT`</summary>
   <p>
   Update existing room
   </p>
   </details>
   <details><summary>`DELETE`</summary>
   <p>
   Delete existing room ???
   </p>
   </detailse> 


# Booking service
* **URL**
   
   /book/:id

* **Methods**
   <details><summary>`GET`</summary>
   <p>
   Return specified booking info
   </p>
   </details>
   <details><summary>`POST`</summary>
   <p>
   Create new booking
   </p>
   </details>
   <details><summary>`PUT`</summary>
   <p>
   Update existing booking
   </p>
   </details>
   <details><summary>`DELETE`</summary>
   <p>
   Delete existing booking
   </p>
   </details>
   
# Guest service
* **URL**
   
   /guest/:id

* **Methods**
   <details><summary>`GET`</summary>
   <p>
   Return specified guest info
   </p>
   </details>
   <details><summary>`POST`</summary>
   <p>
   Create new guest
   </p>
   </details>
   <details><summary>`PUT`</summary>
   <p>
   Update existing guest
   </p>
   </details>
   <details><summary>`DELETE`</summary>
   <p>
   Delete existing guest
   </p>
   </details>
 
    
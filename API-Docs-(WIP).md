# HeapLeak

## Database Schema Design
![Screenshot 2024-06-26 at 18 14 24](https://github.com/dfout/HeapLeak/assets/140226222/84cd52f5-e52f-40ee-98f4-e0f928b486b2)
## API Documentation

## QUESTIONS

### GET ALL QUESTIONS

* Require Authentication: False
* REQUEST
    * Method: GET
    * URL: /api/questions
    * Body: None

* RESPONSE
    ```json
    {
        "Questions":[
            {
                "id": 1,
                "title":"Hello Workd!",
                "body":"How would I fix this typo?"
            }
        ]
    }
    ```

### GET A QUESTION

* Require Authentication: False
* REQUEST
    * Method: GET
    * URL: /api/questions/:questionId
    * Body: None
* RESPONSE
    * Successful
    ```json
    {
        "Question":{
                "id": 1,
                "title":"Hello Workd!",
                "body":"How would I fix this typo?",
                "ownerId":""
            }
    }
    ```
    * Does not exist
    ```json
    {
        "Question":null
    }
    ```
### POST A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
* REQUEST
    * Method: POST
    * URL: /api/questions
    * Body:
    ```json
    {
        "title":"Hello Workd!",
        "body":"How would I fix this typo? It is difficult to figure out."
    }
    ```
* RESPONSE
    * Successful
    ```json
    {
        "id":2,
        "title":"Hello Workd!",
        "body":"How would I fix this typo? It is difficult to figure out.",
        "ownerId":1,
    }
    ```
    * Validation Errors
    ```json
    {
        "message":"Bad Request",
        "errors":{
            "title":"Must be at least 10 characters long",
            "body":"Must be at least 20 character long"
        }
    }
    ```
### UPDATE A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Must be owner of a question
* REQUEST
    * Method: PUT
    * URL: /api/questions/:questionId
    * Body:
    ```json
    {
            "title":"Hello World!",
            "body":"The typo is fixed!"
    }
    ```
* RESPONSE
    * Successful
    ```json
    {
        {
            "Question":{
                "id": 1,
                "title":"Hello World!",
                "body":"The typo is fixed!",
                "ownerId":1
            }
        }
    }
    ```
    * Validation Errors
    ```json
    {
        "message":"Bad Request",
        "errors":{
            "title":"Must be at least 10 characters long",
            "body":"Must be at least 20 character long"
        }
    }
    ```

### DELETE A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Must be owner of a question
* REQUEST
    * Method: DELETE
    * URL: /api/questions/:questionId
    * Body: None

* RESPONSE
    * Successful
    ```json
    {
        "id":1
    }
    ```
    * Question not found
    ```json
    {
        "id":null
    }
    ```

## ANSWERS

### GET ALL ANSWERS FOR A QUESTION

* Require Authentication: false
* REQUEST
    * Method: GET
    * URL: /api/questions/:questionId/answers
    * Body: None

### POST A ANSWER

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
* REQUEST
    * Method: POST
    * URL: /api/questions/:questionId/answers
    * Body: None

### UPDATE A ANSWER

* Require Authentication: True
* Requires Proper Authorization: Must be owner of the answer
* REQUEST
    * Method: PUT
    * URL: /api/answers/:answerId
    * Body: None

### DELETE A ANSWER

* Require Authentication: True
* Requires Proper Authorization: Must be owner of the answer
* REQUEST
    * Method: DELETE
    * URL: /api/answer/:answerId
    * Body: None

## SAVES

### GET ALL SAVES

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
* REQUEST
    * Method: GET
    * URL: /api/saves
    * Body: None
* RESPONSE
    ```json
    {
        "Saved_Questions":[
            {
                "id": 1,
                "title":"Hello Workd!",
                "body":"How would I fix this typo?"
            }
        ]
    }
    ```


### SAVE A QUESTION

* Require Authentication: True
* Requires Proper Authorization:
* REQUEST
    * Method: POST
    * URL: /api/saves/:postId
    * Body: None

* RESPONSE
    ```json
    {
        "Saved_Questions":[
            {
                "id": 1,
                "title":"Hello Workd!",
                "body":"How would I fix this typo?"
            },
            {
                "id": 2,
                "title":"Hedlo Workd!",
                "body":"How would I fix this typo?"
            }
        ]
    }
    ```

### UNSAVE A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST
    * Method: DELETE
    * URL: /api/saves/:postId
    * Body: None

## TOPICS

### GET ALL TAGS

* Require Authentication: True
* Requires Proper Authorization: Is logged in
* REQUEST
    * Method: GET
    * URL: /api/tags
    * Body: None

### GET TAGS FOR A POST

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST
    * Method: GET
    * URL: /api/questions/:questionId/tags
    * Body: None

### ADD TAGS TO A POST

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST
    * Method: POST
    * URL: /api/questions/:questionId/tags
    * Body: None

### REMOVE A TAG FROM A POST

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST
    * Method: DELETE
    * URL: /api/questions/:questionId/tags
    * Body: None

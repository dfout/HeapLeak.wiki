# HeapLeak

## Database Schema Design

## API Documentation

## USER AUTHENTICATION

### USER AUTH HERE

## QUESTIONS

### GET ALL QUESTIONS

* Require Authentication: False
* REQUEST
    * Method: GET
    * URL: /questions
    * Body: None

### GET A QUESTION

* Require Authentication: False
* REQUEST
    * Method: GET
    * URL: /questions/:questionId
    * Body: None

### POST A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
* REQUEST
    * Method: POST
    * URL: /questions
    * Body: None

### UPDATE A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Must be owner of a question
* REQUEST
    * Method: PUT
    * URL: /questions/:questionId
    * Body: None

### DELETE A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Must be owner of a question
* REQUEST
    * Method: DELETE
    * URL: /questions/:questionId
    * Body: None

## ANSWERS

### GET ALL ANSWERS FOR A QUESTION

* Require Authentication: false
* REQUEST
    * Method: GET
    * URL: /questions/:questionId/answers
    * Body: None

### POST A ANSWER

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
* REQUEST
    * Method: POST
    * URL: /questions/:questionId/answers
    * Body: None

### UPDATE A ANSWER

* Require Authentication: True
* Requires Proper Authorization: Must be owner of the answer
* REQUEST
    * Method: PUT
    * URL: /answers/:answerId
    * Body: None

### DELETE A ANSWER

* Require Authentication: True
* Requires Proper Authorization: Must be owner of the answer
* REQUEST
    * Method: DELETE
    * URL: /answer/:answerId
    * Body: None

## SAVES

### GET ALL SAVES

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
* REQUEST
    * Method: GET
    * URL: /saves/:userId
    * Body: None
* RESPONSE
    ```json
    {
        "saved_questions":[
            {
                "id": 1,
                "Title":"Hello Workd!",
                "Body":"How would I fix this typo?"
            }
        ]
    }
    ```


### SAVE A QUESTION

* Require Authentication: True
* Requires Proper Authorization:
* REQUEST
    * Method: POST
    * URL: /saves/:userId/:postId
    * Body: None

* RESPONSE
    ```json
    {
        "saved_questions":[
            {
                "id": 1,
                "Title":"Hello Workd!",
                "Body":"How would I fix this typo?"
            },
            {
                "id": 2,
                "Title":"Hedlo Workd!",
                "Body":"How would I fix this typo?"
            }
        ]
    }
    ```

### UNSAVE A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST
    * Method: DELETE
    * URL: /saves/:userId/:postId
    * Body: None

## TOPICS

### GET TAGS FOR A POST

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST
    * Method: GET
    * URL: /questions/:questionId/tags
    * Body: None

### ADD TAGS TO A POST

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST
    * Method: POST
    * URL: /questions/:questionId/tags
    * Body: None

### REMOVE A TAG FROM A POST

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST
    * Method: DELETE
    * URL: /questions/:questionId/tags
    * Body: None

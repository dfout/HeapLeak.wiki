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
    * URL: /question
    * Body: None

### GET A QUESTION

* Require Authentication: False
* REQUEST
    * Method: GET
    * URL: /question/:questionId
    * Body: None

### POST A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
* REQUEST
    * Method: POST
    * URL: /question/add
    * Body: None

### UPDATE A QUESTION

* Require Authentication: True
* Requires Proper Authorization: Must be owner of a question
* REQUEST
    * Method: PATCH
    * URL: /question/:questionId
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
    * URL: /questions/:questionId/answer
    * Body: None

### POST A ANSWER

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
* REQUEST
    * Method: POST
    * URL: /questions/:questionId/answer/new
    * Body: None

### UPDATE A ANSWER

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
* REQUEST
    * Method: PUT
    * URL: /answer/:answerId
    * Body: None

### DELETE A ANSWER

* Require Authentication: True
* Requires Proper Authorization: Must be logged in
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
    * URL: /saves/:userId/add/:postId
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

## TOPICS

### GET TAGS FOR A POST

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST

### ADD TAGS TO A POST

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST

### REMOVE A TAG FROM A POST

* Require Authentication: True
* Requires Proper Authorization: Owner of the post
* REQUEST

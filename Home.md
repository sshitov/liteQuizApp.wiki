Welcome to the liteQuizApp wiki!

# Database schema

![DBScheme](https://user-images.githubusercontent.com/53571364/106399443-ac2d0380-6429-11eb-8a12-c81fbae3a70b.jpg)

# Classes Diagrams

## 1. Entity classes diagram

![ENTITY_s_Class_Diagram](https://user-images.githubusercontent.com/53571364/106399309-e77b0280-6428-11eb-9b51-9a2c0106283a.png)

## 2. Service classes diagram

![SERVICE_s_Class_Diagram](https://user-images.githubusercontent.com/53571364/106399339-15f8dd80-6429-11eb-9002-3e39f216e5ad.png)

## 3. Repository classes diagram

![REPOSITORY_s_Class_Diagram](https://user-images.githubusercontent.com/53571364/106399386-58bab580-6429-11eb-8450-a0e1076377f8.png)

## 4. Common application classes diagram

![LiteQuizApplication_s_Class_Diagram](https://user-images.githubusercontent.com/53571364/106399411-8a338100-6429-11eb-8223-20006d6485c0.png)

# Use-cases
## Scheme

![lqaUCDiargam](https://user-images.githubusercontent.com/53571364/106399238-7dfaf400-6428-11eb-873a-ccc076f7ff02.jpg)

***

## Scenarios
**Legend:**

**A** – Administrator

**U** – User

**S** – System

**UC.LQA-01:** The administrator can view the table with data about categories, questions, and answers.

**Role:** The administrator

**Main scenario:**

1. A: open dictionaries section
2. S: show basic auth window
3. A: enter correct login and password in basic auth window

**Result:** the table with data about categories, questions, and answers is displayed

**Alternative scenario:**

3a. Enter incorrect login and password in basic auth window

**Result:** System redirects to the 403 Forbidden page

**UC.LQA-02:** The administrator can create a new category

**Role:** The administrator

**Main scenario:**

1. A: click on the create category button
2. S: redirects to the create category page
3. A: enter a value in the category name field
4. A: push the save button

**Result:** The system adds a new category record in the database and redirects to the main dictionaries page

**Alternative scenario:**

4a: A: didn't fill the category name field and push the save button

**Result:** The system shows the message that the field is required and don't add the category record in the database.

**UC.LQA-03:** The administrator can create a new question

**Role:** The administrator

**Main scenario:**

1. A: click on the create question button
2. S: redirects to the create question page
3. A: select the category for a question from the dropdown list
4. A: enter a value in the question name field
5. A: push the save button 

**Result:** The system adds a new question record in the database and redirects to the main dictionaries page

**Alternative scenario:**

5a: A: didn't fill the question name field and\or didn't select the category for the question and push the save button

**Result:** The system shows the message that the field(s) is required and don't add the question record in the database.

**UC.LQA-04:** The administrator can create a new answer

**Role:** The administrator

**Main scenario:**

1. A: click on the create answer button
2. S: redirects to the create answer page
3. A: select the question for an answer from the dropdown list
4. A: enter a value in the answer name field
5. A: marks the answer as right
6. A: push the save button 

**Result:** The system adds a new answer record in the database and redirects to the main dictionaries page

**Alternative scenario:**

6a: A: didn't fill the answer name field and\or didn't select the question for the answer and push the save button

**Result:** The system shows the message that the field(s) is required and don't add the answer record in the database.

**UC.LQA-05:** The administrator can update a category record

**Role:** The administrator

**Main scenario:**

1. A: click on the category name in the data table on the dictionaries page
2. S: redirects to the category page
3. A: enter a new value in the answer name field
4. A: push the update button 

**Result:** The system updates the category record in the database and doesn’t redirect to the main dictionaries page

**Alternative scenario:**

4a: A: cleared the category name field and push the update button

**Result:** The system shows the message that the field is required and doesn't update the record in the database.

**UC.LQA-06:** The administrator can update a question record

**Role:** The administrator

**Main scenario:**

1. A: click on the question name in the data table on the dictionaries page
2. S: redirects to the question page
3. A: enter a new value in the question name field or\and select a new category for the question
4. A: push the update button 

**Result:** The system updates the question record in the database and doesn’t redirect to the main dictionaries page

**Alternative scenario:**

4a: A: cleared the question name field and push the update button

**Result:** The system shows the message that the field is required and doesn't update the record in the database.

**UC.LQA-07:** The administrator can update an answer record

**Role:** The administrator

**Main scenario:**

1. A: click on the answer name in the data table on the dictionaries page
2. S: redirects to the answer page
3. A: enter a new value in the answer name field or\and select a new question for the answer
4. A: push the update button 

**Result:** The system updates the answer record in the database and doesn’t redirect to the main dictionaries page

**Alternative scenario:**

4a: A: cleared the answer name field and push the update button

**Result:** The system shows the message that the field is required and doesn't update the record in the database.

**UC.LQA-08:** The administrator can delete a category record

**Role:** The administrator

**Main scenario:**

1. A: click on the category name in the data table on the dictionaries page
2. S: redirects to the category page
3. A: push the delete button 

**Result:** The system deletes the category record in the database and redirects to the main dictionaries page

**UC.LQA-09:** The administrator can delete a question record

**Role:** The administrator

**Main scenario:**

1. A: click on the question name in the data table on the dictionaries page
2. S: redirects to the question page
3. A: push the delete button 

**Result:** The system deletes the question record in the database and redirects to the main dictionaries page

**UC.LQA-10:** The administrator can delete an answer record

**Role:** The administrator

**Main scenario:**

1. A: click on the answer name in the data table on the dictionaries page
2. S: redirects to the answer page
3. A: push the update button 

**Result:** The system deletes the answer record in the database and redirects to the main dictionaries page

**UC.LQA-11:** The user can answer the quiz question 

**Role:** The user

**Main scenario:**

1. U: click by the category on the main page
2. S: redirects to the start quiz page
3. U: see the category name, number of questions, and start button
4. U: push the start button 
5. S: redirects to the page with the first question, answers, and the next question button
6. U: choose the answer(s)
7. U: click the next question button

**Result:** The system saves the result of an answer and redirects to the next question. 

**UC.LQA-12:** The user can view the result of the quiz after pass

**Role:** The user

**Main scenario:**

**Precondition:** the user is on the last question page of the quiz 

1. U: click the finish button

**Result:** The system redirects to the result page.

**UC.LQA-13:** The user can return to the main application page from the result page

**Role:** The user

**Main scenario:**

**Precondition:** the user is on the result page 

1. U: click the main page button

**Result:** The system redirects to the main page.

***
## Endpoints and exceptions

| Use-case      | Method | Endpoint       | Description  | Exception  |
|---------------|:------:|:--------------:|:------------:|:----------:|
| UC.LQA-01     | GET    | /dictionaries  | Returns all records about categories, questions, and answers from the database  | Not provided  |
| UC.LQA-01     | GET    | /category      | Returns all records about categories from the database  | Not provided  |
| UC.LQA-05     | GET    | /category/{id} | Return the category record by id  | Throw an exception 404 Not Found in case that the category is not found. | 
| UC.LQA-02     | PUT    | /category      | Add a new category record in the database  | Throw an exception 400 Bad Request in case that the category doesn't have the name.  | 
| UC.LQA-05     | POST   | /category/{id} | Update the category record by id  | Throw an exception 404 Not Found in case that the category is not found. Throw an exception 400 Bad Request in case that the category doesn't have the name.  | 
| UC.LQA-08     | DELETE | /category/{id} | Delete the category record by id  | Throw an exception 404 Not Found in case that the category is not found.| 
| UC.LQA-01     | GET    | /question      | Returns all records about questions from the database  | Not provided  |
| UC.LQA-06     | GET    | /question/{id} | Return the category record by id  | Throw an exception 404 Not Found in case that the question is not found.| 
| UC.LQA-03     | PUT    | /question      | Add a new question record in the database  | Throw an exception 400 Bad Request in case that the question doesn't have the name. | 
| UC.LQA-06     | POST   | /question/{id} | Update the question record by id  | Throw an exception 404 Not Found in case that the question is not found.  Throw an exception 400 Bad Request in case that the question doesn't have the name.  | 
| UC.LQA-09     | DELETE | /question/{id} | Delete the question record by id  | Throw an exception 404 Not Found in case that the question is not found.| 
| UC.LQA-01     | GET    | /answer      | Returns all records about answers from the database  | Not provided  |
| UC.LQA-07     | GET    | /answer/{id} | Return the answer record by id  | Throw an exception 404 Not Found in case that the answer is not found.  | 
| UC.LQA-04     | PUT    | /answer      | Add a new answer record in the database  | Throw an exception 400 Bad Request in case that the answer doesn't have the name.  | 
| UC.LQA-07     | POST   | /answer/{id} | Update the answer record by id  | Throw an exception 404 Not Found in case that the answer is not found. Throw an exception 400 Bad Request in case that the answer doesn't have the name.  | 
| UC.LQA-10     | DELETE | /answer/{id} | Delete the answer record by id | Throw an exception 404 Not Found in case that the answer is not found. | 
| UC.LQA-11, UC.LQA-13  | GET    | /      | Return the main page with the category list | Throw an exception 404 Not Found in case that the category is not found.  |
| UC.LQA-11     | GET    | /{category id}/quiz | Return the start quiz page  | Throw an exception 404 Not Found in case that the category is not found.  | 
| UC.LQA-11     | PUT    | /{category id}/quiz/{question id}  | Return the page contain question and answers related to the question  | Throw an exception 404 Not Found in case that the category is not found. Throw an exception 404 Not Found in case that the category is not found. | 
| UC.LQA-12     | POST   | /{category id}/quiz/result | Return the result page | Throw an exception 404 Not Found in case that the category is not found.  | 








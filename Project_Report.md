PROJECT REPORT

AI DATABASE QUERY ASSISTANT

Task ID: AI-SD-006
Student Code: DAS014552

1. Introduction

The AI Database Query Assistant is a Python-based application that allows users to retrieve student database information using natural language questions.

2. Project Objective

- To process user questions using NLP.
- To identify user query intent using Machine Learning.
- To extract important entities.
- To generate SQL queries automatically.
- To execute safe database queries.

3. Technologies Used

- Python
- Google Colab
- NLTK
- spaCy
- Scikit-learn
- TF-IDF
- Logistic Regression
- SQLite
- Pandas

4. System Modules

4.1 NLP Processing: Tokenizes natural language questions using NLTK.

4.2 Intent Classification: Uses TF-IDF and Logistic Regression to classify user questions into different intents.

4.3 Entity Extraction: Uses spaCy and custom rules to identify student names, departments, cities and ages.

4.4 SQL Generation: Converts recognized questions into SQL SELECT queries.

4.5 Database Management: Uses SQLite to store student, department and query history information.

4.6 Query History: Stores previously processed questions and generated SQL queries.

4.7 SQL Security: Validates queries and blocks dangerous commands such as DROP and DELETE.

4.8 Human-readable Response: Displays database results in simple language.

5. Database Design

The application contains three tables:

1. Students – Stores student ID, name, age, department and city.
2. Departments – Stores department name and Head of Department.
3. Query History – Stores user questions, intent, generated SQL and timestamp.

6. Implementation

The project was implemented using Python in Google Colab. NLP techniques process user questions, and a Scikit-learn Machine Learning model predicts the intent. Entity extraction identifies important information. The system generates parameterized SQL queries and retrieves information from SQLite.

7. Testing

The following tests were performed:

1. Show All Students – Successfully displayed five student records.
2. Count Students – Returned a total of 5 students.
3. Average Age – Returned an average age of 19.8.
4. Student Filter – Successfully filtered students from Salem.
5. Department JOIN Report – Displayed department-wise student counts.
6. SQL Security Test – Allowed SELECT and blocked DROP and DELETE commands.

8. Advantages

- Easy database interaction using natural language.
- Reduces the need to write SQL manually.
- Uses Machine Learning for intent classification.
- Includes SQL security validation.
- Maintains query history.

9. Limitations

- Uses a small manually prepared training dataset.
- Supports a limited set of query types.
- Uses sample student database records.

10. Conclusion

The AI Database Query Assistant demonstrates how Natural Language Processing, Machine Learning and SQL can be integrated to simplify database interaction. The project successfully processes supported natural language questions and retrieves student information securely.

11. Future Enhancements

- Support more natural language questions.
- Improve the training dataset.
- Add a graphical user interface.
- Support additional database systems.

Project Status: Successfully Implemented and Tested.

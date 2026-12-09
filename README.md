

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

# NAME: Lakshmi pavithra M
# REGISTER NUMBER:212225220055

# PROJECT TITLE:

AI-Based Student Performance Prediction System

# 1. PROBLEM STATEMENT

In educational institutions, identifying students who may perform poorly in examinations at an early stage is an important challenge. Traditional methods mainly depend on manual observation and previous examination marks, which may not identify learning difficulties early enough.

The proposed system uses Machine Learning techniques to analyse student information such as attendance percentage, internal examination marks, assignment scores, study hours and previous academic performance.

Based on these details, the system predicts the student's possible academic performance and identifies students who may require additional academic support.

# 2. SELECTED ENGINEERING SCENARIO

A college wants to develop an AI-based system that predicts student examination performance using historical academic data.

The system receives information such as:

1. Attendance percentage
2. Internal examination marks
3. Assignment scores
4. Daily study hours
5. Previous semester marks

The collected information is processed using Machine Learning algorithms. The system predicts the expected performance of students and identifies those who may need academic assistance.

The main engineering challenge is to select a suitable prediction algorithm, prepare the dataset, evaluate prediction accuracy and generate useful results.

# 3. BASE PROMPT (NAIVE PROMPT)

### Definition:

A naive prompt is a simple instruction given to an AI system without providing detailed context, constraints or expected output structure.

### Prompt:

> Create an AI-based student performance prediction system.

### ChatGPT Output:

An AI-based student performance prediction system can be developed using Machine Learning. The system collects student information such as attendance, examination marks and study hours. The collected data is used to train a Machine Learning model that predicts student performance.

Algorithms such as Linear Regression, Decision Tree and Random Forest can be used. The system can also identify students who may need additional academic support.

# 4. IMPROVED PROMPTING TECHNIQUES

## Technique 1 – Straightforward Prompting

### Definition:

Straightforward prompting is a technique in which the AI is given a clear and direct instruction about the task. It focuses on obtaining a specific answer without unnecessary complexity.

### Prompt:

> Develop a basic approach for an AI-based student performance prediction system. Explain how attendance percentage, internal marks, assignment scores and study hours can be used to predict students' examination performance. Suggest a suitable Machine Learning algorithm and explain the development steps.

### ChatGPT Output:

An AI-based student performance prediction system can be developed using student academic records.

The development process includes:

1. Data Collection: Collect attendance, internal marks, assignment scores and study hours.
2. Data Preprocessing: Remove missing values and convert the collected information into a suitable format.
3. Feature Selection: Select important features that influence academic performance.
4. Model Training: Train a Machine Learning model using historical student data.
5. Prediction: Predict student examination performance using the trained model.

Random Forest Regression is a suitable starting algorithm because it can learn relationships between multiple student-related features and examination marks.

The model can be evaluated using Mean Absolute Error (MAE), Mean Squared Error (MSE) and R-squared.

## Technique 2 – Role-Based Prompting

### Definition:

Role-based prompting assigns a specific professional role to the AI system. This helps the AI generate responses from the perspective of a person with relevant technical knowledge.

### Prompt:

> Act as an experienced Machine Learning engineer working on an educational technology project.
>
> Design an AI-based student performance prediction system that uses attendance percentage, internal marks, assignment scores, study hours and previous semester marks.
>
> Explain the dataset requirements, preprocessing methods, suitable Machine Learning algorithm, model training process and evaluation metrics.
>
> Present the solution in a simple technical structure suitable for a college engineering project.

### ChatGPT Output:

As a Machine Learning engineer, I recommend developing the system using a supervised learning approach.

The following architecture can be used:

1. Dataset Collection: Collect historical student academic records containing attendance, internal marks, assignments, study hours and previous semester marks.
2. Data Preprocessing: Handle missing values, remove duplicate records and check for incorrect data.
3. Feature Engineering: Select relevant features and convert categorical values into numerical representations where required.
4. Model Selection: Use Random Forest Regression as an initial model because it can capture non-linear relationships between student attributes and examination marks.
5. Model Training: Divide the dataset into training and testing sets.
6. Model Evaluation: Evaluate the model using MAE, RMSE and R-squared.
7. Deployment: Develop a simple web interface that allows authorized users to enter student information and view predictions.

The system should protect student information and provide predictions as academic support rather than treating them as final decisions about a student's ability.

## Technique 3 – Few-Shot Prompting

### Definition:

Few-shot prompting provides the AI with a few examples before asking it to perform a task. These examples help the AI understand the expected input and output format.

### Prompt:

> You are developing an AI-based student performance prediction system.
>
> Follow these examples:
>
> Example 1:
>
> Input:
> Attendance = 90%
> Internal Marks = 85
> Assignment Score = 90
> Study Hours = 4
>
> Output:
> Expected Performance Category = High
>
> Example 2:
>
> Input:
> Attendance = 60%
> Internal Marks = 45
> Assignment Score = 50
> Study Hours = 1
>
> Output:
> Expected Performance Category = Needs Academic Support
>
> Now consider the following input:
>
> Attendance = 78%
> Internal Marks = 68
> Assignment Score = 72
> Study Hours = 3
>
> Predict the expected performance category and explain the factors that may influence the prediction.
>
> Note: Treat the examples as illustrative only. Do not claim that these categories are produced by a trained Machine Learning model.

### ChatGPT Output:

Input Details:

Attendance = 78%

Internal Marks = 68

Assignment Score = 72

Study Hours = 3

Predicted Performance Category = Moderate

Explanation:

The student's attendance is reasonably good, and the internal examination and assignment scores indicate an average academic performance.

The study duration is also moderate. Based on the patterns illustrated in the examples, the student may be placed in the moderate performance category.

Improving study hours and maintaining consistent academic performance may help improve the student's results.

## Technique 4 – Chain-of-Thought / Stepwise Prompting

### Definition:

Stepwise prompting asks the AI to solve a problem through an organized sequence of steps. It improves the structure of the response by dividing a complex problem into smaller tasks.

### Prompt:

> Solve the engineering problem of developing an AI-based student performance prediction system.
>
> Organize the solution into the following stages:
>
> 1. Identify the input parameters.
> 2. Explain the dataset preparation process.
> 3. Select a suitable Machine Learning algorithm.
> 4. Explain the model training process.
> 5. Describe how predictions are generated.
> 6. Identify suitable evaluation metrics.
> 7. Suggest improvements for the system.
>
> Provide a clear explanation for each stage and present the final solution in a structured technical format.

### ChatGPT Output:

Step 1 – Input Parameter Identification:

The system collects attendance percentage, internal examination marks, assignment scores, study hours and previous semester marks.

Step 2 – Dataset Preparation:

Historical student records are collected and stored in a CSV file. Missing values, duplicate records and incorrect entries are handled during preprocessing.

Step 3 – Algorithm Selection:

Random Forest Regression can be selected to predict numerical examination marks. Other algorithms such as Linear Regression and Decision Tree Regression can also be tested for comparison.

Step 4 – Model Training:

The dataset is divided into training and testing sets. The training data is used to train the selected model.

Step 5 – Performance Prediction:

New student information is provided to the trained model. The model predicts the student's expected examination marks.

Step 6 – Model Evaluation:

MAE, RMSE and R-squared are used to measure prediction performance.

Step 7 – System Improvement:

The system can be improved by collecting more historical data, selecting relevant features, tuning model parameters and developing a user-friendly dashboard.

## Technique 5 – Constraint-Based Prompting

### Definition:

Constraint-based prompting provides specific conditions and limitations that the AI must follow while generating its response. It helps obtain practical solutions that match project requirements.

### Prompt:

> Design an AI-based student performance prediction system with the following constraints:
>
> 1. Use Python for implementation.
> 2. Use Pandas and NumPy for data processing.
> 3. Use Scikit-learn for Machine Learning.
> 4. Consider attendance, internal marks, assignment scores and study hours as input features.
> 5. Use Random Forest Regression as the primary prediction algorithm.
> 6. Explain the system using simple technical language.
> 7. Include data preprocessing, training, testing and evaluation.
> 8. Do not assume that a particular prediction accuracy is achieved without actual testing.
> 9. Suggest a simple method to display the predicted results.
>
> Present the solution as an implementable engineering project.

### ChatGPT Output:

The system can be implemented using Python and the Scikit-learn library.

Technology Requirements:

- Programming Language: Python
- Data Processing: Pandas and NumPy
- Machine Learning: Scikit-learn
- Visualization: Matplotlib
- Interface: Streamlit

Implementation Steps:

1. Import the required Python libraries.
2. Load the student academic dataset using Pandas.
3. Handle missing values and perform data preprocessing.
4. Select attendance, internal marks, assignment scores and study hours as input features.
5. Select examination marks as the target variable.
6. Divide the dataset into training and testing sets.
7. Train the Random Forest Regression model.
8. Predict examination marks for unseen student records.
9. Evaluate the model using MAE, RMSE and R-squared.
10. Display the prediction results through a Streamlit dashboard.

The system should be tested using unseen student records before it is used for academic decision support.

# 5. EXPERIMENTAL WORKFLOW

The following flowchart represents the complete process followed in this experiment.

                  +------------------+
                  |      START       |
                  +------------------+
                           |
                           v
             +---------------------------+
             | Select Engineering Problem|
             +---------------------------+
                           |
                           v
             +---------------------------+
             |    Prepare Base Prompt    |
             +---------------------------+
                           |
                           v
             +---------------------------+
             | Apply Different Prompting |
             |        Techniques          |
             +---------------------------+
                           |
                           v
             +---------------------------+
             |    Submit Prompts to      |
             |          ChatGPT          |
             +---------------------------+
                           |
                           v
             +---------------------------+
             | Collect AI-Generated      |
             |         Outputs           |
             +---------------------------+
                           |
                           v
             +---------------------------+
             |    Evaluate Responses     |
             +---------------------------+
                           |
                           v
             +---------------------------+
             |      Compare Results     |
             +---------------------------+
                           |
                           v
             +---------------------------+
             | Select Best Prompting     |
             |        Technique          |
             +---------------------------+
                           |
                           v
             +---------------------------+
             |  Prepare Refined Prompt   |
             +---------------------------+
                           |
                           v
             +---------------------------+
             |   Engineering Validation |
             +---------------------------+
                           |
                           v
                  +------------------+
                  |       END        |
                  +------------------+


# 6. COMPARISON OF AI-GENERATED RESPONSES

The following table compares the responses obtained using different prompting techniques.

| Prompting Technique | Quality | Accuracy | Depth | Clarity |
|---|---|---|---|---|
| Naive Prompt | Moderate | General | Low | Moderate |
| Straightforward | Good | Good | Moderate | Good |
| Role-Based | Very Good | Good | High | Very Good |
| Few-Shot | Good | Depends on examples | Moderate | Good |
| Stepwise | Very Good | Good | High | Very Good |
| Constraint-Based | Very Good | Good | High | Very Good |

# 7. RESPONSE EVALUATION TABLE

The responses are evaluated using a five-point rating scale.

1 – Poor

2 – Below Average

3 – Average

4 – Good

5 – Excellent

| Evaluation Criteria | Naive | Straightforward | Role-Based | Few-Shot | Stepwise | Constraint-Based |
|---|---:|---:|---:|---:|---:|---:|
| Relevance | 3 | 4 | 5 | 4 | 5 | 5 |
| Accuracy | 3 | 4 | 4 | 3 | 4 | 5 |
| Completeness | 2 | 4 | 5 | 3 | 5 | 5 |
| Clarity | 3 | 5 | 5 | 4 | 5 | 5 |
| Feasibility | 2 | 4 | 5 | 3 | 5 | 5 |
| Usefulness | 2 | 4 | 5 | 4 | 5 | 5 |
| TOTAL | 15 | 25 | 29 | 21 | 29 | 30 |

# 8. GRAPHICAL REPRESENTATION

The following graph represents the illustrative total evaluation scores of different prompting techniques.

<img width="953" height="455" alt="image" src="https://github.com/user-attachments/assets/fb7f3862-c854-49e3-9f98-ed77c37b1c92" />


# 9. ANALYSIS AND OBSERVATIONS

The experiment shows that different prompting techniques produce different levels of detail and usefulness when solving the same engineering problem.

The naive prompt provides a general overview of the proposed system but does not explain the complete development process. It gives limited information about dataset preparation, model training and evaluation.

Straightforward prompting provides a clearer response because the task and expected information are specified. Role-based prompting produces a more technical response by assigning the AI the role of a Machine Learning engineer.

Few-shot prompting helps the AI understand the expected output format through examples. However, its prediction may depend heavily on the examples provided.

Stepwise prompting divides the engineering problem into smaller stages and produces a well-organized solution. Constraint-based prompting provides a practical implementation plan by specifying the programming language, libraries, algorithm and project requirements.

The comparison indicates that prompts containing clear instructions, relevant context and specific requirements generally produce more useful responses than simple prompts. However, a naive prompt can still be sufficient for obtaining a basic explanation.

# 10. FINAL SELECTED PROMPTING TECHNIQUE

### Selected Technique: Constraint-Based Prompting

Constraint-based prompting is selected as the most suitable technique for this engineering problem because it provides a clear implementation plan while considering the technical requirements and limitations of the project.

It specifies the programming language, libraries, prediction algorithm, input parameters and evaluation methods. This makes the generated solution more practical for implementation.

# 11. REFINED / FINAL PROMPT

> Act as a professional Machine Learning engineer.
>
> I am developing an AI-Based Student Performance Prediction System as an engineering project.
>
> The objective is to predict student examination marks and identify students who may require additional academic support.
>
> The system should use the following input parameters:
>
> - Attendance percentage
> - Internal examination marks
> - Assignment scores
> - Daily study hours
> - Previous semester marks
>
> Develop a complete technical approach using Python, Pandas, NumPy and Scikit-learn.
>
> Follow these requirements:
>
> 1. Explain the system architecture.
> 2. Describe the dataset collection and preprocessing process.
> 3. Select Random Forest Regression as the primary algorithm and explain why it is suitable.
> 4. Explain model training and testing using an appropriate train-test split.
> 5. Provide a simple implementation workflow.
> 6. Explain prediction generation using new student data.
> 7. Evaluate the model using MAE, RMSE and R-squared.
> 8. Suggest a simple Streamlit dashboard for displaying predictions.
> 9. Explain possible limitations such as insufficient data, missing values and prediction bias.
> 10. Suggest methods to improve model performance.
>
> Use simple technical language and organize the answer into clear development stages.
>
> Do not invent dataset results or claim prediction accuracy without actual model testing.
>
> Include practical engineering considerations such as student data privacy, model validation and responsible use of predictions.

# 12. ENGINEERING VALIDATION

Engineering validation is performed to check whether the proposed AI-generated solution can be implemented using actual programming tools and Machine Learning methods.

### Validation Process:

1. Dataset Validation:

Check whether the dataset contains attendance, internal marks, assignment scores, study hours, previous semester marks and the target examination marks.

2. Data Preprocessing Validation:

Verify that missing values, duplicate records and incorrect entries are handled properly.

3. Model Validation:

Train the Random Forest Regression model using the training dataset and test it using unseen records.

4. Performance Validation:

Calculate MAE, RMSE and R-squared to evaluate the prediction performance.

5. Output Validation:

Compare the predicted marks with actual examination marks in the test dataset.

6. Practical Validation:

Check whether the system produces understandable predictions and whether its results can help teachers identify students who may need academic support.

### Engineering Validation Flowchart:

             +----------------------+
             |    STUDENT DATASET   |
             +----------------------+
                        |
                        v
             +----------------------+
             |  DATA PREPROCESSING  |
             +----------------------+
                        |
                        v
             +----------------------+
             |   FEATURE SELECTION  |
             +----------------------+
                        |
                        v
             +----------------------+
             |    TRAIN-TEST SPLIT  |
             +----------------------+
                        |
                        v
             +----------------------+
             | RANDOM FOREST MODEL  |
             +----------------------+
                        |
                        v
             +----------------------+
             | PREDICT EXAMINATION  |
             |        MARKS         |
             +----------------------+
                        |
                        v
             +----------------------+
             | CALCULATE EVALUATION |
             |       METRICS        |
             +----------------------+
                        |
                        v
                 /----------------\
                /   Performance   \
               <    Acceptable?    >
                \                 /
                 \----------------/
                    /          \
                  YES           NO
                   |             |
                   v             v
          +----------------+  +------------------+
          | Validate and   |  | Improve Dataset  |
          | Display Result |  | or Model         |
          +----------------+  +------------------+
                   |             |
                   v             |
          +----------------+     |
          | FINAL PREDICTION|    |
          |     SYSTEM      |    |
          +----------------+     |
                   |             |
                   v             |
                  END            |
                                 |
                    <------------+


### Expected Validation Output:

The system should generate predicted examination marks for unseen student records. The predicted values can be compared with actual marks to evaluate the model.

The model's performance should be reported only after executing the implementation with a suitable dataset.

# 13. CONCLUSION

In this experiment, different prompting techniques were applied to an AI-Based Student Performance Prediction System using ChatGPT. The generated responses were compared based on relevance, accuracy, completeness, clarity, feasibility and usefulness.

The experiment demonstrated that straightforward, role-based, few-shot, stepwise and constraint-based prompting techniques can improve the structure and depth of AI-generated responses. Constraint-based prompting provided the most practical implementation guidance among the illustrative responses.

This experiment helped understand the importance of prompt clarity and proper instruction design in solving real-world engineering problems using Artificial Intelligence.


# RESULT

The different prompting techniques were successfully applied and compared using the selected engineering problem. The responses were evaluated, and the most suitable prompting technique was identified based on the evaluation criteria.






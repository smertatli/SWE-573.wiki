## 1. Introduction

The purpose of this project is to develop a web application that collects information from Twitter about specified keywords for English language on specified time window, and analyzes the data collected in a desired way so that it shows the trends, entities, connections, semantics, and other desired analysis and data visualizations. All kind of analysis will be elaborated in the following sections.

## 2. Product Scope

This web application will collect data from Twitter for certain specified keywords and will interpret the data by visualizing it, defining entities, relationship between entities, summarizing the trends, and outputs other desired visualization and analysis. By using this product, the client will be able to have access to the current trends about the subject(s) it is interested in, and will be able to use the results and outcomes of the product in its marketing activities and campaigns. By doing so, the client will have a better targeting strategies for relevant audience, and monitors the results of their marketing and/or PR activities.

## 3. Intended Audience
This application will be mainly designed for non-technical end-users to perform social media tracking and analysis. This documentation serves both as a general description and capabilities of the system to be developed, and as a technical overview for the software developers and engineers.

## 4. Glossary
This section describes the meaning of the terms relevant to and used in this application. 

### 4.1 System Components
* User: All register members of the system will be defined as User. A User will have the following properties: username, password, user_type, 
*  and email.
* Report: It is an object every user can create, save, and delete in the system.
* Tracking: 
* Visual: 

### 4.2 Twitter API
* API:
* Tweet:
* Text: 

### 4.3 Text Analytics 
* NLP:
* Token:
* Tokenizer:
* Stemming:
* Stemmer:
* Stop Words:
* Entity:
* n-gram:
* Concurrence:

### 4.4 Social Network Analysis
* SNA: 
* Centrality:
* Clustering Coefficient:
* Centrality: 

### 4.3 Helpers
* TagMe: 
* Django: 
* Docker: 
* networkx: 
* nltk: 
* matplotlib: 
* SNA:
* Wikidata:
* SPARQL: 

## 3. System Requirements

# 3.1 Functional Requirements
**3.1.1 Account Management**

**3.1.1.1** A user shall be able to register him/herself to the system by providing a valid email address and password.  
-A valid email address is the one which is in the format of a standard email address and has not already in use by another user.  
-A valid password is the one which has minimum 6 characters.  
**3.1.1.2** A member shall be able to login to the system by providing his/her credentials.  
**3.1.1.3** A member shall be able to reset his/her password.  
**3.1.1.4** A member shall be able to delete his/her account.  
**3.1.1.5** The system should have a Super User with certain credentials, so that Super User can see all the accounts in the system, and alter them or delete them.  

**3.2. Report Management**

3.2.1. The system should display all the saved report of the user if any

3.2.2. The system should allow the user to select a report

3.2.3. The system should allow the user to open a report

3.2.4. The system should allow the user to close the report

3.2.5. The system should allow the user to change a report

3.2.6. The system should allow the user to save the report

3.2.7. The system should allow the user to delete a report

3.2.8. The system should allow the user to create a new report

**3.3. Tracking Management**

3.3.1. The system should allow the user to specify language to track

3.3.2. The system should allow the user to specify keyword to track

3.3.3. The system should allow the user to specify the time window to track the keywords

3.3.4. The system should allow the user to trigger the tracking process

3.3.5. The system should continue to keep collecting the data even if the user logs out or close the report

3.3.6. The system should allow the user to cancel collecting period and delete the report

3.3.7. The system should notify the user when the collection period is ended

3.3.8. The system should halt the collecting process automatically if it cannot collect any data for x hours.

3.3.9. The system should display a success status if the collection period is successful

3.3.10. The system should display a fail status if the collection period is unsuccessful


**3.4. Data Management**

3.4.1. The system should allow the user to save the collected data to the database

3.4.2. The system should allow the user to retrieve the data from database


**3.5. Data Analysis**

3.5.1. The system should allow the user to specify the type of the report

3.5.2. The system should allow the user to select the desired visualization techniques

3.5.3. The system should allow the user to delete a visualization


**3.6 Twitter API**

3.6.1. The system should be able to connect Twitter via API

3.6.2. The system should translate the user preferences to appropriate format so that Twitter API can understand

3.6.3. The system should return an error message if there is a problem with API

3.6.4. The system should halt the connection after collection is successful or time limit is reached

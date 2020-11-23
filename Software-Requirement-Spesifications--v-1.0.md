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


**3.1.2. Report Module**  
**3.1.2.1.** The system should display a selectable list of previous report with its name, creation date and status if user has any.  
**3.1.2.2.** The user shall be able to create a new report.  
**3.1.2.3.** The user shall be able to open his/her past reports.  
**3.1.2.4.** The user shall be able to alter his/her past reports.  
**3.1.2.5.** The user shall be able to save a report he/she has changed.  
**3.1.2.6.** The user shall be able to delete his/her past reports.  
**3.1.2.7.** The user shall be able to select desired analysis to include in the report.  
**3.1.2.7.** The user shall be able to export a report in pdf format.  


**3.1.3. Data Collection**  
**3.1.3.1.** The system should allow the user to specify keyword(s) to track.  
**3.1.3.2.** The system should allow the user to specify the time window to track the keywords.  
**3.1.3.3.** The system should allow the user to trigger the tracking process.  
**3.1.3.4.** The system should send an email about appropriate status message to user.  
**3.1.3.5.** The system should start collecting relevant data when a report is started by the user.  
**3.1.3.6.** The system should save the data collected from Twitter to a temporary directory.  
**3.1.3.7.** The system should continue to keep collecting the data even if the user logs out or close the report unless he/she deliberately cancel the process.   
**3.1.3.8.** The system should allow the user to cancel collecting process.  
**3.1.3.9.** The system should notify the user via prompt screen when the collection period is over with appropriate result message.  
**3.1.3.10.** The system should halt the collecting process automatically if it cannot collect any data for x hours.  
**3.1.3.11.** The system should display the status when the collection period is over.  
**3.1.3.12.** The system should be able to connect Twitter via API
**3.1.3.13.** The system should translate the user preferences to appropriate format so that Twitter API can understand.  
**3.1.3.14.** The system should return an error message if there is a problem with API.  
**3.1.3.15.** The system should halt the connection after collection is successful or time limit is reached.  


**3.1.4. Text Processing**  
**3.1.4.1.** The system should allow user to specify tokenization preference.  
**3.1.4.2.** The system should allow user to specify stop word removal preference.  
**3.1.4.3.** The system should allow user to upload a text file which includes custom stop words line by line.  
**3.1.4.4.** The system should proceed with the default stop word list if user does not upload a customer list and the stop word removal option is activated.  
**3.1.4.5.** The system should allow user to specify stemming preference.  
**3.1.4.6.** The system should allow user to specify lemmatization preference.  
**3.1.4.7.** The system should allow user to specify POS(part of speech) Tagging preference.  
**3.1.4.8.** The system should allow user to specify Named Entity Recognition (NER) preference.  
**3.1.4.9.** The system should allow user to specify Chunking (shallow parsing) preference.  
**3.1.4.10.** The system should allow user to specify Term Frequency-Inverse Document Frequency preference.  

**3.1.5. Named Entity Recognition**  
**3.1.5.1.** The system should establish a connection to TagMe API of SoBigData project.  
**3.1.5.2.** The system should send processed tweets to TagMe API and get the entity predictions with their confidence levels.  
**3.1.5.3.** The user shall be able to define a custom threshold for entity confidence level so that the system will ignore the ones with scores less than specified threshold.  
**3.1.5.4.** The system should be able to display recognized entities to user.  
**3.1.5.5.** The user shall be able to select desired entities to proceed with the analysis. 

**3.1.6. Graph Network**  
**3.1.6.1.** The system should produce graph networks for entities, words and ngrams.  
**3.1.6.1.** The system should produce centrality, betweenness, and clustering coefficients for entities, words and ngrams.

**3.1.7. Data Analysis**  
**3.1.7.1.** The user shall be able to visualize count trends for certain words, entities, and phrases.  
**3.1.7.1.** The user shall be able to visualize top n most frequent words.  
**3.1.7.1.** The user shall be able to visualize top n co-occurring word pairs up to 5 words.  
**3.1.7.1.** The user shall be able to create a word cloud with specified entities, words, or phrases.  





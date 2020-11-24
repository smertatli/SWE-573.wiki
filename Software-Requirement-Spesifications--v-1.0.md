# 1. Introduction

The purpose of this project is to develop a web application that collects information from Twitter about specified keywords for English language on specified time window, and analyzes the data collected in a desired way so that it shows the trends, entities, connections, semantics, and other desired analysis and data visualizations. All kind of analysis will be elaborated in the following sections.

# 2. Product Scope

This web application will collect data from Twitter for certain specified keywords and will interpret the data by visualizing it, defining entities, relationship between entities, summarizing the trends, and outputs other desired visualization and analysis. By using this product, the client will be able to have access to the current trends about the subject(s) it is interested in, and will be able to use the results and outcomes of the product in its marketing activities and campaigns. By doing so, the client will have a better targeting strategies for relevant audience, and monitors the results of their marketing and/or PR activities.

# 3. Intended Audience
This application will be mainly designed for non-technical end-users to perform social media tracking and analysis. This documentation serves both as a general description and capabilities of the system to be developed, and as a technical overview for the software developers and engineers.

# 4. Glossary
This section describes the meaning of the terms relevant to and used in this application. 

### 4.1 System Components
**User**: All register members of the system will be defined as User. A User will have the following properties: username, password, user_type, and email.  
**Report**: It is an object every user can create, save, and delete in the system.  
**Track**: It is an object every user can create and trigger to initiate data collection process.  
**Graph**: It is an object every user can create and modify to visualize intended analysis.

### 4.2 Twitter API
**API**: An application programming interface (API) is a computing interface that defines interactions between multiple software intermediaries.  
**Tweet**: It is a post made on the social media application Twitter.  
**Text**: It is the main component of a Tweet that conveys the main message of it.  

### 4.3 Text Analytics 
**NLP:** Natural language processing (NLP) is a subfield of linguistics, computer science, and artificial intelligence concerned with the interactions between computers and human language, in particular how to program computers to process and analyze large amounts of natural language data.  
**Token:** Is a string of contiguous characters between two spaces, or between a space and punctuation marks.  
**Tokenizer:** receives a stream of characters, breaks it up into individual tokens (usually individual words), and outputs a stream of tokens.  
**Stemming:** Is the process of producing morphological variants of a root/base word.  
**Stemmer:** Stemming programs are commonly referred to as stemming algorithms or stemmers.  
**Lemmatization:** Unlike Stemming, reduces the inflected words properly ensuring that the root word belongs to the language.  
**Lemma:** In Lemmatization root word is called Lemma. A lemma (plural lemmas or lemmata) is the canonical form, dictionary form, or citation form of a set of words.  
**Stop Words:** Are the words in any language which does not add much meaning to a sentence and can safely be ignored.   
**Entity:** Can be any word or series of words that consistently refers to the same thing.  
**n-gram:** In the fields of computational linguistics and probability, an n-gram is a contiguous sequence of n items from a given sample of text or speech. The items can be phonemes, syllables, letters, words or base pairs according to the application.  
**NER:** Named entity recognition (NER) — sometimes referred to as entity chunking, extraction, or identification — is the task of identifying and categorizing key information (entities) in text. An entity can be any word or series of words that consistently refers to the same thing.  

### 4.4 Social Network Analysis
**SNA:** Social network analysis (SNA) is the process of investigating social structures through the use of networks and graph theory. It characterizes networked structures in terms of nodes (individual actors, people, or things within the network) and the ties, edges, or links (relationships or interactions) that connect them.  
Node: Nodes or vertices are the units that are related to each other.  
Edge: An edge, a set of two elements, is described as a line linking two nodes.  
**Degree Centrality:** Degree centrality assigns an importance score based simply on the number of links held by each node.  
**Betweenness Centrality:** Betweenness centrality measures the number of times a node lies on the shortest path between other nodes.  
**Closeness centrality:** Closeness centrality scores each node based on their ‘closeness’ to all other nodes in the network.  
**Clustering Coefficient:**

### 4.5 Helpers
**TagMe:** Is a powerful tool that identifies on-the-fly meaningful substrings (called "spots") in an unstructured text and link each of them to a pertinent Wikipedia page in an efficient and effective way.  
**Django:** Is a high-level Python Web framework that encourages rapid development and clean, pragmatic design.  
**Docker:** Is a set of platform as a service (PaaS) products that use OS-level virtualization to deliver software in packages called containers.  
**networkx:** A Python package for the creation, manipulation, and study of the structure, dynamics, and functions of complex networks.  
**nltk:** A leading platform for building Python programs to work with human language data.  
**matplotlib:** A comprehensive library for creating static, animated, and interactive visualizations in Python.  
**Plotly:** Is an interactive, open-source, and browser-based graphing library for Python.  
**Seaborn:** A Python data visualization library based on matplotlib. It provides a high-level interface for drawing attractive and informative statistical graphics.  
**Wikidata:** A free and open knowledge base that can be read and edited by both humans and machines.  
**SPARQL:** An RDF query language—that is, a semantic query language for databases—able to retrieve and manipulate data stored in Resource Description Framework (RDF) format.  
**Resource Description Framework (RDF):** is a standard model for data interchange on the Web.  

# 5. System Requirements

## 5.1 Functional Requirements
**5.1.1 Account Management**  
**5.1.1.1** A user shall be able to register him/herself to the system by providing a valid email address and password.  
-A valid email address is the one which is in the format of a standard email address and has not already in use by another user.  
-A valid password is the one which has minimum 6 characters.  
**5.1.1.2** A member shall be able to login to the system by providing his/her credentials.  
**5.1.1.3** A member shall be able to reset his/her password.  
**5.1.1.4** A member shall be able to delete his/her account.  
**5.1.1.5** The system should have a Super User with certain credentials, so that Super User can see all the accounts in the system, and alter them or delete them.  


**5.1.2. Report Module**  
**5.1.2.1.** The system should display a selectable list of previous report with its name, creation date and status if user has any.  
**5.1.2.2.** The user shall be able to create a new report.  
**5.1.2.3.** The user shall be able to open his/her past reports.  
**5.1.2.4.** The user shall be able to alter his/her past reports.  
**5.1.2.5.** The user shall be able to save a report he/she has changed.  
**5.1.2.6.** The user shall be able to delete his/her past reports.  
**5.1.2.7.** The user shall be able to select desired analysis to include in the report.  
**5.1.2.7.** The user shall be able to export a report in pdf format.  


**5.1.3. Data Collection**  
**5.1.3.1.** The system should allow the user to specify keyword(s) to track.  
**5.1.3.2.** The system should allow the user to specify the time window to track the keywords.  
**5.1.3.3.** The system should allow the user to trigger the tracking process.  
**5.1.3.4.** The system should send an email about appropriate status message to user.  
**5.1.3.5.** The system should start collecting relevant data when a report is started by the user.  
**5.1.3.6.** The system should save the data collected from Twitter to a temporary directory.  
**5.1.3.7.** The system should continue to keep collecting the data even if the user logs out or close the report unless he/she deliberately cancel the process.   
**5.1.3.8.** The system should allow the user to cancel collecting process.  
**5.1.3.9.** The system should notify the user via prompt screen when the collection period is over with appropriate result message.  
**5.1.3.10.** The system should halt the collecting process automatically if it cannot collect any data for x hours.  
**5.1.3.11.** The system should display the status when the collection period is over.  
**5.1.3.12.** The system should be able to connect Twitter via API
**5.1.3.13.** The system should translate the user preferences to appropriate format so that Twitter API can understand.  
**5.1.3.14.** The system should return an error message if there is a problem with API.  
**5.1.3.15.** The system should halt the connection after collection is successful or time limit is reached.  


**5.1.4. Text Processing**  
**5.1.4.1.** The system should allow user to specify tokenization preference.  
**5.1.4.2.** The system should allow user to specify stop word removal preference.  
**5.1.4.3.** The system should allow user to upload a text file which includes custom stop words line by line.  
**5.1.4.4.** The system should proceed with the default stop word list if user does not upload a customer list and the stop word removal option is activated.  
**5.1.4.5.** The system should allow user to specify stemming preference.  
**5.1.4.6.** The system should allow user to specify lemmatization preference.  
**5.1.4.7.** The system should allow user to specify POS(part of speech) Tagging preference.  
**5.1.4.8.** The system should allow user to specify Named Entity Recognition (NER) preference.  
**5.1.4.9.** The system should allow user to specify Chunking (shallow parsing) preference.  
**5.1.4.10.** The system should allow user to specify Term Frequency-Inverse Document Frequency preference.  

**5.1.5. Named Entity Recognition**  
**5.1.5.1.** The system should establish a connection to TagMe API of SoBigData project.  
**5.1.5.2.** The system should send processed tweets to TagMe API and get the entity predictions with their confidence levels.  
**5.1.5.3.** The user shall be able to define a custom threshold for entity confidence level so that the system will ignore the ones with scores less than specified threshold.  
**5.1.5.4.** The system should be able to display recognized entities to user.  
**5.1.5.5.** The user shall be able to select desired entities to proceed with the analysis. 

**5.1.6. Graph Network**  
**5.1.6.1.** The system should produce graph networks for entities, words and ngrams.  
**5.1.6.1.** The system should produce centrality, betweenness, and clustering coefficients for entities, words and ngrams.

**5.1.7. Data Analysis**  
**5.1.7.1.** The user shall be able to visualize count trends for certain words, entities, and phrases.  
**5.1.7.1.** The user shall be able to visualize top n most frequent words.  
**5.1.7.1.** The user shall be able to visualize top n co-occurring word pairs up to 5 words.  
**5.1.7.1.** The user shall be able to create a word cloud with specified entities, words, or phrases.  

## 5.2 Non-Functional Requirements
**5.2.1. Performance**  
**5.2.1.1.** The system should have a flexible structure to scale up with the number of reports and users.
**5.2.1.2.** The system should perform the tasks as fast as possible.  

**5.2.2. Reliability**  
**5.2.2.1.** The system should be able to produce what is required.  
**5.2.2.2.** The system should be able to reproduce the same numeric results when it is run on the same with same parameters multiple times.  

**5.2.3. Availability**  
**5.2.3.1.** The system should be available as of 2021-01-10.  
**5.2.3.2.** The system should be available to any user any time via a browser.  
  
**5.2.4. Usability**  
**5.2.4.1.** The system should have easy, clean, intuitive, and informative user interface.  
**5.2.4.2.** They system should have smooth user experience.  

**5.2.5. Security**  
**5.2.5.1.** The collected data should be encrypted and then saved in database.  
**5.2.5.2.** The system should create a backup of the entire system on daily basis.   
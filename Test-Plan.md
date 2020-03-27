# Test Plan 
##  Contents
* [1. Introduction](#introduction)
  * [1.1 Version Control](#version) 
  * [1.2 Overview](#Overview) 
  * [1.3 Scope](#scope) 
  * [1.4 Terminology](#terminology) 
*  [2. FEATURES TO BE TESTED](#2) 
  * [2.1  Graphical User Interface (GUI)](#2.1)	
  * [2.2  Database (DBS)](#2.2)
  * [2.3  Machine Learning Program (MLP)](#2.3)	
* [3.ITEM PASS/FAIL CRITERIA](#3) 
  * [3.1 Exit Criteria](#3.1) 
* [4.REFERENCES](#4)
* [5.TEST DESIGN SPECIFICATIONS](#5)
  * [5.1 Graphical User Interface (GUI)](#5.1) 
    * [5.1.1 Subfeatures To Be Tested](#5.1.1) 
      * [5.1.1.1  Login (GUI.LOGIN_BTN)](#5.1.1.1) 
      * [5.1.1.2 Register (GUI.RGSTR_BTN)](#5.1.1.2) 
      * [5.1.1.3 Ask a Question (GUI.ASAQ_BTN)](#5.1.1.3) 
      * [5.1.1.4 Logout (GUI.LOGT_BTN)](#5.1.1.4) 
      * [5.1.1.5 Profile (GUI.PROF_BTN)](#5.1.1.5) 
      * [5.1.1.6 Admin Panel (GUI.ADP_BTN)](#5.1.1.6) 
      * [5.1.1.7 Categories (GUI.CTGRS_BTN)](#5.1.1.7) 
      * [5.1.1.8 Notification (GUI.NOTIF_BTN)](#5.1.1.8) 
      * [5.1.1.9 Like (GUI.LIKE_BTN)](#5.1.1.9) 
      * [5.1.1.10 Dislike (GUI.DLIKE_BTN)](#5.1.1.10) 
      * [5.1.1.11 Profile Edit (GUI.PROFE_BTN)](#5.1.1.11) 
      * [5.1.1.12 Admin Panel Install (GUI.ADPIN_BTN)](#5.1.1.12) 
      * [5.1.1.13 Admin Panel General Settings (GUI.ADPGS_BTN)](#5.1.1.13) 
      * [5.1.1.14 Admin Panel Users (GUI.ADPUR_BTN)](#5.1.1.14) 
      * [5.1.1.15 Admin Panel Questions (GUI.ADPQS_BTN)](#5.1.1.15) 
      * [5.1.1.16 Admin Panel Categories (GUI.ADPCT_BTN)](#5.1.1.16) 
      * [5.1.1.17 Admin Panel Comments (GUI.ADPCM_BTN)](#5.1.1.17) 
      * [5.1.1.18 Admin Panel Dashboard (GUI.ADPDB_BTN)](#5.1.1.18) 
      * [5.1.1.19 Question Links (GUI.QLINK_BTN)](#5.1.1.19) 
      * [5.1.1.20 Question Show Comments (GUI.QUSCO_BTN)](#5.1.1.20) 
      * [5.1.1.21 Question Tags (GUI.QTAGS_BTN)](#5.1.1.21) 
      * [5.1.1.22 Question Post Answer (GUI.QUPAN_BTN)](#5.1.1.22) 
    * [5.1.2 Test Cases](#5.1.2) 
  * [5.2 Database(DBS)](#5.2) 
     * [5.2.1 Subfeatures To Be Tested](#5.2.1) 
      * [5.2.1.1 Database Queries (DBS.DBQRY)](#5.2.1.1)
    * [5.2.2 Test Cases](#5.2.2)  
  * [5.3 Machine Learning Program (MLP)](#5.3) 
    * [5.3.1 Subfeatures to be tested](#5.3.1) 
      * [5.3.1.1 Cosine Similarity (MLP.COSIM)](#5.3.3.1) 
    * [5.3.2 Test Cases](#5.3.2) 
* [6. DETAILED TEST CASES](#6)
  * [6.1 GUI.LOGIN_BTN.01](#6.1)
  * [6.2 GUI.RGSTR_BTN.01](#6.2)
  * [6.3 GUI.ASAQ_BTN.01](#6.3)
  * [6.4 GUI.LOGT_BTN.01](#6.4)
  * [6.5 GUI.PROF_BTN.01](#6.5)
  * [6.6 GUI.ADP_BTN.01](#6.6)
  * [6.7 GUI.CTGRS_BTN.01](#6.7)
  * [6.8 GUI.NOTIF_BTN.01](#6.8)
  * [6.9 GUI.LIKE_BTN.01](#6.9)
  * [6.10 GUI.DLIKE_BTN.01](#6.10)
  * [6.11 GUI.PROFE_BTN.01](#6.11)
  * [6.12 GUI.ADPIN_BTN.01](#6.12)
  * [6.13 GUI.ADPGS_BTN.01](#6.13)
  * [6.14 GUI.ADPUR_BTN.01](#6.14)
  * [6.15 GUI.ADPQS_BTN.01](#6.15)
  * [6.16 GUI.ADPCT_BTN.01](#6.16)
  * [6.17 GUI.ADPCM_BTN.01](#6.17)
  * [6.18 GUI.ADPDB_BTN.01](#6.18)
  * [6.19 GUI.QLINK_BTN.01](#6.19)
  * [6.20 GUI.QUSCO_BTN).01](#6.20)
  * [6.21 GUI.QTAGS_BTN.01](#6.21)
  * [6.22 GUI.QUPAN_BTN.01](#6.22)
     



      











<a name="introduction"/>

# 1. Introduction

<a name="version"/>

## 1.1 Version Control 
![image](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/master/docs/ProjectDocuments/Test%20Plan%20Document/1.PNG)
<a name="Overview"/>

## 1.2 Overview 
Developers and users will test our system. The system's buttons, pages and AI will be
tested.

<a name="scope"/>

## 1.3 Scope 
This document contains the test plan of the use cases, test cases, and test design features.

<a name="terminology"/> 

## 1.4 Terminology

![image](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/master/docs/ProjectDocuments/Test%20Plan%20Document/term.PNG)

<a name="2"/>

# 2. FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested. For
example, pages and processes running inside the pages. For each major feature, there will be a
Test Design Specification added at the end of this document.
<a name="2.1"/>

## 2.1 Graphical User Interface (GUI)
Graphical User Interface parts used in this project. We separated the GUI in 9 page
which are Home, Register, Login, Install, Profile, Question, Ask Question, Category and
Admin panel. GUI parts contain testing of GUI components such as page, buttons, etc.
<a name="2.2"/>
## 2.2 Database (DBS)
This section includes test scenarios and test plans for Database. Database objects allow
the saved records to be saved. Developers will test if the objects are not working. Testing these
requirements will take place later in this document.
<a name="2.3"/>
## 2.3 Machine Learning Program (MLP)
This part contains test cases and test plans for ML. ML part will be tested on questions
asked and answers received by users. The testing of this requirement will come off later in this
document. 

<a name="3"/> 

# 3. FEATURES NOT TO BE TESTED
<a name="3.1"/>

## 3.1 User Question
We can not test user questions because every user in our system can ask any question.
<a name="4"/>

# 4. REFERENCES 
[1] SDD_100, November18, 2019
[2] SRS_100, December 16, 2019
<a name="5"/>

# 5. TEST DESIGN SPECIFICATIONS 
<a name="5.1"/>

## 5.1 Graphical User Interface (GUI) 
<a name="5.1.1.1"/>

#### 5.1.1.1 Login (GUI.LOGIN_BTN)
Users log into the system with their email and password.
<a name="5.1.1.2"/>

#### 5.1.1.2 Register (GUI.RGSTR_BTN)
Users register to the system from this button.
<a name="5.1.1.3"/>

#### 5.1.1.3 Ask a Question (GUI.ASAQ_BTN)
Users press this button to ask questions. An editor opens where users can write their questions.
<a name="5.1.1.4"/>

#### 5.1.1.4 Logout (GUI.LOGT_BTN)
Sessions ends when user press this button . The user exits the system at that moment.
<a name="5.1.1.5"/>

#### 5.1.1.5 Profile (GUI.PROF_BTN)
Users can view user information by pressing this button and also change some of their
information.
<a name="5.1.1.6"/>

#### 5.1.1.6 Admin Panel (GUI.ADP_BTN)
Administrators can view general and detailed information about the questions.
<a name="5.1.1.7"/>

5.1.1.7 Categories (GUI.CTGRS_BTN)
Users view questions about related categories.
<a name="5.1.1.8"/>

#### 5.1.1.8 Notification (GUI.NOTIF_BTN)
Users receive notifications about the answers to their questions.
<a name="5.1.1.9"/>

#### 5.1.1.9 Like (GUI.LIKE_BTN)
Users can rate all questions.
<a name="5.1.1.10"/>

#### 5.1.1.10 Dislike (GUI.DLIKE_BTN)
Users can rate all questions.
<a name="5.1.1.11"/>

#### 5.1.1.11 Profile Edit (GUI.PROFE_BTN)
Users can change the user information with this button.
<a name="5.1.1.12"/>
 
#### 5.1.1.12 Admin Panel Install (GUI.ADPIN_BTN)
With this button, administrators can easily set up the database.
<a name="5.1.1.13"/>

#### 5.1.1.13 Admin Panel General Settings (GUI.ADPGS_BTN)
Admins can customize the site information. 
<a name="5.1.1.14"/>

#### 5.1.1.14 Admin Panel Users (GUI.ADPUR_BTN)
Admins display a list of all users. They can do things like add and delete new users.
<a name="5.1.1.15"/>

#### 5.1.1.15 Admin Panel Questions (GUI.ADPQS_BTN)
Admins can list questions. They display the status (whether it is solved) of questions from
this list. They can delete questions.
<a name="5.1.1.16"/>

#### 5.1.1.16 Admin Panel Categories (GUI.ADPCT_BTN)
Admins can add new categories, delete the category, and list all categories.
<a name="5.1.1.17"/>

#### 5.1.1.17 Admin Panel Comments (GUI.ADPCM_BTN)
Admins can delete the comment, and list all comments.
<a name="5.1.1.18"/>

#### 5.1.1.18 Admin Panel Dashboard (GUI.ADPDB_BTN)
Administrators can view how many questions are answered, how many questions are solved
and how many are not.
<a name="5.1.1.19"/>

#### 5.1.1.19 Question Links (GUI.QLINK_BTN)
It is a hyperlink that leads to the page of the relevant question.
<a name="5.1.1.20"/>

#### 5.1.1.20 Question Show More Comments (GUI.QUSCO_BTN)
By pressing this button they can read more comments about the question.
<a name="5.1.1.21"/>

#### 5.1.1.21 Question Tags (GUI.QTAGS_BTN)
A button to display the question with the related tags.
<a name="5.1.1.22"/>

#### 5.1.1.22 Question Post Answer (GUI.QUPAN_BTN)
This is the button that allows users to comment.
<a name="5.1.2"/>

### 5.1.2 Test Cases
![image](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/master/docs/ProjectDocuments/Test%20Plan%20Document/tc1.PNG)
![image](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/master/docs/ProjectDocuments/Test%20Plan%20Document/tc2.PNG)
![image](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/master/docs/ProjectDocuments/Test%20Plan%20Document/tc3.PNG)
![image](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/master/docs/ProjectDocuments/Test%20Plan%20Document/tc4.PNG)
<a name="5.2"/>

## 5.2 Database (DBS) 
<a name="5.2.1"/>

### 5.2.1  Subfeatures To Be Tested
<a name="5.2.1.1"/>


#### 5.2.1.1 Database Queries (DBS.DBQRY)
This is not a user-side feature. Database queries are handled in backend of our program. 
<a name="5.2.2"/>


### 5.2.2 Test Cases
![image](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/master/docs/ProjectDocuments/Test%20Plan%20Document/5.2.2.PNG)
<a name="5.3"/>


## 5.3 Machine Learning Program (MLP) 
<a name="5.3.1"/>


### 5.3.1 Subfeatures To Be Tested 
<a name="5.3.1.1"/>


#### 5.3.1.1 Cosine Similarity (MLP.COSIM) 
This is not a user-side feature. Cosine similarity algorithm works on Python script.
<a name="5.3.2"/>


 ### 5.3.2 Test Cases
![image](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/master/docs/ProjectDocuments/Test%20Plan%20Document/5.3.2.PNG)
<a name="6"/>


# 6.  Detailed Test Cases
<a name="6.1"/>

## 6.1 GUI.LOGIN_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.9.PNG?raw=true)
<a name="6.2"/>

## 6.2 GUI.RGSTR_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.2.PNG?raw=true)
<a name="6.3"/>

## 6.3 GUI.ASAQ_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.3.PNG?raw=true)
<a name="6.4"/>

## 6.4 GUI.LOGT_BTN.01 
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.4.PNG?raw=true)
<a name="6.5"/>

## 6.5 GUI.PROF_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.5.PNG?raw=true)
<a name="6.6"/>

## 6.6 GUI.ADP_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.6.PNG?raw=true)
<a name="6.7"/>

## 6.7 GUI.CTGRS_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.7.PNG?raw=true)
<a name="6.8"/>

## 6.8 GUI.NOTIF_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.8.PNG?raw=true)
<a name="6.9"/>

## 6.9 GUI.LIKE_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.9.PNG?raw=true)
<a name="6.10"/>

## 6.10 GUI.DLIKE_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.10.PNG?raw=true)
<a name="6.10"/>

## 6.11 GUI.PROFE_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.11.PNG?raw=true)
<a name="6.12"/>

## 6.12 GUI.ADPIN_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.12.PNG?raw=true)
<a name="6.13"/>

## 6.13 GUI.ADPGS_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.13.PNG?raw=true)
<a name="6.14"/>

## 6.14 GUI.ADPUS_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.14.PNG?raw=true)
<a name="6.15"/>

## 6.15 GUI.ADPQS_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.15.PNG?raw=true)
<a name="6.16"/>

## 6.16 GUI.ADPCT_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.16.PNG?raw=true)
<a name="6.17"/>

## 6.17 GUI.ADPCM_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.17.PNG?raw=true)
<a name="6.18"/>

## 6.18 GUI.ADPDB_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.18.PNG?raw=true)
<a name="6.19"/>

## 6.19 GUI.QLINK_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.19.PNG?raw=true)
<a name="6.20"/>

## 6.20 GUI.QUSCO_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.20.PNG?raw=true)
<a name="6.21"/>

## 6.21 GUI.QTAGS_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.21.PNG?raw=true)
<a name="6.22"/>

## 6.22 GUI.QUPAN_BTN.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-AI-Customer-Support/blob/master/docs/ProjectDocuments/Test%20Plan%20Document/6.22.PNG?raw=true)








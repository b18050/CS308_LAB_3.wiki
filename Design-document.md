## <center> The Text Analyser Project </center>

### <center> Design Document </center>

Version | Date | Author(s) | Description
------- | ----- | ------------------------| ------------------- 
v1.0    | 03/11/20 | Zaidan Bhat (B18040) | Initial version
 | | | Aakash Maurya (B18042) | 
 | | | Chandan Prakash (B18050) | 
 | | | Kalyani Kumari (B18063) | 
 | | | Mohit Kumar (B18072) | 



#### Table of Contents
1. Introduction <br>
    1.1. Design Overview<br>
    1.2. Intended Audience	<br>
    1.3. References	<br>
2. Detailed Design	<br>
    2.1. Architecture	<br>
            <uL> 
                <li> Components </li>
                <li> Interfaces	</li>
            </ul>
    2.2. Algorithms and Data Structures	<br>
    2.3. External Data	<br>
            <uL>
                <li> Databases	</li>
                <li> Files	</li>
            </ul>
    2.4. Performance	<br>
    2.5. Test Scripts <br>

### Introduction
This project can be used to analyse texts. It can be used to find out simple statistics of words in a text file. The project also visualises its data using histograms. Text files can be updated while the program is running i.e. the project works dynamically. 

#### 1.1 Design Overview
The product is based on a GUI interface developed using python. It works on text data provided by user as input file.
It has an easy-to-use Web interface for all users.

#### 1.2 Intended Audience
This document is intended for software managers, coders and testers.

#### 1.3 References

[1] Dr. Padmanabhan Rajan, The Text Analyzer project, IIT Mandi, 03/10/2020. <br>
[2] What is Python GUI?, https://docs.python.org/3/library/tkinter.html.<br>
[3] Handle files in python, https://docs.python.org/3/library/logging.handlers.html <br>
[4] Data visulaisation, Data Structures Using Python, O'Reilly<br>
[5] Stop words, nltk <br>

### 2 Detailed Design
For rapid implementation and future expansion, the python toolkit is used as the platform for Text Analyzer (Ref. [2]).

#### 2.1 Architecture
The Text Analyzer architecture (Fig. 1) conforms to the multi-tier, service-oriented architecture of Python (Ref. [3]).

### Components

### Interfaces

#### 2.2 Algorithms and Data Structures
There are no significant algorithms developed for this product.  The only important data structure is a array of strings used to hold frequency of words. To remove common words, stop words from nltk library is used (Ref. [5]).

#### 2.3 External Data
Stopwords
Text Analyzer does not use any database tables.  It stores words and their frequency.

Files

Text Analyzer uses the configuration and text files provided by user.  It also needs a text file which contain keywords to perform specific analysis on those keywords. This is an optional use or an extension to the project.

#### 2.4 Performance
 
#### 2.5 Test Scripts
 PAGH Clinical Data Management System

## 1. Project Overview
This project is the **PAGH Clinical Data Management System**.  
It is used to:
- Connect to a remote FTP server
- Download new CSV files
- Validate the files using rules
- Store valid files in an archive folder
- Log invalid files in an error log
- Provide a simple user interface (UI) for users

The system is developed using **Python**, **Test-Driven Development (TDD)**, and **Object-Oriented Programming (OOP)**.


## 2. Programming Paradigms Used

### 2.1 Imperative Programming
Used for:
- Downloading files
- Reading CSV files line by line
- Moving files into folders

### 2.2 Object-Oriented Programming (OOP)
Used for:
- FTP processing class
- CSV validation class
- User Interface class

### 2.3 Functional Programming
Used for:
- Validation rules
- Data checking functions

This mixed approach makes the system easy to maintain and reusable.

3. Algorithms and Data Structures

| Task | Algorithm | Data Structure |
|------|-----------|----------------|
| File search | Linear search | List |
| New file check | Membership test | Set |
| CSV record storage | Row iteration | List |
| Duplicate checking | Hash lookup | Set |
| Error counting | Aggregation | Dictionary |

Examples used in Python:
- Lists for linear processing
- Sets for fast membership checks
- Dictionaries for error tracking

 4. Test-Driven Development (TDD)

The system follows **TDD**:
1. Write a test
2. Run the test (fail)
3. Write code
4. Run the test (pass)
5. Repeat

### Test Pyramid Used:
- **Unit Tests** – test CSV rules
- **Integration Tests** – test FTP + validation
- **System Tests** – test full UI

Each CSV file is checked using small and separate validation rules.

5. System Functions

The system performs the following steps:

1. Search the remote FTP server  
2. Download unseen (new) files  
3. Apply discrete validation checks  
4. Store valid files in the archive folder  
5. Store invalid files in the error folder  
6. Log errors in an error log file  

6. Validation Rules for CSV Files
Each CSV file is checked for:
- Correct file name format
- Correct header format
- Correct number of fields
- Valid dates
- Positive dosage value
- Allowed outcome values
- Duplicate records

Only fully valid files are archived.

 7. User Interface (UI)
The UI provides:
- FTP login form
- Server file list
- Search bar
- Validate button
- Process button
- Activity log
- Progress bar

The UI follows:
- Nielsen’s heuristics
- Shneiderman’s Eight Golden Rules
- HCI best practices

 8. Design Pattern Used
The system uses the **MVC (Model–View–Controller)** design pattern:

- **Model** – FTP and validation logic
- **View** – Graphical user interface
- **Controller** – User actions and button events

This improves:
- Code reuse
- Maintenance
- System stability


9. Folder Structure


 10. How to Run the System

1. Install Python  
2. Open terminal or command prompt  
3. Run the program:


4. Enter FTP details  
5. Click **Connect**
6. Select a file
7. Click **Validate** or **Process**

 11. Benefits of the System
- Fast file processing
- High data accuracy
- Automatic error handling
- Easy to use UI
- Follows software engineering best practices

 12. Conclusion
This project demonstrates:
- Correct use of programming paradigms
- Correct pairing of algorithms and data structures
- Successful use of TDD
- Good UI and HCI design
- Use of a common design pattern

The system is safe, efficient, and ready for real hospital use.



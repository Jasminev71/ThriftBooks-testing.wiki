# Search Bar Test Cases

Below are all automated and manual test cases for the ThriftBooks Search Bar component.

---

<details>
<summary><strong>SB-01: [ThriftBooks.com] Basic Search</strong></summary>

### **Description**  

This test case is to ensure that the Search Bar functions using a basic query and returns results on the results page.
### **Test Scenario**  

The user will use the search bar to query a book title and ensure that no errors occur
### **Preconditions**  

* Navigate to [www.ThriftBooks.com](http://www.thriftbooks.com/)
### **Test Steps**  
1. In the search bar, enter the book title 
2. press enter 

### **Expected Results**  
The user should be taken to the search result page and see a list of books related to the entered title. 

</details>

---

<details>
<summary><strong>SB-02: [ThriftBooks.com] Search By Author Name </strong></summary>

### **Description**  

This test will ensure that the search bar works when using an author name instead of using a title
### **Test Scenario**  
The user will verify that search results return books related to the author search query
### **Preconditions**  

* Navigate to http://www.thriftbooks.com/
### **Test Steps**  

1. In the search bar, enter a known author's name 
2. press enter
### **Expected Result**  
The result page should include books written by the entered author. 

</details>

---

<details>
<summary><strong>SB-03: [ThriftBooks.com] Search by ISBN-10</strong></summary>

### **Description**  
This test case is to ensure that end users can look up books using the ISBN-10 number and get the correct book back

### **Test Scenario**  
The user will enter a valid ISBN to verify that the website returns the matching book details page
### **Preconditions**  
* Navigate to [www.ThriftBooks.com](http://www.thriftbooks.com/)

### **Test Steps**  
1. In the search bar, enter the ISBN
2. Press Enter

### **Expected Result**  
The search bar should automatically take the user to the book detail page and not the search results page.

</details>

---

<details>
<summary><strong>SB-04: [ThriftBooks.com] Invalid query results </strong></summary>

### **Description**  
This test case will verify that the system will show no results when the user inputs an invalid string using the search field. 

### **Test Scenario**  
User will enter an invalid title to confirm that the website returns a no results page.
### **Preconditions**  

* Navigate to http://www.thriftbooks.com/  


### **Test Steps**  
1. In the top right corner, click on the search bar 

2. Enter an invalid string

3. Press Enter

### **Expected Result**  
The results page should display “We couldn't find a match for invalid string.”

</details>

---

<details>
<summary><strong>SB-05: [ThriftBooks.com] Empty search queries – </strong></summary>

### **Description**  

This test case will check if the website behaves as expected when the search query is empty.
### **Test Scenario**  
The user will attempt to submit an empty search to confirm that the correct default page is returned. 
### **Preconditions**  

* http://www.thriftbooks.com/
### **Test Steps**  
1. On the top right of the page, click on the search bar

2. Press enter

3. Observe default results

### **Expected Result**  

The search results page will show default results while staying stable. 
</details>

---

<details>
<summary><strong>SB-06: [ThriftBooks.com] Search bar using special characters  – </strong></summary>

### **Description**  
This test will verify that the search bar can handle special characters without returning errors.

### **Test Scenario**  
The user will search using a string of special characters 
### **Preconditions**  

* Navigate to http://www.thriftbooks.com/
### **Test Steps**  

1. In the top right corner, press the search bar

2. Enter special characters

3. Press enter
### **Expected Result**  

The search results page should return “We couldn't find a match for "#$^*()".” and the result page remains stable. 
</details>

---

<details>
<summary><strong>SB-07: [ThriftBooks.com] Extra spacing between search queries – </strong></summary>

### **Description**  

This test ensures that the search bar ignores unnecessary whitespace and returns accurate results.
### **Test Scenario**  
The user will enter a valid book title or author with two spaces in the front and back to verify that the search handles white spaces correctly. 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/

### **Test Steps**  
1. In the top right corner, press the search bar

2. Enter the Query with two spaces in front of the title and behind the title

Example: “  Mistborn  “

3. Press enter 

### **Expected Result**  

The search results page should return the same results as the title without whitespaces
</details>

---

<details>
<summary><strong>SB-08: [ThriftBooks.com] Inconsistent case cap in search  – </strong></summary>

### **Description**  
This test confirms that the search result will remain accurate regardless of letter caps randomly inserted in the book title 

### **Test Scenario**  
The user will enter a title with mixed cases to ensure that the search bar ignores the inconsistencies. 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/

### **Test Steps**  
1. In the top right corner, press the search bar

2. Enter the book title with inconsistent upper/lower case letters

Example: “MiStBoRn”

3. Press Enter

### **Expected Result**  

Results should return the same as the regular cap spelling of the book title on the results page
</details>

---

<details>
<summary><strong>SB-09: [ThriftBooks.com] Single character search


 – </strong></summary>

### **Description**  
This test is to ensure the website can handle a broad search using a single character.



### **Test Scenario**  
The user will only enter a single character 


### **Preconditions**  
* Navigate to http://www.thriftbooks.com/

### **Test Steps**  

1. On the top, press on the search bar

2. Enter a single character

3. Press enter
### **Expected Result**  

A broad set of results containing the single character should appear on the results page

</details>

---

<details>
<summary><strong>SB-10: [ThriftBooks.com] Long search query– </strong></summary>

### **Description**  
This test is to ensure that the search bar handles extremly long input with expereining a UI failure

### **Test Scenario**  
User will enter a verly long string to confirm that website remains stable under extreme input
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/

### **Test Steps**  

1. On the top of the page, press on the search bar

2. Enter a long string( 250+ characters)

3. Press enter 
### **Expected Result**  
The website should handle the user input without freezing, crashing, or returning errors, and display a “We couldn't find a match for” message.

</details>

---

# Format Selection Test Cases
Below are all automated and manual test cases for the ThriftBooksFormat Selection Button components.

---

<details>
<summary><strong>FS-01: [ThriftBooks.com] Default format selection </strong></summary>

### **Description**  
This test verifies that a default format is automatically selected when the book detail page is opened
### **Test Scenario**  
The user will open the book details page to confirm that at least one format option is pre-selected. 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   

* A book detail page is open.

### **Test Steps**  
1. Observe the format selection area 

### **Expected Results**  

One format button is selected by default when the page initially loads. 
</details>

---

<details>
<summary><strong>FS-02: [ThriftBooks.com] Change Selected Format</strong></summary>

### **Description**  
This test will verify that users are able to change the selected format when multiple options are available. 
### **Test Scenario**  
The user will select a different format from the default to ensure that the selection is behaving as expected. 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   
*A book detail page opened
### **Test Steps**  
1. Observe  which format is the default on the book detail page
2. Click on a different format button 

### **Expected Results**  

The user should be able to observe a new format selected by the button being highlighted, and the previously selected format is no longer highlighted.  
</details>

---
<details>
<summary><strong>FS-03: [ThriftBooks.com] Price and details update </strong></summary>

### **Description**  
This test will verify that prices and book details update correctly when the user changes the selected format. 
### **Test Scenario**  
The user will select another available format and verify that the price and details update with the new format
### **Preconditions**  

* Navigate to http://www.thriftbooks.com/   
*A book page detail page opened
### **Test Steps**  
1. Observe the current price of the default selected format
2. Click on a different format button
3. Observe the price and detail change

### **Expected Results**  
The book price, condition, and availability information should update to reflect the new selected format button, with current information being shown. 
</details>

---
<details>
<summary><strong>FS-04: [ThriftBooks.com] One format selection at a time </strong></summary>

### **Description**  
This test confirms that only one format button can be selected at once, and that multiple buttons cannot be selected at once. 
### **Test Scenario**  
The user will click multiple format buttons to verify that selection cannot be more than one at a time. 
### **Preconditions**  

* Navigate to http://www.thriftbooks.com/  

* A book detail page opened
### **Test Steps**  
1. Observe default format
2. Click on a different available format button 
3. Click on the next format button 
4. Click on the last format button

### **Expected Results**  

Anytime that the user chooses a different format, the previous formats are automatically unselected.
</details>

---
<details>
<summary><strong>FS-05: [ThriftBooks.com] Format consistency throughout checkout</strong></summary>

### **Description**  
This test is to ensure that when a user changes to a different format before adding a book to the cart, the chosen format is consistent on the checkout page
### **Test Scenario**  
The user will select a format different than the default and then add the book to the cart to verify that the chosen format is consistent.
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   
* Open a book’s details page
### **Test Steps**  
1. Select a different format from the default 
2. Select a different format 
3. Click Add to Cart on the right of the page
4. Open and verify the book details in the cart

### **Expected Results**  

The book should reflect the last chosen format before it was added to the cart. 
</details>

---
<details>
<summary><strong>FS-06: [ThriftBooks.com] Disabled format tags cannot be selected</strong></summary>

### **Description**  
This test is to ensure that users are unable to select an unavailable format 
### **Test Scenario**  
The user will attempt to click on a disabled formatting option 
### **Preconditions**  

* Navigate to http://www.thriftbooks.com/   

* A book detail page is open
### **Test Steps**  
1. On the “select format” section of the book details page, click on an unavailable format button
2. Observe results

### **Expected Results**  

Clicking on a disabled format button should not allow the button to be selected. 
</details>

---



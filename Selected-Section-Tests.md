# Filter Tags testing on the Selected Section of the results page Test Cases
Below are all automated and manual test cases for the ThriftBooks Selected Section components.

---

<details>
<summary><strong>SS-01: [ThriftBooks.com] Basic Filter tag </strong></summary>

### **Description**  
This test case is to ensure that when a filter is used, it is applied correctly on the selected section of the results page
### **Test Scenario**  
The user will select a filter to confirm that the correct information is displayed 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   

* The user will look up an existing book title and land on the results page

### **Test Steps**  
1. On the search results page, locate the filter panel on the left
2. Apply a filter 
3. Observe the “selected” section of the panel
### **Expected Results**  
A filter tag should be displayed on the “selected” section. 

</details>

---
<details>
<summary><strong>SS-02: [ThriftBooks.com] Results match Selected Filter</strong></summary>

### **Description**  
This test is to ensure that when a user applies a filter tag, the book inventory reflects it
### **Test Scenario**  
The user will apply a filter and verify that all visible results match filter criteria 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   

* The user will look up an existing book title and land on the results page

### **Test Steps**  
1. Apply the format filter to the selected section 
2. Review several books shown in the search results page
3. Check that the format button is correct for the applied filter

### **Expected Results**  

Book results should match the selected filter, and no items outside of the filter criteria should appear. 
</details>

---
<details>
<summary><strong>SS-03: [ThriftBooks.com]  Using multiple filter tags </strong></summary>

### **Description**  
This test verifies that each applied filter will generate a correct and separate filter tag displayed on the “selected” section. 
### **Test Scenario**  
The user will apply more than one filter to confirm that multiple tags are displayed. 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   

* The user will look up an existing book title and land on the results page

### **Test Steps**  
1. Apply one filter from the format section 

2. Apply one filter from the conditions selection

3. Observe the selected section of the results page


### **Expected Results**  
Three tags should be displayed on the selected section, and this would indicate that all filters are applied and are active. 

</details>

---
<details>
<summary><strong>SS-04: [ThriftBooks.com] Remove a single Filter tag </strong></summary>

### **Description**  
This test will ensure that users can remove a single filter using the x icon, and not clear the entire selected filter section. 
### **Test Scenario**  
The user will apply more than one filter, then remove a singular filter from the selected section 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   

* The user will look up an existing book title and land on the results page

*Multiple filter tags applied to the selected section 

### **Test Steps**  
1. Click on the X at the top of a single filter tag

2. Observe the remaining active filter tags 

### **Expected Results**  
The removed tag should no longer be active, and the other selected filter tags are intact and displayed correctly.

</details>

---
<details>
<summary><strong>SS-05: [ThriftBooks.com] Clear all filter tags </strong></summary>

### **Description**  
The test is to ensure that the Clear button is functional and removes all applied filters at once.
### **Test Scenario**  
The user will select the “Clear” button at the top of the “Selected” section of the panel 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   

* The user will look up an existing book title and land on the results page
* Multiple tags are selected
### **Test Steps**  
1. Click on the “Clear” option near the filter tags section

2. Observe the Selected section

### **Expected Results**  

All filter tags should be unapplied from the “Selected” section, and the results page should reflect default results 

</details>

---
<details>
<summary><strong>SS-06: [ThriftBooks.com] Filter tags are preserved when navigating back</strong></summary>

### **Description**  
This test is to ensure that the filter tags are preserved and remain active when a user navigates back to the results page from the book detail page
### **Test Scenario**  
The User will apply more than one filter, then open a book detail page, and then use the browser back button 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   

* The user will look up an existing book title and land on the results page
*The user will apply filter tags from the selected panel on the left
### **Test Steps**  
1. Click on a book from the results page 

2. Use the browser back button to return to the results page

3. Observe selected filters


### **Expected Results**  
The selected filter tags should remain intact, active, and displayed on the “Selected” section. 

</details>

---
<details>
<summary><strong>SS-07: [ThriftBooks.com]  No duplication tags </strong></summary>

### **Description**  
This test is to verify that the same filter tag cannot be applied again, and is not able to create a  duplication tag when selected again 
### **Test Scenario**  
The user will attempt to reapply an already active filter displayed on the “selected” section of the left panel 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   

* The user will look up an existing book title and land on the results page
*Apply more than one filter tag 
### **Test Steps**  
1. Identify a filter that is already displayed on the “Selected” section

2. Attempt to reapply one of the already active filter tags

3. Observe the “Selected” section 


### **Expected Results**  

When a user tries to reapply an already active filter tag, it should automatically remove the tag from the “Selected” section rather than making a duplicate. 
</details>

---
<details>
<summary><strong>SS-08: [ThriftBooks.com] No results display correct fitler tags</strong></summary>

### **Description**  
This test is to ensure that filters in the “Selected” section behave as expected, even when they produce zero matching results 
### **Test Scenario**  
The user will apply filters that result in no search matches to verify that the website UI displays “0 results” correctly 
### **Preconditions**  
* Navigate to http://www.thriftbooks.com/   

* The user will look up an existing book title and land on the results page

### **Test Steps**  
1. The user will apply tags until the search results page displays zero results 

2. Observe the selected section and result message.


### **Expected Results**  

When “0 results are found,” the selected filter tags are active and visible on the “selected” section with no layout issues or errors. 
</details>

---

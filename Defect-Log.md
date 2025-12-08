<details>
<summary><strong>BUG-001 – Selected Filter Tag Overflows Container (UI Defect)</strong></summary>

### **Component**  
 
Selected Section filter Search Tag
### **Description**  

When the user inputs a long query, the selected search tag overflows into the search results page. 
### **Severity**  
Medium 

### **Environment**  

Desktop 11 
Chrome Version: 142.0.3595.94
### **Steps to Reproduce**  

1.Navigate to http://www.thriftbooks.com/   

2.Enter a 250+ character query in the search bar

3.press enter

4.observe the “Selected” filter tage under the no results message
### **Expected Result**  

The filter should stay inside the “Selected” boundary by wrapping the tag down 
### **Actual Result**  

The filter tag overflows beyond its container and stretches across the search results page. 

### **Evidence**  

<img width="1024" height="404" alt="4a88216f-62ae-4812-898c-adbe2761da82" src="https://github.com/user-attachments/assets/996d73a4-a0ba-4bf7-ac58-05af04ee1849" />


</details>




<img width="975" height="227" alt="image" src="https://github.com/user-attachments/assets/b535bcdd-cdc4-439f-9995-121d2887a0a7" />

Version 1.0
Tester: Jasmine Villarreal
 Date: 12/01/2025

Purpose:
	This test plan describes how the three selected components of [thriftbooks.com](http://thriftbooks.com/) will be tested to ensure that they work correctly for end users, meet business requirements, and are stable across supported browsers. 

Scope:
1.	Search bar
2.	Format selection button found on the book detail page
3.	Selected filter tags on the search results page

Test Items
	Search Bar: Global search field on the ThriftBook homepage
	Format Selection Buttons: format choices on the book detail page
	Selected Filter Tag: The tags that appear above search results when filters are applied 
In-Scope
	Testing will focus on key features to ensure that functionality is consistent and that both UI/UX aspects, like layout/labels, are functional, and this will be done using WebDriverIO. Positive and negative test flows will be covered through automated testing, including boundary testing and edge cases. Cross-browser testing will use the latest versions of Chrome, Firefox, and Edge via WebdriverIO configuration. 
Out of Scope:
	The following areas are out of scope for this testing. They will not be included in this testing suite: mobile layout, user account login or create account, payment or checkout flows, back-end database validation, performance testing, or load testing. 
Testing Approach:
	Testing will be automated and will use WebdriverIO to execute all testing types. The initial smoke testing will be automated to confirm that the site is loading correctly and that the critical pages, such as the homepage, search results, queries, and book detail page, are accessible and pass initial testing before deeper testing begins. Positive testing will focus on verifying that each scope component is behaving according to business requirements. Negative testing will use automated inputs, such as using invalid strings, empty values, and special characters, to confirm consistent error handling. Boundary and edge testing will include very short or very long search queries and a combination of filters. Manual testing will be limited to exploratory sessions and quick UI checks to ensure that the website is consistent with no subtle alignments or styling differences, which are not easily captured by automated testing. 

Test Environment
Testing will use the live [Thriftbooks.com](http://thriftbooks.com/) production site using the read-only actions such as searching, filtering, and adding items to the cart without completing checkout. 
Device: Desktop
Framework: WebdriverIO
Test Case Management: Jira

Test Data:
	Testing data will include common search keywords like popular book titles and authors, and an invalid string like “Thisbook123”. Using valid ISBNs will be included, alongside filter format, and other options like price, product type, etc. All this data will be hard-coded values using WebDriverIO. 

[**## Entry/Exit Criteria**]

       Testing will begin when [Thriftbooks.com](http://thriftbooks.com/) is stable and reachable via anonymous browsing. All relevant test cases have been created in Jira, the required browsers are installed and are functioning properly, and the needed test data, such as search queries and filter combinations, have been defined. 
	Testing will be considered complete when all planned test cases have been executed at least once without failing.






















Purpose:
	This test plan describes how the search bar, selected section of results, and format buttons of thriftbooks.com will be tested to ensure that they work correctly for end users, meet business requirements, and are stable across supported browsers. 


Scope:
Search bar
Format selection button found on the book detail page
Selected filter tags on the search results page

Test Items
	Search Bar: Global search field available throughout [thriftbooks.com](http://thriftbooks.com/) 
	Format Selection Buttons: format choices on the book detail page
	Selected Filter Tag: The tags that appear above search results when filters are applied 
In-Scope
Testing will focus on defined scope components and ensure that they function as intended for end users. All expected functional behavior, user interaction, and expected UI/UX responses related to scope components are accounted for. All test cases will run using the WebdriverIO framework. 
Out of Scope:
	The following areas are out of scope for this testing. They will not be included: mobile layout, user account login or create account, payment/checkout flows, back-end database validation, performance testing, or load testing. 
Testing Approach:
	Testing will be automated and will use WebdriverIO to execute all testing types. Beginning with an initial smoke test to confirm that the site is loading correctly and that the critical pages, such as the homepage, search results, queries, and book detail page, are accessible and pass initial testing before deeper testing begins. Positive testing will focus on verifying that each scope component is behaving according to business requirements. Negative testing will use automated inputs, such as using invalid strings, empty values, and special characters, to confirm consistent error handling. Boundary and edge testing will include very short or very long search queries and a combination of filters. Manual testing will be limited to exploratory sessions and quick UI checks to ensure that the website is consistent with no subtle alignments or styling differences, which are not easily captured by automated testing. 

Test Environment
Testing will use the live [Thriftbooks.com](http://thriftbooks.com/) production site using the read-only actions such as searching, filtering, and adding items to the cart without completing checkout. 
Device: Desktop
Framework: WebdriverIO
Test Case Management: Jira

Test Data:
	Test data will include common search keywords like popular book titles and authors, and an invalid string like “Thisbook123”. Using valid ISBNs will be included, alongside filter tags, and other options like price, product type, etc. All this data will be hard-coded values using WebDriverIO. 

Entry/Exit Criteria
	Testing will begin when [Thriftbooks.com](http://thriftbooks.com/) is stable and reachable via anonymous browsing. All relevant test cases have been created in Jira, the required browsers are installed and are functioning correctly, and the needed test data, such as search queries and filter combinations, have been defined. 
	Testing will be considered complete when all planned test cases have been executed at least once without failing.

























Purpose:
	This test plan describes how the search bar, selected section of results, and format buttons of thriftbooks.com will be tested to ensure that they work correctly for end users, meet business requirements, and are stable across supported browsers. 


Scope:
Search bar
Format selection button found on the book detail page
Selected filter tags on the search results page

Test Items
	Search Bar: Global search field available throughout [thriftbooks.com](http://thriftbooks.com/) 
	Format Selection Buttons: format choices on the book detail page
	Selected Filter Tag: The tags that appear above search results when filters are applied 
In-Scope
Testing will focus on defined scope components and ensure that they function as intended for end users. All expected functional behavior, user interaction, and expected UI/UX responses related to scope components are accounted for. All test cases will run using the WebdriverIO framework. 
Out of Scope:
	The following areas are out of scope for this testing. They will not be included: mobile layout, user account login or create account, payment/checkout flows, back-end database validation, performance testing, or load testing. 
Testing Approach:
	Testing will be automated and will use WebdriverIO to execute all testing types. Beginning with an initial smoke test to confirm that the site is loading correctly and that the critical pages, such as the homepage, search results, queries, and book detail page, are accessible and pass initial testing before deeper testing begins. Positive testing will focus on verifying that each scope component is behaving according to business requirements. Negative testing will use automated inputs, such as using invalid strings, empty values, and special characters, to confirm consistent error handling. Boundary and edge testing will include very short or very long search queries and a combination of filters. Manual testing will be limited to exploratory sessions and quick UI checks to ensure that the website is consistent with no subtle alignments or styling differences, which are not easily captured by automated testing. 

Test Environment
Testing will use the live [Thriftbooks.com](http://thriftbooks.com/) production site using the read-only actions such as searching, filtering, and adding items to the cart without completing checkout. 
Device: Desktop
Framework: WebdriverIO
Test Case Management: Jira

Test Data:
	Test data will include common search keywords like popular book titles and authors, and an invalid string like “Thisbook123”. Using valid ISBNs will be included, alongside filter tags, and other options like price, product type, etc. All this data will be hard-coded values using WebDriverIO. 

Entry/Exit Criteria
	Testing will begin when [Thriftbooks.com](http://thriftbooks.com/) is stable and reachable via anonymous browsing. All relevant test cases have been created in Jira, the required browsers are installed and are functioning correctly, and the needed test data, such as search queries and filter combinations, have been defined. 
	Testing will be considered complete when all planned test cases have been executed at least once without failing.























Purpose:
	This test plan describes how the search bar, selected section of results, and format buttons of thriftbooks.com will be tested to ensure that they work correctly for end users, meet business requirements, and are stable across supported browsers. 


Scope:
Search bar
Format selection button found on the book detail page
Selected filter tags on the search results page

Test Items
	Search Bar: Global search field available throughout [thriftbooks.com](http://thriftbooks.com/) 
	Format Selection Buttons: format choices on the book detail page
	Selected Filter Tag: The tags that appear above search results when filters are applied 
In-Scope
Testing will focus on defined scope components and ensure that they function as intended for end users. All expected functional behavior, user interaction, and expected UI/UX responses related to scope components are accounted for. All test cases will run using the WebdriverIO framework. 
Out of Scope:
	The following areas are out of scope for this testing. They will not be included: mobile layout, user account login or create account, payment/checkout flows, back-end database validation, performance testing, or load testing. 
Testing Approach:
	Testing will be automated and will use WebdriverIO to execute all testing types. Beginning with an initial smoke test to confirm that the site is loading correctly and that the critical pages, such as the homepage, search results, queries, and book detail page, are accessible and pass initial testing before deeper testing begins. Positive testing will focus on verifying that each scope component is behaving according to business requirements. Negative testing will use automated inputs, such as using invalid strings, empty values, and special characters, to confirm consistent error handling. Boundary and edge testing will include very short or very long search queries and a combination of filters. Manual testing will be limited to exploratory sessions and quick UI checks to ensure that the website is consistent with no subtle alignments or styling differences, which are not easily captured by automated testing. 

Test Environment
Testing will use the live [Thriftbooks.com](http://thriftbooks.com/) production site using the read-only actions such as searching, filtering, and adding items to the cart without completing checkout. 
Device: Desktop
Framework: WebdriverIO
Test Case Management: Jira

Test Data:
	Test data will include common search keywords like popular book titles and authors, and an invalid string like “Thisbook123”. Using valid ISBNs will be included, alongside filter tags, and other options like price, product type, etc. All this data will be hard-coded values using WebDriverIO. 

Entry/Exit Criteria
	Testing will begin when [Thriftbooks.com](http://thriftbooks.com/) is stable and reachable via anonymous browsing. All relevant test cases have been created in Jira, the required browsers are installed and are functioning correctly, and the needed test data, such as search queries and filter combinations, have been defined. 
	Testing will be considered complete when all planned test cases have been executed at least once without failing.
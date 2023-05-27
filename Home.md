# A brief description of the association
### Organization: Beit Safafa Community Administration

The "Beit Safafa" administrative council is an association that operates from a sense of social and economic responsibility toward the residents of Beit Safafa. They support the residents' initiatives and democratic activism in accordance with their needs and desires, based on mutual responsibility, shared partnership, and community partnership with them and with partner institutions in town. They build community strategies to develop and improve local services, especially in the areas of education, infrastructure, and various aspects of life, by providing supportive programs, activities, and events that are cultural, educational, health-related, religious, sports-related, environmental, social, and voluntary for various age groups in a comfortable and suitable environment that empowers individuals, enhances their status and capabilities, and promotes their sense of belonging. This is achieved through the management of the council and its staff who serve the local community for the benefit of improving the quality of life.

***

# The purpose of the project
Our goal in this project is to convert the site that the organization has already created into an application that is more interactive and more dynamic than the site, while also adding more features that are not available on the site, one of the most important features that we plan to add, is to have the main front page show on-going events, and a news feed for any updates in their organization.

***

# Requirements 
## Functional Requirements:

* User registration: The app must allow users to create an account with their personal information and login credentials.
* Course listing: The app should display a list of available courses, with detailed information about each course.
* Payment processing: The app should enable users to make payments for courses via a secure payment gateway.
* Event notifications: The app should notify users about ongoing events through push notifications.
* Latest events display: The app should display the latest events on the front page of the app.

## Non-Functional Requirements:

* Security: The app must ensure the security of user data and payment information.
* Usability: The app should be easy to use, with an intuitive interface and clear instructions.
* Performance: The app should be responsive and able to handle a large number of users and transactions.
* Reliability: The app should be reliable, with minimal downtime and a high level of availability.

***

# Use Cases
![image](https://user-images.githubusercontent.com/78118809/233849461-f2509c64-2f45-4942-a3ed-08570ef8fe42.png)


***

# Use Case Template

* ## List Courses

**Description:**

The user wants to view a list of available courses in the app.

**Actors:**

User

**Pre-conditions:**

The user is logged in to their account.

**Post-conditions:**

The user can view the list of available courses.

**Main Flow:**

1. The user selects the "Courses" option from the app's main menu.
2. The app retrieves the list of available courses from the database.
3. The app displays the list of courses to the user, including their name, description, and price.
4. The user can click on a course to view more details about it.

**Alternate Flows:**

If there are no courses available, the app displays a message to the user indicating that no courses are currently available.

***


* ##   View Ongoing Events
**Description:**

The user wants to view a list of ongoing events in the app.

**Actors:**

User

**Pre-conditions:**

The user is logged in to their account.

**Post-conditions:**

The user can view the list of ongoing events.

**Main Flow:**

1. The user selects the "Events" option from the app's main menu.
2. The app retrieves the list of ongoing events from the database.
3. The app displays the list of events to the user, including their name, description, and date/time.
4. The user can click on an event to view more details about it.

**Alternate Flows:**

If there are no ongoing events available, the app displays a message to the user indicating that no events are currently ongoing.

***

* ## Edit Course Details
**Description:**

The admin wants to edit the details of a course, such as its name, description, price, and schedule.

**Actors:**

Admin

**Pre-conditions:**

The admin is logged in to their account and has access to the course editing functionality.

**Post-conditions:**

The course details have been updated in the app's database.

**Main Flow:**

1. The admin selects the "Edit Courses" option from the app's main menu.
2. The app displays a list of available courses.
3. The admin selects the course they want to edit from the list.
4. The app displays the current details of the selected course.
5. The admin modifies the desired details of the course.
6. The app validates the changes and updates the course details in the database.
7. The app displays a confirmation message to the admin.

**Alternate Flows:**

If the admin tries to modify a field that is not allowed to be edited, the app displays an error message and does not update the course details.
If the admin cancels the editing process, the app returns to the course list without saving any changes.

***

* ## Register for User

**Description:**

The user wants to register for an account in the app.

**Actors:**

User

**Pre-conditions:**

None

**Post-conditions:**

The user has successfully registered and can now log in to their account.

**Main Flow:**

1. The user selects the "Register" option from the app's login page.
2. The app prompts the user to enter their personal information, including their name, phone number, email address, and password.
3. The user enters their information and submits the form.
4. The app verifies the user's information and creates a new account for the user.
5. The app displays a confirmation message to the user and redirects them to the login page.


**Alternate Flows:**

If the user enters invalid or incomplete information, the app displays an error message and prompts the user to correct their information.


# Risk Assessment


 
 #| Risk Type | Risk | Severity (1-3) | Probability (1-3) | Response / Prevention Program
-- | -- | -- | -- | -- | --
1 | Technical | Third-party library compatibility issues | 3 | 2 | Conduct thorough compatibility testing of third-party libraries, keep them updated, and have fallback options in case of incompatibilities
2 | Security | Data breaches or unauthorized access | 3 | 2 | Implement strong security measures, such as encryption, secure user authentication, and regular security audits; ensure proper data backup and recovery processes
3 | Performance | App slowdown or responsiveness issues | 2 | 3 | Optimize code and app performance, conduct performance testing, and regularly monitor and analyze app performance metrics
4 | User Acceptance | Low user adoption or engagement | 2 | 2 | Conduct user research, gather feedback, and iterate on the app to meet user expectations and improve user experience; invest in effective marketing and user onboarding strategies
5 | Usability | Poor user experience or navigation | 2 | 3 | Conduct user testing and gather feedback to improve app usability, implement intuitive navigation patterns, and provide clear instructions or tutorials for new users
6 | Legal | Non-compliance with data protection laws | 3 | 2 | Stay updated with relevant data protection regulations, implement necessary privacy measures, obtain user consent for data collection, and regularly review and update privacy policies

| Test ID | Test Description | Pre Condition | Test Steps | Test Data (inputs) | Expected Result | Actual Results | Pass/Fail |
|---------|-----------------|---------------|------------|--------------------|-----------------|----------------|-----------|
| ID 1    | Description 1   | Condition 1   | Steps 1    | Data 1             | Expected 1      | Actual 1       | Pass      |
| ID 2    | Description 2   | Condition 2   | Steps 2    | Data 2             | Expected 2      | Actual 2       | Fail      |
| ID 3    | Description 3   | Condition 3   | Steps 3    | Data 3             | Expected 3      | Actual 3       | Pass      |
| ID 4    | Description 3   | Condition 3   | Steps 3    | Data 3             | Expected 3      | Actual 3       | Pass      |
| ID 5    | Description 3   | Condition 3   | Steps 3    | Data 3             | Expected 3      | Actual 3       | Pass      |
| ID 6    | Description 3   | Condition 3   | Steps 3    | Data 3             | Expected 3      | Actual 3       | Pass      |
| ID 7   | Description 3   | Condition 3   | Steps 3    | Data 3             | Expected 3      | Actual 3       | Pass      |
| ID 8    | Description 3   | Condition 3   | Steps 3    | Data 3             | Expected 3      | Actual 3       | Pass      |
| ID 9    | Description 3   | Condition 3   | Steps 3    | Data 3             | Expected 3      | Actual 3       | Pass      |
| ID 10    | Description 3   | Condition 3   | Steps 3    | Data 3             | Expected 3      | Actual 3       | Pass      |






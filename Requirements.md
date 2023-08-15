# 3. Specific requirements

# 3.1. External interfaces
## Registration Form
* a) Name: User Registration Form
* b) Description: This interface enables new users to register for the system by providing their personal information and contact details.
* c) Source: New users accessing the web application.
* d) Valid Range, Accuracy, and/or Tolerance: User-provided information must adhere to defined data validation rules.
* e) Units of Measure: N/A
* f) Timing: Users can access the registration form at any time.
* g) Relationships to Other Inputs/Outputs: This input may trigger account creation and generate confirmation emails.
* h) Screen Formats/Organization: User-friendly form with labeled fields and validation messages.
* i) Window Formats/Organization: N/A
* j) Data Formats: Form input fields include text, email, date, etc.
* k) Command Formats: N/A
* l) End Messages: Upon successful registration, a confirmation message is displayed.

## Player Profile Display
* a) Name: Player Profile Display
* b) Description: This interface shows the detailed profile of a player, including personal information, enrollment status, and statistics.
* c) Source: User or administrator accessing player profiles.
* d) Valid Range, Accuracy, and/or Tolerance: Data accuracy is maintained as per user input or administrator update.
* e) Units of Measure: N/A
* f) Timing: Profiles are displayed upon user or administrator request.
* g) Relationships to Other Inputs/Outputs: May link to transaction history, statistics, and messaging functionalities.
* h) Screen Formats/Organization: Neatly organized profile layout with relevant sections.
* i) Window Formats/Organization: N/A
* j) Data Formats: Displayed data includes text, numbers, dates, and images.
* k) Command Formats: N/A
* l) End Messages: N/A

## Payment Confirmation
* a) Name: Payment Confirmation
* b) Description: This interface confirms successful payment processing for player registration fees.
* c) Source: Payment system upon successful transaction completion.
* d) Valid Range, Accuracy, and/or Tolerance: Ensures accurate transaction amount and payment details.
* e) Units of Measure: Currency (e.g., USD, EUR)
* f) Timing: Displayed immediately after successful payment.
* g) Relationships to Other Inputs/Outputs: Links to player profiles and enrollment status.
* h) Screen Formats/Organization: Simple confirmation message with payment details.
* i) Window Formats/Organization: N/A
* j) Data Formats: Displayed payment information includes text and numbers.
* k) Command Formats: N/A
* l) End Messages: N/A

## Tournament Schedule Display
* a) Name: Tournament Schedule Display
* b) Description: This interface shows upcoming tournament and match schedules for players, administrators, and staff.
* c) Source: Users or administrators accessing the schedule section.
* d) Valid Range, Accuracy, and/or Tolerance: Ensures accurate dates, times, and locations of events.
* e) Units of Measure: Date and time formats (e.g., DD/MM/YYYY, HH:MM AM/PM)
* f) Timing: Schedule is accessible at all times, with real-time updates.
* g) Relationships to Other Inputs/Outputs: Links to event details, team information, and player profiles.
* h) Screen Formats/Organization: Calendar-style layout with event details and filters.
* i) Window Formats/Organization: N/A
* j) Data Formats: Displayed schedule information includes text, dates, and times.
* k) Command Formats: N/A
* l) End Messages: N/A

## Messaging System
* a) Name: Messaging System
* b) Description: This interface allows users, administrators, and staff to send and receive messages within the application.
* c) Source: Users or administrators initiating messages.
* d) Valid Range, Accuracy, and/or Tolerance: Ensures proper message formatting and content.
* e) Units of Measure: N/A
* f) Timing: Messages can be sent and received in real-time.
* g) Relationships to Other Inputs/Outputs: Linked to user profiles and event notifications.
* h) Screen Formats/Organization: User-friendly chat-style interface with message history.
* i) Window Formats/Organization: N/A
* j) Data Formats: Message content includes text and potentially attachments.
* k) Command Formats: N/A
* l) End Messages: N/A


# 3.2. Functions

* **FR01:** The system shall allow all the possible users see the web page.
* **FR02:** The system shall allow players to register to the club.
* **FR03:** The payment system shall be able to make registration payments.
* **FR04**: The player system shall allow the players to view their status and relevant information.
* **FR05**: If the club administration needs to give information to players, the system shall send an alert or message to the registered email or phone.
* **FR06**: If the club administration attempts to search a player, the player system shall display the player information and statistics.
* **FR07**: If players experience technical issues during registration or payment the system should provide a friendly interface to report the issue and receive assistance.
* **FR08**: If a player attempts to register with incomplete information the system should display an error message and prevent registration until all details are provided.
* **FR09**: The system should display to users a board with information or news.
* **FR10**: If the club administration request need to export player data, the system will offer the option to export player statistics to a downloadable file format.
* **FR11**: The system may allow the players and the staff to communicate with an in-app messaging interface.
* **FR12**: If you want to customize the website, the system may allow the user to change the background in the web page between black and white.
* **FR13**: The system shall provide user roles and permissions.
* **FR14**: The payment system shall support multiple payment methods.
* **FR15**: The system shall store registration history.
* **FR16**: The system shall provide multi-language support.
* **FR17**: The system shall integrate social media sharing.
* **FR18**: The system shall implement two-factor authentication.
* **FR19**: If the trainer needs to give information to players, the system shall send an alert or message to the registered email or phone.
* **FR20**: If the players needs to give information to players, the system shall send an alert or message to the registered email or phone.

# 3.3. Usability requirements

* **UR01**: The system shall ensure that players can complete the player registration process within a maximum of 5 minutes, promoting effective onboarding, and reducing time-consuming tasks.

* **UR02**: The interface shall offer intuitive and logically organized navigation, supporting efficient access to desired functionalities for both players and administrators.

* **UR03**: The system shall maintain consistent usability across various devices, including desktop and mobile platforms, to ensure users' satisfaction regardless of the chosen device.

* **UR04**: The system shall prominently present essential information and critical actions related to registration, payment processing, and administrative tasks, reducing the need for users to search for key features.

* **UR05**: The system shall maintain a low error rate, not exceeding 2%, during critical tasks such as payment processing, ensuring users' successful completion of essential actions without encountering significant errors.

# 3.4. Performance requirements
* **PR01**: The system shall support a minimum of 20 terminals accessing the web application simultaneously, ensuring responsive user interaction under standard load conditions.

* **PR02**: The system shall accommodate a minimum of 200 simultaneous users across all functionalities, maintaining smooth user experience without notable performance degradation.

* **PR03**: The system shall handle and process a minimum of 200 player registration transactions and 100 payment transactions per hour during peak load periods, while maintaining a maximum response time of 3 seconds per transaction.

* **PR04**: The system shall promptly display player profiles, statistics, and tournament schedules for a minimum of 100 players, ensuring page load times of no more than 4 seconds for each action.

* **PR05**: The system shall manage a minimum of 1000 player profiles, 500 administrator profiles, and 2000 transaction records while ensuring efficient data retrieval, insertion, and modification operations completed within 1.5 seconds for individual records.

# 3.5. Logical database requirements

* **LDR01**: The database shall store player profiles, including personal information, contact details, and enrollment status. Player information shall be frequently accessed during registration, payment, and administrative tasks.

* **LDR02**: Club administrators shall have read and write access to player data, enabling them to update enrollment status, input statistics, and send notifications. Players shall have read-only access to their profiles.

* **LDR03**: The database shall have entities for "Players," "Administrators," and "Transactions." Players are associated with administrators who manage their data. Transactions link players to payment records.

* **LDR04**: The database shall enforce a unique constraint on player email addresses to prevent duplicate registrations. It shall also ensure that transactions are associated with valid player IDs.

* **LDR05**: The database shall store tournament and match schedules, including dates, locations, and participating teams. This information will be frequently accessed by players, administrators, and staff to coordinate events.


# 3.6. Design constraints
A requirement that limits the options open to a designer of a solution by imposing immovable boundaries and limits (e.g., the system shall incorporate a legacy or provided system element, or certain data shall be maintained in an on-line repository). Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations.

* **DC01**: The system must incorporate the existing user authentication mechanism from the legacy system.

* **DC02**: The system must adhere to data protection regulations without compromising user privacy.

* **DC03**: The system must utilize a third-party payment gateway for payment processing.

* **DC04**: The system's interfaces must be designed to be mobile-responsive.

* **DC05**: Sensitive user data must be encrypted during transmission and storage.

* **DC06**: The system must be designed to accommodate future growth without requiring architectural changes.

* **DC07**: The database design must enforce referential integrity constraints.

* **DC08**: The system must support localization for multiple languages.

* **DC09**: The system's interfaces must work consistently across major web browsers.

* **DC10**: The system must be optimized for acceptable performance levels.

* **DC11**: The system must implement regular data backups and a disaster recovery plan.

* **DC12**: The development process must adhere to the project timeline.


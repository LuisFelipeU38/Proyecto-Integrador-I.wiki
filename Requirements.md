# 3. Specific requirements

# 3.1. External interfaces
Define all inputs into and outputs from the software system. Each interface defined should include the following content: 
* a) Name of item; 
* b) Description of purpose; 
* c) Source of input or destination of output; 
* d) Valid range, accuracy, and/or tolerance;
* e) Units of measure; 
* f) Timing; 
* g) Relationships to other inputs/outputs; 
* h) Screen formats/organization; 
* i) Window formats/organization; 
* j) Data formats; 
* k) Command formats; 
* l) Endmessages.


# 3.2. Functions
Functional requirements describe the system or system element functions or tasks to be performed. Define the fundamental actions that must take place in the software in accepting and processing the inputs and in processing and generating the outputs.

Each team must define at least 20 functional requirements.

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
Define usability (quality in use) requirements. Usability requirements and objectives for the software system include measurable effectiveness, efficiency, and satisfaction criteria in specific contexts of use.

Each team must define at least 5 usability requirements.

# 3.4. Performance requirements
A requirement that defines the extent or how well, and under what conditions, a function or task is to be performed. These are quantitative requirements of system performance and are verifiable individually. Note that there may be more than one performance requirement associated with a single function, functional requirement, or task. Specify both the static and the dynamic numerical requirements placed on the software or on human interaction with the software as a whole. Static numerical requirements may include the following: 
* a) The number of terminals to be supported; 
* b) The number of simultaneous users to be supported; 
* c) Amount and type of information to be handled
Dynamic numerical requirements may include, for example, the numbers of transactions and tasks and the amount of data to be processed within certain time periods for both normal and peak workload conditions.

Each team must define at least 5 performance requirements.


# 3.5. Logical database requirements
Specify the logical requirements for any information that is to be placed into a database, including: 
* a) Types of information used by various functions; 
* b) Frequency of use; 
* c) Accessing capabilities; 
* d) Data entities and their relationships; 
* e) Integrity constraints; 
* f) Data retention requirements. 

Each team must define at least 5 logical database requirements.

* **LDR01**: The database shall store player profiles, including personal information, contact details, and enrollment status. Player information shall be frequently accessed during registration, payment, and administrative tasks.

* **LDR02**: Club administrators shall have read and write access to player data, enabling them to update enrollment status, input statistics, and send notifications. Players shall have read-only access to their profiles.

* **LDR03**: The database shall have entities for "Players," "Administrators," and "Transactions." Players are associated with administrators who manage their data. Transactions link players to payment records.

* **LDR04**: The database shall enforce a unique constraint on player email addresses to prevent duplicate registrations. It shall also ensure that transactions are associated with valid player IDs.

* **LDR05**: The database shall store tournament and match schedules, including dates, locations, and participating teams. This information will be frequently accessed by players, administrators, and staff to coordinate events.


# 3.6. Design constraints
A requirement that limits the options open to a designer of a solution by imposing immovable boundaries and limits (e.g., the system shall incorporate a legacy or provided system element, or certain data shall be maintained in an on-line repository). Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations.


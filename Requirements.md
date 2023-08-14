# 3. Specific requirements
Each requirement shall possess the following characteristics:
Necessary. The requirement defines an essential capability, characteristic, constraint, and/or quality factor. If it is removed or deleted, a deficiency will exist, which cannot be fulfilled by other capabilities of the product or process.
Implementation Free. The requirement, while addressing what is necessary and sufficient in the system, avoids placing unnecessary constraints on the architectural design. The objective is to be implementation independent. The requirement states what is required, not how the requirement should be met.
Unambiguous. The requirement is stated in such a way so that it can be interpreted in only one way. The requirement is stated simply and is easy to understand. 
Consistent. The requirement is free of conflicts with other requirements. 
Complete. The stated requirement needs no further amplification because it is measurable and sufficiently describes the capability and characteristics to meet the stakeholder's need. 
Singular. The requirement statement includes only one requirement with no use of conjunctions. 
Feasible. The requirement is technically achievable, does not require major technological advances, and fits within system constraints (e.g., cost, schedule, technical, legal, regulatory) with acceptable risk. 
Traceable. The requirement is upwards traceable to specific documented stakeholder statement(s) of need, higher tier requirement, or other source (e.g., a trade or design study). The requirement is also downwards traceable to the specific requirements in the lower tier requirements specification or other system definition artefacts. That is, all parent-child relationships for the requirement are identified in tracing such that the requirement traces to its source and implementation. 
Verifiable. The requirement has the means to prove that the system satisfies the specified requirement. Evidence may be collected that proves that the system can satisfy the specified requirement. Verifiability is enhanced when the requirement is measurable.

Requirements should state 'what' is needed, not 'how'. Vague and general terms shall be avoided. They result in requirements that are often difficult or even impossible to verify or may allow for multiple interpretations. The following are types of unbounded or ambiguous terms: 
Superlatives (such as 'best', 'most') 
Subjective language (such as 'user friendly', 'easy to use', 'cost effective') 
Vague pronouns (such as 'it', 'this', 'that') 
Ambiguous adverbs and adjectives (such as 'almost always', 'significant', 'minimal') 
Open-ended, non-verifiable terms (such as 'provide support', 'but not limited to', 'as a minimum')
Comparative phrases (such as 'better than', 'higher quality')
Loopholes (such as 'if possible', 'as appropriate', 'as applicable') 
Negative statements (such as statements of system capability not to be provided)


To describe each requirement, you should use the requirements writing template presented in section 5 Proposing a new requirements specification template (see: Towards a new template for the specification of requirements in semi-structured natural language or https://www.researchgate.net/publication/339396006_Towards_a_new_template_for_the_specification_of_requirements_in_semi-structured_natural_language).

 
Identify each requirement with a unique code. For example, FR01 (for functional requirements), PR02 (for performance requirements), UR03 (for usability requirements) ...



Develop the following subsections.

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

* The system shall allow all the possible users see the web page
* The system shall allow players to register to the club
* The payment system shall be able to make registration payments	
* The player system shall allow the players to view their status and relevant information
* If the club administration needs to give information to players, the system shall send an alert or message to the registered email or phone
* If the club administration attempts to search a player, the player system shall	display the player information and statistics		
* If players experience technical issues during registration or payment the system should provide a friendly interface to report the issue and receive assistance
* If a player attempts to register with incomplete information the system should display an error message and prevent registration until all details are provided
* The system should display to users a board with information or news		
* If the club administration request need to export player data	the system will	offer the option to export player statistics to a downloadable file format			
 * The system may allow the players and the staff to communicate with an in-app messaging interface		
 * If you want to customize the website the system may allow the user to change the background in the web page between black and white
 * The system shall provide user roles and permissions		
* The payment system shall support multiple payment methods	
 * The system shall store registration history	
 * The system shall provide multi-language support	
 * The system shall integrate social media sharing	
 * The system shall implement two-factor authentication	
* If the trainer needs to give information to players the system shall send an alert or message to the registered email or phone
* If the players needs to give information to players the system shall send an alert or message to the registered email or phone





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

# 3.6. Design constraints
A requirement that limits the options open to a designer of a solution by imposing immovable boundaries and limits (e.g., the system shall incorporate a legacy or provided system element, or certain data shall be maintained in an on-line repository). Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations.


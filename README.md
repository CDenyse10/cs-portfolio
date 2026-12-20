# cs-portfolio
Corner Grocer Item-Tracking Program

Project Summary

The Corner Grocer Item-Tracking Program is a C++ application that reads daily grocery purchase records from an input file and counts how often each item appears. The purpose of the program is to help a grocery store understand which items customers purchase most frequently. The program allows users to search for an item's frequency, display all item frequencies, and view a histogram showing purchase counts. It also creates a backup file named frequency.dat.

What I Did Particularly Well

I did particularly well organizing the program using a GroceryTracker class and a map to store grocery items and their purchase frequencies. I also added comments to explain important parts of the code and included error messages to help users understand when a file cannot be opened. Another feature I implemented was case-insensitive searching, which makes the program easier to use. These features helped me create a program that is organized, readable, and functional.

Where I Could Enhance My Code

One area where I could improve my code is by adding more input validation and handling additional file errors. For example, I could check for whitespace-only lines in the input file and verify that the backup file was written successfully. I could also separate the class into a header file and an implementation file to make the project easier to maintain as it grows. These improvements would make the program more reliable, easier to update, and better prepared for different types of input.

Most Challenging Parts and How I Overcame Them

One of the most challenging parts of this project was working with maps to store item names and count their frequencies. I also had to make sure searches worked regardless of capitalization and that the program could read the input file and create the backup file correctly. I overcame these challenges by reviewing my code, using comments to understand each section, and testing the program with different menu options. In the future, I can use C++ documentation, course resources, debugging tools in Visual Studio, and instructor feedback to help solve programming problems.

Transferable Skills

The skills I developed in this project will be useful in future programming courses and software development projects. I practiced using C++ classes, maps, loops, functions, strings, and file input and output. I also gained experience with debugging, testing, and handling errors. These skills will help me develop programs that organize information, process data, and provide useful results to users.

Making the Program Maintainable, Readable, and Adaptable

I made the program maintainable by organizing its functionality into a GroceryTracker class with separate methods for loading items, searching frequencies, displaying results, creating a histogram, and writing the backup file. I added comments to explain the purpose of important functions and used descriptive names for variables and methods. The map keeps item records organized and supports efficient searching. Separating the program's tasks into individual methods also makes it easier to update or add features in the future.

Testing

I tested the program in Visual Studio to verify that it loaded the grocery input file and created frequency.dat. I also checked that Cranberries returned a frequency of 10, that the item frequencies and histogram displayed correctly, and that menu option four exited the program. These tests helped me confirm that the main features worked as expected.

Technologies Used

C++

Visual Studio

File input and output

Maps and strings

GitHub

CS 255: Systems Analysis and Design — DriverPass Project Reflection

Project Summary

The DriverPass project involved designing a web-based system for a driving training company that wanted to help customers prepare for their DMV driving tests. The client was DriverPass, and the owner, Liam, wanted a system that would make it easier to manage customers, driving lesson appointments, training packages, and student progress. The proposed system allows customers to register for accounts, schedule or change driving lessons, access online classes and practice tests when included in their package, and review their progress. Employees can manage appointments, customer records, drivers, vehicles, packages, and reports. The system also needs to receive updates from the DMV so the training information stays current.

What I Did Particularly Well

I think I did well identifying the client's needs and organizing them into clear requirements for the system. In the Business Requirements Document, I described the system's functional and nonfunctional requirements, including appointment scheduling, user permissions, security, and offline access to stored information. In the System Design Document, I used UML diagrams to help explain how users interact with the system and how its parts work together. I also included technical requirements for hardware, software, networking, security, and maintenance. These details helped connect the client's business needs to a proposed system design.

What I Would Revise

If I could revise one part of my work, I would improve the explanations that connect the UML diagrams to the written system requirements. I would make sure each diagram is clearly labeled and that the actors, activities, and system processes are explained in enough detail for someone who is not familiar with the project. I would also review the requirements and diagrams together to make sure they are consistent. These improvements would make the documents easier to understand and help developers use them as a guide when building the system.

Interpreting and Implementing the User's Needs

I interpreted the user's needs by focusing on the problems DriverPass wanted to solve, such as managing driving appointments, tracking student progress, organizing training packages, and keeping DMV information up to date. I translated these needs into functional requirements, such as allowing customers and the secretary to schedule lessons, assigning drivers and vehicles, and recording practice test scores. I also considered nonfunctional requirements, including security, accuracy, availability, and ease of use. Considering user needs is important because a system should solve the client's actual problems rather than simply provide features that developers think would be useful. Understanding those needs helps prevent misunderstandings, reduces unnecessary work, and results in a system that users can rely on.

My Approach to Software Design

My approach to software design is to understand the problem first, gather requirements, identify the users and their responsibilities, and then organize the information before designing the system. I would use interviews, requirement lists, use case diagrams, activity diagrams, sequence diagrams, and class diagrams to understand both what the system needs to do and how its parts interact. I would also review the design with the client, test important scenarios, and revise the design based on feedback. In future projects, I plan to continue using these techniques because they help identify problems early, communicate ideas clearly, and keep the final system focused on the user's needs.




CS 230 Module Eight Journal: The Gaming Room

Client and Software Requirements

The client for this project was The Gaming Room. They wanted to expand their existing game, Draw It or Lose It, into a web-based application that could support multiple teams and players. The software needed to work across different operating systems and allow users to participate in multiplayer games. The design also needed to make sure that game names and identifiers were unique and that only one instance of a game could exist.

What I Did Particularly Well

I think I did particularly well explaining the software requirements and organizing the design document. I considered the client's needs and addressed different areas of the application, including operating platforms, memory management, storage, and security. I also worked on explaining the design decisions so that the client and development team could understand how the application would work.

What I Found Helpful About the Design Process

Working through the design document helped me understand why planning is important before writing code. It allowed me to organize the requirements, think about how the different components would work together, and identify possible issues before development. The diagrams and written explanations also helped me understand how the application should be structured.

What I Would Revise

If I could revise one part of my design document, I would spend more time reviewing and improving the UML diagrams. I would make sure the diagrams clearly showed the relationships between the classes and how the different parts of the application interacted. This would make the document easier for developers to understand and follow.

Interpreting and Implementing the User's Needs

I interpreted the client's needs by focusing on creating a multiplayer game that could operate across different platforms. I included requirements for managing games, teams, and players while preventing duplicate game names and instances. Considering the user's needs is important because the purpose of the software is to provide a solution that meets the client's expectations. If those needs are overlooked, the finished application may not work the way the client intended.

My Approach to Designing Software

My approach to designing software was to start by reviewing the client's requirements and identifying the main functions the application needed. I then considered the operating systems, system architecture, security, and how the different components would work together. In future projects, I would continue using requirement analysis, UML diagrams, and object-oriented design. I would also review the design throughout development and test the application to make sure it meets the client's needs.



CS 250 Module Eight Journal: Agile and Scrum

Interpreting User Needs and Creating User Stories

I interpret user needs by understanding what the customer wants the program to accomplish and identifying the problems the software should solve. User stories help because they describe a feature from the user's point of view and explain why that feature is important. During the SNHU Travel project, I created user stories for features such as personalized travel recommendations, selecting travel preferences, comparing destination prices, and setting a vacation budget. These stories helped break the project into smaller requirements that could be prioritized and tested. They also helped make sure the development team understood what the customer expected.

My Approach to Developing Programs and Using Agile

My approach to developing programs is to first understand the requirements, plan the work, and break the project into smaller tasks. I believe it is important to test the program throughout development instead of waiting until the end to find problems. Agile processes I would like to continue using in future projects include Sprint Planning, Daily Scrums, Product Backlog Refinement, Sprint Reviews, and Sprint Retrospectives. These practices help keep the team organized, allow changes to be addressed, and provide opportunities to improve the software. The SNHU Travel project showed me how important flexibility is when customer needs and priorities change.

Being a Good Team Member in Software Development

Being a good team member means communicating clearly, completing assigned responsibilities, listening to other team members, and being willing to help when problems come up. It also means speaking up when something is not going as planned instead of waiting until it affects the entire project. Throughout this course, I learned that the Product Owner, Scrum Master, Developer, and Tester all have different responsibilities, but they must work together to reach the same goal. I also learned that accepting feedback and being open to other ideas can help the entire team produce better results. Good teamwork requires accountability, respect, communication, and cooperation.

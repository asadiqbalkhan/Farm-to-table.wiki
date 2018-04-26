
# Executive Summary

What we’ll be working on is an Employee Management System (EMS). As the name suggests, it’s meant to be a system to manage employees - mostly keeping track of all employee details, what departments they’re working on, their wages and their join dates.

Nowadays, as companies get larger and larger, more sophisticated systems beyond mere paper and pencil are needed to accurately keep track of employees. Especially as companies expand with more branches and transferring records from branch to branch becomes far more than a simple chore, a faster alternative is required. Preferably a digital one too, as digital copies are far easier to maintain and peruse than paper, and will also be more convenient to use going forward as more and more systems make the move to a digital format.

In order to perform this task, the software we’re working on will need to be able to keep comprehensive logs on all employees in a given company, while being flexible enough to accommodate different company structures, such as different departments. It will also be able to generate simplified reports in an easy to read format for the higher ups to read.

In the future, as we develop the system, it should eventually gain the ability to generate more advanced reports for different purposes, as well as be able to manage leaves. There can also be a space for performance ratings and other comments to help companies get maximum use out of their employees, and even skill ratings in certain areas. These can help identify staff who are in need of training, or can be shifted to another role where they can do more good. The system should also incorporate permissions to ensure that only authorized people can access certain information and perform certain tasks.


***
# Initial Architecture

The client-server architecture is best-suited for this software, as all employee records should be managed by a central server. The server will manage the database, while the clients handle the displaying of data and send and receive data requests to and from the master. As the software is quite minimalistic, a browser would be able to act as a client from most computers, even with the barest of hardware necessary for operation.

Alternatively there’s also the peer-to-peer architecture, which would allow the employee records to be accessed from any computer with the software installed. However, it would then open up the records to easier tampering so it would be more secure to have the software operate on a single main server and allow clients to connect to it instead. The records are unlikely to be updated on an hourly basis, so there is no need for them to be constantly available for editing after all.


***

# Problem
In every company regardless of size, there will always be employees. Years ago, the way employers kept track of their employees is through documentation. Each employee had an individual file, stored away in a file cabinet. This method of employee management was all that companies could do back then, and it had many weaknesses. Any changes had to be performed manually with a pen, the files were made of paper, so they were susceptible to water damage and writing errors. They also did not account for human error, such as when a person working on the file missed out a field or so. 
With the advent of computers, having a good employee management system allows a company to have some peace of mind when it comes to keeping track of their employees. This service is valuable to our organization as it also applies to us, as we have employees to manage and also this is our source of revenue as we are the developers for this project.

***
# Scope/Initial Requirements
In this day and age, there are thousands of companies globally with varying sizes, and all of them share one need in common – the need for an easier way to manage their employees. One solution to their problems is an Employee Management System. An Employee Management System is a program that allows a company to more efficiently manage their employees, by providing an easy-to-use, and secure platform for them to use. This program will allow administrators to add, remove or modify an employee’s record with ease. It is also secure, as the data can be stored on a cloud – as insurance for the company should they face any hardware malfunction. In the end, our goal is to create an Employee Management System for companies to purchase and use. It should be noted however, that this program mainly functions as a Management System for Employee tracking, and should not be used for anything else as the program has its limitations. The limitations involve most anything outside the scope of this project, so it will not function well as an inventory management system, for example. The current stakeholders are the development team, and our goal is as follows:

-	To create a usable Employee Management System
-	To improve the User Interface of the system
-	To improve on the functionality of the system
-	To make life easier for administrators in the HR department of companies
-	To fix any bugs or issues in the system

![](usecase.PNG)

***

# Cost estimation & Funding strategy
The estimated cost of the project ranges from rm3600 – rm5000, depending on additional functionalities outside of our project scope. Our pricing follows a fixed rate as our working hours are not stable, and since we are students, we work on it while keeping in mind the deadline. The approach that we are taking in order to get the funding for this, is that we are requesting for 25% of the cost as a deposit in order for us to start working on the project.

***
# Release Plan
![](gantt.PNG)

***
# Risk Management Strategy
Management of risk is a vital task for the Project Leader/Manager. The initial task is to identify the potential risk posed to the project which can be seen in the Initial Risk List after the project team discussed and identified them. The mitigation strategies implemented are going to be discussed below.

***

# Initial Risk List
This is the initial risk list; the risks are listed in priority order from top to bottom. Descriptions are provided below the table. Risks with a pre-mitigation magnitude of 2.0 or below are not listed.

***

![](risk_1.PNG)
![](risk_2.PNG)

# Software development process: 

## Agile Methodology (Scrum Agile Model)
The Scrum Agile Model is inspired by the Iterative and Incremental model, It defines a way for a team to work to reach a common goal. This development lifecycle recognizes and assumes that requirements and goals need to change and challenges the assumptions within traditional waterfall model approaches. The Scrum model is a data-driven approach to sharing information and process improvements.

The model consists of 3 attributes
### 1)	Scrum Roles
i.	Product Owner
ii.	Scrum Master
iii.	Scrum Team
### 2)	 Scrum Artifacts
i.	Product Backlog
ii.	Spring Backlog
iii.	Burn down chart
### 3)	 Scrum Ceremonies
i.	Sprint Planning
ii.	Daily Scrum
iii.	Spring Review & Retrospective

### Advantages
•	Helps the company in saving time and money
•	Fast moving, cutting edge developments can be coded and tested rapidly which can rectify any mistake 
•	Clear visibility of the project development as there is a daily meeting between the scrum master and scrum team 
        members in which 3 questions are address. 
•	1) What have you completed since the last meeting
•	2) What is the plan of action for today?
•	3)  What issues if any are hindering the progress of the project?
•	Like any other agile methodology, this is also iterative in nature and requires feedback from the product owner at 
        every stage.
•	Due to the short sprints of 7 days for example the feedback from the product owner can be adjusted according to his/her requirements easily.
•	Easier to deliver a quality product in a scheduled time
•	Overhead cost in terms of process and management is minimal thus leading to a rapid and cheap result.
### Disadvantages 
•	Lacks project design
•	Adding stories mid-spring can be a major factor which could slow down the development process
•	Lack of sponsor support
•	Insufficient training of the scrum team required to develop a product
•	Excessive preparation or planning for the development phase
•	Task being allocated instead of adopted(chosen)
•	Conflicting/ Split roles (scrum master / owner / developer)
•	Wasted daily standup with problem solving
•	Too much time spent in each sprint
•	Product owner may really want a fixed sprint (since it will be a working product in development)

An indication of the process being followed (if applicable).
# Other project details (where applicable): 
a.	Team Makeup (resourcing plan)
- The team consists of 3 developers. Lee Hon Meng, Asad Iqbal, and Ivan Kho Wen How. Asad and Lee are in charge of the programming and bug fixing side of the project, whereas Ivan is in charge of the visual elements of the project.

b.	Budget Constraints
- We have a very limited budget, but we do not have much to pay for.

c.	Communication Plans
- WhatsApp
- Discord
- Slack
- Daily scrum meetings

d.	Escalation Procedures
- Should an issue escalate, our plan of action is to have a group meeting in order to hash out any dissatisfaction. The way to solve a problem is to list down the pros and cons of any issues or decisions and to have a voting process in order to decide.

e.	Governance Strategy.
- Our governance strategy is rather non-hierarchical. Each member has their own specialities, and since there are so few of us in the team, we are a very tight knit team where decisions made are approved by most, if not all of the members. We believe in working together as a team, so that the final product can be as close as possible to what we originally envisioned.

![](scrum.PNG)
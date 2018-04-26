![](top.PNG)
# Executive Summary

The life of a farmer has never been easy, with long hours daily, be it plowing away at the soil or rearing the animals under the swealtering heat, praying for a bountiful harvest every season; life is not easy for them. With the advent of supermarkets and chemically enhanced vegetables and animal meat, the numbers of farmers are slowly dwindling. They are having difficulty sustaining their livelihood. 

What we aim to do is to create a website that allows the farmers to better connect with clients. The website will be a medium for chef's to order fresh produce straight from the farmer. These days, farmers are still reliant on the Farmer's market to sell their produce, but customers would rather the convenience of purchasing their groceries through supermarkets. While farmers can still sell their produce to supermarkets, they lose profits as the supermarkets would want those produce at a discounted rate. 

What we are offering is an alternative that maximizes the farmers profit margins, as we do not take percentage cuts but rather, a one-time payment. So in the long run, farmers would definitely have a better profit margin overall.

***
# Initial Architecture
![](mvc.PNG)
The initial software architecture pattern being used in the development process is the Model View Controller (MVC). As the working platform is a web application the use of MVC is the best selection for architecting as it is the most widely used pattern to implement user interfaces. The MVC divides the application into three interconnected parts. This is done to separate internal representation of information allowing efficient code reuse and parallel development.
The model is responsible for managing the data of the application, it receives user input from the controller. The view means presentation of the model in a format whereas the controller responds to the user input and performs interactions on the data model objects. Controller receives the input, optionally validating and then passing it to the input model.

## Model = HTML 

***

![](model.PNG)

***

## View = CSS
![](view.PNG)

***

## Controller = BROWSER
![](control.PNG)

Alternatively we considered using the Layered Architecture, even though initially it may seem that the model is similar to the model-view-controller (MVC) concept;however, they are different.The difference derives from the rule in a three tier architecture is that the client tier never communicates directly with the data tier;in a three-tier model all communication must pass through the middle tier which provides an efficient filter.Conceptually the layered architecture commonly known as the 3-tier is linear, where as the MVC is triangular: As it can be seen in the diagram above the view sends updates to the controller , the controller updates the model, and the view is displayed after being updated from the model As we are developing a web based application the layered architecture caters to the fact that the nature of the Web is itself layered: has formats over protocols and uses client-server model. 


***

# Problem

In this day and age, farming has become more uncommon than before. People don't want to become farmers due to the large amounts of work required to be done, only to have difficulty selling the produce. Farmer's relied on selling their produce at Farmer's market, only to see the slowly dwindling number of customers there as people prefer to shop at giant supermarkets these days for convenience purposes. The other option they have is to sell their produce to large supermarket corporations - at a discounted rate, causing them to earn even less than they potentially would - leaving farmers struggling to make ends meet. Farmer's also find it difficult to sell their produce as they have to live far from the city in order to grow large amounts of produce (due to space requirements of a farm), and large corporations would rather buy from suppliers that sell chemically enhanced produce as it is cheaper and quicker to produce.

However, with the advent of computers, and the ever growing internet accessibility means that farmer's can now access the internet from the comfort of their own homes. Having their own website to sell their produce allows the farmer to market their products better, reaching out to a very large audience that is the internet. This service is valuable to us developers as, it is our trade to develop software and this helps keep farming community going strong, supplying clean and healthy food produces that we consume on a daily basis.

***
# Scope/Initial Requirements

With the problem mentioned above, the goal of this project is to create a website for the farmer to use and sell his/her produce online, instantly connecting them to clients like chef's working in restaurants; and chef's are known to be returning clients as they need fresh produce every day. The limitations of this website is that it is mainly catered towards farmer's and chef's, as the larger objective for this entire project is to bridge the gap for farmer's, making it easier for them to sell their produce.

The main stakeholders for this project:
- Farmer's
- Developer's
- Chef's

The goals of the stakeholders are:
- To have a stable and functional website
- To have a website that is pleasant to the eyes
- To have a website that is simple to use

![](usecaseupdated.PNG)

***

# Cost estimation & Funding strategy

The estimated cost of the project ranges from rm2000 - rm6000, pending on additional functionalities. Our pricing follows a fixed rate as we the developers do not have have stable working hours as we are students. We are however, strict with deadlines to ensure that we always deliver the product punctually. Our funding strategy involves requesting for a deposit payment by our customer; usually around 25% of the cost up front in order for us to support ourselves while working on the project.

***
# Release Plan

![](ganttupdated.PNG)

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
![](scrum.PNG)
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
- The team consists of 2 developers. Lee Hon Meng and Asad Iqbal. Lee is mainly in charge of the programming and debugging department whereas Asad is mainly in charge of the visual elements and is also part of the programming department.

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


Welcome to the SWE20001-D-Task wiki!

# Project Vision: # 

# 1.	Executive Summary # 

The purpose of the report is to help the organization analysis and clarify about the impact of the business processes, competing technologies and information systems in the organization. By understanding how the business processes will affect the business operates, the raw data given by the organization will be analyzed so that the organization can make improvements in the growth of future sales. Moreover, current and future business models are created to show how a different business structure can help in enhancing the business operation and increase the profits of the organization. 

A prototype of web based application is developed with advanced technologies that give benefits for both organization and consumers which provide a competitive advantage to the organization as people nowadays are online. Besides, the report provides a clearer understanding on how to collect information from different type of tools such as Web Analytics, Social Network Analysis and Customer Relationship Management as well as how to ensure the safety and security of the customers details. 

In order to collect all the information needed, we have done the information researching through several articles on the internet. We suggest that the organization should do in-depth researches on consumers demands and develop advanced technologies in order to achieve the organization goal in a more effective and efficient way so that they can stand out of the competitors.

In this project, we had applied several risk management such as risk avoidance, risk acceptance, risk transference and risk mitigation. As risk avoidance, we as the developers have to avoid decisions that could cause rise in risks, such as dividing our tasks and also plan ahead on tasks to avoid any scheduled risks. We also accepted that the project development process will not be completely perfect and therefore would accept and be ready for any type of risk if they may arise, which is another part of the risk management calle risk acceptance. Risk transference is more to having a third party that is willing to take a fall if the project did not meet certain expectations and is in risk of failing. Finally, risk mitigation is about planning for disaster and having ways to lessen the negative impacts of disaster towards the project, such as reducing task dependencies and also not putting off difficult tasks until later. 

The list of assumptions that we had made for this project covers the scope, schedule and technology. The scope of this project was to help the Chevrolet car industry to showcase their products online and also stay ahead of their competitors. As for the project schedule, this project is expected to be finished in two months time, and as for the technology, we are expected to finish this project by using HTML, CSS and PhP. The software development process that we used for this project is called the Iterative and Incremental development process. Basically this development process involved slicing the work into pieces which are called increments and the project could easily benefit from this as other increments could be built upon the last increment. This would help us in the addition of features on already produced works. 

The resourcing plan in our team involves working more efficiently and ensuring that the team workforce is well balanced. For example the resourcing plans we applied included work hours which made sure that team members are not overworked. The next resourcing plan is about the team’s skill sets, which also plays a major role in this project. The tasks given to team members are based on the skill sets that they have where the more complex tasks are given to the members who are more skilled and experienced. Lastly is availability, where we would take into account the schedule of our team members to make sure if they are busy or available on certain times for them to complete their tasks. Communication plans for our team are using Slack as a means of communication, and by the end of each task team members are allowed to review other team member’s works and give their feedback. Escalation procedures are simple, which is avoiding miscommunication and differing ideas are argued based on facts. Finally, the governance strategy in our team is ensuring that we have flexibility in our project by welcoming ideas from team members, and establishing good communication in between team members.



# 2.	Problem: # 


In this era of globalization, gone are the days of people asking each other about a good car dealership rather they just type in the car dealership name on Google, study their products or services and compare it with their competitors. 

Most of the time, clients tend to visit nearby car dealership which is often does not meet the clients’ need such as the desired car is unavailable despite being on the same brand as what the dealership is selling. 

In addition, clients would have to go all the way to the car dealership just to ask about specifications on some cars. Instead of explaining, the staff will hand the clients a brochure which does not really contain a lot of information of the car. They’re better off reading the same details online.

Booking for an appointment is also an uncertainty for some. Clients should be told beforehand that some documents might be needed for the appointment. Clients’ details should be stored and the staff can have access to them.
	
The client should be able to have a look at the brand and services anytime and anyplace depending on his/her convenience. They should not search for that missing brochure or wait for that ad to appear in the media.



# 3.	Initial architecture: # 

The project will be delivered as a web based app which requires HTML, CSS and PHP codes. HTML codes are mainly used for the layout and all the contents of the webpage whereas the CSS codes will support the HTML files by design of the website. The PHP codes will be minor in the project as its’ purpose is to write input data and read recorded data. 

### The webpage contains : ### 
1.	Homepage
2.	Digital Showroom Page
3.	4 Sub Vehicle Category Pages
4.	16 Product Pages
5.	Enquiry Page
6.	About Us Page

A mind map have been created for the purpose of website flow.
 
Another file will be attached upon submission






### Additional features to be implemented : ### 

1.	Add function of saving enquiry form results to database
2.	Add function for admin panel to access/display the data previously submitted to enquiry form
3.	Add drop down menu for digital showroom
4.	Add new page for each car that shows the specification of the car

### Alternatives considered but not included ### 

An idea was proposed which is adding a ‘login feature’ for admin to edit and view some information on the website. After discussion and consideration, the team decided to not add the function due to reasons :

1.	Take a huge amount of time to implement the function due to its complexity level.
2.	Not enough time to implement it due to other personal affairs and commitment.
3.	Requires website makeover for the admin panel.

Instead of this feature, the team decided to make it simpler which is for the    admin to check the saved data from database with an inaccessible page for non-admin which is also known as feature number 2.











# 4.	Scope/initial requirements: # 

The project is focusing on the targeted audience, in this case the client and the sale manager of the car dealership. For the client, they should be able to browse through selection of cars and knowing the specifications of the cars to prevent questioning regarding the products. The client should also be able to send an enquiry form for booking details. For the sale manager, he/she should be able to retrieve information from the clients in the website’s database.

### User Case Specification 1 ### 
Use Case Name :	Filling enquiry form
Actor(s)	Client(Primary)
Summary Description	Allow clients to fill in the enquiry form.
Priority	Must have
Status	Medium level of details
Pre-Condition	-	Client browse for specific car
-	The website is online property
Post-Condition	-	Client filled the form along with interested product
-	Client details being recorded into the database
Main Success Scenario	1.	Client browse for car through various selection
2.	Client search for needed specification
3.	Client filled in information in enquiry form
4.	Client’s information has been recorded
Extensions	       1a. No desired car
       2a. No desired specification
       3a. Some information is not filled
       4a. Internet connection lost upon submitting form
Business Rules	       B1. Correct details and information
       B2. Appropriate format of email and phone number
       B3. Select desired product
Non-Functional Requirements	       NF1: Time taken for complete the task. 
       NF2: Language support. 
       NF3: User-friendly UI. 



### User Case Specification 2	### 
Use Case Name :	Check client’s details
Actor(s)	Sale Manager(Primary)
Summary Description	Allow sale manager to access client’s details
Priority	Must have
Status	Medium level of details
Pre-Condition	-	Sale manager access to admin panel
-	The website is online property
Post-Condition	-	Sale manager able to receive clients’ information
Main Success Scenario	1.	Sale manager access the website
2.	Sale manager search for clients’ intel
3.	Sale manager received the clients’ recorded information
Extensions	       1a. No internet access
       2a. Client have not filled in the form
       3a. Error in the database server
Business Rules	       B1. Admin Panel site acknowledgement
Non-Functional Requirements	       NF1: Time taken for complete the task. 
       NF2: Language support. 
       NF3: User-friendly UI. 
















### Use Case Diagram ### 

 













# 5.	Release plan: # 
The project schedule showing number of iterations, their durations, and expected release dates. May use a high-level Gantt chart.


Project will be expected to deliver before the end of this month. Our team decided to do the tasks by 2 sprints. Our sprint only consists of 1 week since we are going to manage the project fast paced. A gantt chart will present how we will divide our tasks and the end date is usually expected while the reality it’s going to be earlier than that.

 
(A separated file will be included upon submission for clearer vision)












# 6.	Risks: # 

1.	Schedule risk
-	Schedule risk is the risk that project task and activities will take longer than the actual time given to complete causing the project to be delayed therefore resulting to poor planning. Schedule risk often involved in cost related due each time that is wasted or delayed, cost will be increasing every time to keep the project on going and it slows down the project benefits.

2.	Performance risk
-	Performance risk is simply a risk that the project will not create the best outcome that meets one’s or organization’s expectations. Even if everything is on the right budget, the right amount of time and calculations, planning even the right number of human resources, project management will still face performance risk as it is inevitable to avoid which highly contributes to be delayed and lost a lot of money and time.

3.	Cost risk
-	Funds plays the important segment when it comes to the project since it covers all the cost for instance manpower and materials involved as it requires a huge sum of funds to make the project feasible. However, cost risk is the most common project risk that everyone encounters. This is probably due to inaccurate planning, misjudge cost estimation and inaccurate project scope estimation. Consequently, project managers ended up spending more than the budget that was set in the first place.








### Risk/Impact Matrix ### 
1.	Cost Risk


 


2.	Performance Risk

 




3.	Schedule Risk


 

### Management to the risk. ### 
1.	Risk Avoidance

Risk avoidance is when our team refuses to accept it, or does not permit risk existence. Therefore, we would engage in decisions which could give rise to any risk. For example, we could divide our tasks accordingly to manage scheduled risk better, and also plan the tasks carefully as to not result in any project delays. We could also go through design evaluation processes where we ask external parties, such as higher members of Chevrolet company to use test project and send us their feedback. This could tackle performance issues which may rise from dissatisfaction of our clients.

2.	Risk Acceptance

Accepting risks can be a form of self-insurance. Any and all risk that are not accepted, transferred, or avoided are said to be retained. In our project most of the risks we accept are relatively small. For example, we accept the fact that some tasks might be delayed due to many reasons which could result in a delayed project or that our clients might not be completely satisfied with our end product.

3.	Risk Transference

Risk transference is handing off risks to a willing third party. This is the mostly costly approach to risk management  but pays off well as it keeps the project going.

4.	Risk Mitigation
Risk mitigation is the process of planning for disasters and having a way to lessen negative impacts. We applied examples of risk mitigation by scheduling risky tasks earlier. As the timing of tasks is a major risk factor. Planning difficult tasks until later could increase schedule risks. This would inevitably result in project failure as the project costs increase. We had also reduced activity dependencies. Having multiple dependencies when completing a task could increase schedule risk. To avoid this our team arranged our schedule so as to not have an overabundance of dependencies for a task.

# 7.	Assumptions:# 
a.	Scope
This project is made to help the Chevrolet car industry to showcase their products through an online website, where customers are able to review different types of cars and at the same time, communicate with Chevrolet through appointments. This project could help Chevrolet’s car industry to thrive as more customers have easy access to information about their products.  




b.	Schedule

This project is expected to be finished in two months time. The tasks will be divided evenly and all team members are expected to adhere to the due dates assigned to finish each task.

c.	Technology

		We are expected to complete this project by using HTML, CSS and PhP.  Our project will be able to run using XAMPP software.

# 8.	Software development process:# 

The software development process that we used through the course of this project is an Iterative and Incremental development process. Iterative and incremental development process functions on the bases that the work is sliced into pieces (increments). Therefore each of these increments would be built on top of the increment before. The project incorporates the iterative and incremental software development process so that there is gradual increase in our feature additions on already produced works.

# 9.	 Other project details : # 

a.	Team makeup (resourcing plan)

Resource planning in our team is about working more efficiently and managing the division of the workforce to ensure that it is properly balanced. This helped us to deliver the best results in our project whilst also increasing the team’s satisfaction and retention.

Resourcing plans that we applied:
1.	Work hours
In terms of work hours, we ensured that our team members are not overworked. The division of work could help keep the team focused and motivated for the next task. (For example we dedicated about 6 hours per-day to focus on building the project.


2.	Skill sets

Skill sets play a major role in our project. Some team members are more skilled and experienced in website building than others. Therefore, the tasks given to team members are based on the skill sets that they have. This means that the more complex tasks are to be managed by more skilled team members, and the other team members could focus on other tasks they are good at. This saves us a lot more time, as our tasks could be done efficiently this way and we could finish them within the scheduled time.
3.	Availability

Team members availability are also to be taken into consideration in our resourcing plans. It is very important for us to know when each team member is busy or available, as it helps us to determine when specific tasks are expected to be done before moving on to our next tasks. 

b.	Communication plans

As a tool of communication, our team had created a Slack  workspace dedicated to this project. Our team is able to communicate with each other as we help meetings weekly to update each other about their status or should they face any problems in their task. Team members are also allowed to review the task done to give their feedback.



c.	Escalation procedures

Disagreements are bound to happen in a team setting, especially in a huge project like this. Since our team only consists of two people, our escalation procedures are simple. We make sure that the information passed to the other member is clear and concise to avoid misunderstandings. If we have differing ideas, we would present our arguments based on facts, so that it could help resolve the issues at hand.


d.	Governance strategy.

Governance strategy is important for our team as it ensures the team’s management success. Governance strategy consisted of the practices, steps, strategies and decisions used to direct our project execution. We ensured that we are flexible in our project, which means we would be welcoming to new ideas provided by our team members. We are not too uptight in our tasks, and would be understanding if team members are not able to complete them in time and would offer our help. Secondly, we would also try to be consistent and concise with our team. For example, establishing effective and clear communication between team members to avoid misunderstandings and conflict.

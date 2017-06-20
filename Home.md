
# **_Mens Toilet Interactive Device Project_**

**_Author： Zhentao Lu_**

**_02/2015-03/2016_**

**_Copyright belongs to the author_**
***
# Contents
# [[Preface|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#preface-1]]
# 1. [[Define the problem|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#1-define-the-problem-1]]
## a) [[Define the project|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#a-define-the-project-1]]
### i. [[Select the project|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#i-select-the-project-1]]
### ii. [[Sketch the concept|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#ii-sketch-the-concept-1]]
### iii. [[Define and tailor the process|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#iii-define-and-tailor-the-process-1]]
### iv. [[Define the owner, the customer and the user|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#iv-collect-customer-comments-1]]
### v. [[Write a mission statement|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#v-write-a-mission-statement-1]]
## b) [[Define the context|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#b-define-the-context-1]]
### i. [[Define the system boundary|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#i-define-the-system-boundary-1]]
### ii. [[Document the context of the system|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#ii-document-the-context-of-the-system-1]]
### iii. [[Study the current context|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#iii-study-the-current-context-1]]
### iv. [[Collect customer comments|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#iv-collect-customer-comments-1]]
### v. Summarize the project (product) objectives
## c) Define functional requirements	
### i.Collect use cases	
### ii.Prioritize use cases	
### iii.Describe use case behaviours	
### iv.Summarize functional requirements from use cases	
### v.Repeat for secondary use cases	
### vi.Finalize requirements	
# 2.Measurement the need and set targets	
## a)Measure the need	
### i.Determine measure of effectiveness	
#### 1.Identify the goals of the measurement	
#### 2.Refine the goals with questions	
#### 3.Specify the metrics	
#### 4.Develop Data collection methods	
### ii.Repeat for secondary goals	
### iii.Weight the product objectives	
### iv.Benchmark competition on measures of effectiveness	
## b)Translate to technical requirements	
### i.The house of quality	
#### 1.Identify engineering characteristics	
#### 2.Map engineering characteristics to customer attributes	
#### 3.Document engineering interrelationships	
#### 4.Identify units of measure and benchmark competitions	
#### 5.Determine target technical performance measure	
### ii.Collect and rationalize system-level requirements	
## c)Identify the customer value proposition	
# 3.Explore the design space	
## a)Discover concepts	
### i.Clarify the problem and decompose the functions	
### ii.Brainstorm and research	
### iii.Organize concept fragments	
### iv.Prune and expand	
## b)Explore concepts	
### i.Combine concept fragments	
### ii.Generate integrated concepts	
## c)Identify subsystem	
# 4.Optimize design choices	
## a)Select concepts	
### i.Identify alternatives	
### ii.Identify attributes	
### iii.Screen the alternatives	
### iv.Rate alternatives	
### v.Weight the attributes	
### vi.Calculate weight and sort	
### vii.Score and select alternatives	
## b)Optimize parameters	
### i.Define the product family	
# 5.Develop the architecture	
## a)Design the behaviour	
### i.Review use cases, context, and functional requirements	
### ii.Map behaviours to subsystems	
### iii.Identify messages, triggers, and interfaces	
### iv.Identify system states	
### v.Set targets for behaviour	
### vi.Extract functional requirements to originating requirements	
### vii.Trace-derived requirements to originating requirements	
### viii.The centrality of the operational description template	
## b)Design the flow and control	
### i.Identify functional relationships	
### ii.Summarize state changes	
## c)Design the structure	
### i.Identify interfaces and finalize subsystems	
### ii.Document links	
### iii.Identify emergent interactions	
### iv.Sketch a design concept	
### v.Create a rough-cut bill of materials	
### vi.Create a rough-cut reliability estimate	
### vii.Allocate target technical performance measure to subsystem	
# 6.Validate the design	
## a)Verify requirements	
### i.Conduct design reviews	
#### 1.Determine if entry criteria are met	
#### 2.Schedule the review meeting	
#### 3.Present the design	
#### 4.Collect review panel comments	
#### 5.Use exit criteria to assess whether the review was passed	
#### 6.Reschedule if the review did not pass	
### ii.Develop the test plan	
#### 1.Identify behavioural test sequence	
#### 2.Develop behavioural test methodology	
#### 3.Repeat for nonbehavioural tests	
#### 4.Map test activities to system requirements	
## b)Manage risks	
### i.Conduct failure modes and effects analysis	
#### 1.Select functions	
#### 2.identify failure modes	
#### 3.assess potential impact of failure	
#### 4.brainstorm possible causes	
#### 5.suggest corrective actions	
#### 6.rate the severity of impact	
#### 7.Rate the likelihood of causal occurrence	
#### 8.Assess the risks	
#### 9.Prioritize the action	
# 7.Execute the design	
## a)Schedule the project and track progress	
### i.Develop the task list (work breakdown structure)	
### ii.Estimate durations	
### iii.Task percent complete	
### iv.Identify task inputs, outputs, and deliverables	
### v.Establish task precedence relationships	
### vi.Schedule the project	
### vii.Display a Gantt chart	
### viii.Adjust the schedule for team availability	
## b)Conduct management reviews	
# 8.Iterate the design process	
## a)Iterate until feasible	
### i.Backtracking strategies	
## b)Iterate with improvement	
## c)Iterate by level	
### i.Level-by-level decomposition: the Vee diagram	
#### 1.Detail functions into behaviours	
#### 2.Allocate nonbehavioural requirements: linked houses of quality	
#### 3.Maintain hierarchies and traceabilities	
## d)Dive and surface: a system view	
### Appendix 1 IBM Rational Rhapsody - Design black box system model	
### Appendix 2 IBM Rational Rhapsody - Design white box system model

# Preface
This project is based on the process described in the book - Getting Design Right. The author of the book is Dr. Peter L. Jackson, who is a professor in School of Operations Research and Information Engineering in Cornell University. 
This project uses similar terminology as  in the book. Readers should focus on the essence of the design, in stead of specific terms. In the book many tables are made by using Excel for analysis purpose. Here some diagrams are made by using IBM Rational Rhapsody and Microsoft Project. 

![](https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/blob/master/Image/preface.jpg)

This project process involves eight stages – define, measurement, explore, optimize, develop, validate, execute and iterate.

![](https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/blob/master/Image/8steps.jpg)

The presented template shows the process of product design and project management. As an example, it may not represent a delicate engineering design. Instead, it’s focusing on pre-engineering design and post-engineering test. As indicated in the traditional “Vee” model clearly indicates two parts of the procedure, the design stage and manufacturing stage and the assembly and test stage. According to the Vee model, when the project is moving from the upper left towards the bottom, the design becomes optimized with its details completed. When moving from the bottom towards the upper right, tests are preformed to verify the design at different stages.

# 1. Define the problem
## a) Define the project
### i. Select the project

Starting with an idea. That could be a problem you want to solve. This will lead you to look for possible solutions. The idea can be a solution as well. Then you should think about the problem that the solution can solve, and think about other possible solutions. Alternatively, it can be an idea of making something interesting. In this case, appealing is the issue to be considered through the process.

### ii. Sketch the concept

The best way to show your idea is to present it with a schematic drawing. It does not need to contain much details. It may be scratched on one piece of paper, which can be presented conveniently.

### iii. Define and tailor the process

Depending on your budget of time and money, you need to find a balance way between how much resource spending on scheduling and how much spending on performing. You may consider skipping part of the procedure presented here, but please note that this should be done with caution, as the procedure is a result based on many professionals' decades of practice. Therefore tailoring the procedure requires extensive experience.

### iv. iv. Define the owner, the customer and the user

Sometimes all these three roles can be represented one, but most of the time they are different. 
    Owner: sets design goals and authorizes major design decision.
    Customer: purchases the system and prepares for the usage.
    User: actually uses the system.

### v. Write a mission statement

Write a mission statement to describe the goal of the project. The statement is expressed by the view of the owner.

## b) Define the context

### i. Define the system boundary

The project can be accomplished by one person then communication will not be an issue. For team working project, that would be an important aspect. System boundary should be defined at first that what(internal) needs to be designed and what the external items can not be changed. When a new item is identified, to determine which type of it is necessary. If it is not relevant to the system, it can be ignored.

### ii. Document the context of the system

Now it’s time to think about the relationships between the system we are going to design and the external entities.

#### 1. Context diagram
#`the diagram is to be added`

The system we are going to design is placed in the center and it’s surrounded by external entities. Those external entities can be linked by arc but because of their attribute there’s few things we can do about them. According to the diagram, a sentence should be formed by the external entity, the system and the words between them. The sentence expresses a relationship about the external entity and the system.

#### 2. Context matrices
#`table to be added`
Put those sentences resulted from the last section into a tabular form. Now for convenient, use A, B, C and so on to represent different external entity

### iii. Study the current context

It is necessary to consider the system in the context in which it will be used. So the current process followed by the customer should be studied carefully. 
When studying the current context of the system, several roles can be played to get useful information. They are observer, apprentice and partner. Observer is just watching the process without changing anything. Apprentice is learning the process and think about the reason of doing it. Sometimes apprentice can be changed into questioner. Partner is getting involved in the process a little deep and looking for alternative ways to complete the same task in the process.

### iv. Collect customer comments

The product you are going to design may be an ideal one and there is no similar product in the market. Customer comments may be a good way to collect information about the context. The comments can be obtained from surveys, error logs, warranty claim of relevant products, even distributing the prototype of your design and getting feedback.

### v. Summarize the project(product) objectives

After collecting many comments from customers, it’s necessary to extract a statement of project objectives. The way of extracting can be diving and surfacing. Diving means develop the details of the system. Surfacing means develop an abstract idea of the system. More practice way to apply the concept is separated into two steps. The first one is to put relevant comments in one group. Then write a name or sentence above those comments.

#`pic to be added`

Finally, the result of summary should be a table showing all concerns from customers.

## c) Define functional requirements

Now it’s time to list out functional requirements of the system. The list shows what kind of function the system should have. The requirements are all statements with words “shall” instead of “should”. When writing requirements, pay more attention on avoiding to restrict the design domain. At the same time, try to not miss important requirements. “Diving-and-surfacing” method can be used for the people who don’t have much experience on writing requirements.

### i. Collect use cases

Use case means one example of being used by user. Starting from different aspect can achieve different use case. Some of them are very obvious but some are not. 

### ii. Prioritize use cases






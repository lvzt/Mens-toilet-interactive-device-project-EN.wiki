
# **_Mens Toilet Interactive Device Project_**

**_Author： Zhentao Lu_**

**_02/2015-03/2016_**

**_Copyright belongs to the author_**
***
# Contents
# [[Preface|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#preface-1]]
# 1.Define the problem	
## a)Define the project	
### i.Select the project	
### ii.Sketch the concept	
### iii.Define and tailor the process	
### iv.Define the owner, the customer and the user	
### v.Write a mission statement	
## b)Define the context	
### i.Define the system boundary	
### ii.Document the context of the system	
### iii.Study the current context	
### iv.Collect customer comments	
### v.Summarize the project(product) objectives	
## c)Define functional requirements	
### i.Collect use cases	
### ii.Prioritize use cases	
### iii.Describe use case behaviors	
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
### iii.Weight the prodect objectives	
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
### i.Clarify the problem and cecompose the functions	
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
### vi.计算权重并排序	
### vii.Score and select alternatives	
## b)Optimize parameters	
### i.Define the product family	
# 5.Develop the architecture	
## a)Design the behavior	
### i.Review use cases, context, and functional requirements	
### ii.Map behaviors to subsystems	
### iii.Identify messages, triggers, and interfaces	
### iv.Identify system states	
### v.Set targets for behavior	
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
### vi.Create a rought-cut reliability estimate	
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
#### 1.Identify behavioral test sequence	
#### 2.Develop behavioral test methodology	
#### 3.Repeat for nonbehavioral tests	
#### 4.Map test activities to system requirements	
## b)Manage risks	
### i.Conduct failure modes and effectis analysis	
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
### iv.Identify task unputs, outputs, and deliverables	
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
#### 1.Detil functions into behaviors	
#### 2.Allocate nonbehavioral requirments: linked houses of quality	
#### 3.Maintain hierarchies and traceabilities	
## d)Dive and surface: a system view	
### Appendix 1 IBM Rational Rhapsody 绘制黑盒系统模型	
### Appendix 2 IBM Rational Rhapsody 绘制白盒系统模型	

# Preface
This template is based on the process described in the book - Getting Design Right. The author of the book is Dr. Peter L. Jackson, who is a professor in School of Operations Research and Information Engineering in Cornell University. 
This template uses the same strategy used in the book that before the last chatper the professional terms are all avoided. So the terms like system or product in the first seven chapters can be interpreted by common sense. The orginal book has many tables made by Excel to expand the anlysis. In this template, there are some diagrams made by other softwares such as IBM Rational Rhapsody and Microsoft Project because of their convenience. 

![](https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/blob/master/Image/preface.jpg)

This template follow the process which has eight stages – define, measurement, explore, optimize, develop, validate, execute and iterate.

![](https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/blob/master/Image/8steps.jpg)

This template is showing a process of product design and a little degree of project management. But it’s not aiming to present delicated engineering design. Instead, it’s focusing on pre-engineering design and post-engineering test. “Vee” model clarifies the goal that this template will complete the job above the black bar and engineering experts will accomplish the mission under the bar. According to the Vee model, when project is moving downward from upper left to the middle of buttom, more detailed design is produced. When getting upward to the upper right, more tests are conducted. The point is that using every level of test to verify the engineering design at the same level. 

# **_1. Define the problem_**




# **_Mens Toilet Interactive Device Project_**

**_Author： Zhentao Lu_**

**_02/2015-03/2016_**

**_Copyright belongs to the author_**
***
# Contents
# [[Preface|https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/wiki#preface-1]]
# 1.Define the problem	9
## a)Define the project	9
### i.Select the project	9
### ii.Sketch the concept	9
### iii.Define and tailor the process	9
### iv.Define the owner, the customer and the user	9
### v.Write a mission statement	9
## b)Define the context	10
### i.Define the system boundary	10
### ii.Document the context of the system	10
### iii.Study the current context	11
### iv.Collect customer comments	11
### v.Summarize the project(product) objectives	12
## c)Define functional requirements	12
### i.Collect use cases	13
### ii.Prioritize use cases	13
### iii.Describe use case behaviors	13
### iv.Summarize functional requirements from use cases	14
### v.Repeat for secondary use cases	14
### vi.Finalize requirements	14
# 2.Measurement the need and set targets	15
## a)Measure the need	15
### i.Determine measure of effectiveness	15
#### 1.Identify the goals of the measurement	15
#### 2.Refine the goals with questions	16
#### 3.Specify the metrics	16
#### 4.Develop Data collection methods	17
### ii.Repeat for secondary goals	19
### iii.Weight the prodect objectives	19
### iv.Benchmark competition on measures of effectiveness	20
## b)Translate to technical requirements	23
### i.The house of quality	23
#### 1.Identify engineering characteristics	23
#### 2.Map engineering characteristics to customer attributes	24
#### 3.Document engineering interrelationships	25
#### 4.Identify units of measure and benchmark competitions	26
#### 5.Determine target technical performance measure	27
### ii.Collect and rationalize system-level requirements	30
## c)Identify the customer value proposition	31
# 3.Explore the design space	31
## a)Discover concepts	31
### i.Clarify the problem and cecompose the functions	31
### ii.Brainstorm and research	32
### iii.Organize concept fragments	33
### iv.Prune and expand	33
## b)Explore concepts	34
### i.Combine concept fragments	34
### ii.Generate integrated concepts	35
## c)Identify subsystem	39
# 4.Optimize design choices	40
## a)Select concepts	40
### i.Identify alternatives	40
### ii.Identify attributes	40
### iii.Screen the alternatives	41
### iv.Rate alternatives	42
### v.Weight the attributes	42
### vi.计算权重并排序	43
### vii.Score and select alternatives	44
## b)Optimize parameters	44
### i.Define the product family	45
# 5.Develop the architecture	46
## a)Design the behavior	46
### i.Review use cases, context, and functional requirements	46
### ii.Map behaviors to subsystems	47
### iii.Identify messages, triggers, and interfaces	50
### iv.Identify system states	55
### v.Set targets for behavior	61
### vi.Extract functional requirements to originating requirements	66
### vii.Trace-derived requirements to originating requirements	67
### viii.The centrality of the operational description template	71
## b)Design the flow and control	77
### i.Identify functional relationships	77
### ii.Summarize state changes	77
## c)Design the structure	82
### i.Identify interfaces and finalize subsystems	82
### ii.Document links	83
### iii.Identify emergent interactions	84
### iv.Sketch a design concept	85
### v.Create a rough-cut bill of materials	85
### vi.Create a rought-cut reliability estimate	86
### vii.Allocate target technical performance measure to subsystem	87
# 6.Validate the design	88
## a)Verify requirements	88
### i.Conduct design reviews	88
#### 1.Determine if entry criteria are met	88
#### 2.Schedule the review meeting	89
#### 3.Present the design	89
#### 4.Collect review panel comments	89
#### 5.Use exit criteria to assess whether the review was passed	89
#### 6.Reschedule if the review did not pass	89
### ii.Develop the test plan	89
#### 1.Identify behavioral test sequence	89
#### 2.Develop behavioral test methodology	98
#### 3.Repeat for nonbehavioral tests	99
#### 4.Map test activities to system requirements	100
## b)Manage risks	102
### i.Conduct failure modes and effectis analysis	103
#### 1.Select functions	103
#### 2.identify failure modes	103
#### 3.assess potential impact of failure	103
#### 4.brainstorm possible causes	105
#### 5.suggest corrective actions	106
#### 6.rate the severity of impact	108
#### 7.Rate the likelihood of causal occurrence	108
#### 8.Assess the risks	109
#### 9.Prioritize the action	109
# 7.Execute the design	112
## a)Schedule the project and track progress	112
### i.Develop the task list (work breakdown structure)	112
### ii.Estimate durations	115
### iii.Task percent complete	116
### iv.Identify task unputs, outputs, and deliverables	117
### v.Establish task precedence relationships	120
### vi.Schedule the project	125
### vii.Display a Gantt chart	126
### viii.Adjust the schedule for team availability	127
## b)Conduct management reviews	131
# 8.Iterate the design process	132
## a)Iterate until feasible	133
### i.Backtracking strategies	133
## b)Iterate with improvement	135
## c)Iterate by level	136
### i.Level-by-level decomposition: the Vee diagram	136
#### 1.Detil functions into behaviors	137
#### 2.Allocate nonbehavioral requirments: linked houses of quality	137
#### 3.Maintain hierarchies and traceabilities	138
## d)Dive and surface: a system view	139
### Appendix 1 IBM Rational Rhapsody 绘制黑盒系统模型	140
### Appendix 2 IBM Rational Rhapsody 绘制白盒系统模型	144

# Preface
This template is based on the process described in the book - Getting Design Right. The author of the book is Dr. Peter L. Jackson, who is a professor in School of Operations Research and Information Engineering in Cornell University. 
This template uses the same strategy used in the book that before the last chatper the professional terms are all avoided. So the terms like system or product in the first seven chapters can be interpreted by common sense. The orginal book has many tables made by Excel to expand the anlysis. In this template, there are some diagrams made by other softwares such as IBM Rational Rhapsody and Microsoft Project because of their convenience. 

![](https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/blob/master/Image/preface.jpg)

This template follow the process which has eight stages – define, measurement, explore, optimize, develop, validate, execute and iterate.

![](https://github.com/lvzt/Mens-toilet-interactive-device-project-EN/blob/master/Image/8steps.jpg)

This template is showing a process of product design and a little degree of project management. But it’s not aiming to present delicated engineering design. Instead, it’s focusing on pre-engineering design and post-engineering test. “Vee” model clarifies the goal that this template will complete the job above the black bar and engineering experts will accomplish the mission under the bar. According to the Vee model, when project is moving downward from upper left to the middle of buttom, more detailed design is produced. When getting upward to the upper right, more tests are conducted. The point is that using every level of test to verify the engineering design at the same level. 

# **_1. Define the problem_**



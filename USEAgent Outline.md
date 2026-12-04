This is the outline of the talk on [[USEAgent as AI Software Engineer]]

1. Title:
   Unified Software Engineering Agent as AI Software Agent
   -presented by Prasun Kumar Bhuin
2. Outline
3. Section: Context (2 slides)
	1. About the paper
	   Author: Leonhard Applis and Yuntong Zhang (joint first authors from National University of Singapore)
	   Presented at Proceedings of the 2026 IEEE/ACM 48th ICSE '26
	   26 citations (Semantic Scholar)
	2. Why I chose this paper?
	   Having a single agent that can perform the work of multiple specialized agents is intriguing for me who has 3+ years of experience as a Software Engineer.
4. Section: Motivation (3 slides)
	1. The problem
		Software Engineering is composed of multiple tasks like 
			- Editing Code
			- Finding Relevant code
			- Finding relevant tests
			- Reproducing bugs
			- Reviewing code
			- Executing tests 
			- etc
	2. Current solutions and why they are not enough
		1. [[AutoCodeRover]] and Agentless are specialized for a specific task and workflow based. 
			   Cheap and interpretable but not versatile since restricted autonomy given during agent decision making.
		2. Openhands [[CodeActAgent]] and Google Jules uses provide a console to LLM to execute any command. 
			   "Extremely flexible but hard to control". Difficult to interpret and raise security concern
	3. Proposal and Benefits
		Goal is to "build an unified agent which can orchestrate and handle multiple capabilities"
		- Applicable to multiple Software engineering tasks
		- Utilizes domain specific optimization
		- Interpretable
		- More effective ensemble. Example: "better test-generation should benefit reproduction in program repair"
		- More Feasible to co-opt it Unified Agent in future development environments
5. Section: Methodology
	1. Parts of the Agent:
		1. Meta Agent
		2. Actions
		3. Task State
	2. Meta Agent
	   Solves the challenge to Adapt to tasks beyond a fixed workflow.
	3. Actions
	4. Task State
	5. [[ReAct]] 
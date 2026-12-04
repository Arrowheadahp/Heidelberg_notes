This is the outline of the talk on [[USEAgent as AI Software Engineer]]

1. Title:
   Unified Software Engineering Agent as AI Software Agent
   -presented by Prasun Kumar Bhuin
2. Outline
3. Section: Context
	1. About the paper
	   Author: Leonhard Applis and Yuntong Zhang (joint first authors from National University of Singapore)
	   Presented at Proceedings of the 2026 IEEE/ACM 48th ICSE '26
	   26 citations (Semantic Scholar)
	2. Why I chose this paper?
	   Having a single agent that can perform the work of multiple specialized agents is intriguing for me who has 3+ years of experience as a Software Engineer.
4. Section: Motivation
	1. The problem
		- Software Engineering is composed of multiple tasks like testing, debugging and repair.
		- Current solution is to have specialized agents to tackle each task
		- Author's goal is to "build an unified agent which can orchestrate and handle multiple capabilities"
	2. Benefits
		- Consolidated agentic capability for Software engineering tasks
		- More effective ensemble since for example: "better test-generation should benefit reproduction in program repair"
		- More Feasible to co-opt it Unified Agent in future development environments
	3. Current solutions and why not enough
		1. [[AutoCodeRover]] and Agentless are workflow based. Not versatile since restricted autonomy given during agent decision making.
		2. Openhands [[CodeActAgent]] and Google Jules uses provide a console to LLM to execute . Versatile but Tools usage not granular to be interpretable
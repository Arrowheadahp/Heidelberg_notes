This is the outline of the talk on [[USEAgent as AI Software Engineer]]

Additional papers: 
1. React: https://arxiv.org/abs/2210.03629
2. Survey on Large Language Models for Software Engineering: https://arxiv.org/abs/2312.15223
3. Large Language models for Software Engineering: Survey and open problems: https://arxiv.org/abs/2310.03533

Outline:
1. Title:
   Unified Software Engineering Agent as AI Software Engineer
   -presented by Prasun Kumar Bhuin
2. Outline
3. Section: Context 
	1. About the paper
	   Author: Leonhard Applis and Yuntong Zhang (joint first authors from National University of Singapore)
	   Presented at Proceedings of the 2026 IEEE/ACM 48th ICSE '26
4. Section: Introduction (2 slides)
	1. The problem
		Software Engineering is composed of multiple tasks 
		Additional paper[2] shows 112 such tasks across 5 phases of Software Development)
		The phases are 
			Requirements and Design
			Development
			Testing
			Maintenance
			Management
	2. Proposal and Benefits
		Goal is to "build an unified agent which can orchestrate and handle multiple capabilities"
		- Applicable to multiple Software engineering tasks
		- Utilizes domain specific optimization
		- Interpretable
		- More effective ensemble. Example: "better test-generation should benefit reproduction in program repair"
		- More Feasible to co-opt it Unified Agent in future development environments
5. Related Work
   4 divisions and how different agents are configured
	1. Predefined Workflow/ dynamic (cost and interpretability vs versatility): AutoCodeRover, Agentless
	2. handles multiple task types or not
	3. Granularity of unit of work (terminal level command gives"Extremely flexible but hard to control". Difficult to interpret and raise security concern): CodeActAgent, Jules
	4. is multi agent system or not
6. Section: Methodology
	1. Parts of the Agent:
		1. Orchestrator: Meta Agent
		   React style loop that reasons with output from previous action and decides on the next action
		2. Actions: 
		   The list of specialized actions available to the Meta Agent that can be invoked multiple times
		3. Memory: 
			1. short term : presented to Meta Agent
			2. consensus memory (shared knowledge): Task state
			3. long term: RAG
	2. Meta Agent
	   Solves the challenge to Adapt to tasks beyond a fixed workflow.
	   Loop
		1. Observe
			1. Current Task State
			2. overall task description
			3. Output from previous task
		2. Select action from action space
		3. Invoke action with only outcome to achieve
		4. if satisfactory answer or predefined limit reached
			1. invoke finish action
	3. Actions
	   Gets as input: Outcome to achieve
	   Changes Task State as well
	   Description of each of the 7 actions in brief
	4. Task State
	   Consensus Memory to communicate with other Actions using Artifacts
	   Includes:
		1. Code locations
		2. test locations
		3. Execution Results
		4. Diff Store
	5. ReAct (additional Paper used extensively in Meta Agent)
		1. Reasoning and Actions interleaved
		2. step up from only actions and chain of thought
		3. wide range of usage
		4. Meta Agent reasons with the task state, task description and previous outputs
		5. takes action be invoking Actions from action space
7. Section: Benchmark
	1. Need for a new Benchmark:
		1. Existing benchmarks are fragmented differing in scope and metric
		2. No single benchmark available to test all purpose AI Software Engineers
	2. USE Bench
		1. Unified Interface for agentic interaction with unified Benchmark
		2. Single API for the benchmark
		3. Amalgamation of 4 benchmarks
	3. Individual Benchmarks with examples and count of tests
		1. SWE Bench Verified: program repair
		2. SWT bench lite: Regression testing
		3. Repocod: Code generation
		4. Repotest: Test Generation
		5. Compound +2
	4. Challenges (additional Paper 3)
		1. Emergent properties of LLMs pose challenges in testing
		2. tasks such as design, documentation, analytics are hard to verify and benchmark
8. Section: Evaluation (6 slides)
	1. Setup: Claude 3.5 sonnet, Deepseekv3, temp:0
	2. Efficacy of USE Agent vs OpenHands
	3. Solutions memorized or not
	4. Ablation Study (removing dynamic action choice and Execute Tests)
	5. Self configuration (Different tasks make the Meta agent choose actions differently)
	6. Cost Analysis
9. Section: Discussion
	1. Limitations
		1. Natural Language Ambiguity
		2. Lack of Backtracking
		3. Overfitting tests in the Repo
		4. Test coverage as a proxy for capability instead of semantic coverage
	2. Criticisms:
		1. USEAgent and USEBench tackles 6 tasks that are easily verifiable and does not tackle others. 
		   Performance of USEAgent with more actions and actions that are not easily verifiable has not been verified.
		2. Additional paper 2 warns weak tests against false positives and test coverage is an inadequate oracle. USEBench inherits the leakages of its composing benchmarks
		3. Additional Paper 1, React,  states observation as a grounded environment feedback but for META Agent, some of the observation is output from another LLM. the loop is therefore not as grounded and may be self graded.
	3. Key Takeaway: "A dynamic orchestration of coarse, intent based actions gives a good trade-off between versatility across tasks, and interpretability for developers."
10. References





	5. Current solutions and why they are not enough
		1. [[AutoCodeRover]] and Agentless are specialized for a specific task and workflow based. 
			   Cheap and interpretable but not versatile since restricted autonomy given during agent decision making.
		2. Openhands [[CodeActAgent]] and Google Jules uses provide a console to LLM to execute any command. 
			   "Extremely flexible but hard to control". Difficult to interpret and raise security concern

- Editing Code
		- Finding Relevant code
		- Finding relevant tests
		- Reproducing bugs
		- Reviewing code
		- Executing tests 
		- etc (
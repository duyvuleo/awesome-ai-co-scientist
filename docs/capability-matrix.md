# Capability and evidence matrix

[← Overview](../README.md) · [Research synthesis](research-synthesis.md) · [Local reproducibility reports](reproducibility.md)

**38 systems · Sources reviewed 2027-01-02.** Source-based comparison of the cataloged systems. Cells describe inspected public documentation or author-reported methods and evaluation, not independent execution or reproduction. Memory means explicit research state, not knowledge encoded in model weights. Not established means the examined source does not establish the capability; it does not prove absence.

Each cell cites a paper, project document, or inspected code section. Numbered sources and evidence notes appear below each system. The matrix does not assign an overall ranking.

Paper reports and static code inspection are distinct from independent execution. **Not established** indicates insufficient evidence in the examined sources, not absence of a capability. See [local reports](reproducibility.md) for executed checks.

Rows follow release dates, newest first; year-only records follow dated records within each year. Memory refers to stored research state. Verification distinguishes execution checks from scientific validation.

## Research workflow

| System | Human involvement | Hypothesis generation | Experiment execution | Memory |
| --- | --- | --- | --- | --- |
| [GROVE](#grove-system)<br>2026-12-30 | A user provides the task, evaluation environment, model access, worker limits and time budgets. The controller then manages search and selection. [2](#grove-system-sources) | Agents propose alternative components of a predictive method, exclude earlier mechanisms and group compatible combinations. Execution feedback can prompt new candidates. [1](#grove-system-sources) | The controller schedules bounded implementation attempts, compares candidates within and across groups and starts parallel refinement from the selected attempts. [3,4,5,6](#grove-system-sources) | SQLite records branch histories, scores, selection decisions and deferred work. Finalists can share notes while retaining their own workspaces. [9,6](#grove-system-sources) |
| [Ramulux](#ramulus-system)<br>2026-12-30 | People supplied the topic, selected a question to pursue, chose accepted sources and wrote or approved each problem statement. The direct geometry problem included suggested proof directions. [1](#ramulus-system-sources) | Agents survey prior work, propose a first step and conjecture, then attempt it. Four judges assess the question with this evidence. Users choose which question to pursue. [1](#ramulus-system-sources) | One agent runs the initial experiment for an empirical question and a second repeats it. The selected retrieval study expanded from 512 queries to 1,670 and examined three encoders. [1](#ramulus-system-sources) | A file-based tree preserves claims, evidence, checks and cross-branch dependencies. Corrections become new nodes. A later campaign can reuse selected claims from an earlier tree. [1](#ramulus-system-sources) |
| [E4 Agent](#e4-agent-system)<br>2026-12-27 | Researchers set the starting material, objective, acceptance thresholds and prompting schedule. The agent iterates within that setup. [1](#e4-agent-system-sources) | The agent proposes up to three crystal edits per turn in Python and records a rationale and predicted lithium diffusivity before evaluation. [1](#e4-agent-system-sources) | Molecular dynamics estimates lithium and host diffusion at 600 K. The workflow uses density functional theory for the band gap and a machine-learned potential for stability. [1](#e4-agent-system-sources) | RawMemory retains the reference structure and earlier turns. The loop records proposal code, predictions, measurements and reflections for later prompts. [3,4](#e4-agent-system-sources) |
| [DeePTB-Pilot](#deeptb-pilot-system)<br>2026-12-15 | The researcher sets the objective and can review the workflow and parameters. The authors retain expert responsibility for the choice of functional, pseudopotentials, basis and other foundational approximations. [1](#deeptb-pilot-system-sources) | The paper shows diagnosis of suspect results and assessment of scaling relationships in a specified materials problem. It does not evaluate open-ended generation of research hypotheses. [1](#deeptb-pilot-system-sources) | A dependency graph coordinates local or remote simulation steps. Diagnostic checks can trigger parameter refinement and re-execution of an affected calculation. [1](#deeptb-pilot-system-sources) | The runtime persists workflow state, job logs and result records. The documented workspace supports resuming work and inspecting earlier outputs. [2](#deeptb-pilot-system-sources) |
| [Syxplain](#syxplain-system)<br>2026-11-25 | A researcher supplies a table, defines the target and features, and can provide literature or request web retrieval. The report presents conflicts for review. [1](#syxplain-system-sources) | The agent proposes formulas and chooses features, operators and transformations for symbolic regression. Its search tools withhold the law catalogue and the literature gathered during the run. [1](#syxplain-system-sources) | Numerical routines fit candidate formulas, launch PySR searches and use SINDy for rate equations. The system can integrate a candidate rate law to check whether the simulated trajectory diverges. [1](#syxplain-system-sources) | A discovery session keeps a model registry, search records and a notebook of agent observations for the current analysis. [2](#syxplain-system-sources) |
| [Abelio](#abelio-system)<br>2026-11-17 | Researchers approve the objective and constraints. For the prospective case, investigators chose one of nine reports, specified two follow-up goals and selected one proposal from each set of eight. [1](#abelio-system-sources) | Agents reframe the objective, search across disciplines and combine candidate ideas. A defender, reviewer and judge refine or discard each hypothesis. [1](#abelio-system-sources) | Abelio handed proposals to researchers. The investigators adapted the designs and performed the reported experiments. [1](#abelio-system-sources) | The defender retains debate history. Reviewers and judges start each revision without that history. A cache stores intermediate outputs keyed by agent configuration and inputs. [1](#abelio-system-sources) |
| [DiscoveryRSI](#discoveryrsi-system)<br>2026-10-16 | Researchers supply domain evidence; human reviewers assess proposals. Independent scientific validation remains necessary. [1](#discoveryrsi-system-sources) | Evolutionary search develops proposals through revision, repair, crossover, and restart. [1](#discoveryrsi-system-sources) | Compiles selected plans into Harbor tasks; readiness and execution checks are separate from scientific validation. [1](#discoveryrsi-system-sources) | Versioned hypothesis graphs link evidence, revisions, contributor histories, and execution records. [1](#discoveryrsi-system-sources) |
| [Agentic Scientist](#agentic-scientist-system)<br>2026-10-13 | Researchers define tasks and rubrics; the conference case included human result verification and manuscript editing. [1](#agentic-scientist-system-sources) | Ideation agents propose falsifiable hypotheses with implementation plans and explicit rubric targets. [1](#agentic-scientist-system-sources) | Coding agents run bounded experiments, followed by baselines, ablations, and separate final evaluation. [1,2](#agentic-scientist-system-sources) | Worker histories and distilled shared conclusions persist across research cycles; optional pruning archives earlier context. [1](#agentic-scientist-system-sources) |
| [ScientistTwo](#scientisttwo-system)<br>2026-09-17 | Starts from human-defined research problems and existing baselines; subsequent research cycles are described as autonomous. [1](#scientisttwo-system-sources) | Extracts baseline limitations, checks candidate novelty, and evolves ideas from successful and failed experiments. [1](#scientisttwo-system-sources) | Screens on subsets, escalates to full benchmarks, and adds ablation and rebuttal experiments. [1](#scientisttwo-system-sources) | Aggregates historical execution traces, including unsuccessful attempts, to guide subsequent idea evolution. [1](#scientisttwo-system-sources) |
| [ScienceBuddy](#sciencebuddy-system)<br>2026-09-15 | Researchers supply materials and steer workspace conversations; released training experiments instead use bounded simulated feedback. [1](#sciencebuddy-system-sources) | Supports evidence exploration and analysis refinement; autonomous novel-hypothesis quality is not established by the workspace demonstration. [1](#sciencebuddy-system-sources) | Workspace exposes tool execution; released RSI experiments alternate harness selection and task-model training. [1](#sciencebuddy-system-sources) | Retains task conversations, trajectories, and artifacts; harness revisions and model-weight updates are distinct mechanisms. [1](#sciencebuddy-system-sources) |
| [Eureka Machine](#recursive-eureka-machine-system)<br>2026-06-11 | Flint was developed by people and agents; earlier research included manual and AI-assisted inspection. [2,1](#recursive-eureka-machine-system-sources) | Proposes research ideas and combines promising directions across experiment branches. [1](#recursive-eureka-machine-system-sources) | Implements and tests training changes and GPU kernels; Flint extends the reported use to model development. [1,2](#recursive-eureka-machine-system-sources) | Retains useful context from earlier experiments across long-running parallel research threads. [1](#recursive-eureka-machine-system-sources) |
| [ScientistOne](#scientistone-system)<br>2026-05-25 | Seed papers and task adapters frame the pipeline; humans correct flagged score, compliance, and reference audit results. [1](#scientistone-system-sources) | Ranks literature-grounded candidate approaches by novelty and feasibility before parallel exploration. [1](#scientistone-system-sources) | Solver branches submit executable candidates to task evaluators; selected solutions receive ablation experiments. [1](#scientistone-system-sources) | Preserves retrieved references, execution logs, evaluator scores, and evidence tags connecting pipeline stages. [1](#scientistone-system-sources) |
| [auto-psych](#auto-psych-system)<br>2026 | Researchers supply the paradigms, seed theories, stimulus spaces, consent material and survey templates. Consenting Prolific participants provided choices in two domains under a researcher-approved protocol. [1](#auto-psych-system-sources) | Theorists use posterior-predictive critiques to propose or refine an explanation, then encode it as a probabilistic program in PyMC or memo. [2](#auto-psych-system-sources) | A program selects stimuli that distinguish registered models. The pipeline deployed constrained online surveys for randomness and reference games. For the number game it sampled previously collected responses. [1](#auto-psych-system-sources) | A registry carries candidate programs, fit scores and surviving models between rounds. The next design uses the candidates’ predictions, updated from the data collected so far. [2](#auto-psych-system-sources) |
| [auto_research (astrophysics)](#astrophysics-auto-research-system)<br>2026 | Researchers supply questions and decide whether checked tools are promoted from a working branch to the trusted toolkit. [1](#astrophysics-auto-research-system-sources) | Agents propose analysis procedures and missing tools for supplied research questions; autonomous selection of a research agenda is not established. [1](#astrophysics-auto-research-system-sources) | Workers perform IXPE data analysis and commission executable tools; the reported investigations use archived observations, not autonomous physical acquisition. [1](#astrophysics-auto-research-system-sources) | Generated tools persist in a separate toolkit for later use, with recorded output provenance; systematic cross-task reuse was not measured. [1](#astrophysics-auto-research-system-sources) |
| [Brilliance](#brilliance-system)<br>2026 | Scientists provide detailed requests and physics constraints, inspect results, and supply additional guidance for the harder design investigation. [1](#brilliance-system-sources) | The agent proposes and revises calculation strategies, parameterizations, and diagnostic studies within a scientist-specified objective. [1](#brilliance-system-sources) | Agent-written programs call JuTrack for lattice design, particle tracking, and offline measured-response calibration; live machine operation is not evaluated. [1](#brilliance-system-sources) | Dedicated project workspaces retain conversation history, programs, inputs, lattices, and numerical outputs for continued investigation. [1](#brilliance-system-sources) |
| [CAMSPER](#camsper-system)<br>2026 | Project owners choose permitted resources. Researchers review proposed jobs and confirm changes in the built-in interface. External clients handle their own confirmations. [1](#camsper-system-sources) | The authors describe planning tool calls and answering research questions. They do not establish a procedure for generating and comparing competing hypotheses. [1](#camsper-system-sources) | Approved jobs can run locally, in a sandbox, on CAMCEADHUB or through Slurm. The system can submit and monitor processing jobs for authorized users. [1](#camsper-system-sources) | Project verifiers accept facts and decisions with their reasons and alternatives. Temporary context expires. Users can review proposed lessons before sharing them. [1](#camsper-system-sources) |
| [Copanion](#copanion-system)<br>2026 | Researchers set the goal and can steer work through messages, reports or responses to agent requests. The main benchmark runs proceeded without mid-run user intervention. [1](#copanion-system-sources) | The agent proposes candidate methods using trade-offs between earlier results, tree search and lessons retrieved across branches. It can reject the recommended parent or start a new branch. [1](#copanion-system-sources) | The agent sets up comparisons, implements methods, runs experiments and revises work after checks. Time remaining enters model requests. The time-budget study allowed overruns. [1](#copanion-system-sources) | A tree records method ancestry. Stored hypotheses, experiments and lessons support later search. Report snapshots preserve the supporting files for follow-up questions. [1](#copanion-system-sources) |
| [DiscoveryAgent](#discoveryagent-system)<br>2026 | Scientists specify data and objectives, select or rewrite hypotheses between rounds, interrogate checkpoints and perform consequential follow-up interpretation and analyses. [1](#discoveryagent-system-sources) | A hypothesis agent proposes directions from literature and accumulated findings; autonomous selection or scientist editing determines the next scoped investigation. [1](#discoveryagent-system-sources) | A director dispatches sandboxed computational analyses, literature/web queries and optional Census or OpenTargets tools; physical laboratory execution is outside scope. [1](#discoveryagent-system-sources) | Three-agent empirical-memory integration carries findings between rounds; active/passive code documentation, query checkpoints and Git history preserve procedural and artifact state. [1](#discoveryagent-system-sources) |
| [EDL](#edl-system)<br>2026 | Researchers provide the task, evaluator, resource limits and environment. The controller selects the next experiments within those limits. [1](#edl-system-sources) | The controller proposes a concrete code change and its intended mechanism, chooses source implementations and specifies what to preserve or check. [2](#edl-system-sources) | The outer loop passes plans to coding workers and records implementation, evaluation and repair. Results from the committed experiments inform the next round. [2](#edl-system-sources) | A trial journal retains successes, failures and costs, indexed by algorithmic direction. The next controller can retrieve detailed histories behind the summaries. [2](#edl-system-sources) |
| [Geophysics Agent](#geophysics-agent-system)<br>2026 | Researchers upload spectra, supply measurement conditions and cell geometry, and ask analysis questions. The assistant identifies additional measurements that could resolve ambiguity. [1](#geophysics-agent-system-sources) | The workflow considers predefined explanations for an observed shift, including changes in pore water or at mineral surfaces. It can leave the cause undetermined. [1](#geophysics-agent-system-sources) | The deployed assistant calls tools to check and fit spectra and plot results. The author ran the joint transport and spectral fits separately by script. [1](#geophysics-agent-system-sources) | The agent retains the last six user turns and associated tool calls in context. The project also stores raw measurements, provenance records and conversation traces. [1](#geophysics-agent-system-sources) |
| [GWAgent](#gwagent-system)<br>2026 | Researchers specify the scientific objective, physical starting model, validation metrics and stopping rules. They supervise data splits and examine candidate outputs for shortcuts. [1](#gwagent-system-sources) | The agent proposes analytic residual models and changes to their basis and tests whether they improve agreement with the simulator. The supplied decomposition constrains the search. [1](#gwagent-system-sources) | Claude Code executes proposed implementations, compares simulated waveforms and times candidates. The paper describes stages for dynamics, residual fitting, simplification and parameter inference. [1](#gwagent-system-sources) | Successful and failed attempts are preserved as context. The workflow records source code, fitted models, metrics, plots and optimization logs across iterations. [1](#gwagent-system-sources) |
| [NORA](#nora-system)<br>2026 | Nine checkpoint types structure oversight; case reports record additional substantive interventions in data, environment, methods, and scope. [1](#nora-system-sources) | Literature synthesis, candidate ideas, and novelty checks precede human direction selection within spatial data science. [1](#nora-system-sources) | Skills coordinate spatial data processing, analysis, and research artifacts; case studies cover street-view estimation, crime fairness, and surface depressions. [1](#nora-system-sources) | Structured handoff and project files retain pipeline position, review state, experiment outputs, and recovery context across sessions. [1](#nora-system-sources) |
| [OceanMind](#oceanmind-system)<br>2026 | Researchers provide an ocean question and dataset context. They can clarify missing parameters, inspect the workflow and refine the request as intermediate maps and calculations appear. [1](#oceanmind-system-sources) | The paper demonstrates testing a user-supplied hypothesis about bloom locations and water masses. It leaves independent generation of new research questions unassessed. [1](#oceanmind-system-sources) | The controller runs computations over ocean state estimates. An agent can supply a restricted Python step for an operation outside the registered tools. [1](#oceanmind-system-sources) | A memory agent selects context before planning and synthesis. It can retain user preferences, definitions, artifacts and procedures across turns. Explicit instructions take priority. [1](#oceanmind-system-sources) |
| [OpenResearch](#openresearch-system)<br>2026 | Researchers select agents and compute, review the proposed team and follow a director chat. Members can continue work while the director handles routine questions or escalates decisions to the researcher. [1,5,6,10,11](#openresearch-system-sources) | Project documents literature-grounded hypothesis development using alphaXiv, bioRxiv, and PubMed integrations. [1](#openresearch-system-sources) | Teams can run locally or on remote backends and cap agent and compute spending separately. Cost estimates can be unavailable. Queued member runs count toward a configured concurrency limit. The director’s own runs are exempt. [1,2,3,5,7,9,12](#openresearch-system-sources) | Local SQL storage links experiment logs, code and artifacts. Eligible chats keep versioned reports. The team shares experiment cards and review requests. Pending questions and subscriptions persist across restarts. [1,2,4,6,9,11](#openresearch-system-sources) |
| [OpenScientist](#openscientist-system)<br>2026 | Researchers supply questions, data, and iteration limits. Co-investigation mode pauses between iterations for researcher feedback. [3](#openscientist-system-sources) | Documents iterative proposal, prioritization, testing, and supported/rejected hypothesis records informed by data and literature. [2](#openscientist-system-sources) | Python execution returns outputs, plots, and failure information with configurable timeouts; this is computational analysis, not demonstrated physical laboratory control. [4](#openscientist-system-sources) | Database-backed knowledge state records hypotheses, findings, literature, analysis logs, iteration summaries, and researcher feedback. [5](#openscientist-system-sources) |
| [Repo2Reproduce](#repo2reproduce-system)<br>2026 | The researcher supplies a paper, its official repository and optionally the exact result to reproduce. Without a specified result, the agent selects a feasible central claim. [3](#repo2reproduce-system-sources) | The target-selection agent recovers an existing claim. The inspected documentation does not describe generating new scientific hypotheses. [3](#repo2reproduce-system-sources) | A controller runs the validated manifest, checks termination and expected outputs, and bounds repairs. Platform-specific ports are checked for numerical parity before separate performance comparisons. [1](#repo2reproduce-system-sources) | Each run persists its target, configuration, execution manifest, logs and patches. Stored artifacts support inspection and resumption at a missing or invalid stage. [1](#repo2reproduce-system-sources) |
| [Repo2ROCm](#repo2rocm-system)<br>2026 | The user supplies a research repository. In the evaluation, researchers selected repositories and defined tasks and the grading rubric. The software plans and attempts the migration. [1](#repo2rocm-system-sources) | The planner proposes compatibility repairs for an existing workload. Open-ended scientific hypothesis generation was outside the reported task. [1](#repo2rocm-system-sources) | The executor builds the environment, adapts code and runs a repository workload. A limited optional mode attempts an explicit paper experiment. [1](#repo2rocm-system-sources) | The system stores prior repair actions and outcomes, retrieves similar failures and distills completed trajectories to guide subsequent repositories. [1](#repo2rocm-system-sources) |
| [ResearchWorld](#researchworld-system)<br>2026 | Researchers construct the ten questions from prior papers, define the search boundary, rubrics and comparison protocol, and set worker and resource configurations. The authors used automated reviewers and judges. [1](#researchworld-system-sources) | An idea role proposes research directions and an idea-review role critiques them. Other roles can request revisions when experimental results challenge the proposed claim. [2](#researchworld-system-sources) | The experiment role runs computational analyses on public inputs under CPU, memory and time limits and returns code and results to downstream roles. [1](#researchworld-system-sources) | Each role owns a workspace. A queue and append-only ledger record pending work, actions and resource use. Checkpoints preserve project state when a new worker takes over. [4](#researchworld-system-sources) |
| [ScienceDB AI dataset Q&A](#sciencedb-dataset-qa-system)<br>2025-12-31 | The researcher selects or supplies a dataset and asks a question. The reported planner requests clarification when operation dependencies form a cycle. [1](#sciencedb-dataset-qa-system-sources) | The paper evaluates questions about existing datasets. Autonomous generation and testing of new scientific hypotheses is unestablished. [1](#sciencedb-dataset-qa-system-sources) | Executes computational analyses on selected files and columns, including filtering, normalization and supported joins, after a planner resolves dependencies. [1](#sciencedb-dataset-qa-system-sources) | Session state and step-level traces are stored in PostgreSQL. Persistent file summaries and typed relations provide dataset context for later queries. [1](#sciencedb-dataset-qa-system-sources) |
| [Kosmos](#kosmos-system)<br>2025-11-04 | Scientists curate datasets and objectives, critically assess findings, and supply validation evidence; one final discovery report is manually curated. [3](#kosmos-system-sources) | Iterates literature search, data analysis, and hypothesis generation around the supplied research objective. [1](#kosmos-system-sources) | Executes computational analyses on supplied datasets; physical experiment execution is not established as a system capability. [1](#kosmos-system-sources) | A structured world model consolidates agent outputs and guides later research cycles. [1](#kosmos-system-sources) |
| [AI Scientist v2](#ai-scientist-v2-system)<br>2025-04-10 | Researchers supply topics; the workshop study selected initial ideas and best completed manuscripts across multiple runs. [1](#ai-scientist-v2-system-sources) | Generates and refines ideas from a topic brief with literature-based novelty checking. [1,2](#ai-scientist-v2-system-sources) | Progressive tree search develops prototypes, tunes hyperparameters, executes research agendas, and runs ablations. [1](#ai-scientist-v2-system-sources) | Search nodes retain code and error information; stage checkpoints and selected nodes carry progress forward. [1](#ai-scientist-v2-system-sources) |
| [Google Co-Scientist](#google-co-scientist-system)<br>2025-02-19 | Scientists set objectives, constraints, and feedback; all three biomedical validation campaigns used expert involvement. [1,2](#google-co-scientist-system-sources) | Generates, critiques, ranks, and evolves hypotheses through multi-agent debate and tournaments. [1,2](#google-co-scientist-system-sources) | Proposes experimental protocols; collaborating researchers conduct the reported wet-lab validation. [2](#google-co-scientist-system-sources) | Persistent context memory stores agent/system state and tournament progress; feedback updates prompts rather than model weights. [1,2](#google-co-scientist-system-sources) |
| [Agent Laboratory](#agent-laboratory-system)<br>2025-01-08 | Humans supply the research idea; optional co-pilot checkpoints approve or redirect each subtask. [1](#agent-laboratory-system-sources) | Develops experiment plans around researcher-supplied ideas after literature review. [1](#agent-laboratory-system-sources) | Prepares datasets, iteratively writes and repairs Python experiments, and interprets outputs before report writing. [1](#agent-laboratory-system-sources) | Retains bounded code/error histories and paper summaries; documented checkpoints restore workflow state. [1,2](#agent-laboratory-system-sources) |
| [Biomni](#biomni-system)<br>2025 | Researchers issue biomedical requests and supply data; the agent plans tool use and executes generated analysis code. [1](#biomni-system-sources) | Documents hypothesis generation from analyses, including a single-cell annotation example. [1](#biomni-system-sources) | Runs code against a biomedical tool/software environment; this does not establish autonomous physical laboratory operation. [1](#biomni-system-sources) | Exposes conversation traces and retrieves curated know-how; adaptive memory across research projects is not established here. [1](#biomni-system-sources) |
| [ClimateAgent](#climateagent-system)<br>2025 | Researchers provide a question and configure model and data access. Benchmark authors specify data sources, analysis requirements and expected outputs. Users can resume from a selected step. [1](#climateagent-system-sources) | The planner decomposes a supplied analysis task. The study leaves independent generation and testing of new climate hypotheses unassessed. [1](#climateagent-system-sources) | Specialized modules generate and run scripts to retrieve data, compute statistics, draw figures and write reports. The controller retries failed steps within a fixed limit. [1](#climateagent-system-sources) | The controller writes task state to context.json and reloads it for resumed runs. Saved results include selected script paths and captured output or failure messages. [3](#climateagent-system-sources) |
| [Virtual Lab](#virtual-lab-system)<br>2025 | A human researcher sets meeting agendas and provides high-level feedback to specialist agents. [1,3](#virtual-lab-system-sources) | Team and individual discussions develop research approaches; the demonstrated campaign designed a nanobody pipeline. [1,3](#virtual-lab-system-sources) | Agents produced computational design workflows; the paper reports separate experimental testing of resulting nanobodies. [1,3](#virtual-lab-system-sources) | Meeting code accepts prior summaries and context, accumulates messages, and saves discussions as JSON and Markdown. [2](#virtual-lab-system-sources) |
| [AI Scientist v1](#ai-scientist-system)<br>2024 | Humans provide executable starting templates, baseline experiments, and the research domain. [1,2](#ai-scientist-system-sources) | Proposes template-conditioned ideas and filters similarity through literature search. [1](#ai-scientist-system-sources) | Edits template code, runs computational experiments, repairs failures, and produces plots and manuscripts. [1](#ai-scientist-system-sources) | Maintains an idea archive and experimental notes; reported parallel experiments omitted waiting for review feedback before new ideation. [1](#ai-scientist-system-sources) |
| [Coscientist](#coscientist-system)<br>2023 | Users specify tasks and supply hardware/materials; the integrated chemistry experiment still required manual plate movement. [1](#coscientist-system-sources) | Plans syntheses and selects reaction conditions; unrestricted novel-hypothesis discovery is not established by these tasks. [1](#coscientist-system-sources) | Uses code execution and laboratory APIs, demonstrated with Opentrons and Emerald Cloud Lab. [1](#coscientist-system-sources) | Planner receives tool outputs as conversational messages; durable research memory across independent runs is not established. [1](#coscientist-system-sources) |

## Evidence and access

| System | Verification | Available code | Evaluation setting |
| --- | --- | --- | --- |
| [GROVE](#grove-system)<br>2026-12-30 | TDC requires independently executed collaboration results before hidden testing. NatureBench sends the highest-scoring submission from any stage to a model judge with source, outputs and selected trace evidence. [8,7,9,10](#grove-system-sources) | Public code includes the stage controller, benchmark adapters and run database. Benchmark data and the upstream NatureBench environment are separate. [3,9,8,7,2](#grove-system-sources) | The authors ran 22 TDC-ADMET tasks and ten NatureBench Lite tasks three times per configuration. Each run had one RTX A6000 and a four-hour research budget. [1](#grove-system-sources) |
| [Ramulux](#ramulus-system)<br>2026-12-30 | The engine records a checker’s verdict and can assign repairs. Closure requires a completed, accepted proof with the designated claim identifier. The question scorer can still recommend an open or disputed question. [7,6,5](#ramulus-system-sources) | Ramulux v1.2 includes the question loop, engine, campaign inputs and both original and revised proofs. The Lean formalizations take numerical bounds as inputs. Separate programs check those bounds. Live agents require model access. [14,15,16,17,18](#ramulus-system-sources) | Ten questions from one topic included eight theoretical comparisons between one agent and short campaigns. People selected one question for a retrieval study. Separate campaigns addressed one geometry problem. [1](#ramulus-system-sources) |
| [E4 Agent](#e4-agent-system)<br>2026-12-27 | The code checks host diffusion, band gap and energy above the convex hull. Unmeasured criteria block eligibility. It ranks eligible proposals by lithium diffusivity. [5,6](#e4-agent-system-sources) | The public release includes fixed and alternating policy examples. The mock demonstration bypasses the model and scientific calculations. Full runs require external services, GPU resources and VASP on Slurm. [2](#e4-agent-system-sources) | The main comparison covers three models, four policies and three runs per combination, each lasting 30 turns from LGPS. A separate Kimi study varies reasoning effort. [1](#e4-agent-system-sources) |
| [DeePTB-Pilot](#deeptb-pilot-system)<br>2026-12-15 | Checks compare physical observables with expected behavior. Figure 2 shows an apparent gap shrinking after a band crossing was sampled more densely. [1](#deeptb-pilot-system-sources) | The official repository supplies a backend, scientific tool interfaces, plugins and documentation for running the workflow locally or remotely. [2](#deeptb-pilot-system-sources) | The authors studied nanotube band gaps and transport in simulation. Results cover 569 nanotubes in the atlas and 102 structures in the low-temperature device analysis. [1](#deeptb-pilot-system-sources) |
| [Syxplain](#syxplain-system)<br>2026-11-25 | The selector checks ordinary equations against context and literature before ranking eligible fits by cross-validation. A separate report compares the recommendation with held-out performance and other evidence. Warnings do not override the choice. [3](#syxplain-system-sources) | The MIT repository provides the agent backend, web interface, PySR worker, local Slurm emulator and documentation for REST and MCP clients. Full analyses require access to a language model. [4](#syxplain-system-sources) | The authors demonstrate two targets on one synthetic coating line, phosphorus estimation on 119 soil samples and one-step temperature prediction at one river gauge. The supplement includes an additional soil run. [1](#syxplain-system-sources) |
| [Abelio](#abelio-system)<br>2026-11-17 | Reviewers challenge claims against retrieved literature. The report writer matches citation markers to records. Researchers evaluated two selected proposals experimentally. [1](#abelio-system-sources) | Public Rust components cover ideation and report writing. The gateway release contains its prompt. A substitute search service replaces the production backend. [2,3,4](#abelio-system-sources) | The authors compared hypotheses on shared objectives from a set of 50 and tested stage omissions. One human-selected research direction led to two prospective cell studies. [1](#abelio-system-sources) |
| [DiscoveryRSI](#discoveryrsi-system)<br>2026-10-16 | Blinded critique and development-set checks; independent calibration of automated scientific scores remains pending. [1](#discoveryrsi-system-sources) | Public harness, adapters, role prompts, replay store, benchmark runner, and model checkpoint; private campaign traces excluded. [2,3,4](#discoveryrsi-system-sources) | Life-science evaluations and a battery extension; automated scoring, human proposal review, and retrospective literature matching. [1](#discoveryrsi-system-sources) |
| [Agentic Scientist](#agentic-scientist-system)<br>2026-10-13 | Evaluator checks, rubric gates, evidence maps, and model audits; human audits still found evaluation-protocol violations. [1](#agentic-scientist-system-sources) | Public orchestration implementation, example evaluators, presets, and run-inspection interface. [2](#agentic-scientist-system-sources) | Author-run computational task and model comparisons, plus a separately human-supervised ALIFE research case. [1](#agentic-scientist-system-sources) |
| [ScientistTwo](#scientisttwo-system)<br>2026-09-17 | Combines experimental comparisons, artifact integrity audits, and simulated peer review; the paper also reports human manuscript evaluation. [1,2](#scientisttwo-system-sources) | Generated research artifacts are presented; a release of the complete orchestration framework is not established by the project page. [2](#scientisttwo-system-sources) | 107 publication-derived problems yield 86 successful improvements; most score and review comparisons condition on those successes. A separate human study assesses 33 papers. [1](#scientisttwo-system-sources) |
| [ScienceBuddy](#sciencebuddy-system)<br>2026-09-15 | Users inspect tool records; the simplified experiment uses verifier-assisted feedback and fixed validation-task selection. [1](#sciencebuddy-system-sources) | Simple-SciBuddy experiment source is public; hosted frontend, accounts, and product API source are excluded. [1](#sciencebuddy-system-sources) | Frozen train/validation/test tasks with sequential harness/RL stages; separate recorded biomedical workspace demonstrations. [1](#sciencebuddy-system-sources) |
| [Eureka Machine](#recursive-eureka-machine-system)<br>2026-06-11 | Checks reward hacking and variance; human feedback helped improve detectors. These are creator-reported safeguards. [1](#recursive-eureka-machine-system-sources) | Selected training scripts and kernels are public outputs; complete Eureka Machine framework source is not established. [3](#recursive-eureka-machine-system-sources) | NanoChat Autoresearch, NanoGPT Speedrun, and SOL-ExecBench; later Flint development is a separate product case. [3,2](#recursive-eureka-machine-system-sources) |
| [ScientistOne](#scientistone-system)<br>2026-05-25 | Four integrity checks audit scores, compliance, references, and method–code alignment; majority votes miss a documented own-system exploit. [1](#scientistone-system-sources) | Generated papers and solver code are public; full framework source availability is not established by the project page. [2](#scientistone-system-sources) | 75 adapted ADRS outputs; MLE-Bench transfer permits repeated test-grader feedback to select submissions, departing from the official single-submission protocol. [1](#scientistone-system-sources) |
| [auto-psych](#auto-psych-system)<br>2026 | Checks include convergence, predictive distinctness and comparison with seeds. A preregistered test on new participants checked reference-game predictions, while separate simulated studies tested recovery of known response distributions. [1,3](#auto-psych-system-sources) | The authors provide a public MIT-licensed framework and instructions for simulated, archived and live collection. A tagged snapshot accompanies the reference-game preregistration. [4,5](#auto-psych-system-sources) | Three constrained paradigms, three discovery runs per paradigm. Two of three reference-game winners beat the strongest promoted seed in the preregistered follow-up with 1,108 included participants. [1](#auto-psych-system-sources) |
| [auto_research (astrophysics)](#astrophysics-auto-research-system)<br>2026 | Tool gates and cross-provider review stopped 64/65 planted defects; review rejected 40/69 defect-free controls. Reports check numerical provenance, which does not certify scientific correctness. [1](#astrophysics-auto-research-system-sources) | Public orchestration and separate toolkit source; configured model services and astronomy dependencies are required. [2](#astrophysics-auto-research-system-sources) | Four related IXPE analyses, a planted-defect/control benchmark, and three runs per model-role assignment; these are author-run evaluations, not independent reproduction. [1](#astrophysics-auto-research-system-sources) |
| [Brilliance](#brilliance-system)<br>2026 | Candidate-linked numerical results, finite-sample tracking, exported-lattice checks, and specialist calibration comparisons; partial outcomes remain explicit. [1](#brilliance-system-sources) | Public Python framework, JuTrack integration, expert modules, and example gallery; Julia and a configured model backend are required. [2](#brilliance-system-sources) | Storage-ring design and offline HEPS calibration cases, with an expert-module ablation and a model comparison; not a repeated multi-task reliability benchmark. [1](#brilliance-system-sources) |
| [CAMSPER](#camsper-system)<br>2026 | The chat checks whether cited passages support answers. Logs preserve tool calls and approvals. The authors scored evaluation answers against prepared keys. [1](#camsper-system-sources) | The public astronomy package provides calculators, archive access and tools for local files. The hosted service requires registration. A release of the full platform source remains unverified. [2,3](#camsper-system-sources) | Nine models answered questions with and without retrieval and tools. Of 148 prepared questions, 52 to 142 contributed paired scores per model. [1](#camsper-system-sources) |
| [Copanion](#copanion-system)<br>2026 | Deterministic checks inspect required fields and file links. A model assesses stage completion. A separate Codex audit measured coverage of seven evidence categories without rerunning the full experiments. [1](#copanion-system-sources) | The public repository includes the research workflow, evidence validation routines, a generated Rotation-VQ paper and a replay of the recommendation study. Upstream data and checkpoints are separate. [2,3,4,5,6](#copanion-system-sources) | Five Scientist-Bench tasks and 75 MLE-bench tasks complement a 150-hour recommendation study and a 70-hour post-training study using feedback from 50 GPQA questions. [1](#copanion-system-sources) |
| [DiscoveryAgent](#discoveryagent-system)<br>2026 | Read-only audit agents trace existing evidence; separate execution-enabled audits recompute or extend analyses. Synthetic-error tests and test-access remediation are distinct from general scientific correctness. [1](#discoveryagent-system-sources) | Public core framework and campaign starting configurations; separate interactive Mac app and selected generated-analysis package. Historical prompts, environments and research inputs are not fully bundled. [3,4,5,6](#discoveryagent-system-sources) | Two predictive tasks, three expert-led case studies, automated planted-error audits and an eight-person review study; some predictors and findings are author-reconstructed or extended post hoc. [1](#discoveryagent-system-sources) |
| [EDL](#edl-system)<br>2026 | The planner checks proposed source roles and available execution slots. Validation scores guide search, followed by separate final submission evaluations on MLE-Lite. [2,4](#edl-system-sources) | Public implementations and guides cover MLE-Lite, AI4AI-Bench and nanoGPT. The authors document the NatureBench Lite launcher as outside the release. [3](#edl-system-sources) | Author comparisons span 22 MLE-Lite tasks, ten selected NatureBench tasks, a nanoGPT speedrun and eight AI4AI-Bench tasks, with different budgets for each setting. [1](#edl-system-sources) |
| [Geophysics Agent](#geophysics-agent-system)<br>2026 | Tools flag unresolved estimates and log exclusions. Verification includes contract and mutation tests, synthetic cases and replay of conversations against the deployment. [1](#geophysics-agent-system-sources) | Public source includes the ReAct loop, tool loading and registration of functions that couple transport to spectra. These registrations alone do not show which functions ran in the deployment. [2,3](#geophysics-agent-system-sources) | The author illustrates a live analysis request and separately compares mechanistic models on one sand column. The comparison withholds frequencies and, in a separate fit, a flushing interval. [1](#geophysics-agent-system-sources) |
| [GWAgent](#gwagent-system)<br>2026 | The researchers compare detector-weighted waveform mismatch, phase error and runtime with the reference simulator. Timing checks on new configurations exposed cached results. Human checks also caught errors in data partitioning. [1](#gwagent-system-sources) | Public MIT-licensed repository with workflow instructions, a dynamics implementation, modulation-fitting scripts and comparison utilities. The published workflow describes individual stages and progress tracking. [3,4](#gwagent-system-sources) | The authors fit eccentric binary black-hole waveforms to simulator outputs and evaluate 150 separate validation waveforms. They apply the resulting surrogate to GW200129 and compare its likelihoods to the reference model. [1](#gwagent-system-sources) |
| [NORA](#nora-system)<br>2026 | Separate reviewers and rubric gates guide revision, but generated examples retain validation errors, including an invalid fairness-bound proof in Appendix F.1. [1](#nora-system-sources) | Public skills, agent definitions, hooks, and helper tools run inside Claude Code; the current README documents 23 workflow skills. [2](#nora-system-sources) | Three spatial case studies, six expert raters and three LLM reviewers; expert rigor averages 5.17/10. Four component ablations are qualitative. [1](#nora-system-sources) |
| [OceanMind](#oceanmind-system)<br>2026 | The controller validates arguments, dependencies and output types. Bounded replanning can reuse valid intermediate results. The paper compares selected fields with in situ and satellite observations. [1](#oceanmind-system-sources) | The public LangGraph implementation registers agent, tool and finalization steps, with optional answer-generation nodes. The code alone does not identify the configuration used for the paper’s benchmark. [2](#oceanmind-system-sources) | The authors tested 240 ocean analysis queries at four complexity levels and illustrated other regions with selected Copernicus data products. [1](#oceanmind-system-sources) |
| [OpenResearch](#openresearch-system)<br>2026 | Inspectability is documented; an independent scientific-validity verification protocol is not established by the README. [1](#openresearch-system-sources) | The project publishes the workspace source, desktop builds and command-line client. The v0.3.0 release notes warn that older 0.2.x clients cannot read the migrated database. [1,8,9](#openresearch-system-sources) | A controlled discovery evaluation is not established by the examined README; it describes product workflows. [1](#openresearch-system-sources) |
| [OpenScientist](#openscientist-system)<br>2026 | Citation validation matches quoted snippets against stored abstracts. This establishes textual correspondence, not the correctness of analyses or scientific conclusions. [5](#openscientist-system-sources) | Public Apache-2.0 source supports self-hosting; pinned code was inspected without installation or runtime validation. [1](#openscientist-system-sources) | Five main and three supplementary cases include a hidden within-cohort test, an external cohort and randomized control, repeated runs on one question and a prespecified comparison assessed by one blinded expert. [9,10,11](#openscientist-system-sources) |
| [Repo2Reproduce](#repo2reproduce-system)<br>2026 | Compares the measured value, metric, protocol, aggregation and relevant baseline advantage with the frozen target. Sections 5 and 8 give different scalar tolerances. [2](#repo2reproduce-system-sources) | AMD provides the framework and documents its stages, dependencies and AMD GPU requirements. The public benchmark README lists 22 paper–repository pairs. [3,4](#repo2reproduce-system-sources) | Same-model comparison on 25 selected paper claims. The structured workflow matched 21 and the general coding agent matched 13. The aggregate assesses the complete system. [1](#repo2reproduce-system-sources) |
| [Repo2ROCm](#repo2rocm-system)<br>2026 | Functional verification requires runtime evidence of GPU-backed work. A separate metric verifier compares outputs with explicit target values and tolerances. [1](#repo2rocm-system-sources) | The public repository documents the migration system, benchmark harness, operating modes and artifact formats. [2](#repo2rocm-system-sources) | The paper reports 60 functional migrations, a ten-repository same-model comparison, a 20-repository paired memory ablation and two paper-metric case studies. [1](#repo2rocm-system-sources) |
| [ResearchWorld](#researchworld-system)<br>2026 | Internal review can send work back for revision. In the evaluation, order-swapped model judges audited manuscripts against code, output files and histories on four criteria. [2](#researchworld-system-sources) | The public v1.0.0 tag identifies the inspected research runtime and evaluation suite. The documentation identifies external assets for auxiliary benchmarks. [3,4,7](#researchworld-system-sources) | Ten research tasks. The team scored 9–1–0 against Claude Code in the primary project audit and 7–2–1 after three early team runs were replaced under uniform per-container limits (wins–ties–losses). [1,5,6](#researchworld-system-sources) |
| [ScienceDB AI dataset Q&A](#sciencedb-dataset-qa-system)<br>2025-12-31 | An LLM validator checks reads, joins and dependency order. A trace verifier checks the dataset, cited variables and support from generated code before returning the answer. [1](#sciencedb-dataset-qa-system-sources) | CNIC documents a hosted Q&A service and the paper describes its backend. A public release of the implementation was not established. [3,1](#sciencedb-dataset-qa-system-sources) | The authors compare eight baselines on 25,846 generated questions with unanswerable probes and report a separate weighted comparison from online session logs. [2](#sciencedb-dataset-qa-system-sources) |
| [Kosmos](#kosmos-system)<br>2025-11-04 | Reports link claims to papers or notebooks; expert reanalysis checks 102 sampled statements, with weaker interpretation accuracy than analysis accuracy. [3](#kosmos-system-sources) | Hosted access is documented; a complete public framework source release is not established by the examined announcement. [2](#kosmos-system-sources) | Seven discovery case studies across data-rich fields; statement accuracy assessed on 102 statements from three reports. [1](#kosmos-system-sources) |
| [AI Scientist v2](#ai-scientist-v2-system)<br>2025-04-10 | Replications, ablations, and visual/model review are supplemented by workshop review; internal audits still find leakage and claim–code mismatches. [1](#ai-scientist-v2-system-sources) | Public tree-search workflow, configuration, ideation, and manuscript-generation source. [2](#ai-scientist-v2-system-sources) | Three human-selected workshop submissions from multiple runs; one received an acceptance-worthy decision and all were withdrawn under the evaluation agreement. [1](#ai-scientist-v2-system-sources) |
| [Google Co-Scientist](#google-co-scientist-system)<br>2025-02-19 | Combines model tournaments, expert assessment, and specific biomedical experiments; model ranking alone is not empirical validation. [1,2](#google-co-scientist-system-sources) | Nature explicitly states full source is unavailable; pseudocode, prompts, and experimental access are provided. [1,3](#google-co-scientist-system-sources) | Biomedical case studies in drug repurposing, liver fibrosis, and antimicrobial resistance, with automated and human hypothesis assessment. [1,2](#google-co-scientist-system-sources) |
| [Agent Laboratory](#agent-laboratory-system)<br>2025-01-08 | Execution feedback and simulated reviewer refinement; authors separately collect human ratings of generated research. [1](#agent-laboratory-system-sources) | Public multi-agent workflow, solvers, and configurations under MIT licensing. [2](#agent-laboratory-system-sources) | Five selected research questions, co-pilot studies, and separate mle-solver evaluation on MLE-Bench. [1](#agent-laboratory-system-sources) |
| [Biomni](#biomni-system)<br>2025 | Provides trace inspection and a task-scoring benchmark interface; a universal scientific-claim verifier is not established. [1](#biomni-system-sources) | Public agent and environment source; the README distinguishes the frozen release from the hosted platform. [1](#biomni-system-sources) | README documents Biomni-Eval1 with 433 instances across ten biological reasoning tasks, plus usage examples. [1](#biomni-system-sources) |
| [ClimateAgent](#climateagent-system)<br>2025 | The system uses metadata checks, syntax checks and execution feedback. A separate model judge compares reports and figures with expert references. Experts identified omissions in an atmospheric river map. [1](#climateagent-system-sources) | The public repository contains the workflow runner, benchmark prompts, reference reports and figures, grading scripts and a GPT-5 baseline. Some tasks require access to external data providers. [2](#climateagent-system-sources) | The authors compare reports on 85 climate workflows across six domains. They also test removing prior context on six tasks and report a preliminary six-task comparison with DeepAgent. [1](#climateagent-system-sources) |
| [Virtual Lab](#virtual-lab-system)<br>2025 | Reported wet-lab binding measurements complement computational design scores; released discussions and experimental data permit inspection. [3](#virtual-lab-system-sources) | Public agent-meeting implementation and nanobody-design notebooks, discussions, and computational results. [1,3](#virtual-lab-system-sources) | A SARS-CoV-2 nanobody-design campaign with 92 designed candidates and experimental binding evaluation. [3](#virtual-lab-system-sources) |
| [AI Scientist v1](#ai-scientist-system)<br>2024 | Uses execution feedback, literature novelty checks, and an LLM reviewer; reviewer ratings do not establish claim correctness. [1](#ai-scientist-system-sources) | Public pipeline, templates, and example outputs; external model and compute dependencies remain. [2](#ai-scientist-system-sources) | Author-run diffusion, language-modeling, and grokking experiments with automated manuscript assessment. [1](#ai-scientist-system-sources) |
| [Coscientist](#coscientist-system)<br>2023 | Reports measured reaction products, lookup-table yield optimization, and cloud-lab quality-control failures. [1](#coscientist-system-sources) | Supporting data and simplified implementation are public; Apache 2.0 with Commons Clause restricts commercial use. [2](#coscientist-system-sources) | Six chemistry and automation tasks, including physical synthesis and optimization over previously measured reaction datasets. [1](#coscientist-system-sources) |

## Evidence notes

<a id="grove-system"></a>

### GROVE

[Catalog entry](systems.md#grove-system) · Source check: 2027-01-02.

NatureBench Lite allows repeated evaluator feedback and uses a model for validity review. Equal research time does not imply equal token use or elapsed time. The implementation was inspected without execution.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Project documentation | [2](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/README.md) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/pdf/2612.50156v1) |
| Experiment execution | Code inspection | [3](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/run.py) · [4](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/stages/explore.py) · [5](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/stages/screen.py) · [6](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/stages/collaborate.py) |
| Memory | Code inspection | [9](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/db.py) · [6](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/stages/collaborate.py) |
| Verification | Code inspection | [8](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/benchmarks/tdc.py) · [7](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/benchmarks/naturebench.py) · [9](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/db.py) · [10](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/benchmarks/review_evidence.py) |
| Available code | Code inspection | [3](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/run.py) · [9](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/db.py) · [8](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/benchmarks/tdc.py) · [7](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/benchmarks/naturebench.py) · [2](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.50156v1) |

<a id="grove-system-sources"></a>

1. [GROVE v1](https://arxiv.org/pdf/2612.50156v1) — Sections 3–4 and Figure 3 describe the search. Sections 5.1–5.6, Figures 4–8, Tables 1–2 and the limitations on page 9 cover results and costs. Appendix A explains Figures 1–2. Appendices B–C, Equations 13–15 and Tables 3–7 specify tasks, selection, scoring and averaging. Appendices D–E and Figures 9–12 cover collaboration, recovery, diversity, example runs and model use.
2. [Project guide at e866b26](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/README.md) — Requirements, Benchmark Data Preparation, Configuration, Submission & Evaluation Protocol and Outputs.
3. [Controller](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/run.py) — run and main handle configuration, resumption, stage deadlines and finalization.
4. [Exploration](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/stages/explore.py) — validate_dimensions, run and sample check the audit, carry proposals into later steps and group candidates.
5. [Screening](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/stages/screen.py) — validate_decision, execute_batch, select, replenish, scope_loop and run govern retries, additions and advancement.
6. [Collaboration](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/stages/collaborate.py) — run and worker promote selected attempts, exchange notes and check for independently executed submissions.
7. [NatureBench adapter](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/benchmarks/naturebench.py) — prepare_task, evaluate and finalize require upstream tasks, pause the research clock for scoring and send the highest score to review.
8. [TDC adapter](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/benchmarks/tdc.py) — prompt_protocol, best_collaboration and finalize limit hidden testing to independently executed collaboration submissions.
9. [Run database](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/db.py) — SCHEMA and DB.best store branch histories and select from successful scored attempts across stages.
10. [Review evidence](https://github.com/Misaka-N/GROVE/blob/e866b2670936718646497b28339242c490dfde29/src/grove/benchmarks/review_evidence.py) — peer_reads, build_trace and excerpt describe the scope of recorded branch history, observed peer reads and omissions.

<a id="ramulus-system"></a>

### Ramulux

[Catalog entry](systems.md#ramulus-system) · Source check: 2026-12-31.

The short campaigns used more agent tasks. Model judgments and selected examples leave the value of the ranking procedure uncertain. The study did not follow a system-generated question through to closure. The Lean files take numerical claims as hypotheses. The authors document separate checks for these claims.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2612.41435v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/pdf/2612.41435v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2612.41435v1) |
| Memory | Paper report | [1](https://arxiv.org/pdf/2612.41435v1) |
| Verification | Code inspection | [7](https://github.com/MoGuanlin/Ramulus/blob/8f14e077dc45392cd1d20ea3f7674a469717de46/engine/ramulus-v6/ramulus/engine/engine.py) · [6](https://github.com/MoGuanlin/Ramulus/blob/8f14e077dc45392cd1d20ea3f7674a469717de46/qloop/judge.py) · [5](https://github.com/MoGuanlin/Ramulus/blob/8f14e077dc45392cd1d20ea3f7674a469717de46/qloop/explore.py) |
| Available code | Project documentation | [14](https://github.com/MoGuanlin/ramulux/releases/tag/v1.2) · [15](https://github.com/MoGuanlin/ramulux/blob/98334a0aeb431cc9667b15dd4321c448f1eb2968/CHANGELOG.md) · [16](https://github.com/MoGuanlin/ramulux/blob/98334a0aeb431cc9667b15dd4321c448f1eb2968/README.md) · [17](https://github.com/MoGuanlin/ramulux/blob/98334a0aeb431cc9667b15dd4321c448f1eb2968/delaunay-stretch-factor/README.md) · [18](https://github.com/MoGuanlin/ramulux/blob/98334a0aeb431cc9667b15dd4321c448f1eb2968/delaunay-stretch-factor/problem_packs/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.41435v1) |

<a id="ramulus-system-sources"></a>

1. [Ramulus v1](https://arxiv.org/pdf/2612.41435v1) — Sections 2.1–2.5 and Figures 2–3 describe agents and the question loop. Sections 3.1–3.5, Remark 1, Tables 1–2 and Appendices A, C and E cover the proof campaigns and checks. Section 4, Tables 3–4, Figure 9 and Appendix D give the scoring and first attempts. Sections 5–7 and Figure 10 distinguish the retrieval study, human choices and limitations..
2. [Ramulus v1.0](https://github.com/MoGuanlin/Ramulus/releases/tag/v1.0) — Release date, proof documents, source package and verification programs.
3. [Project README](https://github.com/MoGuanlin/Ramulus/blob/8f14e077dc45392cd1d20ea3f7674a469717de46/README.md) — How it works, setup requirements, approval and spending limits.
4. [Delaunay proof guide](https://github.com/MoGuanlin/Ramulus/blob/8f14e077dc45392cd1d20ea3f7674a469717de46/delaunay-stretch-factor/README.md) — Theorem statements and the scope of the 14 numerical verification programs.
5. [First-attempt code](https://github.com/MoGuanlin/Ramulus/blob/8f14e077dc45392cd1d20ea3f7674a469717de46/qloop/explore.py) — status, checks_passed and Explorer.audit distinguish a checked answer, a disputed result and a conjecture alone..
6. [Question assessment code](https://github.com/MoGuanlin/Ramulus/blob/8f14e077dc45392cd1d20ea3f7674a469717de46/qloop/judge.py) — aggregate, finished and deliverable_text distinguish scores, vetoes and recommendation status from resolution..
7. [Campaign engine](https://github.com/MoGuanlin/Ramulus/blob/8f14e077dc45392cd1d20ea3f7674a469717de46/engine/ramulus-v6/ramulus/engine/engine.py) — Engine._transition and _finalize validate and journal tree changes. _record_check assigns revisions and close_campaign checks claim identifiers and recorded verdicts..
8. [Ramulux v1.1](https://github.com/MoGuanlin/ramulux/releases/tag/v1.1) — 28 December 2026 release of the system and proof artifacts.
9. [Version 1.1.0 changelog](https://github.com/MoGuanlin/ramulux/blob/14883fb056fa0293be241b67eb52ab370ef1a44d/CHANGELOG.md) — Added and Changed identify the new name, retained engine commands and Lean projects..
10. [Ramulux project guide](https://github.com/MoGuanlin/ramulux/blob/14883fb056fa0293be241b67eb52ab370ef1a44d/README.md) — Link to the Ramulus paper, question selection, software requirements and spending limits.
11. [Ramulux proof guide](https://github.com/MoGuanlin/ramulux/blob/14883fb056fa0293be241b67eb52ab370ef1a44d/delaunay-stretch-factor/README.md) — What each folder contains and Checking the Lean theorems distinguish the formal statements from the numerical checks..
12. [Proof through chains of disks](https://github.com/MoGuanlin/ramulux/blob/14883fb056fa0293be241b67eb52ab370ef1a44d/delaunay-stretch-factor/chains/README.md) — The Lean theorem and its 56 numerical hypotheses.
13. [Direct proof](https://github.com/MoGuanlin/ramulux/blob/14883fb056fa0293be241b67eb52ab370ef1a44d/delaunay-stretch-factor/direct/README.md) — The Lean theorem, its 67 numerical hypotheses and the omitted explicit bound in Theorem 1.2.
14. [Ramulux v1.2](https://github.com/MoGuanlin/ramulux/releases/tag/v1.2) — GitHub publication time on 30 December 2026 UTC, revised proofs, problem packs and archive.
15. [Version 1.2.0 changes](https://github.com/MoGuanlin/ramulux/blob/98334a0aeb431cc9667b15dd4321c448f1eb2968/CHANGELOG.md) — The entry dated 31 December lists the new proof lengths, engine directory and location of the original pair..
16. [Version 1.2 project guide](https://github.com/MoGuanlin/ramulux/blob/98334a0aeb431cc9667b15dd4321c448f1eb2968/README.md) — Question loop, engine, model access and spending limits.
17. [Proof archive and verification](https://github.com/MoGuanlin/ramulux/blob/98334a0aeb431cc9667b15dd4321c448f1eb2968/delaunay-stretch-factor/README.md) — The folder table separates the two new proofs from the arXiv v1 pair. The Lean projects take numerical bounds as parameters..
18. [Campaign inputs](https://github.com/MoGuanlin/ramulux/blob/98334a0aeb431cc9667b15dd4321c448f1eb2968/delaunay-stretch-factor/problem_packs/README.md) — Starting bounds and allowed proof methods for each campaign.

<a id="e4-agent-system"></a>

### E4 Agent

[Catalog entry](systems.md#e4-agent-system) · Source check: 2026-12-30.

One starting structure, short high-temperature simulations and a single alternating schedule limit generalization. A high diffusion coefficient alone cannot establish improved ionic conductivity.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2612.43635v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/pdf/2612.43635v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2612.43635v1) |
| Memory | Code inspection | [3](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/src/eve/loop.py) · [4](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/src/eve/prompts.py) |
| Verification | Code inspection | [5](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/src/eve/config.py) · [6](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/src/eve/models.py) |
| Available code | Project documentation | [2](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.43635v1) |

<a id="e4-agent-system-sources"></a>

1. [Full preprint and supplement](https://arxiv.org/pdf/2612.43635v1) — Sections 2–5, Figures 1–6 and Tables 1–5 cover the search, structural distance, eligibility and conductivity estimate. Section 5.3 and Figure 3 report candidate counts. Supporting Information S1–S3, Prompts S1–S4, Tables S1–S5 and Figures S1–S2 specify the protocol and additional runs..
2. [Release guide](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/README.md) — Quick start, four search conditions and requirements for scientific runs.
3. [Search loop](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/src/eve/loop.py) — _evaluate and run connect proposals, batch measurements, reflection and history..
4. [Prompt and memory](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/src/eve/prompts.py) — build_prompt, the incumbent calculation and RawMemory render prior turns and the starting reference..
5. [Screen thresholds](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/src/eve/config.py) — Temperature, seed sets, host diffusion, minimum band gap and maximum hull energy.
6. [Candidate filtering](https://github.com/shu-ozawa/E4-agent/blob/190101a4d10497097eb2b12917455598c2cee7c5/src/eve/models.py) — is_solid, unmet_criteria, is_eligible and best_candidate check completeness and rank eligible proposals..

<a id="deeptb-pilot-system"></a>

### DeePTB-Pilot

[Catalog entry](systems.md#deeptb-pilot-system) · Source check: 2026-12-17.

Evidence comes from author-reported computational case studies. Expert modeling choices and physical approximations constrain the predictions. The separate supporting document describing detailed traces remains unverified.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2612.24180v1) |
| Hypothesis generation | Not established | [1](https://arxiv.org/pdf/2612.24180v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2612.24180v1) |
| Memory | Project documentation | [2](https://github.com/DeePTB-Lab/dptb-pilot/blob/efa06669b2a6b0dd451c2df8832b8b1140437bdd/README.md) |
| Verification | Paper report | [1](https://arxiv.org/pdf/2612.24180v1) |
| Available code | Project documentation | [2](https://github.com/DeePTB-Lab/dptb-pilot/blob/efa06669b2a6b0dd451c2df8832b8b1140437bdd/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.24180v1) |

<a id="deeptb-pilot-system-sources"></a>

1. [Main v1 article](https://arxiv.org/pdf/2612.24180v1) — Section 2, Table 1, Figures 1–7, discussion and Supporting Information Available statement.
2. [Pinned official project README](https://github.com/DeePTB-Lab/dptb-pilot/blob/efa06669b2a6b0dd451c2df8832b8b1140437bdd/README.md) — Project overview, service and plugin architecture, approval, task execution and stored outputs.

<a id="syxplain-system"></a>

### Syxplain

[Catalog entry](systems.md#syxplain-system) · Source check: 2026-12-22.

Single runs illustrate how supplied claims can help or distort selection. The authors tested no long-range river forecast and reported no candidate excluded by a web statement.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2612.31030v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/pdf/2612.31030v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2612.31030v1) |
| Memory | Code inspection | [2](https://github.com/HUN-REN-AI1Science/syxplain/blob/c8cce8624733c2baa263cd00c692ae09a6dc34db/src/backend/services/discovery/session.py) |
| Verification | Project documentation | [3](https://github.com/HUN-REN-AI1Science/syxplain/blob/c8cce8624733c2baa263cd00c692ae09a6dc34db/docs/how-it-works.md) |
| Available code | Project documentation | [4](https://github.com/HUN-REN-AI1Science/syxplain/blob/c8cce8624733c2baa263cd00c692ae09a6dc34db/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.31030v1) |

<a id="syxplain-system-sources"></a>

1. [Versioned paper and supplement](https://arxiv.org/pdf/2612.31030v1) — Sections 2–4, Figures 1–3 and Tables 3–4 on the pipeline and use cases. Sections S2–S7 and Tables S2–S10 on selection, holdout results and limitations. Sections S8–S9 and Tables S11–S12 on run history and software versions.
2. [Pinned discovery session](https://github.com/HUN-REN-AI1Science/syxplain/blob/c8cce8624733c2baa263cd00c692ae09a6dc34db/src/backend/services/discovery/session.py) — DiscoverySession model registry, search state and notebook initialization and updates, including lines 222–253 and 1366.
3. [Pinned workflow documentation](https://github.com/HUN-REN-AI1Science/syxplain/blob/c8cce8624733c2baa263cd00c692ae09a6dc34db/docs/how-it-works.md) — Sections 3–7 on exploration, literature, selection, checks and explanation.
4. [Pinned v1.0.0 README](https://github.com/HUN-REN-AI1Science/syxplain/blob/c8cce8624733c2baa263cd00c692ae09a6dc34db/README.md) — Quick start, Programmatic API, Chat assistants, Repository layout and License.

<a id="abelio-system"></a>

### Abelio

[Catalog entry](systems.md#abelio-system) · Source check: 2026-12-29.

Model ratings and distances from retrieved abstracts measure aspects of proposed ideas. The single experimental case required investigator selection and adaptation. The released search service differs from the one used in the study.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2611.22988v2) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/pdf/2611.22988v2) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2611.22988v2) |
| Memory | Paper report | [1](https://arxiv.org/pdf/2611.22988v2) |
| Verification | Paper report | [1](https://arxiv.org/pdf/2611.22988v2) |
| Available code | Project documentation | [2](https://github.com/Asteromorph-Corp/abelio-1.0/blob/4be5e5f8c7e294e4b099b28aa38fb988ba28d2bb/README.md) · [3](https://github.com/Asteromorph-Corp/abelio-1.0/blob/4be5e5f8c7e294e4b099b28aa38fb988ba28d2bb/abelio_report/README.md) · [4](https://github.com/Asteromorph-Corp/abelio-1.0/blob/4be5e5f8c7e294e4b099b28aa38fb988ba28d2bb/gateway/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2611.22988v2) |

<a id="abelio-system-sources"></a>

1. [Full preprint](https://arxiv.org/pdf/2611.22988v2) — Sections 2.1–2.3, 4.1–4.9 and 4.17 and Figures 1–2 cover architecture, costs, comparisons and ablations. Sections 2.4–3 and 4.10, Figures 3–4 and Appendix A distinguish investigator choices, original proposals and experimental outcomes.
2. [Release guide](https://github.com/Asteromorph-Corp/abelio-1.0/blob/4be5e5f8c7e294e4b099b28aa38fb988ba28d2bb/README.md) — Contents, requirements and differences between the paper runs, the paper tag and the main branch.
3. [Report writer](https://github.com/Asteromorph-Corp/abelio-1.0/blob/4be5e5f8c7e294e4b099b28aa38fb988ba28d2bb/abelio_report/README.md) — Public interface and Markdown outputs.
4. [Gateway documentation](https://github.com/Asteromorph-Corp/abelio-1.0/blob/4be5e5f8c7e294e4b099b28aa38fb988ba28d2bb/gateway/README.md) — Scope of the published gateway component.

<a id="discoveryrsi-system"></a>

### DiscoveryRSI

[Catalog entry](systems.md#discoveryrsi-system) · Source check: 2026-10-23.

Proposal quality, task readiness, completed experiments, and independent scientific support are separate outcomes. Literature correspondence depends on retrieval and operational cutoff assumptions; it does not show causal influence on subsequent research.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2610.23839v2) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2610.23839v2) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2610.23839v2) |
| Memory | Paper report | [1](https://arxiv.org/html/2610.23839v2) |
| Verification | Paper report | [1](https://arxiv.org/html/2610.23839v2) |
| Available code | Project documentation | [2](https://github.com/Gen-Verse/DiscoveryRSI) · [3](https://github.com/Gen-Verse/DFM-Bench) · [4](https://huggingface.co/Gen-Verse/DiscoveryRSI-27B) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2610.23839v2) |

<a id="discoveryrsi-system-sources"></a>

1. [DiscoveryRSI paper, v2](https://arxiv.org/html/2610.23839v2) — Sections 3–7; Appendices C.2, D.3, E, and F.
2. [Official DiscoveryRSI repository](https://github.com/Gen-Verse/DiscoveryRSI) — What DiscoveryRSI does; Research Domains; Quick Start.
3. [Official DFM-Bench repository](https://github.com/Gen-Verse/DFM-Bench) — Five Evaluation Levels; Quick Start; Documentation and Provenance.
4. [DiscoveryRSI-27B model card](https://huggingface.co/Gen-Verse/DiscoveryRSI-27B) — Model Details; Training and Evaluation; release exclusions.

<a id="agentic-scientist-system"></a>

### Agentic Scientist

[Catalog entry](systems.md#agentic-scientist-system) · Source check: 2026-10-22.

Rubrics protect only stated constraints. A conference acceptance with human verification and edits does not measure acceptance of unaltered autonomous outputs.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2610.18933v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2610.18933v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2610.18933v1) · [2](https://github.com/SakanaAI/AI-Scientist-v3/blob/df8313889a004f8a44a472e19a833cd547bb828a/README.md) |
| Memory | Paper report | [1](https://arxiv.org/html/2610.18933v1) |
| Verification | Paper report | [1](https://arxiv.org/html/2610.18933v1) |
| Available code | Project documentation | [2](https://github.com/SakanaAI/AI-Scientist-v3/blob/df8313889a004f8a44a472e19a833cd547bb828a/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2610.18933v1) |

<a id="agentic-scientist-system-sources"></a>

1. [Agentic Scientist paper, v1](https://arxiv.org/html/2610.18933v1) — Sections 3.1–3.5, 4.1–4.3, 5, and 6.3 (Rubric-specification sensitivity).
2. [Repository README at df8313889a00](https://github.com/SakanaAI/AI-Scientist-v3/blob/df8313889a004f8a44a472e19a833cd547bb828a/README.md) — Quickstart; What you get; How it works; Resume a run or run only some phases.

<a id="scientisttwo-system"></a>

### ScientistTwo

[Catalog entry](systems.md#scientisttwo-system) · Source check: 2026-11-09.

Automated acceptance is a reviewer-model outcome. Success-conditioned means and unmatched baseline paper pools limit comparison; refinement and held-out ratings need separate interpretation.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2609.19644v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2609.19644v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2609.19644v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2609.19644v1) |
| Verification | Paper report | [1](https://arxiv.org/html/2609.19644v1) · [2](https://scientist-two.github.io/) |
| Available code | Not established | [2](https://scientist-two.github.io/) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2609.19644v1) |

<a id="scientisttwo-system-sources"></a>

1. [ScientistTwo paper, v1](https://arxiv.org/html/2609.19644v1) — Sections 4.1–4.3; Tables 2–5 and 10; Appendix A (107 challenges) and B (comparison boundaries).
2. [ScientistTwo project](https://scientist-two.github.io/) — Read What ScientistTwo Wrote; A Closed Loop from Idea to Accepted Paper; Every Claim Backed by Its Artifacts.

<a id="sciencebuddy-system"></a>

### ScienceBuddy

[Catalog entry](systems.md#sciencebuddy-system) · Source check: 2026-10-22.

Released experiment evidence does not establish continual improvement of the hosted product during researcher use. Simulation and human collaboration are separate settings.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Project documentation | [1](https://github.com/Gen-Verse/ScienceBuddy/blob/53177995fd549068cbe25282273bed771e843f50/README.md) |
| Hypothesis generation | Not established | [1](https://github.com/Gen-Verse/ScienceBuddy/blob/53177995fd549068cbe25282273bed771e843f50/README.md) |
| Experiment execution | Project documentation | [1](https://github.com/Gen-Verse/ScienceBuddy/blob/53177995fd549068cbe25282273bed771e843f50/README.md) |
| Memory | Project documentation | [1](https://github.com/Gen-Verse/ScienceBuddy/blob/53177995fd549068cbe25282273bed771e843f50/README.md) |
| Verification | Project documentation | [1](https://github.com/Gen-Verse/ScienceBuddy/blob/53177995fd549068cbe25282273bed771e843f50/README.md) |
| Available code | Project documentation | [1](https://github.com/Gen-Verse/ScienceBuddy/blob/53177995fd549068cbe25282273bed771e843f50/README.md) |
| Evaluation setting | Project documentation | [1](https://github.com/Gen-Verse/ScienceBuddy/blob/53177995fd549068cbe25282273bed771e843f50/README.md) |

<a id="sciencebuddy-system-sources"></a>

1. [Repository README at 53177995fd54](https://github.com/Gen-Verse/ScienceBuddy/blob/53177995fd549068cbe25282273bed771e843f50/README.md) — ScienceBuddy: work with your scientific material; Use the workspace; Double-recursive RSI; Experiment code in this repository.

<a id="recursive-eureka-machine-system"></a>

### Eureka Machine

[Catalog entry](systems.md#recursive-eureka-machine-system) · Source check: 2026-10-22.

Released outputs and creator-run benchmarks do not isolate the automated system’s causal contribution, total human effort, or full search cost. Inspectable artifacts are not a complete research-loop release.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Project documentation | [2](https://recursive.com/updates/introducing-recursive-flint) · [1](https://recursive.com/updates/first-steps-toward-automated-ai-research) |
| Hypothesis generation | Project documentation | [1](https://recursive.com/updates/first-steps-toward-automated-ai-research) |
| Experiment execution | Project documentation | [1](https://recursive.com/updates/first-steps-toward-automated-ai-research) · [2](https://recursive.com/updates/introducing-recursive-flint) |
| Memory | Project documentation | [1](https://recursive.com/updates/first-steps-toward-automated-ai-research) |
| Verification | Project documentation | [1](https://recursive.com/updates/first-steps-toward-automated-ai-research) |
| Available code | Not established | [3](https://github.com/recursive-org/first-steps-toward-automated-ai-research) |
| Evaluation setting | Project documentation | [3](https://github.com/recursive-org/first-steps-toward-automated-ai-research) · [2](https://recursive.com/updates/introducing-recursive-flint) |

<a id="recursive-eureka-machine-system-sources"></a>

1. [First Steps Toward Automated AI Research](https://recursive.com/updates/first-steps-toward-automated-ai-research) — Research loop, benchmark experiments, reward-hacking checks, and limitations.
2. [Introducing Flint](https://recursive.com/updates/introducing-recursive-flint) — A four-month experiment in automated research; architecture, quantization, and inference sections.
3. [Released research outcomes repository](https://github.com/recursive-org/first-steps-toward-automated-ai-research) — README: nanoGPT_speedrun, SOL-ExecBench, and nanochat_autoresearch artifact descriptions.

<a id="scientistone-system"></a>

### ScientistOne

[Catalog entry](systems.md#scientistone-system) · Source check: 2026-11-09.

Audit success depends on check coverage and human corrections. Repeated test feedback, baseline adapters, and unreconciled artifact-selection differences qualify benchmark comparisons; auditability is not scientific truth.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2605.26340v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2605.26340v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2605.26340v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2605.26340v1) |
| Verification | Paper report | [1](https://arxiv.org/html/2605.26340v1) |
| Available code | Not established | [2](https://scientist-one.github.io/) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2605.26340v1) |

<a id="scientistone-system-sources"></a>

1. [ScientistOne paper, v1](https://arxiv.org/html/2605.26340v1) — Sections 5–6 and 9; Appendix A.1 case 3/footnote 3 (missed exploit); Appendix F (up to 16 test-grader queries); Appendix G (adapter and selection differences).
2. [ScientistOne project](https://scientist-one.github.io/) — Generated Papers & Code; System Overview; CoE Audit; integrity-comparison footnote.

<a id="auto-psych-system"></a>

### auto-psych

[Catalog entry](systems.md#auto-psych-system) · Source check: 2026-12-07.

Only reference games had a separately preregistered prospective comparison. The other studies used trial-level leave-one-out prediction on discovery data or responses held out from an existing corpus. The range of stimuli, model families and recruited population constrains generalization.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2606.26460v2) |
| Hypothesis generation | Paper report | [2](https://arxiv.org/html/2606.26460v2) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2606.26460v2) |
| Memory | Paper report | [2](https://arxiv.org/html/2606.26460v2) |
| Verification | Paper report | [1](https://arxiv.org/pdf/2606.26460v2) · [3](https://api.osf.io/v2/registrations/s48jv/) |
| Available code | Project documentation | [4](https://github.com/mcfrank/auto-psych/blob/eafaaa3dbf994f693fe1f8891ef237f69e8f9075/README.md) · [5](https://github.com/mcfrank/auto-psych/releases/tag/rsa-prereg-final) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2606.26460v2) |

<a id="auto-psych-system-sources"></a>

1. [Complete v2 methods and empirical results](https://arxiv.org/pdf/2606.26460v2) — Results pp. 6–12, Methods pp. 14–15 and SI Tables S1–S3; participant accounting and comparison by display type in SI A.4 and C..
2. [Versioned framework and methods in the paper](https://arxiv.org/html/2606.26460v2) — Workflow and modeling loop. SI A, Algorithms 1 and 2. SI F, prompts for the critic and theorist..
3. [OSF registration record](https://api.osf.io/v2/registrations/s48jv/) — Reference-resolution prospective test, 15 October 2026.
4. [Framework repository at inspected commit](https://github.com/mcfrank/auto-psych/blob/eafaaa3dbf994f693fe1f8891ef237f69e8f9075/README.md) — Outer loop, inner loop, number game, preregistration and participant modes.
5. [Official release tag](https://github.com/mcfrank/auto-psych/releases/tag/rsa-prereg-final) — rsa-prereg-final, published 15 October 2026.

<a id="astrophysics-auto-research-system"></a>

### auto_research (astrophysics)

[Catalog entry](systems.md#astrophysics-auto-research-system) · Source check: 2026-11-07.

Reported numerical provenance can retain a wrong value or mismatched context. Tool-review failures and rejection of defect-free controls limit reliability; later reuse, conclusion revision, and human verification cost remain unmeasured.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2611.05251v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2611.05251v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2611.05251v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2611.05251v1) |
| Verification | Paper report | [1](https://arxiv.org/html/2611.05251v1) |
| Available code | Project documentation | [2](https://github.com/tomthestuka/auto_research/blob/55ef3fb4f0b4f6a77ff0efa603d055854f171b6e/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2611.05251v1) |

<a id="astrophysics-auto-research-system-sources"></a>

1. [Astrophysics auto_research paper, v1](https://arxiv.org/html/2611.05251v1) — Sections 2–3 (roles, tool checks, provenance); 4 (analyses); 5.2 (65 defects and 69 controls); 6–7 (model-tier runs and limitations); Data availability.
2. [Orchestration README at 55ef3fb4f0b4](https://github.com/tomthestuka/auto_research/blob/55ef3fb4f0b4f6a77ff0efa603d055854f171b6e/README.md) — Introduction; toolkit working/trusted branches; Setup and two environments.

<a id="brilliance-system"></a>

### Brilliance

[Catalog entry](systems.md#brilliance-system) · Source check: 2026-11-09.

Detailed human specifications and further scientist guidance contribute expertise. The ambitious low-emittance candidate still fails momentum-acceptance requirements; offline agreement does not identify unique physical errors or prove operational readiness.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2610.15615v3) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2610.15615v3) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2610.15615v3) |
| Memory | Paper report | [1](https://arxiv.org/html/2610.15615v3) |
| Verification | Paper report | [1](https://arxiv.org/html/2610.15615v3) |
| Available code | Project documentation | [2](https://github.com/Jinyu95/Brilliance/blob/a8644932920ae6a4fcacedee544ac4dbc78ec47f/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2610.15615v3) |

<a id="brilliance-system-sources"></a>

1. [Brilliance paper, v3](https://arxiv.org/html/2610.15615v3) — Sections 2.1–2.4 (design, calibration and configuration comparisons); 3 (scope and unresolved constraints); 4.1–4.3 (framework and numerical checks).
2. [Brilliance README at a8644932920a](https://github.com/Jinyu95/Brilliance/blob/a8644932920ae6a4fcacedee544ac4dbc78ec47f/README.md) — Install; Configure; Use; Demonstration; Extend.

<a id="camsper-system"></a>

### CAMSPER

[Catalog entry](systems.md#camsper-system) · Source check: 2026-12-26.

Account permissions, unconfirmed outbound requests and model fallbacks affected coverage. These paired question scores cannot rank models on a common test set or establish discovery quality.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2612.39236v1) |
| Hypothesis generation | Not established | [1](https://arxiv.org/pdf/2612.39236v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2612.39236v1) |
| Memory | Paper report | [1](https://arxiv.org/pdf/2612.39236v1) |
| Verification | Paper report | [1](https://arxiv.org/pdf/2612.39236v1) |
| Available code | Project documentation | [2](https://camsper.ast.cam.ac.uk/) · [3](https://pypi.org/pypi/camsper-astro-tools/0.5.0/json) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.39236v1) |

<a id="camsper-system-sources"></a>

1. [CAMSPER v1](https://arxiv.org/pdf/2612.39236v1) — Sections 2–6, Figure 1 and Tables 1–2 on roles, approvals, retrieval and computing. Section 7 on project memory. Sections 8–9 and Figure 2 on deployments, paired questions and exclusions. Section 11 and Data Availability on access..
2. [University of Cambridge project page](https://camsper.ast.cam.ac.uk/) — How it works, Open tools, registration and access conditions.
3. [PyPI release metadata and documentation](https://pypi.org/pypi/camsper-astro-tools/0.5.0/json) — Version 0.5.0 description, tool groups, name change, public benchmark and upload dates.

<a id="copanion-system"></a>

### Copanion

[Catalog entry](systems.md#copanion-system) · Source check: 2026-12-22.

The artifact audit scores individual requirements. Paper review is automated, leaderboard budgets vary and repeated feedback on the same GPQA questions limits conclusions about generalization.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2612.04936v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/pdf/2612.04936v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2612.04936v1) |
| Memory | Paper report | [1](https://arxiv.org/pdf/2612.04936v1) |
| Verification | Paper report | [1](https://arxiv.org/pdf/2612.04936v1) |
| Available code | Project documentation | [2](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/README.md) · [3](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/docs/usage/auto-research.md) · [4](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/src/copanion/research/README.md) · [5](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/examples/recommendation/README.md) · [6](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/examples/auto-research/rotation-vq/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.04936v1) |

<a id="copanion-system-sources"></a>

1. [Complete arXiv v1 paper](https://arxiv.org/pdf/2612.04936v1) — Sections 3–4, Tables 1–4 and Figures 3–9 on search, benchmark scores, inspection and steering. Appendices A–E cover the algorithm, tasks, costs, audit design, generated manuscripts and search histories..
2. [Pinned Copanion README](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/README.md) — Auto Research and Research in action, especially the validation and GPQA development results.
3. [Auto Research guide](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/docs/usage/auto-research.md) — Start a study, Evidence and exploration, Follow progress and steer the work and Budget-aware research.
4. [Research primitives](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/src/copanion/research/README.md) — Main APIs and Invariants for checking evidence bundles and claim records.
5. [Recommendation example](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/examples/recommendation/README.md) — Sections 1–2 and 6 on upstream data, fixed evaluation and preserved search results.
6. [Rotation-VQ example](https://github.com/copanion-lian/copanion/blob/4b3b080836acc828b2b35e8242963cd1d31b3d57/examples/auto-research/rotation-vq/README.md) — The generated paper and What Copanion developed.

<a id="discoveryagent-system"></a>

### DiscoveryAgent

[Catalog entry](systems.md#discoveryagent-system) · Source check: 2026-11-20.

Unequal execution models and budgets confound steering attribution; hosted comparator resources are unobserved. The human audit arm also receives checkpoints and an interface. Planted-error recovery, selected case studies and stored artifacts do not establish broad scientific validity, repeated-campaign reliability or independent reproduction.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2611.21950v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2611.21950v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2611.21950v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2611.21950v1) |
| Verification | Paper report | [1](https://arxiv.org/html/2611.21950v1) |
| Available code | Project documentation | [3](https://github.com/owencqueen/DiscoveryAgent-code/blob/b510bb2c6c098620d76927c3a628bf8060658df4/README.md) · [4](https://github.com/evangorrell/DiscoveryAgent-app/blob/150776e378942a9e449320c72698b103d1d293d0/README.md) · [5](https://github.com/owencqueen/DiscoveryAgent-reproduction/blob/97e1964cc65f62abcc014e99155c9165b26a39f4/README.md) · [6](https://github.com/owencqueen/DiscoveryAgent-reproduction/blob/97e1964cc65f62abcc014e99155c9165b26a39f4/DATA_REQUIREMENTS.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2611.21950v1) |

<a id="discoveryagent-system-sources"></a>

1. [DiscoveryAgent main paper, v1](https://arxiv.org/html/2611.21950v1) — Sections 2.1–2.6 and 3; Methods 4.2–4.9, 4.11–4.16.
2. [DiscoveryAgent ancillary scientific supplement, v1](https://arxiv.org/src/2611.21950v1/anc/supplementary_information.pdf) — Notes 5–17, 41–51; Tables 8–11 and 35–36: reconstruction, audit controls, access differences and resource budgets.
3. [Pinned core README](https://github.com/owencqueen/DiscoveryAgent-code/blob/b510bb2c6c098620d76927c3a628bf8060658df4/README.md) — How it works; Paper campaign configurations; Reproducibility limits; What is not included.
4. [Pinned separate app README](https://github.com/evangorrell/DiscoveryAgent-app/blob/150776e378942a9e449320c72698b103d1d293d0/README.md) — Local research workspace, system requirements and scientist steering.
5. [Pinned analysis-package README](https://github.com/owencqueen/DiscoveryAgent-reproduction/blob/97e1964cc65f62abcc014e99155c9165b26a39f4/README.md) — Panel inventory; rendering from bundled summaries versus analysis execution.
6. [Pinned input requirements](https://github.com/owencqueen/DiscoveryAgent-reproduction/blob/97e1964cc65f62abcc014e99155c9165b26a39f4/DATA_REQUIREMENTS.md) — External input provenance and historical genomics metadata reconstruction.

<a id="edl-system"></a>

### EDL

[Catalog entry](systems.md#edl-system) · Source check: 2026-12-18.

Results depend on executable task objectives and task-specific grouping. Equal search-time caps can permit substantial differences in token consumption.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2612.26017v1) |
| Hypothesis generation | Paper report | [2](https://arxiv.org/html/2612.26017v1) |
| Experiment execution | Paper report | [2](https://arxiv.org/html/2612.26017v1) |
| Memory | Paper report | [2](https://arxiv.org/html/2612.26017v1) |
| Verification | Paper report | [2](https://arxiv.org/html/2612.26017v1) · [4](https://github.com/FrontisAI/OpenRSI/blob/796f97fe727ecca29b5f4a72f0c722fa5ad8141d/EDL/discovery/README.md) |
| Available code | Project documentation | [3](https://github.com/FrontisAI/OpenRSI/blob/796f97fe727ecca29b5f4a72f0c722fa5ad8141d/EDL/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.26017v1) |

<a id="edl-system-sources"></a>

1. [Complete v1 paper](https://arxiv.org/pdf/2612.26017v1) — Sections 3–5 and Appendix D.1 on tasks, resource limits and final submission evaluation.
2. [Versioned v1 methods and appendices](https://arxiv.org/html/2612.26017v1) — Sections 4.1–4.2, Appendices C.1–C.4 and D.1 on trial storage, planning and feedback.
3. [Pinned EDL release README](https://github.com/FrontisAI/OpenRSI/blob/796f97fe727ecca29b5f4a72f0c722fa5ad8141d/EDL/README.md) — Run an experiment and Follow a planning round.
4. [MLE-Lite guide at the reviewed revision](https://github.com/FrontisAI/OpenRSI/blob/796f97fe727ecca29b5f4a72f0c722fa5ad8141d/EDL/discovery/README.md) — Prepare the benchmark input and Run an experiment.

<a id="geophysics-agent-system"></a>

### Geophysics Agent

[Catalog entry](systems.md#geophysics-agent-system) · Source check: 2026-12-20.

The modeling comparison uses a more flexible electrical model than the 1 Hz reference. No electrode pair or independent column was held out, and the scripted fits do not measure end-to-end agent performance.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2612.25607v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/pdf/2612.25607v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2612.25607v1) |
| Memory | Paper report | [1](https://arxiv.org/pdf/2612.25607v1) |
| Verification | Paper report | [1](https://arxiv.org/pdf/2612.25607v1) |
| Available code | Code inspection | [2](https://github.com/ChaoZeng-pnnl/Geophysics-Agent/blob/aeefaef55418fee9c0824e10ac8b299541d3dec5/Agentic-systems/agents/geophysics_agent.py) · [3](https://github.com/ChaoZeng-pnnl/Geophysics-Agent/blob/aeefaef55418fee9c0824e10ac8b299541d3dec5/Modeling-tool/mcp_server.py) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.25607v1) |

<a id="geophysics-agent-system-sources"></a>

1. [Complete versioned paper](https://arxiv.org/pdf/2612.25607v1) — Sections 3.1–3.7, Figure 5 and Listing 1 on interaction, history and checks. Sections 4–5, especially Tables 2–3, Figure 9 and the final paragraph of Section 5.5 on page 16. Sections 6.2–6.4 on evaluation limits..
2. [Agent implementation at the reviewed revision](https://github.com/ChaoZeng-pnnl/Geophysics-Agent/blob/aeefaef55418fee9c0824e10ac8b299541d3dec5/Agentic-systems/agents/geophysics_agent.py) — Agentic-systems/agents/geophysics_agent.py, _run_agent and geophysics_agent_node, lines 543–625.
3. [Modeling service at the reviewed revision](https://github.com/ChaoZeng-pnnl/Geophysics-Agent/blob/aeefaef55418fee9c0824e10ac8b299541d3dec5/Modeling-tool/mcp_server.py) — Modeling-tool/mcp_server.py, lines 46–55 and 215–252, imports and registrations for transport and spectral coupling.

<a id="gwagent-system"></a>

### GWAgent

[Catalog entry](systems.md#gwagent-system) · Source check: 2026-12-11.

One gravitational-wave surrogate application, bounded by the simulator and physical model. Humans supervised validation splits and audited invalid shortcuts. Baseline search effort varied across methods.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2605.11280v2) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/pdf/2605.11280v2) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2605.11280v2) |
| Memory | Paper report | [1](https://arxiv.org/pdf/2605.11280v2) |
| Verification | Paper report | [1](https://arxiv.org/pdf/2605.11280v2) |
| Available code | Project documentation | [3](https://github.com/tousifislam/gwAgent/blob/667158bc8fc86d71ab86ef1cd44c86078f34d11c/README.md) · [4](https://github.com/tousifislam/gwAgent/blob/667158bc8fc86d71ab86ef1cd44c86078f34d11c/global_workflow.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2605.11280v2) |

<a id="gwagent-system-sources"></a>

1. [Versioned full paper](https://arxiv.org/pdf/2605.11280v2) — Figures 1–8, Tables I–III, Appendices A–I, especially Table II and the diagnostic cases in Appendix I.
2. [Versioned study methods and outcomes](https://arxiv.org/html/2605.11280v2) — Physics-informed residual learning, surrogate construction, held-out mismatch and runtime, and Bayesian inference on GW200129.
3. [Pinned project README](https://github.com/tousifislam/gwAgent/blob/667158bc8fc86d71ab86ef1cd44c86078f34d11c/README.md) — Repository Structure, software contents and citation.
4. [Pinned workflow protocol](https://github.com/tousifislam/gwAgent/blob/667158bc8fc86d71ab86ef1cd44c86078f34d11c/global_workflow.md) — Goal, pipeline overview, step details and progress tracking.

<a id="nora-system"></a>

### NORA

[Catalog entry](systems.md#nora-system) · Source check: 2026-11-09.

Report completion and review gates do not establish scientific validity. The generated fairness proof assumes a symmetric adjacency matrix is positive semidefinite on its image and turns an upper bound into a lower bound; expert intervention and uncalibrated measurement uncertainty remain material.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2605.02092v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2605.02092v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2605.02092v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2605.02092v1) |
| Verification | Paper report | [1](https://arxiv.org/html/2605.02092v1) |
| Available code | Project documentation | [2](https://github.com/GRIND-Lab-Core/night_owl_research_agent/blob/5f7a2465abb62efbee19c6e32139d4a71c444014/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2605.02092v1) |

<a id="nora-system-sources"></a>

1. [NORA paper, v1](https://arxiv.org/html/2605.02092v1) — Sections 4 and 7.1–7.4; Appendices B.2/C.2 (proposed improvements), E (qualitative ablations), F.1 PDF pp79–80 (generated proof), F.2–F.3 (measurement and proxy limits).
2. [NORA README at 5f7a2465abb6](https://github.com/GRIND-Lab-Core/night_owl_research_agent/blob/5f7a2465abb62efbee19c6e32139d4a71c444014/README.md) — Quick Start; Architecture; Skills (23 workflow skills); compare the paper’s 21-skill architecture.

<a id="oceanmind-system"></a>

### OceanMind

[Catalog entry](systems.md#oceanmind-system) · Source check: 2026-12-21.

Reference sequences came from the system’s own skills. The authors’ separate 69-query server test used shorter data windows. The paper’s supplementary comparisons remain unverified.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2610.03780v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/pdf/2610.03780v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2610.03780v1) |
| Memory | Paper report | [1](https://arxiv.org/pdf/2610.03780v1) |
| Verification | Paper report | [1](https://arxiv.org/pdf/2610.03780v1) |
| Available code | Code inspection | [2](https://github.com/YangLabHKUST/OceanMind/blob/21517d0f8ab1e93b621308c17a847dd6885f9f70/packages/agent_loop/graph.py) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2610.03780v1) |

<a id="oceanmind-system-sources"></a>

1. [Versioned paper](https://arxiv.org/pdf/2610.03780v1) — Figures 1–2 and pp. 5–7 on the comparison. Figures 3–6 on regional analyses and transfer. Methods on pp. 16–19, especially memory, workflow repair and the benchmark protocol. Data and code availability on pp. 19–20..
2. [LangGraph implementation](https://github.com/YangLabHKUST/OceanMind/blob/21517d0f8ab1e93b621308c17a847dd6885f9f70/packages/agent_loop/graph.py) — packages/agent_loop/graph.py, build_graph, especially the node and edge definitions on lines 438–490.
3. [Separate server test on 25 September 2026](https://github.com/YangLabHKUST/OceanMind/blob/21517d0f8ab1e93b621308c17a847dd6885f9f70/benchmarking/live_review_2026-09-25.md) — Baseline outcome at 63c311f, reproduced issues and source change under validation.

<a id="openresearch-system"></a>

### OpenResearch

[Catalog entry](systems.md#openresearch-system) · Source check: 2026-12-24.

The release and merged changes document coordination and run controls. They do not establish a scientific performance gain, cost saving or independent validation of experimental outcomes.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Project documentation | [1](https://github.com/alphaXiv/OpenResearch/blob/a3a640ca068b8f371f2f9bce26da5530f2f2aebf/README.md) · [5](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.2.32) · [6](https://github.com/alphaXiv/OpenResearch/pull/1286) · [10](https://github.com/alphaXiv/OpenResearch/pull/1292) · [11](https://github.com/alphaXiv/OpenResearch/pull/1295) |
| Hypothesis generation | Project documentation | [1](https://github.com/alphaXiv/OpenResearch/blob/a3a640ca068b8f371f2f9bce26da5530f2f2aebf/README.md) |
| Experiment execution | Project documentation | [1](https://github.com/alphaXiv/OpenResearch/blob/a3a640ca068b8f371f2f9bce26da5530f2f2aebf/README.md) · [2](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.2.31) · [3](https://github.com/alphaXiv/OpenResearch/pull/1217) · [5](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.2.32) · [7](https://github.com/alphaXiv/OpenResearch/pull/1288) · [9](https://github.com/alphaXiv/OpenResearch/blob/6d84dd6da679aa98fec2ef1e15209ec2c77759e5/README.md) · [12](https://github.com/alphaXiv/OpenResearch/pull/1435) |
| Memory | Project documentation | [1](https://github.com/alphaXiv/OpenResearch/blob/a3a640ca068b8f371f2f9bce26da5530f2f2aebf/README.md) · [2](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.2.31) · [4](https://github.com/alphaXiv/OpenResearch/pull/1202) · [6](https://github.com/alphaXiv/OpenResearch/pull/1286) · [9](https://github.com/alphaXiv/OpenResearch/blob/6d84dd6da679aa98fec2ef1e15209ec2c77759e5/README.md) · [11](https://github.com/alphaXiv/OpenResearch/pull/1295) |
| Verification | Not established | [1](https://github.com/alphaXiv/OpenResearch/blob/a3a640ca068b8f371f2f9bce26da5530f2f2aebf/README.md) |
| Available code | Project documentation | [1](https://github.com/alphaXiv/OpenResearch/blob/a3a640ca068b8f371f2f9bce26da5530f2f2aebf/README.md) · [8](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.3.0) · [9](https://github.com/alphaXiv/OpenResearch/blob/6d84dd6da679aa98fec2ef1e15209ec2c77759e5/README.md) |
| Evaluation setting | Not established | [1](https://github.com/alphaXiv/OpenResearch/blob/a3a640ca068b8f371f2f9bce26da5530f2f2aebf/README.md) |

<a id="openresearch-system-sources"></a>

1. [Repository README at a3a640ca068b](https://github.com/alphaXiv/OpenResearch/blob/a3a640ca068b8f371f2f9bce26da5530f2f2aebf/README.md) — Introduction; Get started; How it works.
2. [OpenResearch v0.2.31 release notes](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.2.31) — Run estimates and per-chat status reports.
3. [Pre-launch estimate change](https://github.com/alphaXiv/OpenResearch/pull/1217) — Merged change description, estimate output and untimed baseline.
4. [Experiment chat status reports](https://github.com/alphaXiv/OpenResearch/pull/1202) — Merged change description, eligibility, version retention and links to run metrics.
5. [OpenResearch v0.2.32 release notes](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.2.32) — Changes for research swarms and the two spending limits.
6. [Merged research-team change](https://github.com/alphaXiv/OpenResearch/pull/1286) — Proposal approval, separate agent workspaces, shared board, experiment cards and director chat.
7. [Merged spending-limit change](https://github.com/alphaXiv/OpenResearch/pull/1288) — Subscription exclusion from agent spending and stopping team-launched metered runs.
8. [OpenResearch v0.3.0 release](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.3.0) — Database migration notice and change list for the director, member questions and concurrent runs.
9. [README at the v0.3.0 release commit](https://github.com/alphaXiv/OpenResearch/blob/6d84dd6da679aa98fec2ef1e15209ec2c77759e5/README.md) — Get started and How it works, including agent configuration, supported compute and the local experiment record.
10. [Research team director](https://github.com/alphaXiv/OpenResearch/pull/1292) — Merged change 1292 on planning context, routine intervention and decisions reserved for the operator.
11. [Member questions and escalation](https://github.com/alphaXiv/OpenResearch/pull/1295) — Merged change 1295 on continuing other work, routing questions to the director and retaining pending decisions across restarts.
12. [Concurrent run limit](https://github.com/alphaXiv/OpenResearch/pull/1435) — Merged change 1435 on member launches, queued work and exclusion of runs by the director.

<a id="openscientist-system"></a>

### OpenScientist

[Catalog entry](systems.md#openscientist-system) · Source check: 2026-12-30.

Investigators corrected inputs and refined prompts. The randomized control retained false positives in the final report. Network restrictions allowed external inference and the software differed across settings. Withholding structured state left draft reports and logs available. The six capability cells retain the separate October source assessment. The published analyses span several software configurations.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Code inspection | [3](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/src/openscientist/orchestrator/discovery.py) |
| Hypothesis generation | Project documentation | [2](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/docs/DISCOVERY_AGENT_REFERENCE.md) |
| Experiment execution | Code inspection | [4](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/src/openscientist/code_executor.py) |
| Memory | Code inspection | [5](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/src/openscientist/knowledge_state.py) |
| Verification | Code inspection | [5](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/src/openscientist/knowledge_state.py) |
| Available code | Project documentation | [1](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/README.md) |
| Evaluation setting | Paper report | [9](https://www.nature.com/articles/s41591-026-04808-6.pdf) · [10](https://static-content.springer.com/esm/art%3A10.1038%2Fs41591-026-04808-6/MediaObjects/41591_2026_4808_MOESM1_ESM.pdf) · [11](https://static-content.springer.com/esm/art%3A10.1038%2Fs41591-026-04808-6/MediaObjects/41591_2026_4808_MOESM2_ESM.pdf) |

<a id="openscientist-system-sources"></a>

1. [Repository README at 9513b998cea5](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/README.md) — Overview; Features; Usage; license.
2. [Discovery-agent reference at 9513b998cea5](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/docs/DISCOVERY_AGENT_REFERENCE.md) — Hypothesis Tracking Workflow; Your Approach; Important Principles.
3. [Discovery orchestrator at 9513b998cea5](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/src/openscientist/orchestrator/discovery.py) — _wait_for_coinvestigate_feedback; _run_primary_discovery_loop.
4. [Code executor at 9513b998cea5](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/src/openscientist/code_executor.py) — execute_code; timeout and output handling.
5. [Knowledge state at 9513b998cea5](https://github.com/openscientist-io/openscientist/blob/9513b998cea591995cd63ece71d0bbf23eb1c846/src/openscientist/knowledge_state.py) — KnowledgeState; add_hypothesis; validate_citation; database persistence.
6. [Author manuscript via Europe PMC](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13015679/fullTextXML) — Methods; Results and Figure 2; Case Study 1; Case Study 4; Discussion.
7. [Official journal publication and version record](https://www.nature.com/articles/s41591-026-04808-6) — About this article, publication history. Accepted 10 November, first published 16 November, version of record 15 December 2026..
8. [Accepted manuscript reviewed in November (link now redirects to final PDF)](https://www.nature.com/articles/s41591-026-04808-6_reference.pdf) — Page numbers refer to the November preview. Results Cases 1–5 and Discussion, PDF pp. 8–16; Table 1, pp. 17–18; Methods, pp. 22–25; main Figures 1–5, pp. 27–31; Extended Data Figures 1–3, pp. 32–34 and Tables 1–3, pp. 35–37; appended reporting summary, pp. 38–40.
9. [Nature Medicine version of record](https://www.nature.com/articles/s41591-026-04808-6.pdf) — PDF pp. 2–9, Table 1 and Figures 1–5 cover the workflow, case selection and results. Methods and access statements are on pp. 12–13, Extended Data Figures and Tables on pp. 15–20, and the reporting summary on pp. 21–23.
10. [Complete scientific Supplementary Information](https://static-content.springer.com/esm/art%3A10.1038%2Fs41591-026-04808-6/MediaObjects/41591_2026_4808_MOESM1_ESM.pdf) — Final supplement PDF pp. 3–8 list the 93 jobs in Table 1. Tables 2–3 on pp. 9–12 cover prompt changes and the separate survival rerun. Case 3, Experiments 1–5, Tables 4–6 and Figure 1 appear on pp. 13–18, with the inference exception and deployment comparison on pp. 14–15. Table 7 and Cases 6–8 with Tables 8–10 are on pp. 19–28. The November preview used the supplement’s printed numbering, one page earlier than these PDF pages..
11. [Reporting summary](https://static-content.springer.com/esm/art%3A10.1038%2Fs41591-026-04808-6/MediaObjects/41591_2026_4808_MOESM2_ESM.pdf) — All three scanned pages cover software, pre-existing data, exclusions, replication, randomization, blinding and outcomes. Also appended to the final article on PDF pp. 21–23.

<a id="repo2reproduce-system"></a>

### Repo2Reproduce

[Catalog entry](systems.md#repo2reproduce-system) · Source check: 2026-12-08.

One model and a hardware-constrained task panel. The paper gives conflicting scalar match tolerances. Numerical agreement on a port did not always recover the paper’s speed advantage.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Project documentation | [3](https://github.com/AMD-AGI/Repo2Reproduce/blob/6b767860b6fec56398142dea9458b6548294b2c8/README.md) |
| Hypothesis generation | Not established | [3](https://github.com/AMD-AGI/Repo2Reproduce/blob/6b767860b6fec56398142dea9458b6548294b2c8/README.md) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2612.07445v1) |
| Memory | Paper report | [1](https://arxiv.org/pdf/2612.07445v1) |
| Verification | Paper report | [2](https://arxiv.org/html/2612.07445v1) |
| Available code | Project documentation | [3](https://github.com/AMD-AGI/Repo2Reproduce/blob/6b767860b6fec56398142dea9458b6548294b2c8/README.md) · [4](https://github.com/AMD-AGI/Repo2Reproduce/blob/6b767860b6fec56398142dea9458b6548294b2c8/dataset/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.07445v1) |

<a id="repo2reproduce-system-sources"></a>

1. [Versioned complete paper](https://arxiv.org/pdf/2612.07445v1) — Sections 4–8, Figures 1–2, Table 1, and Appendix A.1–A.3.
2. [Versioned methods and outcomes](https://arxiv.org/html/2612.07445v1) — Section 5 on the scalar rule and Section 8 on its limitations.
3. [Official framework at inspected revision](https://github.com/AMD-AGI/Repo2Reproduce/blob/6b767860b6fec56398142dea9458b6548294b2c8/README.md) — Project evolution, Architecture, Stages and Requirements.
4. [Pinned benchmark inventory](https://github.com/AMD-AGI/Repo2Reproduce/blob/6b767860b6fec56398142dea9458b6548294b2c8/dataset/README.md) — File format, target-selection note and table of 22 paper–repository pairs.

<a id="repo2rocm-system"></a>

### Repo2ROCm

[Catalog entry](systems.md#repo2rocm-system) · Source check: 2026-12-09.

Scientific metric verification was limited to two cases. A single automatic judge graded path fidelity on a manually selected evaluation panel, and the proceedings and current README describe different GPU models.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://aclanthology.org/2026.emnlp-industry.134.pdf) |
| Hypothesis generation | Paper report | [1](https://aclanthology.org/2026.emnlp-industry.134.pdf) |
| Experiment execution | Paper report | [1](https://aclanthology.org/2026.emnlp-industry.134.pdf) |
| Memory | Paper report | [1](https://aclanthology.org/2026.emnlp-industry.134.pdf) |
| Verification | Paper report | [1](https://aclanthology.org/2026.emnlp-industry.134.pdf) |
| Available code | Project documentation | [2](https://github.com/Gaurav7888/Repo2ROCm/blob/6b94af62ae61347657c936f261ca00279fc83ef0/README.md) |
| Evaluation setting | Paper report | [1](https://aclanthology.org/2026.emnlp-industry.134.pdf) |

<a id="repo2rocm-system-sources"></a>

1. [Final 14-page proceedings paper](https://aclanthology.org/2026.emnlp-industry.134.pdf) — Sections 2–3.4 and Limitations, Figure 1, Tables 1–5, Appendices A–D.
2. [Original framework at inspected revision](https://github.com/Gaurav7888/Repo2ROCm/blob/6b94af62ae61347657c936f261ca00279fc83ef0/README.md) — Operating modes, Workflow, Functional reproduction, Result reproduction, Benchmark harness and Limitations.

<a id="researchworld-system"></a>

### ResearchWorld

[Catalog entry](systems.md#researchworld-system) · Source check: 2026-12-17.

One counted run per primary comparison, automated judges and unequal actual token use. The four-task expanded-baseline study reuses tasks and does not match token consumption.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2612.09905v2) |
| Hypothesis generation | Paper report | [2](https://arxiv.org/html/2612.09905v2) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2612.09905v2) |
| Memory | Project documentation | [4](https://github.com/a-green-hand-jack/ResearchWorld/blob/0b11917eef7cb9eaf23df8bdda0e992e1e47845a/researchworld/README.md) |
| Verification | Paper report | [2](https://arxiv.org/html/2612.09905v2) |
| Available code | Project documentation | [3](https://github.com/a-green-hand-jack/ResearchWorld/blob/0b11917eef7cb9eaf23df8bdda0e992e1e47845a/README.md) · [4](https://github.com/a-green-hand-jack/ResearchWorld/blob/0b11917eef7cb9eaf23df8bdda0e992e1e47845a/researchworld/README.md) · [7](https://github.com/a-green-hand-jack/ResearchWorld/tree/v1.0.0) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2612.09905v2) · [5](https://arxiv.org/pdf/2612.09905v3) · [6](https://arxiv.org/pdf/2612.09905v4) |

<a id="researchworld-system-sources"></a>

1. [Full v2 experiment and evaluation description](https://arxiv.org/pdf/2612.09905v2) — Sections 3–5, Tables 2–4, and Appendices D, E, F and H.
2. [Versioned paper](https://arxiv.org/html/2612.09905v2) — Sections 3.1–3.4 and 4.1–4.3 on persistent state, research roles and auditing.
3. [Public release README at inspected commit](https://github.com/a-green-hand-jack/ResearchWorld/blob/0b11917eef7cb9eaf23df8bdda0e992e1e47845a/README.md) — Repository Structure, Prerequisites, External Benchmark Datasets.
4. [Pinned core system README](https://github.com/a-green-hand-jack/ResearchWorld/blob/0b11917eef7cb9eaf23df8bdda0e992e1e47845a/researchworld/README.md) — Kernel and ResearchWorld Domain descriptions.
5. [V3 package evaluation and resource comparison](https://arxiv.org/pdf/2612.09905v3) — Section 4.2 and Table 2, with underlying effort in Appendix H.
6. [V4 evaluation and resource comparisons](https://arxiv.org/pdf/2612.09905v4) — Table 2, Table 15, Appendices E.2 and G.1.
7. [Tagged public source](https://github.com/a-green-hand-jack/ResearchWorld/tree/v1.0.0) — v1.0.0 tag and repository inventory.

<a id="sciencedb-dataset-qa-system"></a>

### ScienceDB AI dataset Q&A

[Catalog entry](systems.md#sciencedb-dataset-qa-system) · Source check: 2026-12-03.

Every reported task completed, but relational accuracy was 39.79%. The highest-level questions share the system’s graph construction. Online sample size, component outcomes and score weights are unreported. Public documentation establishes hosted access; public backend source and independent reproducibility remain unverified.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2611.38498v1) |
| Hypothesis generation | Not established | [1](https://arxiv.org/html/2611.38498v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2611.38498v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2611.38498v1) |
| Verification | Paper report | [1](https://arxiv.org/html/2611.38498v1) |
| Available code | Not established | [3](https://cnic.cas.cn/tzgg/202512/t20251231_8094377.html) · [1](https://arxiv.org/html/2611.38498v1) |
| Evaluation setting | Paper report | [2](https://arxiv.org/pdf/2611.38498v1) |

<a id="sciencedb-dataset-qa-system-sources"></a>

1. [SciCREST v1 architecture](https://arxiv.org/html/2611.38498v1) — Sections 3.1–3.4 and 5.1, including dataset selection, evidence paths, execution validation, stored traces and session state. Section 4 defines the tasks called knowledge discovery..
2. [SciDAB and online evaluation](https://arxiv.org/pdf/2611.38498v1) — pp. 7–9, Sections 4–5, Table 2 and Figure 5.
3. [Official CNIC dataset Q&A announcement](https://cnic.cas.cn/tzgg/202512/t20251231_8094377.html) — 31 December 2025 product description and access link.

<a id="kosmos-system"></a>

### Kosmos

[Catalog entry](systems.md#kosmos-system) · Source check: 2026-11-09.

Work-time equivalents are collaborator estimates. Sampled statement accuracy does not establish a general discovery success rate; selected cases and manually curated reporting retain human contributions.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [3](https://arxiv.org/html/2511.02824v2) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2511.02824v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2511.02824v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2511.02824v1) |
| Verification | Paper report | [3](https://arxiv.org/html/2511.02824v2) |
| Available code | Not established | [2](https://edisonscientific.com/news/announcing-kosmos) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2511.02824v1) |

<a id="kosmos-system-sources"></a>

1. [Kosmos paper, v1](https://arxiv.org/html/2511.02824v1) — Sections 2.1, 2.2–2.5, 3.1–3.2, and 4.1.1.
2. [Official Kosmos announcement](https://edisonscientific.com/news/announcing-kosmos) — Kosmos; The discoveries.
3. [Kosmos paper, v2](https://arxiv.org/html/2511.02824v2) — Sections 2.1–2.3; Methods 4.7.2 (manual report curation); Supplementary Information 1–4 (inputs and assessment rubrics).

<a id="ai-scientist-v2-system"></a>

### AI Scientist v2

[Catalog entry](systems.md#ai-scientist-v2-system) · Source check: 2026-11-09.

Human idea and manuscript selection, with an unspecified full-run denominator, prevent estimating arbitrary-run success. Workshop review does not independently validate every reported experiment.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2504.08066v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2504.08066v1) · [2](https://github.com/SakanaAI/AI-Scientist-v2/blob/96bd51617cfdbb494a9fc283af00fe090edfae48/README.md) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2504.08066v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2504.08066v1) |
| Verification | Paper report | [1](https://arxiv.org/html/2504.08066v1) |
| Available code | Project documentation | [2](https://github.com/SakanaAI/AI-Scientist-v2/blob/96bd51617cfdbb494a9fc283af00fe090edfae48/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2504.08066v1) |

<a id="ai-scientist-v2-system-sources"></a>

1. [AI Scientist-v2 paper, v1](https://arxiv.org/html/2504.08066v1) — Sections 4.1–4.2 (selection and withdrawal); Appendix C.1–C.3 (code and manuscript audits).
2. [Repository README at 96bd51617cfd](https://github.com/SakanaAI/AI-Scientist-v2/blob/96bd51617cfdbb494a9fc283af00fe090edfae48/README.md) — Generate Research Ideas; Run AI Scientist-v2 Paper Generation Experiments; Frequently Asked Questions.

<a id="google-co-scientist-system"></a>

### Google Co-Scientist

[Catalog entry](systems.md#google-co-scientist-system) · Source check: 2026-10-22.

Evidence is concentrated in selected biomedical investigations. Empirical validation of particular hypotheses does not establish clinical utility or broad discovery reliability.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://www.nature.com/articles/s41586-026-10644-y) · [2](https://arxiv.org/html/2502.18864v1) |
| Hypothesis generation | Paper report | [1](https://www.nature.com/articles/s41586-026-10644-y) · [2](https://arxiv.org/html/2502.18864v1) |
| Experiment execution | Paper report | [2](https://arxiv.org/html/2502.18864v1) |
| Memory | Paper report | [1](https://www.nature.com/articles/s41586-026-10644-y) · [2](https://arxiv.org/html/2502.18864v1) |
| Verification | Paper report | [1](https://www.nature.com/articles/s41586-026-10644-y) · [2](https://arxiv.org/html/2502.18864v1) |
| Available code | Paper report | [1](https://www.nature.com/articles/s41586-026-10644-y) · [3](https://deepmind.google/blog/co-scientist-a-multi-agent-ai-partner-to-accelerate-research/) |
| Evaluation setting | Paper report | [1](https://www.nature.com/articles/s41586-026-10644-y) · [2](https://arxiv.org/html/2502.18864v1) |

<a id="google-co-scientist-system-sources"></a>

1. [Co-Scientist Nature paper](https://www.nature.com/articles/s41586-026-10644-y) — Co-Scientist overview; System analysis and evaluation; Methods: context memory; Code availability.
2. [Original co-scientist paper, v1](https://arxiv.org/html/2502.18864v1) — Sections 3.1–3.5, 4.5–4.7, and 5.
3. [Official access announcement](https://deepmind.google/blog/co-scientist-a-multi-agent-ai-partner-to-accelerate-research/) — Developing agentic tools with the scientific community.

<a id="agent-laboratory-system"></a>

### Agent Laboratory

[Catalog entry](systems.md#agent-laboratory-system) · Source check: 2026-10-22.

Human ratings, autonomous experiments, and an isolated solver benchmark measure different capabilities; co-pilot results include researcher intervention.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2501.04227v1) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2501.04227v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2501.04227v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2501.04227v1) · [2](https://github.com/SamuelSchmidgall/AgentLaboratory/blob/d9017d90e329112d2a80b7712f37ee9094d2cd27/README.md) |
| Verification | Paper report | [1](https://arxiv.org/html/2501.04227v1) |
| Available code | Project documentation | [2](https://github.com/SamuelSchmidgall/AgentLaboratory/blob/d9017d90e329112d2a80b7712f37ee9094d2cd27/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2501.04227v1) |

<a id="agent-laboratory-system-sources"></a>

1. [Agent Laboratory paper, v1](https://arxiv.org/html/2501.04227v1) — Sections 3.2, 3.3.1, 4.1–4.4, and Appendix A.1.
2. [Repository README at d9017d90e329](https://github.com/SamuelSchmidgall/AgentLaboratory/blob/d9017d90e329112d2a80b7712f37ee9094d2cd27/README.md) — Overview; Co-Pilot mode; Tip 3: load previous saves from checkpoints; License.

<a id="biomni-system"></a>

### Biomni

[Catalog entry](systems.md#biomni-system) · Source check: 2026-10-22.

This row describes the inspected public implementation and documented evaluation interface, not an independent biomedical validation. Hosted and released versions can differ.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Project documentation | [1](https://github.com/snap-stanford/Biomni/blob/400c1f366b96a35ca253e13c9b06c5076af41d65/README.md) |
| Hypothesis generation | Project documentation | [1](https://github.com/snap-stanford/Biomni/blob/400c1f366b96a35ca253e13c9b06c5076af41d65/README.md) |
| Experiment execution | Project documentation | [1](https://github.com/snap-stanford/Biomni/blob/400c1f366b96a35ca253e13c9b06c5076af41d65/README.md) |
| Memory | Project documentation | [1](https://github.com/snap-stanford/Biomni/blob/400c1f366b96a35ca253e13c9b06c5076af41d65/README.md) |
| Verification | Not established | [1](https://github.com/snap-stanford/Biomni/blob/400c1f366b96a35ca253e13c9b06c5076af41d65/README.md) |
| Available code | Project documentation | [1](https://github.com/snap-stanford/Biomni/blob/400c1f366b96a35ca253e13c9b06c5076af41d65/README.md) |
| Evaluation setting | Project documentation | [1](https://github.com/snap-stanford/Biomni/blob/400c1f366b96a35ca253e13c9b06c5076af41d65/README.md) |

<a id="biomni-system-sources"></a>

1. [Repository README at 400c1f366b96](https://github.com/snap-stanford/Biomni/blob/400c1f366b96a35ca253e13c9b06c5076af41d65/README.md) — Overview; Basic Usage; PDF Generation; Biomni-Eval1; Know-How Library; Important Note.

<a id="climateagent-system"></a>

### ClimateAgent

[Catalog entry](systems.md#climateagent-system) · Source check: 2026-12-21.

The main scores assess reports. Judge agreement varies by domain, and the public paired evaluator specifies a different model and scale from Section 4.5. Distinct inference budgets complicate causal comparisons.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/pdf/2511.20109v2) |
| Hypothesis generation | Not established | [1](https://arxiv.org/pdf/2511.20109v2) |
| Experiment execution | Paper report | [1](https://arxiv.org/pdf/2511.20109v2) |
| Memory | Code inspection | [3](https://github.com/Relaxed-System-Lab/ClimateAgent/blob/72e06c12c199f0aed0f4cd56844dc91804bd98db/app/report-generate/new-approach/agents/orchestrating.py) |
| Verification | Paper report | [1](https://arxiv.org/pdf/2511.20109v2) |
| Available code | Project documentation | [2](https://github.com/Relaxed-System-Lab/ClimateAgent/blob/72e06c12c199f0aed0f4cd56844dc91804bd98db/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/pdf/2511.20109v2) |

<a id="climateagent-system-sources"></a>

1. [Complete arXiv v2 manuscript](https://arxiv.org/pdf/2511.20109v2) — Sections 3–5, Algorithm 1, Tables 1–3 and Appendices A–C on implementation and execution. Appendices D–H, especially Tables 6 and 8–11 and Figures 8–9, cover attribution, failures, judging, cost and the preliminary comparison..
2. [Pinned project README](https://github.com/Relaxed-System-Lab/ClimateAgent/blob/72e06c12c199f0aed0f4cd56844dc91804bd98db/README.md) — Start here, Climate-Agent-Bench-85, Quick start, Evaluate a run and Repository guide.
3. [Pinned workflow controller](https://github.com/Relaxed-System-Lab/ClimateAgent/blob/72e06c12c199f0aed0f4cd56844dc91804bd98db/app/report-generate/new-approach/agents/orchestrating.py) — OrchestratingAgent._save_context, _run_python and run, including the resume index, retry loop and failure recording.
4. [Pinned paired-report evaluator](https://github.com/Relaxed-System-Lab/ClimateAgent/blob/72e06c12c199f0aed0f4cd56844dc91804bd98db/app/report-generate/new-approach/eval_scripts/evaluate_reports.py) — build_llm_prompt, lines 32–42, and main, lines 69–95, on images, rubric and model selection.

<a id="virtual-lab-system"></a>

### Virtual Lab

[Catalog entry](systems.md#virtual-lab-system) · Source check: 2026-10-22.

The evidence concerns one human-guided biological campaign. Source inspection and paper-reported experimental validation do not establish general autonomous laboratory capability.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://github.com/zou-group/virtual-lab/blob/8a3a4fd9ccc0cd297bd523751e03bc9527c91832/README.md) · [3](https://www.nature.com/articles/s41586-025-09442-9) |
| Hypothesis generation | Paper report | [1](https://github.com/zou-group/virtual-lab/blob/8a3a4fd9ccc0cd297bd523751e03bc9527c91832/README.md) · [3](https://www.nature.com/articles/s41586-025-09442-9) |
| Experiment execution | Paper report | [1](https://github.com/zou-group/virtual-lab/blob/8a3a4fd9ccc0cd297bd523751e03bc9527c91832/README.md) · [3](https://www.nature.com/articles/s41586-025-09442-9) |
| Memory | Code inspection | [2](https://github.com/zou-group/virtual-lab/blob/8a3a4fd9ccc0cd297bd523751e03bc9527c91832/src/virtual_lab/run_meeting.py) |
| Verification | Paper report | [3](https://www.nature.com/articles/s41586-025-09442-9) |
| Available code | Project documentation | [1](https://github.com/zou-group/virtual-lab/blob/8a3a4fd9ccc0cd297bd523751e03bc9527c91832/README.md) · [3](https://www.nature.com/articles/s41586-025-09442-9) |
| Evaluation setting | Paper report | [3](https://www.nature.com/articles/s41586-025-09442-9) |

<a id="virtual-lab-system-sources"></a>

1. [Repository README at 8a3a4fd9ccc0](https://github.com/zou-group/virtual-lab/blob/8a3a4fd9ccc0cd297bd523751e03bc9527c91832/README.md) — Virtual Lab; Virtual Lab for nanobody design.
2. [Meeting implementation at 8a3a4fd9ccc0](https://github.com/zou-group/virtual-lab/blob/8a3a4fd9ccc0cd297bd523751e03bc9527c91832/src/virtual_lab/run_meeting.py) — run_meeting: summaries/contexts arguments, message accumulation, save_meeting, and return_summary.
3. [Virtual Lab Nature paper](https://www.nature.com/articles/s41586-025-09442-9) — Abstract; Data availability; Code availability; Figure 4 caption.

<a id="ai-scientist-system"></a>

### AI Scientist v1

[Catalog entry](systems.md#ai-scientist-system) · Source check: 2026-10-22.

The study tests small computational templates. Proposed open-ended improvement and automated review thresholds should not be treated as independently demonstrated scientific discovery or venue acceptance.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://arxiv.org/html/2408.06292v1) · [2](https://github.com/SakanaAI/AI-Scientist/blob/1de1dbc1f4ee2c5f61e9c94348d55eb51d7fa2eb/README.md) |
| Hypothesis generation | Paper report | [1](https://arxiv.org/html/2408.06292v1) |
| Experiment execution | Paper report | [1](https://arxiv.org/html/2408.06292v1) |
| Memory | Paper report | [1](https://arxiv.org/html/2408.06292v1) |
| Verification | Paper report | [1](https://arxiv.org/html/2408.06292v1) |
| Available code | Project documentation | [2](https://github.com/SakanaAI/AI-Scientist/blob/1de1dbc1f4ee2c5f61e9c94348d55eb51d7fa2eb/README.md) |
| Evaluation setting | Paper report | [1](https://arxiv.org/html/2408.06292v1) |

<a id="ai-scientist-system-sources"></a>

1. [AI Scientist paper, v1](https://arxiv.org/html/2408.06292v1) — Sections 3, 4, 6, and 8; Section 6 archive-feedback implementation departure.
2. [Repository README at 1de1dbc1f4ee](https://github.com/SakanaAI/AI-Scientist/blob/1de1dbc1f4ee2c5f61e9c94348d55eb51d7fa2eb/README.md) — Introduction; Setting Up the Templates; Run AI Scientist Paper Generation Experiments.

<a id="coscientist-system"></a>

### Coscientist

[Catalog entry](systems.md#coscientist-system) · Source check: 2026-10-22.

Successful configured chemistry tasks do not establish unrestricted chemistry research. The public simplified implementation is not a complete release of the original experimental system.

| Dimension | Evidence basis | Sources |
| --- | --- | --- |
| Human involvement | Paper report | [1](https://www.nature.com/articles/s41586-023-06792-0) |
| Hypothesis generation | Paper report | [1](https://www.nature.com/articles/s41586-023-06792-0) |
| Experiment execution | Paper report | [1](https://www.nature.com/articles/s41586-023-06792-0) |
| Memory | Paper report | [1](https://www.nature.com/articles/s41586-023-06792-0) |
| Verification | Paper report | [1](https://www.nature.com/articles/s41586-023-06792-0) |
| Available code | Project documentation | [2](https://github.com/gomesgroup/coscientist/blob/417e82b85743f88719ba7cf8838220fcb872e2ae/README.md) |
| Evaluation setting | Paper report | [1](https://www.nature.com/articles/s41586-023-06792-0) |

<a id="coscientist-system-sources"></a>

1. [Coscientist Nature paper](https://www.nature.com/articles/s41586-023-06792-0) — Main; Coscientist system architecture; Documentation search module; Integrated chemical experiment design; Chemical reasoning capabilities.
2. [Repository README at 417e82b85743](https://github.com/gomesgroup/coscientist/blob/417e82b85743f88719ba7cf8838220fcb872e2ae/README.md) — Supporting information; Directories; License.

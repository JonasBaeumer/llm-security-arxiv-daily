## Updated on 2026.11.23
> Usage instructions: [here](./docs/README.md#usage)

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href=#jailbreak-attacks>Jailbreak Attacks</a></li>
    <li><a href=#red-teaming>Red Teaming</a></li>
    <li><a href=#llm-safety-alignment>LLM Safety Alignment</a></li>
    <li><a href=#prompt-injection-(owasp-llm01)>Prompt Injection (OWASP LLM01)</a></li>
    <li><a href=#sensitive-information-disclosure-(owasp-llm02)>Sensitive Information Disclosure (OWASP LLM02)</a></li>
    <li><a href=#supply-chain-(owasp-llm03)>Supply Chain (OWASP LLM03)</a></li>
    <li><a href=#excessive-agency-and-agentic-security-(owasp-llm06)>Excessive Agency and Agentic Security (OWASP LLM06)</a></li>
    <li><a href=#system-prompt-leakage-(owasp-llm07)>System Prompt Leakage (OWASP LLM07)</a></li>
    <li><a href=#vector-and-embedding-weaknesses-/-rag-security-(owasp-llm08)>Vector and Embedding Weaknesses / RAG Security (OWASP LLM08)</a></li>
    <li><a href=#unbounded-consumption-(owasp-llm10)>Unbounded Consumption (OWASP LLM10)</a></li>
  </ol>
</details>

## Jailbreak Attacks

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**2026-11-20**|**The Assistant Persona Differs Across Languages in Activation Space**|Daniel Yoo et.al.|[2611.27504](http://arxiv.org/abs/2611.27504)|null|
|**2026-11-20**|**Jagged Robustness: Uneven Safety Transfer and Emerging Vulnerabilities under LLM Quantization**|Ramneek Agnihotri et.al.|[2611.27424](http://arxiv.org/abs/2611.27424)|null|
|**2026-11-19**|**SEOYUN: Refusal-Inducing Exam Documents for AI-Glasses Pipelines**|Dohyeon Kwon et.al.|[2611.26033](http://arxiv.org/abs/2611.26033)|null|
|**2026-11-18**|**Jailbreak Detection on Large Language Models via Contrastive Prototype Structures**|Yan Qiu et.al.|[2611.24936](http://arxiv.org/abs/2611.24936)|null|
|**2026-11-17**|**Dressed in Authority: Practical Black-Box Jailbreaking of MLLMs via Visual Trust Bias**|Weihang Liu et.al.|[2611.22292](http://arxiv.org/abs/2611.22292)|null|
|**2026-11-17**|**EGS: A Complementary Safety Framework for Educational LLMs**|Zexuan Fei et.al.|[2611.22203](http://arxiv.org/abs/2611.22203)|null|
|**2026-11-17**|**Is 4-Bit Quantization More Than Noise to a Chat Model's Safety Behaviour? Attributing Behavioural Shifts with Matched Perturbations**|Ege Kaya et.al.|[2611.22186](http://arxiv.org/abs/2611.22186)|null|
|**2026-11-16**|**Eight in Ten LLMs Leak System-Prompt Secrets: Nevan, an Agentic Capture-the-Flag Study**|Ana Clara Zoppi Serpa et.al.|[2611.21956](http://arxiv.org/abs/2611.21956)|null|
|**2026-11-14**|**Hardening Agentic Web Populations Through Multi-Criterion Competitive Co-Evolution: Lessons from Wargame Strategy Optimization**|Shashank Raj et.al.|[2611.19319](http://arxiv.org/abs/2611.19319)|null|
|**2026-11-13**|**LLMs are Vulnerable to Malicious Requests with Indistinguishable Intent**|Wenzhuo Xu et.al.|[2611.17818](http://arxiv.org/abs/2611.17818)|null|
|**2026-11-12**|**Creating Steering Vectors via Input Optimisation**|Batuhan Akar et.al.|[2611.17481](http://arxiv.org/abs/2611.17481)|null|
|**2026-11-12**|**Alignment with Reflect-Reasoning: Learning How To Follow Principles**|Henry Bell et.al.|[2611.17398](http://arxiv.org/abs/2611.17398)|null|
|**2026-11-10**|**POEM: Output-Relative Block-Sparse Attention for Long-Context Prefilling**|Haoyi Wu et.al.|[2611.13578](http://arxiv.org/abs/2611.13578)|null|
|**2026-11-10**|**TERM: Target-Free Jailbreak Defense via Entropy-Guided Residual Modulation**|Yunkai Dang et.al.|[2611.13577](http://arxiv.org/abs/2611.13577)|null|
|**2026-11-09**|**AnyBreak: Towards Jailbreaking Any T2I Model for Any Concept**|Qi Lu et.al.|[2611.11980](http://arxiv.org/abs/2611.11980)|null|
|**2026-11-08**|**Beyond AUROC: Deployment-Aware Evaluation of Model-Internal Jailbreak Detectors**|Mohammad Tehabsim et.al.|[2611.11067](http://arxiv.org/abs/2611.11067)|null|
|**2026-11-06**|**Beyond the Prompt: Leveraging Pre-Decoding States for Jailbreak Detection in dLLMs**|Adam Hazimeh et.al.|[2611.10258](http://arxiv.org/abs/2611.10258)|null|
|**2026-11-06**|**META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM**|Mahabubur Rahman Miraj et.al.|[2611.10089](http://arxiv.org/abs/2611.10089)|null|
|**2026-11-06**|**GuardrailAgent: An Agentic Framework for Jailbreak Defense**|Tianze Chang et.al.|[2611.09734](http://arxiv.org/abs/2611.09734)|null|
|**2026-11-13**|**AttentionSwitch: Jailbreak Defense for LLMs via Joint Learning of Sparse Attention-Head Selection and Scaling**|Doniyorkhon Obidov et.al.|[2611.08752](http://arxiv.org/abs/2611.08752)|null|
|**2026-11-05**|**"Blind Compliance": Coercive Control in AI Jailbreaking**|Acacia L. Ackles et.al.|[2611.08226](http://arxiv.org/abs/2611.08226)|null|
|**2026-11-05**|**JailBound: FOL-Guided Jailbreak Evaluation for Exploring LLM Behavioral Boundaries**|Fazong Wu et.al.|[2611.07530](http://arxiv.org/abs/2611.07530)|null|
|**2026-11-04**|**Addition by Subtraction: Toward Mitigating Fragile Safety Alignment in Large Language Models**|Hamid Dashtbani et.al.|[2611.06553](http://arxiv.org/abs/2611.06553)|null|
|**2026-11-04**|**SafeStart: Mitigating the Overlooked Safety Cost of Active Expert Reduction in MoE LLM Serving**|Erfan Baghaei Potraghloo et.al.|[2611.06147](http://arxiv.org/abs/2611.06147)|null|
|**2026-11-04**|**TraceRouter++: Causal Semantic Routing Realignment via Optimal Transport**|Chuancheng Shi et.al.|[2611.04878](http://arxiv.org/abs/2611.04878)|null|
|**2026-11-03**|**BrainwashedLLM: Jailbreaking via Automated Adversarial Chain of Thoughts Discovery**|Masoud Poorghaffar Aghdam et.al.|[2611.04717](http://arxiv.org/abs/2611.04717)|null|
|**2026-11-03**|**From Guidelines to Practice: Defining Requirements for AI Red-Teaming Tools**|Gia Phong Tran et.al.|[2611.04271](http://arxiv.org/abs/2611.04271)|null|
|**2026-11-02**|**VagueBench: Benchmarking the Robustness of Embodied Agents on Ambient Context Illusions**|Yang Qu et.al.|[2611.03765](http://arxiv.org/abs/2611.03765)|null|
|**2026-11-02**|**VeriHarm-Bench: Measuring Harmful Success in LLM Coding Agents Verifiably**|Wei-Lin Chen et.al.|[2611.03575](http://arxiv.org/abs/2611.03575)|null|
|**2026-11-03**|**PGuard: A Native, Streaming, and Plug-in Guardrail for Multimodal Large Language Models**|Junyu Lin et.al.|[2611.02791](http://arxiv.org/abs/2611.02791)|null|
|**2026-11-01**|**HaloGuard 2.0: An Open-Weights Constitutional Output Guard for Multilingual Response Safety**|Ashmiya Lenin et.al.|[2611.02134](http://arxiv.org/abs/2611.02134)|null|
|**2026-10-31**|**J-Anchor: Defending Against Prefill Attacks via J-Space Selective Refusal Restoration**|Running Yang et.al.|[2611.01342](http://arxiv.org/abs/2611.01342)|null|
|**2026-10-30**|**Circuit Oracle: Automating Attribution Graph Analysis via Natural-Language Queries**|Shariar Kabir et.al.|[2611.00420](http://arxiv.org/abs/2611.00420)|null|
|**2026-10-29**|**CoFiBreak: A Coarse-to-Fine Diversity Reward for Effective Multi-Turn Jailbreak**|Jialin Song et.al.|[2610.40926](http://arxiv.org/abs/2610.40926)|null|
|**2026-11-03**|**ChatGPT as a Surveillance Assistant? An Exploratory Case Study of AI-Assisted Surveillance Risks**|Ayana Hussain et.al.|[2610.40890](http://arxiv.org/abs/2610.40890)|null|
|**2026-11-12**|**Systematic Evaluation of Adversarial Jailbreaking Attacks and Defenses Across Seven Large Language Models**|Md. Robiul Islam Niloy et.al.|[2610.39509](http://arxiv.org/abs/2610.39509)|null|
|**2026-10-28**|**Discovering Jailbreaks via Curriculum of Models**|Michał Burzyński et.al.|[2610.38833](http://arxiv.org/abs/2610.38833)|null|
|**2026-10-28**|**Rethinking LLM Jailbreak Evaluation: Continuous Risk Landscapes Beyond Binary Outcomes**|Yukai Zhou et.al.|[2610.38595](http://arxiv.org/abs/2610.38595)|null|
|**2026-10-28**|**Jailbreak Connectivity: Towards Diverse, Transferable, and Universal Multimodal Large Language Model Jailbreak**|Xu Zhang et.al.|[2610.38091](http://arxiv.org/abs/2610.38091)|null|
|**2026-10-27**|**Poisoned Skills: Propagating Jailbreaks Through Agent Markdown Files**|Kashyap R Manjusha et.al.|[2610.37738](http://arxiv.org/abs/2610.37738)|null|
|**2026-11-06**|**Probabilistic Sequential Safety for Stochastic Dynamical Systems**|Abhijit Mazumdar et.al.|[2610.37311](http://arxiv.org/abs/2610.37311)|null|
|**2026-10-27**|**PrivacyEvalClaw: A Tool-Augmented Deliberative Agent for Auditing Privacy Leakage in LLM Jailbreak Responses**|Krishna Kanth Nakka et.al.|[2610.36711](http://arxiv.org/abs/2610.36711)|null|
|**2026-10-26**|**SpecGuard: Detecting Multi-Turn LLM Jailbreaks via Specification-Based Runtime Monitoring**|Junle Li et.al.|[2610.36258](http://arxiv.org/abs/2610.36258)|null|
|**2026-10-27**|**SEMA-Auto: Sighted and Efficient Multi-Turn Attack with Autonomy**|Mingqian Feng et.al.|[2610.35743](http://arxiv.org/abs/2610.35743)|null|
|**2026-10-25**|**SentryBench: A Cost-Sensitive Benchmark for Adversarial Robustness of Tool-Using LLM Agents in Public-Safety Deployments**|Md Abu Yusuf et.al.|[2610.34535](http://arxiv.org/abs/2610.34535)|null|
|**2026-10-25**|**Identically Trained Language Models Break on Different Jailbreaks**|Chi-Wei Chang et.al.|[2610.34074](http://arxiv.org/abs/2610.34074)|null|
|**2026-10-24**|**Task Format as a Factor in Adaptation: A Controlled Comparison of LoRA and Full Fine-Tuning for Prompt-Safety Classification**|John Alderete et.al.|[2610.33813](http://arxiv.org/abs/2610.33813)|null|
|**2026-10-29**|**Reject, Remember, Retry: Why Multi-Turn Attackers Should Remember Their Mistakes**|Jekaterina Novikova et.al.|[2610.31937](http://arxiv.org/abs/2610.31937)|null|
|**2026-10-22**|**Omni-UBench: Benchmarking Omni-Modal LLM-based Guardrails Across Safety, Utility, and Reliability**|Junhao Wang et.al.|[2610.31713](http://arxiv.org/abs/2610.31713)|null|
|**2026-10-23**|**Harmful Responses Are Jailbreak Templates: Transferring Autoregressive Jailbreaks to Diffusion Language Models**|Jinwei Gan et.al.|[2610.31331](http://arxiv.org/abs/2610.31331)|null|
|**2026-10-22**|**Faithful Latent Harm Monitors Work No Better Than the Models Own Behaviour at a Matched False Alarm Rate**|Abhishek Mishra et.al.|[2610.30727](http://arxiv.org/abs/2610.30727)|null|
|**2026-10-21**|**Mirage: Targeted Jailbreaks Against Post-Generation Safety Checkers in Multimodal Diffusion Models**|Shanghao Shi et.al.|[2610.30348](http://arxiv.org/abs/2610.30348)|null|
|**2026-10-21**|**Beyond Binary Labels: Diagnostic Evaluation of LLM Safety with Prompt-Level Rubrics**|Hongyu Li et.al.|[2610.29225](http://arxiv.org/abs/2610.29225)|null|
|**2026-10-20**|**Combining Long-Term Memory and LLMs Comes at a High Cost: From Prompt Injection to Persistent Compromise**|Pedro H. Barcha Correia et.al.|[2610.28810](http://arxiv.org/abs/2610.28810)|null|
|**2026-10-19**|**Concerns in Benchmarking Jailbreaks: An Empirical Study of Attack Success Rates**|Leon Tu Nguyen et.al.|[2610.26595](http://arxiv.org/abs/2610.26595)|null|
|**2026-10-22**|**Beyond Attack Success Rate: Cost-Aware Metric for Evaluating Iterative LLM Jailbreaks**|Rohan Menon et.al.|[2610.26589](http://arxiv.org/abs/2610.26589)|null|
|**2026-10-19**|**LLMs Prompted for Legal Context Refuse More: Overrefusal from Small On-Premises LLMs in Criminal Legal Context**|Anastasiia Kucherenko et.al.|[2610.26211](http://arxiv.org/abs/2610.26211)|null|
|**2026-10-19**|**Budgeted Attack Scheduling for LLM Red-Teaming: The Roles of Static Priors, Semantic Guidance, and Online Feedback**|Zhicheng Fang et.al.|[2610.25897](http://arxiv.org/abs/2610.25897)|null|
|**2026-10-17**|**Peer Pressure: Execution-Verified Co-Evolution of Attacker and Defender Populations for Code Security**|Khushbu Pahwa et.al.|[2610.24896](http://arxiv.org/abs/2610.24896)|null|
|**2026-10-17**|**The Missing Compliance Class: LLM Graders That Collapse Jailbreak Success, and a Free Check**|Ruqiya Bin Safi et.al.|[2610.24872](http://arxiv.org/abs/2610.24872)|null|
|**2026-10-17**|**Pair-Aware Optimization: Coordinating Exploration and Refinement for Jailbreaking LLM Agents**|Juanyang Xu et.al.|[2610.24823](http://arxiv.org/abs/2610.24823)|null|
|**2026-10-17**|**Refuse the Harm, Complete the Task via Graph-of-Rules Planning for LLM-Enabled Robots**|Ali Taheri et.al.|[2610.24603](http://arxiv.org/abs/2610.24603)|null|
|**2026-10-17**|**From Stories to Features: Scaling Concept Vectors for AI Alignment & Interpretability**|Dmitry Scherbakov et.al.|[2610.24556](http://arxiv.org/abs/2610.24556)|null|
|**2026-10-14**|**RedDarwin: Evolving Jailbreak Skills against Frontier LLMs**|Zhouyuan Ma et.al.|[2610.23726](http://arxiv.org/abs/2610.23726)|null|
|**2026-10-16**|**Monitor-Validity Failures: LLM Safety Evidence Paths at Evolving Framework Boundaries**|Junchi Liao et.al.|[2610.23362](http://arxiv.org/abs/2610.23362)|null|
|**2026-10-16**|**MobileJailBench: Red Queen Jailbreak Benchmarking for Mobile Agents**|Songping Wang et.al.|[2610.23303](http://arxiv.org/abs/2610.23303)|null|
|**2026-10-16**|**ECHO: Replacing the Compliance Proxy with Response Harmfulness in Optimization-Based Jailbreak Attack**|Yuanwei Wu et.al.|[2610.23030](http://arxiv.org/abs/2610.23030)|null|
|**2026-10-16**|**Multiple Turns, Short Horizons: Measuring Effective-Horizon Compression in Jailbreaks**|Zhipeng Wei et.al.|[2610.22928](http://arxiv.org/abs/2610.22928)|null|
|**2026-10-15**|**Refusal Is Not Robustness: Measuring Harmful Reachability in Autoregressive Language Models**|Parv Kapoor et.al.|[2610.22754](http://arxiv.org/abs/2610.22754)|null|
|**2026-10-15**|**LEMON: Equivariant Learning over Attention Maps for Zero-Shot Misbehavior Monitoring on New LLMs**|Guy Bar-Shalom et.al.|[2610.22723](http://arxiv.org/abs/2610.22723)|null|
|**2026-10-15**|**SAFETYEDIT: Sparse Internal Targets with Prompt-Wide Control for LLM Jailbreak Backdoors**|Yutong Ke et.al.|[2610.22640](http://arxiv.org/abs/2610.22640)|null|
|**2026-10-14**|**Counterfactual Neighborhood Risk Fields: Evidence-Grounded Selective Safety for Vision-Language Models**|Tianshi Wang et.al.|[2610.20679](http://arxiv.org/abs/2610.20679)|null|
|**2026-10-14**|**Diagnose Before You Refine: Multi-Dimensional Judge Feedback for Query-Efficient Jailbreak Attacks**|Yixin Tan et.al.|[2610.19971](http://arxiv.org/abs/2610.19971)|null|
|**2026-10-14**|**Moral Combat: Exploiting Moral Foundations Theory to Jailbreak LLMs**|Adel Khorramrouz et.al.|[2610.19587](http://arxiv.org/abs/2610.19587)|null|
|**2026-10-13**|**Did the LLM Answer the Question? A Semantic Reconstruction Game for Jailbreak Evaluation**|Liam Davis et.al.|[2610.19306](http://arxiv.org/abs/2610.19306)|null|
|**2026-10-13**|**Cross-Lingual Transfer of Evil Vectors Is Directionally Asymmetric**|Juann Kim et.al.|[2610.17880](http://arxiv.org/abs/2610.17880)|null|
|**2026-10-13**|**The Tokens Strike Back: Safety-Aware Denoising with Directional Embedding-based Revision**|Amman Yusuf et.al.|[2610.17636](http://arxiv.org/abs/2610.17636)|null|
|**2026-10-12**|**TRAP: Tree-Guided Reinforcement-Augmented Probing for Automated LLM Jailbreaking**|Mohammad Reza Mirbagheri et.al.|[2610.17313](http://arxiv.org/abs/2610.17313)|null|
|**2026-10-15**|**CT0: Cybersecurity Transformer**|Víctor Mayoral-Vilches et.al.|[2610.16550](http://arxiv.org/abs/2610.16550)|null|
|**2026-10-12**|**ATTCK-R: Knowledge-Aware Long-Horizon Jailbreaking for Protected LLMs**|Md Mushfiqur Rahman et.al.|[2610.16305](http://arxiv.org/abs/2610.16305)|null|
|**2026-10-12**|**The Sharp Directions Are Against You: Curvature Analysis of Activation Steering**|Seyedarmin Azizi et.al.|[2610.16084](http://arxiv.org/abs/2610.16084)|null|
|**2026-10-20**|**Exploring Jailbreak Vulnerability Across Depth-Based Dynamic Inference in Large Language Models**|Lass Najmuldeen et.al.|[2610.15207](http://arxiv.org/abs/2610.15207)|null|
|**2026-10-08**|**Scenes as an Attack Surface: Uncovering Scene-Grounded Safety Failures in MLLMs**|Tongxi Wu et.al.|[2610.14094](http://arxiv.org/abs/2610.14094)|null|
|**2026-10-09**|**Attention Sees, MLP Refuses: Tracing the Attention-to-MLP Safety Pathway in LLMs**|Zixuan Weng et.al.|[2610.13078](http://arxiv.org/abs/2610.13078)|null|
|**2026-10-08**|**One Word Opens the Gate: The Option-Channel Attack on Typed Decision Models as Agent Guardrails**|Seyedarmin Azizi et.al.|[2610.12292](http://arxiv.org/abs/2610.12292)|null|
|**2026-10-07**|**BRANCH: Bypassing Multi-Scanner AI Guardrails**|William Hackett et.al.|[2610.10742](http://arxiv.org/abs/2610.10742)|null|
|**2026-10-23**|**Safe at One Loop, Risky at Another: Aligning Safety Across Recurrent Depths in Looped Language Models**|Yi Wang et.al.|[2610.10625](http://arxiv.org/abs/2610.10625)|null|
|**2026-10-07**|**PatchBench: Measuring Collateral Damage in Activation Patching**|Alexi Canesse et.al.|[2610.10276](http://arxiv.org/abs/2610.10276)|null|
|**2026-10-07**|**From Expected Harmfulness to Likelihood: A Probabilistic Reformulation of Jailbreaking LLM Agents**|Juanyang Xu et.al.|[2610.09973](http://arxiv.org/abs/2610.09973)|null|
|**2026-10-07**|**Understanding and Mitigating Token-Pruning-Induced Vulnerabilities in VLMs**|Shuailong Wang et.al.|[2610.09703](http://arxiv.org/abs/2610.09703)|null|
|**2026-10-06**|**Detecting Unseen Jailbreak Sources: A Multi-Source Conformal Detection Perspective**|Xunlei Qian et.al.|[2610.09167](http://arxiv.org/abs/2610.09167)|null|
|**2026-10-13**|**Secure Speculative Decoding for Large Language Models**|Yichi Zhang et.al.|[2610.08678](http://arxiv.org/abs/2610.08678)|null|
|**2026-10-05**|**Safeguarding LLMs via Model-Agnostic Latent Safety Signals from Dark Knowledge**|Wonjun Lee et.al.|[2610.07532](http://arxiv.org/abs/2610.07532)|null|
|**2026-10-05**|**Dynamic Budget Allocation for LLM Evaluation under Hard Resource Constraints**|Shai Feldman et.al.|[2610.07362](http://arxiv.org/abs/2610.07362)|null|
|**2026-10-05**|**Jailbreaking Open-Weight LLMs via Random Embedding Perturbations**|Abhinav Sudhakar Dubey et.al.|[2610.07125](http://arxiv.org/abs/2610.07125)|null|
|**2026-10-04**|**Beyond Refusal Patterns: Safe-Role Internalization for Robust and Generalizable LLM Safety Alignment**|Jinghao Pang et.al.|[2610.07023](http://arxiv.org/abs/2610.07023)|null|
|**2026-10-04**|**Which Image Property Carries the Jailbreak? A Controlled Dissection of Image-to-Text Jailbreaks**|Boyuan Chen et.al.|[2610.07009](http://arxiv.org/abs/2610.07009)|null|
|**2026-10-04**|**Where Does the Audio Jailbreak Live? A Controlled Frequency-Depth Audit of AdvWave-P on Qwen2-Audio**|Boyuan Chen et.al.|[2610.07005](http://arxiv.org/abs/2610.07005)|null|
|**2026-10-05**|**Benchmarking Jailbreak Guardrails for Embodied Agents**|Xunguang Wang et.al.|[2610.06122](http://arxiv.org/abs/2610.06122)|null|
|**2026-10-04**|**Don't Judge an LLM Only by Its Activations: Discovering Suppressed Safety Features via Counterfactual Activation Potential**|Swadesh Swain et.al.|[2610.05541](http://arxiv.org/abs/2610.05541)|null|
|**2026-10-04**|**Red-TTT: Test-Time Training for Automated Jailbreaking Large Language Models**|Tongyan Hu et.al.|[2610.05282](http://arxiv.org/abs/2610.05282)|null|
|**2026-10-04**|**Hidden Risks of Jev: An Empirical Study of Security, Privacy, and Dual Use**|Shang Wang et.al.|[2610.04985](http://arxiv.org/abs/2610.04985)|null|
|**2026-10-03**|**Reactivating Alignment: Defending LLMs from Jailbreaks via Intention-Aware Input-Output Matching**|Luoyu Chen et.al.|[2610.04470](http://arxiv.org/abs/2610.04470)|null|
|**2026-10-03**|**Target-free Latent Safety Alignment**|Luoyu Chen et.al.|[2610.04467](http://arxiv.org/abs/2610.04467)|null|
|**2026-10-02**|**Beware EviLLM: Enabling Vulnerability Injection via Large Language Models**|Zeezoo Ryu et.al.|[2610.03857](http://arxiv.org/abs/2610.03857)|null|
|**2026-10-02**|**CorrectGuard: Eyes-Off Correctness Estimation for Black-Box Security Guardrails**|Adam Faulkner et.al.|[2610.03470](http://arxiv.org/abs/2610.03470)|null|
|**2026-10-02**|**Bounded Reachability & Jailbreak Detection via Contraction-Constrained State Space Models**|Omanshu Thapliyal et.al.|[2610.02853](http://arxiv.org/abs/2610.02853)|null|
|**2026-10-02**|**MLCommons Jailbreak Benchmark v1.0**|Carsten Maple et.al.|[2610.02827](http://arxiv.org/abs/2610.02827)|null|
|**2026-10-01**|**Mitigating Private Data Leakage in LLMs with Whiteout**|Anna Yoo Jeong Ha et.al.|[2610.02418](http://arxiv.org/abs/2610.02418)|null|
|**2026-10-01**|**Prompted to Discriminate: Generalizing Malicious-Input Probes in the Wild**|Elad David et.al.|[2610.02413](http://arxiv.org/abs/2610.02413)|null|
|**2026-10-01**|**Intent-Hiding Jailbreaks: An Information-Theoretic Framework for Compositional Attacks**|Fengwei Tian et.al.|[2610.02302](http://arxiv.org/abs/2610.02302)|null|
|**2026-10-03**|**Kernelized Activation Steering**|Laziz U. Abdullaev et.al.|[2610.01062](http://arxiv.org/abs/2610.01062)|null|
|**2026-10-01**|**MOMAT: Mixture of Multiple Atlases for Low-Power Jailbreak Defense of Quantized LLMs**|Boyang Li et.al.|[2610.01058](http://arxiv.org/abs/2610.01058)|null|
|**2026-09-30**|**CodeMimicry: Exploiting Safety Generalization Lag in Large Language Models via Structured Code Completion**|Zhen Liang et.al.|[2609.39902](http://arxiv.org/abs/2609.39902)|null|
|**2026-09-30**|**SceneJail: Exploiting Video Scenario Context to Jailbreak Multimodal LLMs**|Wenyu Chen et.al.|[2609.38899](http://arxiv.org/abs/2609.38899)|null|
|**2026-10-01**|**Alignment via Training Against Probes Without Losing Monitorability**|Lena Libon et.al.|[2609.38645](http://arxiv.org/abs/2609.38645)|null|
|**2026-09-29**|**CollageAttack: Exploiting Cross-Modal Alignment Flaws in T2I Models through Spatial Text Composition**|Zhiyi Mou et.al.|[2609.38253](http://arxiv.org/abs/2609.38253)|null|
|**2026-09-29**|**Inference-Layer Security: Defending Against Adversarial Inference and Infrastructure Abuse**|Keifer Lee et.al.|[2609.38239](http://arxiv.org/abs/2609.38239)|null|
|**2026-09-23**|**The System Prompt Illusion: How Instruction Preambles Modify Computation in Language Models**|Muhammad Usama et.al.|[2609.38205](http://arxiv.org/abs/2609.38205)|null|
|**2026-09-30**|**ACTR: Aligning Thoughts and Responses for Multilingual Safety in Reasoning LLMs**|Xianhui Zhang et.al.|[2609.37054](http://arxiv.org/abs/2609.37054)|null|
|**2026-09-29**|**Controlled Decoding Attacks on Black-Box LLMs**|Jesson Wang et.al.|[2609.36956](http://arxiv.org/abs/2609.36956)|null|
|**2026-09-29**|**Does the Unsafe Gradient Survive a Conversation? On the Fragility of Gradient-Based Jailbreak Detection in Multi-Turn Dialogue**|Omar Sheta et.al.|[2609.36849](http://arxiv.org/abs/2609.36849)|null|
|**2026-09-29**|**Constitutional adapters: Inference-time interventions for misalignment and misuse**|Adam S. Lowet et.al.|[2609.36657](http://arxiv.org/abs/2609.36657)|null|
|**2026-09-29**|**Self-Evolving Defense: Continual Security Policy Learning for LLM Agents**|Minh Nhat Le et.al.|[2609.36603](http://arxiv.org/abs/2609.36603)|null|
|**2026-09-27**|**Agentic Commerce Bench: Measuring Fraud Detection for Agents That Spend Money**|Ankit Srivastava et.al.|[2609.35886](http://arxiv.org/abs/2609.35886)|null|
|**2026-09-28**|**Jailbreaks for Black-Box Uncertainty Quantification in Large Reasoning Models**|Lucas Biechy et.al.|[2609.35350](http://arxiv.org/abs/2609.35350)|null|
|**2026-09-28**|**Narrow Multimodal Fine-Tuning Can Induce Emergent Misalignment**|Shunchang Liu et.al.|[2609.35291](http://arxiv.org/abs/2609.35291)|null|
|**2026-09-28**|**Jailbreak Context Lingers: Divergent Safety Routing and Its Cross-Task Predictability in Tool Agents**|Xi Wang et.al.|[2609.34686](http://arxiv.org/abs/2609.34686)|null|
|**2026-09-27**|**SafeMol: Dual-Modality Safety Alignment for Molecular Multimodal Models**|Xinmiao Wang et.al.|[2609.33640](http://arxiv.org/abs/2609.33640)|null|
|**2026-09-26**|**LLM Alignment--Utility Asymmetry under Semantic-Preserving Transformations**|Mohan Li et.al.|[2609.32717](http://arxiv.org/abs/2609.32717)|null|
|**2026-09-26**|**AnchorRep: Defending LLMs Against Cross-Model Adversarial Transfer via Representation Repulsion**|Gal Wertheizer et.al.|[2609.32602](http://arxiv.org/abs/2609.32602)|null|
|**2026-09-26**|**Escaping Alignment: A Physical Trap Model of Best-of-N Jailbreaking**|Marco Biroli et.al.|[2609.32116](http://arxiv.org/abs/2609.32116)|null|
|**2026-09-15**|**What Drives Dialectal Jailbreaks? An Ablation of Surface Form, Cultural Framing, and Strategy Banks**|Qingyang Xu et.al.|[2609.31664](http://arxiv.org/abs/2609.31664)|null|
|**2026-09-25**|**Monitor Jailbreaking: Evading Chain-of-Thought Monitoring Without Encoded Reasoning**|Julian Schulz et.al.|[2609.31121](http://arxiv.org/abs/2609.31121)|null|
|**2026-09-25**|**TempQ-Jail: Query-Constrained Candidate Ranking for Text-to-Video Jailbreak Attacks**|Tianmeng Fang et.al.|[2609.31032](http://arxiv.org/abs/2609.31032)|null|
|**2026-09-25**|**Why Jailbreaks Succeed in Diffusion Language Models: An Energy Landscape Analysis**|Thong Bach et.al.|[2609.30841](http://arxiv.org/abs/2609.30841)|null|
|**2026-09-25**|**PrivDrift: Auditing User-Secret Leakage Under Topic Drift in Active LLM Conversations**|Luciano Maldonado et.al.|[2609.30094](http://arxiv.org/abs/2609.30094)|null|
|**2026-09-24**|**Prefilling the Reasoning Channel: Output-Prefix Attacks on Reasoning LLMs**|Lukáš Brůna et.al.|[2609.29775](http://arxiv.org/abs/2609.29775)|null|
|**2026-09-24**|**Just Ask Jev: Reinforcement Learning for Calibrated Decisions as a Zero-Shot Detector of AI Alignment Failures**|Ruoqi Guo et.al.|[2609.29429](http://arxiv.org/abs/2609.29429)|null|
|**2026-09-24**|**AEGIS: Audio Endogenous Guarding via Internal Signals Against Large Audio-Language Model Jailbreaks**|Yu-Ling Liao et.al.|[2609.29287](http://arxiv.org/abs/2609.29287)|null|
|**2026-09-23**|**Psychoacoustically Aligned Latent Smoothing for Adversarial Robustness of Full-Duplex Speech-to-Speech Dialogue Models**|Kian Shamsaie et.al.|[2609.27378](http://arxiv.org/abs/2609.27378)|null|
|**2026-09-21**|**Decoding Guardrails: XAI-Guided Perturbation Analysis of Prompt Injection Detection**|Fernando Outeda et.al.|[2609.24801](http://arxiv.org/abs/2609.24801)|null|
|**2026-09-20**|**On the Efficiency-Safety Dilemma in Large Reasoning Models**|Yifei Yang et.al.|[2609.23587](http://arxiv.org/abs/2609.23587)|null|
|**2026-09-18**|**CASCADE Against Jailbreaks: Combination Across Stages with Controlled Attack-Defense Evaluation**|Jiale Luo et.al.|[2609.21793](http://arxiv.org/abs/2609.21793)|null|
|**2026-09-18**|**HE-Guardrail: A Homomorphic Guardrail Against Jailbreak Attacks for Encrypted Large Language Model Inference**|Byeongseo Min et.al.|[2609.21484](http://arxiv.org/abs/2609.21484)|null|
|**2026-09-18**|**Hiding in Plain Sight: A Diffusion-based Mitigation of Geolocation Privacy Leakage in Vision-Language Models**|Yining Wang et.al.|[2609.21363](http://arxiv.org/abs/2609.21363)|null|
|**2026-09-16**|**Beyond Routine Compliance: Cunning Data Cultivates Safety Vigilance in Large Language Models**|Youjia Wang et.al.|[2609.18515](http://arxiv.org/abs/2609.18515)|null|
|**2026-09-15**|**Can We Stop The Ads? Taxonomy and Characterization of Smartphone Splash Ads and Existing Countermeasures**|Shuhao Zhang et.al.|[2609.17316](http://arxiv.org/abs/2609.17316)|null|
|**2026-09-14**|**Divide, Consult, Conquer: Capability Laundering Through Aligned LLMs**|Mark Russinovich et.al.|[2609.15383](http://arxiv.org/abs/2609.15383)|null|
|**2026-09-13**|**Another Blueprint In The Wall: How to Ask Frontier AI Like a Kid?**|Afshin Khadangi et.al.|[2609.14803](http://arxiv.org/abs/2609.14803)|null|
|**2026-09-13**|**SPARK: Representation-Level KV Memory Alignment for Safer Vision-Language Models**|Mohd Azfar et.al.|[2609.14258](http://arxiv.org/abs/2609.14258)|null|
|**2026-09-11**|**How User-AI Mistreatment Occurs and Matters in Conversational Systems?**|Fanqi Zeng et.al.|[2609.13579](http://arxiv.org/abs/2609.13579)|null|
|**2026-09-11**|**Harmfulness Propagation Dynamics: Layer-wise Trajectories of Adversarial Intent in Large Language Models**|Noor Islam S. Mohammad et.al.|[2609.13534](http://arxiv.org/abs/2609.13534)|null|
|**2026-09-11**|**SoK: Rethinking Jailbreaking in the Era of Agentic AI: Attacks, Defenses, and Practical Consideration**|Md Jueal Mia et.al.|[2609.12413](http://arxiv.org/abs/2609.12413)|null|
|**2026-09-08**|**Understanding In-Context Multimodal Jailbreaks via Posterior Reweighting**|Xu Zhang et.al.|[2609.10613](http://arxiv.org/abs/2609.10613)|null|
|**2026-09-07**|**An Empirical Measurement of Jailbreaking Evaluators**|Yujie Mu et.al.|[2609.10594](http://arxiv.org/abs/2609.10594)|null|
|**2026-09-09**|**CS-Guard: Benchmarking LLM Guardrails for Code Generation Security**|Jinyang Li et.al.|[2609.09798](http://arxiv.org/abs/2609.09798)|null|
|**2026-09-09**|**Arbitrary Cipher Attacks Against Large Language Models Do Not Require Fine-Tuning**|Thomas Rivasseau et.al.|[2609.09553](http://arxiv.org/abs/2609.09553)|null|
|**2026-09-28**|**DuplexJail: Spoken Interruption Attacks on Full-Duplex Speech Models**|Jaechul Roh et.al.|[2609.09420](http://arxiv.org/abs/2609.09420)|null|
|**2026-09-08**|**Compositional Multilingual and Behavioral Attribute Steering**|Hyun Gu Kang et.al.|[2609.08410](http://arxiv.org/abs/2609.08410)|null|
|**2026-09-08**|**Structural Jailbreaks Generalize but Do Not Compound: A cross-provider and multilingual study of Involuntary In-Context Learning**|Tejasvi C. Addagada et.al.|[2609.08373](http://arxiv.org/abs/2609.08373)|null|
|**2026-09-08**|**Style Over Substance: Content-Invariant Wrappers Flip LLM Safety-Judge Verdicts**|Yongxi Zhou et.al.|[2609.08236](http://arxiv.org/abs/2609.08236)|null|
|**2026-09-08**|**Does Deeper Reasoning Compromise Alignment? Revealing and Mitigating of Alignment Collapse in Large Reasoning Models**|Yu-Hang Wu et.al.|[2609.08186](http://arxiv.org/abs/2609.08186)|null|
|**2026-09-07**|**The Price of Consistency: Exploiting Visual Anchors for Multimodal Jailbreaking in Video Generation**|Peng Li et.al.|[2609.07216](http://arxiv.org/abs/2609.07216)|null|
|**2026-09-25**|**The Geometry of Refusal: Why Post-Hoc Safety Is Fragile and Pretraining-Time Safety Persists**|Srikanth Malla et.al.|[2609.06934](http://arxiv.org/abs/2609.06934)|null|
|**2026-09-06**|**SRD-GUARD: A Defense Framework of LLMs via Semantic Rewriting and Joint Multi-Model Scoring for Latent Intent Exposure**|Qi Wang et.al.|[2609.06540](http://arxiv.org/abs/2609.06540)|null|
|**2026-09-05**|**Agentic Pressure: The Endogenous Entropy of Reliable Autonomy**|Hengle Jiang et.al.|[2609.05995](http://arxiv.org/abs/2609.05995)|null|
|**2026-09-05**|**SAFEGuard: Detect Optimization-Based Jailbreak Attacks Through Harmful Semantic Analysis and Fluency Measurement**|Quoc Viet Vo et.al.|[2609.05850](http://arxiv.org/abs/2609.05850)|null|
|**2026-09-05**|**Bait-and-Recover: Poisoning Internal Refusal Signals to Defend LLMs against White-Box Editing Jailbreaks**|Tian Gao et.al.|[2609.05794](http://arxiv.org/abs/2609.05794)|null|
|**2026-09-01**|**DIVA: Exploiting Cross-Step Conditional Propagation for Visual Jailbreaks in Discrete Diffusion Vision-Language Models**|Guorui Song et.al.|[2609.05525](http://arxiv.org/abs/2609.05525)|null|
|**2026-09-04**|**TIER: Threat Implicitness Benchmark for Evaluating LLM Safety Behaviors**|Thu-Hien Trinh-Thi et.al.|[2609.05117](http://arxiv.org/abs/2609.05117)|null|
|**2026-09-04**|**Locating and Steering Refusal Beyond Attention**|Preethi Carmel Bosco et.al.|[2609.04721](http://arxiv.org/abs/2609.04721)|null|
|**2026-09-04**|**IndicSafeEval: Safety Robustness of Large Language Models under Multilingual Persuasive Jailbreak Attacks**|Saikat Mondal et.al.|[2609.03781](http://arxiv.org/abs/2609.03781)|null|
|**2026-09-03**|**AlcaTRAz - Anchored Tree-Rule Defense Against Jailbreaks**|Jakub Reš et.al.|[2609.03693](http://arxiv.org/abs/2609.03693)|null|
|**2026-09-03**|**Trust Me, I'm Your Developer: Self-Issued Authentication in Large Language Models**|Syed Ghazanfar Abbas et.al.|[2609.03247](http://arxiv.org/abs/2609.03247)|null|
|**2026-09-02**|**Before the Script, Set the Stage: How Worldview Simulation Amplifies Psychologically Grounded Persuasion in Multi-Turn Jailbreaking**|Siyu Chen et.al.|[2609.02414](http://arxiv.org/abs/2609.02414)|null|
|**2026-09-02**|**SEAL: Reinforcing Global Safety in Mixture-of-Experts through Shared Expert ALignment**|Qingyu Meng et.al.|[2609.02293](http://arxiv.org/abs/2609.02293)|null|
|**2026-09-02**|**Breadth Beats Depth: Improving GCG-Based Jailbreak Optimization with Breadth-Oriented Suffix Search**|Shiliang Xiao et.al.|[2609.02172](http://arxiv.org/abs/2609.02172)|null|
|**2026-08-31**|**Context Inference Attacks Without Jailbreaks**|Prince Jha et.al.|[2609.01663](http://arxiv.org/abs/2609.01663)|null|
|**2026-09-02**|**Jailbreaking Text-to-Image Models Through Cracks: Navigating Heterogeneous Safety Filters via Multi-Agent Debate**|Kaiyan Wen et.al.|[2609.01168](http://arxiv.org/abs/2609.01168)|null|
|**2026-09-01**|**HiveTraceGuard-Pro: A Compact Generative Guardrail for Prompt Injection, Jailbreaks, and Adversarial Obfuscation**|Nikita Oblakov et.al.|[2609.01046](http://arxiv.org/abs/2609.01046)|null|
|**2026-08-31**|**Validity-Aware Jailbreak Evaluation for Large Language Models**|Qilong Wu et.al.|[2609.00498](http://arxiv.org/abs/2609.00498)|null|
|**2026-08-31**|**Do VLMs Share Safety Neurons Across Modalities?**|Jiaxuan Li et.al.|[2608.30750](http://arxiv.org/abs/2608.30750)|null|
|**2026-08-31**|**The Fragility of Jailbreak Robustness Across Operational States**|Yuna Park et.al.|[2608.30748](http://arxiv.org/abs/2608.30748)|null|
|**2026-08-31**|**The Safety Relay in Roleplay Jailbreaks: A Component-Resolved Causal Analysis of Harm Recognition and Refusal**|Md Mokarram Chowdhury et.al.|[2608.30585](http://arxiv.org/abs/2608.30585)|null|
|**2026-09-01**|**TACS: Trajectory-Aware Candidate Selection for LLM Jailbreak Suffix Optimization**|Shiliang Xiao et.al.|[2608.29564](http://arxiv.org/abs/2608.29564)|null|
|**2026-09-02**|**Automated Researchers Can Mitigate Well-characterized Alignment Failures**|Chen Yueh-Han et.al.|[2608.28945](http://arxiv.org/abs/2608.28945)|null|
|**2026-08-27**|**Nemotron 3.5 Content Safety Moderator: A Compact Multimodal, Multilingual, and Reasoning Enabled Content Safety Moderator**|Varun Singh et.al.|[2608.27548](http://arxiv.org/abs/2608.27548)|null|
|**2026-09-03**|**Fully Unleashing the Multimodal Attacker: Meta-Adaptive Jailbreaking of Vision-Language Models**|Benlei Cui et.al.|[2608.27531](http://arxiv.org/abs/2608.27531)|null|
|**2026-08-27**|**Circuit Discovery Helps Detect LLM Jailbreaking: A Mechanistic Interpretability Study**|Paria Mehrbod et.al.|[2608.27504](http://arxiv.org/abs/2608.27504)|null|
|**2026-09-06**|**RedEvoAgent: Automatic Red-Teaming Agent with Experience-Driven Skill Evolution**|Junjie Zhang et.al.|[2608.27439](http://arxiv.org/abs/2608.27439)|null|
|**2026-08-28**|**TempJail: Temporal Jailbreak Attacks against Image-to-Video Generation Models**|Qi Lu et.al.|[2608.26971](http://arxiv.org/abs/2608.26971)|null|
|**2026-08-27**|**A Single Suffix to Break Them All: Basin-Aware Jailbreaks for Merged Model Families**|Yu Zhe et.al.|[2608.26506](http://arxiv.org/abs/2608.26506)|null|
|**2026-08-26**|**NeuronFuzz: Safety Neuron Guided Fuzzing for LLM Safety Evaluation**|Zhiyuan Xu et.al.|[2608.26222](http://arxiv.org/abs/2608.26222)|null|
|**2026-08-26**|**A Self-Evolving Multi-Agent Framework Defense against LLM Jailbreak Attacks**|Tongyan Hu et.al.|[2608.26008](http://arxiv.org/abs/2608.26008)|null|
|**2026-08-26**|**SkillShield: Prompt-Space Security Skills for LLM Coding Agents**|Xiaodong Wu et.al.|[2608.25817](http://arxiv.org/abs/2608.25817)|null|
|**2026-08-26**|**MMJailBench: A Factorized Benchmark for Disentangling Multimodal Jailbreak Vulnerabilities**|Tianshi Wang et.al.|[2608.25490](http://arxiv.org/abs/2608.25490)|null|
|**2026-09-03**|**Refusal geometry reflects refusal training: diverse refusal prefixes can raise stable rank and weaken refusal vector ablation attacks**|Andrey Labunets et.al.|[2608.25390](http://arxiv.org/abs/2608.25390)|null|
|**2026-08-25**|**NeuronGuard: Robust LLM Safety Alignment via Ablation-Aware Safety Signal Redistribution**|Anjun Gao et.al.|[2608.23959](http://arxiv.org/abs/2608.23959)|null|
|**2026-08-24**|**Towards Automated Cyber Threat Intelligence Elicitation in Underground Forums**|Lorenzo Bossi et.al.|[2608.23185](http://arxiv.org/abs/2608.23185)|null|
|**2026-08-24**|**PsychJail: Exploring Psychological Jailbreaks via Multi-Turn Persuasion of LLM Policies**|Zeyu Feng et.al.|[2608.23028](http://arxiv.org/abs/2608.23028)|null|
|**2026-08-23**|**Text-Anchored Semantic Perturbations for Transferable Jailbreak Attacks on Multimodal Large Language Models**|Wenyun Li et.al.|[2608.22312](http://arxiv.org/abs/2608.22312)|null|
|**2026-08-22**|**Breaking the Assumptions: Auditing Input-Side Jailbreak Defenses Against Semantic Attacks**|Aaditya Pratap et.al.|[2608.21895](http://arxiv.org/abs/2608.21895)|null|
|**2026-08-22**|**GuardPaint:SpeculativeSafetyDecodingforText-to-ImageGeneration**|Shreyash Dhoot et.al.|[2608.21869](http://arxiv.org/abs/2608.21869)|null|
|**2026-08-22**|**No One Model Catches Every Harm: Benchmarking Content Moderation Across Safety Scenarios**|Afshin Orojlooyjadid et.al.|[2608.21775](http://arxiv.org/abs/2608.21775)|null|
|**2026-08-21**|**ReFrame: Evidence-Guided Test-Time Safety Alignment in Multimodal Large Language Models**|Wenzheng Jiang et.al.|[2608.21100](http://arxiv.org/abs/2608.21100)|null|
|**2026-08-21**|**Certified Multi-Turn Robustness for LLM Safety via Compositional Bounds and Safety Persistence**|Yang Liu et.al.|[2608.20820](http://arxiv.org/abs/2608.20820)|null|
|**2026-08-20**|**TempJail: Temporal Jailbreak Attack against Large Vision-Language Models via Subtitle Scheduling**|Ling Zhou et.al.|[2608.19737](http://arxiv.org/abs/2608.19737)|null|
|**2026-08-18**|**Reflex-Guard: A Low-Latency Guardrail for LLM Prompt Safety Using Dense Semantic Embeddings**|Istiaque Ahmed et.al.|[2608.17556](http://arxiv.org/abs/2608.17556)|null|
|**2026-08-18**|**Fair ASR: Re-Evaluating Black-Box Jailbreaks under Shared Target-Call Budgets**|Zhida He et.al.|[2608.17360](http://arxiv.org/abs/2608.17360)|null|
|**2026-08-18**|**COMIC: Reference-Aware Safety Gating for Multimodal Large Language Models**|Md Abdullahil Oaphy et.al.|[2608.17234](http://arxiv.org/abs/2608.17234)|null|
|**2026-08-17**|**Fool's Gold: Defensive Deception Against Safety-Removal Attacks on Open-Weight Models**|Mark Russinovich et.al.|[2608.17202](http://arxiv.org/abs/2608.17202)|null|
|**2026-08-17**|**Security of Foundation-Model-Powered Embodied Agents: Attack Surfaces, Attacks, Defenses, and Evaluation**|Jiawei Liu et.al.|[2608.16843](http://arxiv.org/abs/2608.16843)|null|
|**2026-08-16**|**TRACE: Trajectory Aware Reasoning for Multi-Turn Adversarial Conversation Evaluation**|Md Messal Monem Miah et.al.|[2608.15594](http://arxiv.org/abs/2608.15594)|null|
|**2026-08-14**|**Tripwire: Triggering Aligned Refusal via Statistically Certified Safety Neurons**|Wei Zhao et.al.|[2608.14392](http://arxiv.org/abs/2608.14392)|null|
|**2026-08-13**|**Language-Specific Gaps in AI Safety Training Datasets**|Chialuka Prisca-Mary Onuoha et.al.|[2608.13695](http://arxiv.org/abs/2608.13695)|null|
|**2026-08-13**|**Synthetic Persona Pretraining: Alignment from Token Zero**|Julian Minder et.al.|[2608.13482](http://arxiv.org/abs/2608.13482)|null|
|**2026-08-13**|**HiRoute: Hierarchical Routed Prompt Tuning for Safety Alignment of Large Language Models**|Fangzhou Chen et.al.|[2608.12821](http://arxiv.org/abs/2608.12821)|null|
|**2026-08-12**|**Understanding Content Moderation in Large Language Models through Restricted Books: From Refusal to Warning**|Xucheng Yu et.al.|[2608.11806](http://arxiv.org/abs/2608.11806)|null|
|**2026-08-11**|**Data Attribution of Emergent Misalignment with Persona Features**|Clemens Vetter et.al.|[2608.11025](http://arxiv.org/abs/2608.11025)|null|
|**2026-08-11**|**SafeCA: Safe Cross-Attention Localization and Regulation for Text-to-Video Jailbreak Defense**|Siyuan Liang et.al.|[2608.10933](http://arxiv.org/abs/2608.10933)|null|
|**2026-08-11**|**ProbGuard: Calibrated Safety Risk Estimation from LLM Output Distributions**|Xinzhe Huang et.al.|[2608.10621](http://arxiv.org/abs/2608.10621)|null|
|**2026-08-11**|**Measuring Semantic Abstractness of SAE Features via Nonlocality**|Chuqiao Lin et.al.|[2608.10537](http://arxiv.org/abs/2608.10537)|null|
|**2026-08-11**|**On Understanding, Identifying, and Mitigating Vulnerabilities in Agentic Large Language Models**|Md Jafrin Hossain et.al.|[2608.10530](http://arxiv.org/abs/2608.10530)|null|
|**2026-08-11**|**SafeCap: Improving LVLM Safety with Image Captioning Reinforcement Learning**|Caoyuan Ma et.al.|[2608.10513](http://arxiv.org/abs/2608.10513)|null|
|**2026-08-10**|**Stealing Reasoning Traces from Proprietary LLM APIs**|Alexander Panfilov et.al.|[2608.09867](http://arxiv.org/abs/2608.09867)|null|
|**2026-08-10**|**Measuring the Wrong Thing: Internal Harmfulness Scores Anti-Rank Successful Jailbreaks**|Mingyu Luo et.al.|[2608.09624](http://arxiv.org/abs/2608.09624)|null|
|**2026-08-10**|**Dual-Adversarial Safety Alignment: Cultivating Intrinsic Threat Comprehension in LRMs**|Hongli Shen et.al.|[2608.09542](http://arxiv.org/abs/2608.09542)|null|
|**2026-08-09**|**When Skills Meet Safety: Benchmarking and Characterizing the Adaptive Jailbreak Robustness of Skill-Merged LLMs**|Yu Ma et.al.|[2608.08542](http://arxiv.org/abs/2608.08542)|null|
|**2026-08-09**|**Yesterday's Shield, Today's Spear: A Self-Evolving Safety Guardrail in Production**|Cong Ming et.al.|[2608.08471](http://arxiv.org/abs/2608.08471)|null|
|**2026-08-08**|**Capability-Routed Guard: Defending Large Reasoning Models Against Reasoning-Centric Jailbreaks**|Yiyong Liu et.al.|[2608.07892](http://arxiv.org/abs/2608.07892)|null|
|**2026-08-07**|**The Anatomy of a Prompt Injection: A Component Model for Structured Analysis**|Jeremy McHugh et.al.|[2608.07808](http://arxiv.org/abs/2608.07808)|null|
|**2026-07-27**|**Evolving Safety Landscape of Multi-modal Large Language Models: A Survey of Emerging Threats and Safeguards**|Xi Li et.al.|[2608.07535](http://arxiv.org/abs/2608.07535)|null|
|**2026-08-07**|**Diffusion LLMs as Targets and Adversaries: Mechanistic Safety Exploits**|Elena Dumitrescu et.al.|[2608.07430](http://arxiv.org/abs/2608.07430)|null|
|**2026-08-11**|**ECHO: A Locally-Deployable Agentic Health Assistant with Temporal Memory, Safety Guardrails, and Speech Assessment**|Abdulkadir Külçe et.al.|[2608.06110](http://arxiv.org/abs/2608.06110)|null|
|**2026-08-05**|**Mood Matters: How Syntactic Sensitivity Undermines Safety Alignment**|Alina Klerings et.al.|[2608.05409](http://arxiv.org/abs/2608.05409)|null|
|**2026-08-03**|**A Multimodal Automatic Redteaming Evaluation based on Atomic Jailbreak Strategy Decoupling and Combination**|Shiji Zhao et.al.|[2608.04034](http://arxiv.org/abs/2608.04034)|null|
|**2026-08-04**|**ICO: Enhancing Semantic-Shift Jailbreaks via Iterative Context Optimization**|Hujian Zhu et.al.|[2608.03210](http://arxiv.org/abs/2608.03210)|null|
|**2026-08-05**|**AI Security Leaderboard: Methodology, Results and Minimal Standard**|Jasper Timm et.al.|[2608.03070](http://arxiv.org/abs/2608.03070)|null|
|**2026-08-03**|**Safety in Batches? Understanding and Mitigating Safety Failures in Batch Prompting**|Kihyun Kim et.al.|[2608.02681](http://arxiv.org/abs/2608.02681)|null|
|**2026-08-02**|**Moving the Safety Barrier: Dynamic Routing Adaptive Alignment Against White-Box Attacks**|Shangze Li et.al.|[2608.02674](http://arxiv.org/abs/2608.02674)|null|
|**2026-08-02**|**No Single Neuron of Failure: Distributed Safety Alignment Against White-Box Attacks**|Simiao Xie et.al.|[2608.01414](http://arxiv.org/abs/2608.01414)|null|
|**2026-08-02**|**The Boy Who Cried Wolf: Adversarial Misclassification of Safe Inputs as Unsafe in Multimodal Guardrails**|Shuo Shi et.al.|[2608.01373](http://arxiv.org/abs/2608.01373)|null|
|**2026-08-02**|**SoK: Intent-Oriented Systematization of Multi-Turn LLM Jailbreaks**|Siyuan Li et.al.|[2608.01117](http://arxiv.org/abs/2608.01117)|null|
|**2026-08-09**|**Decoy Images Amplify Caption-Mediated Defenses Against Encoded Jailbreaks**|Haoyu Zhang et.al.|[2608.01043](http://arxiv.org/abs/2608.01043)|null|
|**2026-08-02**|**Mind the Gap: Zero-Query Jailbreaks via Filter-Generator Discrepancy in Text-to-Image Systems**|Wanguang Li et.al.|[2608.00973](http://arxiv.org/abs/2608.00973)|null|
|**2026-07-30**|**Safety, or Just Capability? A Validity Audit of Agent-Safety Benchmarks**|Youting Wang et.al.|[2607.28685](http://arxiv.org/abs/2607.28685)|null|
|**2026-08-23**|**A Cross-Architecture Audit of Direction-Based Inference-Time Defences in Vision-Language Models**|Xiangyu Yin et.al.|[2607.27910](http://arxiv.org/abs/2607.27910)|null|
|**2026-07-29**|**RoguePrompt: Dual-Layer Encoding for Self-Reconstruction to Circumvent LLM Moderation**|Benyamin Tafreshian et.al.|[2607.27373](http://arxiv.org/abs/2607.27373)|null|
|**2026-07-26**|**Asymmetric Collapse in Model Merging: When Refusal Over- writes Recognition**|Aarnav Choudhary et.al.|[2607.27240](http://arxiv.org/abs/2607.27240)|null|
|**2026-07-29**|**On-Policy Distillation for LLM Safety: A Routing Approach to Template-Robust Realignment**|Yongjian Guo et.al.|[2607.27081](http://arxiv.org/abs/2607.27081)|null|
|**2026-07-29**|**ToxScreen: Detecting Whether an LLM Has Been Poisoned**|Anthony Hughes et.al.|[2607.26849](http://arxiv.org/abs/2607.26849)|null|
|**2026-07-29**|**Borrowed Strength: Best-of-N Search over a Code EncodingBreaks Self-Check Jailbreak Defenses**|Haoyu Zhang et.al.|[2607.26639](http://arxiv.org/abs/2607.26639)|null|
|**2026-08-09**|**Attack Ensembles Expose a Safety-Utility Trade-off in Black-Box Guard Defenses Against Encoded VLM Jailbreaks**|Haoyu Zhang et.al.|[2607.26574](http://arxiv.org/abs/2607.26574)|null|
|**2026-07-29**|**Prosody-driven Jailbreaks in Audio LLMs: A Controlled Study and Mechanistic Analysis**|Jiachen Qian et.al.|[2607.26541](http://arxiv.org/abs/2607.26541)|null|
|**2026-07-28**|**Inspect India Evals: An Open Benchmarking Framework for Evaluating Large Language Models in the Indian Linguistic and Cultural Context**|Abhishek Kumar Singh et.al.|[2607.25375](http://arxiv.org/abs/2607.25375)|null|
|**2026-07-29**|**SafeFlow: Semantic Information-Flow Control for Blocking Malicious Propagation in Multi-Agent Systems**|Haowen Dai et.al.|[2607.25255](http://arxiv.org/abs/2607.25255)|null|
|**2026-07-27**|**TYPO: Instruction-Dense Visual Jailbreaks against Commercial Closed-Source Image-Generation Models**|Meng Xie et.al.|[2607.24897](http://arxiv.org/abs/2607.24897)|null|
|**2026-07-27**|**When LLM Defenses Backfire: Characterizing Safety, Performance, and Cost Trade-offs**|Tong Zhang et.al.|[2607.24392](http://arxiv.org/abs/2607.24392)|null|
|**2026-08-13**|**Do LLMs Know Their Vulnerable Scenarios?**|Ziheng Peng et.al.|[2607.23496](http://arxiv.org/abs/2607.23496)|null|
|**2026-07-21**|**Visual Token Compression Enhances Robustness of MLLMs**|Shishen Gu et.al.|[2607.22716](http://arxiv.org/abs/2607.22716)|null|
|**2026-07-24**|**SIREN (Luring LLMs onto the Rocks): PAIR-Driven Preference Manipulation in Web-RAG Recommenders**|Evan Caville et.al.|[2607.21951](http://arxiv.org/abs/2607.21951)|null|
|**2026-07-22**|**Geometric Configurations of Perturbed Jailbreak Prompts**|Lynn Delcon et.al.|[2607.20581](http://arxiv.org/abs/2607.20581)|null|
|**2026-07-22**|**DARWIN: Evolving Jailbreak Adversary and Guardrail for LLM Safety Evaluation and Protection**|Weiwei Qi et.al.|[2607.19829](http://arxiv.org/abs/2607.19829)|null|
|**2026-07-20**|**JailMeter: An Evidence-Based Evaluation Framework for Jailbreak Attacks on Large Language Models**|Qingjia Huang et.al.|[2607.19424](http://arxiv.org/abs/2607.19424)|null|
|**2026-07-21**|**Data Leakage Prevention in Agentic Applications via Preemptive Hardening**|Akansha Shukla et.al.|[2607.18847](http://arxiv.org/abs/2607.18847)|null|
|**2026-08-06**|**An Early Warning of Emerging Biosecurity Risks in Frontier LLMs**|Zhida He et.al.|[2607.18056](http://arxiv.org/abs/2607.18056)|null|
|**2026-07-22**|**Stress Testing Concept Erasure with Large Language Model Agents**|Yuyang Xue et.al.|[2607.17890](http://arxiv.org/abs/2607.17890)|null|
|**2026-07-20**|**Dynamic Defense Profiling Enables Cognitive Jailbreak of Text-to-Image Models**|Dongdong Yang et.al.|[2607.17779](http://arxiv.org/abs/2607.17779)|null|
|**2026-07-19**|**Between Safe Boundaries: Exploiting Temporal Consistency for Jailbreaking Text-To-Video Generation Models**|Xingkai Peng et.al.|[2607.17279](http://arxiv.org/abs/2607.17279)|null|
|**2026-07-19**|**How Jailbreak Attacks Inform Safety Alignment: A Defender-Centric, Shapley-Based Evaluation of Jailbreak Contributions**|Yukai Zhou et.al.|[2607.17152](http://arxiv.org/abs/2607.17152)|null|
|**2026-06-23**|**LLM Unlearning for Cyber Defense: A Survey on Methods, Challenges, and Emerging Threats**|Ruppikha Sree Shankar et.al.|[2607.16227](http://arxiv.org/abs/2607.16227)|null|
|**2026-07-17**|**Refusal is Not Safety! Benchmarking Latent Safety Risks of LLM-Driven Content Humorization**|Yu Cui et.al.|[2607.15977](http://arxiv.org/abs/2607.15977)|null|
|**2026-06-18**|**Hidden in Thought: Transferable Chain-of-Thought Artifacts Induce Harmful Behavior**|Ali khalil et.al.|[2607.15286](http://arxiv.org/abs/2607.15286)|null|
|**2026-07-15**|**When Is Delegated Play Truthful? Within-Range Regret and the Trilemma of Aligned Delegation**|Taksch Dube et.al.|[2607.14357](http://arxiv.org/abs/2607.14357)|null|
|**2026-07-15**|**Inference-Time Concept Suppression and Video-Centric Evaluation for Text-to-Video Models**|Wenxuan Chen et.al.|[2607.14194](http://arxiv.org/abs/2607.14194)|null|
|**2026-07-14**|**Breaking Refusal in the First Half: A Mechanistic Study of the Prefill Jailbreak**|Alex Kwon et.al.|[2607.14147](http://arxiv.org/abs/2607.14147)|null|
|**2026-07-13**|**Securing LLMs in the Wild: Privacy and Security Challenges at the Edge**|Ren-Yi Huang et.al.|[2607.13088](http://arxiv.org/abs/2607.13088)|null|
|**2026-06-12**|**Safeguard-Conditioned Uplift: Measuring Utility-Risk Frontiers for Dual-Use Biology Assistants**|Dipesh Tharu Mahato et.al.|[2607.13039](http://arxiv.org/abs/2607.13039)|null|
|**2026-07-14**|**Silent Alarm: A J-Space Protocol for Comparing Danger Recognition Across Models and Quantization Levels**|Roman Prosvirnin et.al.|[2607.12792](http://arxiv.org/abs/2607.12792)|null|
|**2026-07-13**|**MJ: Multi-turn LLM Jailbreaking via Decomposed Credit Assignment**|Junyoung Park et.al.|[2607.11070](http://arxiv.org/abs/2607.11070)|null|
|**2026-07-11**|**Minionese: Comprehensive Benchmark and Mechanistic Study of Multilingual LLM Safety**|Chigozirim Ifebi et.al.|[2607.10112](http://arxiv.org/abs/2607.10112)|null|
|**2026-07-09**|**Optimizing Against Safety Representations: Activation-Guided Adversarial Suffixes and the Geometry of Refusal**|Ege Çakar et.al.|[2607.08883](http://arxiv.org/abs/2607.08883)|null|
|**2026-07-09**|**Persuasion Attacks Can Decrease Effectiveness of CoT Monitoring**|Jennifer Za et.al.|[2607.08066](http://arxiv.org/abs/2607.08066)|null|
|**2026-07-08**|**Efficient Safety Alignment of Language Models via Latent Personality Traits**|Mohamed Amine Merzouk et.al.|[2607.07918](http://arxiv.org/abs/2607.07918)|null|
|**2026-07-08**|**Mechanistic Interpretability of LLM Jailbreaks via Internal Attribution Graphs**|Anupam Wagle et.al.|[2607.07903](http://arxiv.org/abs/2607.07903)|null|
|**2026-07-08**|**Open Models, Open Risks: Measuring Unsafe Generation in Text-to-Image Models In the Wild**|Peilin Han et.al.|[2607.07827](http://arxiv.org/abs/2607.07827)|null|
|**2026-07-08**|**Breaking Database Lock-in: Agentic Regeneration of High Performance Storage Readers for Database Bypass**|Victor Giannakouris et.al.|[2607.07696](http://arxiv.org/abs/2607.07696)|null|
|**2026-07-08**|**Online Data Selection Is Implicit Alignment**|Aoxiong Zeng et.al.|[2607.07023](http://arxiv.org/abs/2607.07023)|null|
|**2026-07-07**|**AEGIS: A Mechanism-Guided Defense against Visual Synonym Jailbreaks in Text-to-Image Models**|Yuanmin Huang et.al.|[2607.06120](http://arxiv.org/abs/2607.06120)|null|
|**2026-07-09**|**Refused in Chat, Written in Code: Workflow-Level Jailbreak Construction in IDE Coding Agents**|Abhishek Kumar et.al.|[2607.03968](http://arxiv.org/abs/2607.03968)|null|
|**2026-07-03**|**Overloading Large Vision-Language Models for Jailbreaking**|Haoyu Zhang et.al.|[2607.02961](http://arxiv.org/abs/2607.02961)|null|
|**2026-07-01**|**Cognitive Firewall: A Proactive, Zero-Trust, Multi-Gate Framework for LLM Safety**|Michele Guida et.al.|[2607.01277](http://arxiv.org/abs/2607.01277)|null|
|**2026-07-08**|**HARC: Coupling Harmfulness and Refusal Directions for Robust Safety Alignment**|Shei Pern Chua et.al.|[2607.00572](http://arxiv.org/abs/2607.00572)|null|
|**2026-07-01**|**Beyond the Prompt: Jailbreaking Function-Calling LLMs via Simulated Moderation Traces**|Junlong Liu et.al.|[2607.00481](http://arxiv.org/abs/2607.00481)|null|
|**2026-07-05**|**Harnessing Textual Refusal Directions for Multimodal Safety**|Moreno D'Incà et.al.|[2606.31876](http://arxiv.org/abs/2606.31876)|null|
|**2026-07-23**|**CHERRY: Compressed Hierarchical Experts with Recurrent Representational Yield**|Dohyeon Kwon et.al.|[2606.31796](http://arxiv.org/abs/2606.31796)|null|
|**2026-06-30**|**Securing the AI Agent: A Unified Framework for Multi-Layer Agent Red Teaming**|Yong Yang et.al.|[2606.31227](http://arxiv.org/abs/2606.31227)|null|
|**2026-07-21**|**EvalSafetyGap: A Hybrid Survey and Conceptual Framework for LLM Evaluation-Safety Failures**|Buğra Alperen Uluırmak et.al.|[2606.30219](http://arxiv.org/abs/2606.30219)|null|
|**2026-06-28**|**Resolution Thresholds in VLM Detection of Harmful ASCII Art Across Construction Modes and Languages**|Yikai Hua et.al.|[2606.29649](http://arxiv.org/abs/2606.29649)|null|
|**2026-06-28**|**SCARCE: Scalable Cascade Analysis for Rare-event Characterisation via Embeddings**|Yingjie Wang et.al.|[2606.29623](http://arxiv.org/abs/2606.29623)|null|
|**2026-06-27**|**Bad company corrupts good morals: Understanding and Measuring Narrative-Induced Moral Reasoning Degradation in LLMs**|Wanying Yu et.al.|[2606.28981](http://arxiv.org/abs/2606.28981)|null|
|**2026-06-29**|**Robust Harmful Features Under Jailbreak Attacks: Mechanistic Evidence from Attention Head Specialization in Large Language Models**|Yanchen Yin et.al.|[2606.28153](http://arxiv.org/abs/2606.28153)|null|
|**2026-06-26**|**Low-Agreeableness Persona Conditioning for Safe LLM Fine-Tuning**|Austin MY Cheung et.al.|[2606.27709](http://arxiv.org/abs/2606.27709)|null|
|**2026-06-25**|**Jailbreaking for the Average Jane: Choosing Optimal Jailbreaks via Bandit Algorithms for Automatically Enhanced Queries**|Prarabdh Shukla et.al.|[2606.26936](http://arxiv.org/abs/2606.26936)|null|
|**2026-06-25**|**Adversarial Diffusion Across Modalities: A Fusion Survey of Attacks, Defenses, and Evaluation for Text, Vision, and Vision-Language Models**|Abrar Alotaibi et.al.|[2606.26566](http://arxiv.org/abs/2606.26566)|null|
|**2026-06-24**|**At the Edge of Understanding: Sparse Autoencoders Trace The Limits of Transformer Generalization**|Praneet Suresh et.al.|[2606.26396](http://arxiv.org/abs/2606.26396)|null|
|**2026-06-24**|**Verifying Intent and Harm: A Unified Defense Against LLM-Generated Threats**|Poojitha Thota et.al.|[2606.26377](http://arxiv.org/abs/2606.26377)|null|
|**2026-06-24**|**RAS: Measuring LLM Safety Through Refusal Alignment**|Chang-Chieh Huang et.al.|[2606.25750](http://arxiv.org/abs/2606.25750)|null|
|**2026-06-24**|**VPA-Guard: Defending and Benchmarking Image-to-Video Generation Against Visual Prompt Attacks**|Yining Sun et.al.|[2606.25592](http://arxiv.org/abs/2606.25592)|null|
|**2026-06-25**|**How Reliable Is Your Jailbreak Judge? Calibration and Adversarial Robustness of Automated ASR Scoring**|Yang Gao et.al.|[2606.25487](http://arxiv.org/abs/2606.25487)|null|
|**2026-06-23**|**What Intermediate Layers Know: Detecting Jailbreaks from Entropy Dynamics**|Sofiia Nikolenko et.al.|[2606.25182](http://arxiv.org/abs/2606.25182)|null|
|**2026-06-23**|**LLMs Prompted for Legal Context Object More: Overrefusal from Small On-Premises LLMs in Criminal Legal Context**|Anastasiia Kucherenko et.al.|[2606.24585](http://arxiv.org/abs/2606.24585)|null|
|**2026-07-14**|**Pigeonholing: how bad prompts hurt models, causing collapse and mistakes**|Hyunji Nam et.al.|[2606.24267](http://arxiv.org/abs/2606.24267)|null|
|**2026-06-23**|**PixJail: Self-Evolving Paper-to-Pipeline Reproduction for Text-to-Image Jailbreak Evaluation**|Leyi Sheng et.al.|[2606.24081](http://arxiv.org/abs/2606.24081)|null|
|**2026-06-22**|**REALM: A Unified Red-Teaming Benchmark for Physical-World VLMs**|Yifei Zhao et.al.|[2606.23892](http://arxiv.org/abs/2606.23892)|null|
|**2026-06-22**|**TROPT: An Open Framework for Unifying and Advancing Discrete Text Optimization**|Matan Ben-Tov et.al.|[2606.23496](http://arxiv.org/abs/2606.23496)|null|
|**2026-06-22**|**IndicGuard: A Multilingual Safety Guard Model and Dataset for Indic Languages**|Parth Bramhecha et.al.|[2606.22841](http://arxiv.org/abs/2606.22841)|null|
|**2026-06-30**|**The Geometry of Refusal: Linear Instability in Safety-Aligned LLMs**|Shivam Ratnakar et.al.|[2606.22686](http://arxiv.org/abs/2606.22686)|null|
|**2026-06-21**|**AgentLens: Interpretable Safety Steering via Mechanistic Subspaces for Multi-Turn Coding Agent**|Weidi Luo et.al.|[2606.22673](http://arxiv.org/abs/2606.22673)|null|
|**2026-06-19**|**Toward Open Weight Models Without Risks: Separating Public and Private Capabilities in LLMs**|Charbel El Feghali et.al.|[2606.21638](http://arxiv.org/abs/2606.21638)|null|
|**2026-06-19**|**Scalable Hierarchical Attention Transformers for Multi-Turn Jailbreak Detection in Long Conversations**|Chenhui Hu et.al.|[2606.21082](http://arxiv.org/abs/2606.21082)|null|
|**2026-06-19**|**OTTER: A Red-Teaming System for Toxicity-Evading Jailbreak Prompt Optimization**|Jerry Wang et.al.|[2606.21077](http://arxiv.org/abs/2606.21077)|null|
|**2026-06-12**|**BELLS-O: Evaluating the Operational Trade-offs of LLM Supervision Systems**|Leonhard Waibl et.al.|[2606.20668](http://arxiv.org/abs/2606.20668)|null|
|**2026-06-18**|**What Do Safety-Aligned LLMs Learn From Mixed Compliance Demonstrations?**|Sihui Dai et.al.|[2606.20508](http://arxiv.org/abs/2606.20508)|null|
|**2026-06-26**|**Analyzing Defensive Misdirection Against Model-Guided Automated Attacks on Agentic AI Systems**|Reza Soosahabi et.al.|[2606.20470](http://arxiv.org/abs/2606.20470)|null|
|**2026-06-18**|**SafeSpec: Fast and Safe LLM via Dynamic Reflective Sampling**|Haotian Xu et.al.|[2606.19755](http://arxiv.org/abs/2606.19755)|null|
|**2026-06-16**|**A Red-Team Study of Anthropic Fable 5 & Opus 4.8 Models**|Nicola Franco et.al.|[2606.18193](http://arxiv.org/abs/2606.18193)|null|
|**2026-06-16**|**AnchorKV: Safety-Aware KV Cache Compression via Soft Penalty with a Refusal Anchor**|Ning Ni et.al.|[2606.17872](http://arxiv.org/abs/2606.17872)|null|
|**2026-06-15**|**An Evaluation of Data Leakage Risks in Tool-Using LLM Agents in Realistic Scenarios**|Hankyul Baek et.al.|[2606.17114](http://arxiv.org/abs/2606.17114)|null|
|**2026-06-15**|**Adaptive and Explicit safe: Triggering Latent Safety Awareness in Large Reasoning Models**|Ke Miao et.al.|[2606.16808](http://arxiv.org/abs/2606.16808)|null|
|**2026-06-15**|**Automated jailbreak attack targeting multiple defense strategies**|Qi Wang et.al.|[2606.16751](http://arxiv.org/abs/2606.16751)|null|
|**2026-06-15**|**DoubtProbe: Black-Box Jailbreak Defense via Structural Verification and Semantic Auditing**|Xuanyu Yin et.al.|[2606.16527](http://arxiv.org/abs/2606.16527)|null|
|**2026-06-15**|**Rapid Poison: Practical Poisoning Attacks Against the Rapid Response Framework**|David Huang et.al.|[2606.16242](http://arxiv.org/abs/2606.16242)|null|
|**2026-06-14**|**GAS-Leak-LLM: Genetic Algorithm-Based Suffix Optimization for Black-Box LLM Jailbreaking**|Aman Anifer et.al.|[2606.15788](http://arxiv.org/abs/2606.15788)|null|
|**2026-06-16**|**From Shield to Target: Denial-of-Service Attacks on LLM-Based Agent Guardrails**|Yuguang Zhou et.al.|[2606.14517](http://arxiv.org/abs/2606.14517)|null|
|**2026-06-12**|**A Low-Rank Subspace Analysis of LLM Interventions**|Angira Sharma et.al.|[2606.14388](http://arxiv.org/abs/2606.14388)|null|
|**2026-06-11**|**FreoStream:Enhancing Stream Guardrails via Future-Aware Reasoning and Safety-Aligned Optimization**|Jianwei Wang et.al.|[2606.13737](http://arxiv.org/abs/2606.13737)|null|
|**2026-06-10**|**Prefill Awareness in Large Language Models**|Andy Wang et.al.|[2606.12747](http://arxiv.org/abs/2606.12747)|null|
|**2026-06-25**|**Does AI Reviewer See the Full Picture? Attacking and Defending Multimodal Peer Review**|Xinyu Zhao et.al.|[2606.12716](http://arxiv.org/abs/2606.12716)|null|
|**2026-06-10**|**Smarter Saboteurs, Better Fixers: Scaling & Security in Linear Multi-Agent Workflows**|Timothy McAllister et.al.|[2606.12709](http://arxiv.org/abs/2606.12709)|null|
|**2026-06-10**|**OCELOT: Inference-Leakage Budgets for Privacy-Preserving LLM Agents**|Jin Xie et.al.|[2606.12341](http://arxiv.org/abs/2606.12341)|null|
|**2026-06-29**|**Online Shift Detection and Conformal Adaptation for Deployed Safety Classifiers**|Jun Wen Leong et.al.|[2606.11949](http://arxiv.org/abs/2606.11949)|null|
|**2026-06-10**|**Grammar-Constrained Decoding Can Jailbreak LLMs into Generating Malicious Code**|Yitong Zhang et.al.|[2606.11817](http://arxiv.org/abs/2606.11817)|null|
|**2026-06-09**|**JailbreakOPT: Tool-Assisted Iterative Jailbreak Prompt Optimization**|Ge Shi et.al.|[2606.11425](http://arxiv.org/abs/2606.11425)|null|
|**2026-06-09**|**Risk Under Pressure: Compute-Aware Evaluation of Adversarial Robustness in Language Models**|Malikeh Ehghaghi et.al.|[2606.11409](http://arxiv.org/abs/2606.11409)|null|
|**2026-04-22**|**One Jailbreak, Many Tongues: Learning Language-Insensitive Intention Representations for Multilingual Jailbreak Detection**|Shuyu Jiang et.al.|[2606.11202](http://arxiv.org/abs/2606.11202)|null|
|**2026-06-14**|**When the Chain of Thought Knows Better: Failure Modes in Multi-Turn Reasoning Models**|Sai Kartheek Reddy Kasu et.al.|[2606.10740](http://arxiv.org/abs/2606.10740)|null|
|**2026-06-09**|**Assessing Automated Prompt Injection Attacks in Agentic Environments**|David Hofer et.al.|[2606.10525](http://arxiv.org/abs/2606.10525)|null|
|**2026-06-08**|**Context-Fractured Decomposition Attacks on Tool-Using LLM Agents: Exploiting Artifact Provenance Gaps**|Xiaofeng Lin et.al.|[2606.09084](http://arxiv.org/abs/2606.09084)|null|
|**2026-06-06**|**Shared Latent Structures Enable Unified Backdoor Detection and Mitigation in LLMs**|Omar Mahmoud et.al.|[2606.07963](http://arxiv.org/abs/2606.07963)|null|
|**2026-06-05**|**Beyond Pass/Fail: Using Process Mining to Understand How LLMs Resist (and Fail) Red Team Attacks**|Zvi Topol et.al.|[2606.07833](http://arxiv.org/abs/2606.07833)|null|
|**2026-06-05**|**MLingualFC: Evaluating Jailbreak Vulnerabilities in Multilingual Vision-Language Models**|Rishabh Makwana et.al.|[2606.07706](http://arxiv.org/abs/2606.07706)|null|
|**2026-06-05**|**Defending Jailbreak Attacks on Large Language Models via Manifold Trajectory Kinetics**|Hangtao Zhang et.al.|[2606.07335](http://arxiv.org/abs/2606.07335)|null|
|**2026-06-04**|**Beyond Similarity: Trustworthy Memory Search for Personal AI Agents**|Jiawen Zhang et.al.|[2606.06054](http://arxiv.org/abs/2606.06054)|null|
|**2026-06-08**|**SpeechJBB: Probing Safety Alignment and Comprehension in Large Audio Language Models under Code-Switched Speech**|Virginia Ceccatelli et.al.|[2606.06037](http://arxiv.org/abs/2606.06037)|null|
|**2026-06-04**|**Steering Vectors are an Adversarial Attack Surface**|Abzal Aidakhmetov et.al.|[2606.05958](http://arxiv.org/abs/2606.05958)|null|
|**2026-06-04**|**Consistency Training Along the Transformer Stack**|Sukrati Gautam et.al.|[2606.05817](http://arxiv.org/abs/2606.05817)|null|
|**2026-06-04**|**Membrane: A Self-Evolving Contrastive Safety Memory for LLM Agent Defense**|Minseok Choi et.al.|[2606.05743](http://arxiv.org/abs/2606.05743)|null|
|**2026-06-04**|**Safety Paradox: How Enhanced Safety Awareness Leaves LLMs Vulnerable to Posterior Attack**|Long P. Hoang et.al.|[2606.05614](http://arxiv.org/abs/2606.05614)|null|
|**2026-06-04**|**SlotGCG: Exploiting the Positional Vulnerability in LLMs for Jailbreak Attacks**|Seungwon Jeong et.al.|[2606.05609](http://arxiv.org/abs/2606.05609)|null|
|**2026-06-04**|**GuardNet: Ensemble Strategies of Shallow Neural Networks for Robust Prompt Injection and Jailbreak Detection**|Paulo Ricardo Ferreira Neves et.al.|[2606.05566](http://arxiv.org/abs/2606.05566)|null|
|**2026-06-03**|**Hybrid Adversarial Defence for Natural Language Understanding Tasks**|Manar Abouzaid et.al.|[2606.04612](http://arxiv.org/abs/2606.04612)|null|
|**2026-06-03**|**Off-Distribution Voices: Fanfiction Subgenres as Universal Vernacular Jailbreaks for Aligned LLMs**|Zhongze Luo et.al.|[2606.04483](http://arxiv.org/abs/2606.04483)|null|
|**2026-06-01**|**MaskForge: Structure-Aware Adaptive Attacks for Jailbreaking Diffusion Large Language Models**|Yingzi Ma et.al.|[2606.04027](http://arxiv.org/abs/2606.04027)|null|
|**2026-06-02**|**Investigating Adversarial Robustness of Multi-modal Large Language Models**|Hashmat Shadab Malik et.al.|[2606.03713](http://arxiv.org/abs/2606.03713)|null|
|**2026-06-02**|**Black-box, Adaptive, Efficient, Transferable, Harmful, Applicable... Attacks Are All You Need to Break LLMs**|Vincent Limbach et.al.|[2606.03647](http://arxiv.org/abs/2606.03647)|null|
|**2026-06-02**|**NeuroArmor: Safe-Variant-Guided Representation Consistency for Selective Re-Anchoring in Jailbreak Defense**|Zhongyang Lin et.al.|[2606.03486](http://arxiv.org/abs/2606.03486)|null|
|**2026-06-02**|**PsychoPass: Geometric Profiling of Multi-Turn Adversarial LLM Conversations**|Muberra Ozmen et.al.|[2606.03136](http://arxiv.org/abs/2606.03136)|null|
|**2026-06-11**|**Patcher: Post-Hoc Patching of Backdoored Large Language Models**|Anjun Gao et.al.|[2606.02995](http://arxiv.org/abs/2606.02995)|null|
|**2026-06-01**|**Gate AI: LLM Security Benchmark Evaluation Methodology and Results**|Ryle Goehausen et.al.|[2606.02959](http://arxiv.org/abs/2606.02959)|null|
|**2026-06-01**|**Which Defense Closes Which Threat? Attributing OWASP-LLM-Top-10 Coverage and Its Brittleness Under Paraphrasing**|Alexandre Cristovão Maiorano et.al.|[2606.02822](http://arxiv.org/abs/2606.02822)|null|
|**2026-05-31**|**D-Judge: Disrupting Multi-Turn Jailbreaks using Semantics-Preserving Output Rewriting**|Huanli Gong et.al.|[2606.02640](http://arxiv.org/abs/2606.02640)|null|
|**2026-05-30**|**MultiTurnPSB: Evaluating Multi-Turn Jailbreak Attacks an dClassifier-Based Defenses for Medical AI Safety**|Anushka Sheoran et.al.|[2606.02630](http://arxiv.org/abs/2606.02630)|null|
|**2026-06-01**|**Jailbreaking Multimodal Large Language Models using Multi-Clip Video**|Choongwon Kang et.al.|[2606.02111](http://arxiv.org/abs/2606.02111)|null|
|**2026-06-01**|**Benign Inputs, Harmful Outputs: Cross-Modal Jailbreaking via Distributed Semantic Recomposition**|Yani Wang et.al.|[2606.01837](http://arxiv.org/abs/2606.01837)|null|
|**2026-06-01**|**THRD: A Training-Free Multi-Turn Defense Framework for Jailbreak Attacks on Large Language Models**|Zhiqing Ma et.al.|[2606.01738](http://arxiv.org/abs/2606.01738)|null|
|**2026-05-31**|**TukaBench: A Culturally Grounded Jailbreak Benchmark for African Languages**|Victor Akinode et.al.|[2606.01322](http://arxiv.org/abs/2606.01322)|null|
|**2026-06-07**|**MENTIS: What Belief Changes Under Alignment? Measuring Multi-Scale Latent Torsion in Language Models**|Partha Pratim Saha et.al.|[2606.01060](http://arxiv.org/abs/2606.01060)|null|
|**2026-05-29**|**Persona Attack: Incremental Memory Injection Jailbreak Attack against Large Language Models**|Junyoung Park et.al.|[2606.00150](http://arxiv.org/abs/2606.00150)|null|
|**2026-03-25**|**Learning from Mistakes: Can LLM Self-Recover after Misalignment?**|Olga E. Sorokoletova et.al.|[2606.00003](http://arxiv.org/abs/2606.00003)|null|
|**2026-05-29**|**Stateful Online Monitoring Catches Distributed Agent Attacks**|Davis Brown et.al.|[2605.31593](http://arxiv.org/abs/2605.31593)|null|
|**2026-05-29**|**TRACE: Task-Aware Adaptive Self-Evolving Agentic Jailbreaking**|Churui Zeng et.al.|[2605.30883](http://arxiv.org/abs/2605.30883)|null|
|**2026-05-28**|**Token Inflation: How Dishonest Providers Can Overcharge for Large Language Model Usage**|Shahinul Hoque et.al.|[2605.30040](http://arxiv.org/abs/2605.30040)|null|
|**2026-05-28**|**Audio Jailbreaks in Large Audio-Language Models: Taxonomy, Attack-Defense Analysis, and Cost-Aware Evaluation**|Bo-Han Feng et.al.|[2605.30031](http://arxiv.org/abs/2605.30031)|null|
|**2026-05-28**|**Opir: Efficient Multi-Task Safety Classification for Toxicity, Jailbreaks, Hate Speech, and Harmful Content**|Ihor Stepanov et.al.|[2605.29659](http://arxiv.org/abs/2605.29659)|null|
|**2026-05-28**|**Beyond Attack Success Rate: Temporal Logit Observability for LLM Safety Failures**|Junyoung Park et.al.|[2605.29629](http://arxiv.org/abs/2605.29629)|null|
|**2026-05-28**|**Evolving Skill-Structured Attack Memory Enhances LLM Jailbreaking**|Junke Zhang et.al.|[2605.29237](http://arxiv.org/abs/2605.29237)|null|
|**2026-05-27**|**AIRGuard: Guarding Agent Actions with Runtime Authority Control**|Suliu Qin et.al.|[2605.28914](http://arxiv.org/abs/2605.28914)|null|
|**2026-06-15**|**Code as a Weapon: A Consensus-Labeled Prompt Bank for Measuring Coding-Model Compliance with Malicious-Code Requests**|Richard J. Young et.al.|[2605.28734](http://arxiv.org/abs/2605.28734)|null|
|**2026-05-27**|**Mitigating Adaptive Attacks against Reasoning Models with Activation Consistency Training**|Avidan Shah et.al.|[2605.28467](http://arxiv.org/abs/2605.28467)|null|
|**2026-05-27**|**SNARE: Adaptive Scenario Synthesis for Eliciting Overeager Behavior in Coding Agents**|Yubin Qu et.al.|[2605.28122](http://arxiv.org/abs/2605.28122)|null|
|**2026-05-27**|**KSAFE-MM: A Multimodal Safety Benchmark via Localized Contextualization for Korean Cultural Risks**|Yongwoo Kim et.al.|[2605.28013](http://arxiv.org/abs/2605.28013)|null|
|**2026-05-27**|**When Think-with-Image Meets Safety: What Determines Multimodal Jailbreak Robustness?**|Yuan Tian et.al.|[2605.27932](http://arxiv.org/abs/2605.27932)|null|
|**2026-05-27**|**Disentangling Adversarial Prompts: A Semantic-Graph Defense for Robust LLM Security**|Xiang Fang et.al.|[2605.27823](http://arxiv.org/abs/2605.27823)|null|
|**2026-05-30**|**Cross-Entropy Games and Frost Training**|Arthur Renard et.al.|[2605.27701](http://arxiv.org/abs/2605.27701)|null|
|**2026-05-26**|**PAST2HARM: A Simple Adaptive Past Tense Attack for Jailbreaking Multimodal AI**|Snehasis Mukhopadhyay et.al.|[2605.27545](http://arxiv.org/abs/2605.27545)|null|
|**2026-05-26**|**BAIT: Boundary-Guided Disclosure Escalation via Self-Conditioned Reasoning**|Xuan Luo et.al.|[2605.27110](http://arxiv.org/abs/2605.27110)|null|
|**2026-05-26**|**Open-Weight LLM Fine-Tuning Defenses are Susceptible to Simple Attacks**|Kevin Kuo et.al.|[2605.26526](http://arxiv.org/abs/2605.26526)|null|
|**2026-05-26**|**Jailbreak susceptibility prediction and mitigation via the behavioral geometry of models**|Hayden Helm et.al.|[2605.26409](http://arxiv.org/abs/2605.26409)|null|
|**2026-05-25**|**Curriculum Learning for Safety Alignment**|Sandeep Kumar et.al.|[2605.26315](http://arxiv.org/abs/2605.26315)|null|
|**2026-05-24**|**Furina: Fragmented Uncertainty-Driven Refusal Instability Attack**|Tongxi Wu et.al.|[2605.26158](http://arxiv.org/abs/2605.26158)|null|
|**2026-05-24**|**Localization then Neutralization: Gradient-guided Token Suppression against Visual Prompt Injection Attack**|Dongpeng Zhang et.al.|[2605.25194](http://arxiv.org/abs/2605.25194)|null|
|**2026-05-24**|**Reflect-Guard: Enhancing LLM Safeguards against Adversarial Prompts via Logical Self-Reflection**|Lixing Lin et.al.|[2605.24834](http://arxiv.org/abs/2605.24834)|null|
|**2026-05-24**|**RouteScan: A Non-Intrusive Approach to Auditing MoE LLMs Safety via Expert Routing Telemetry**|Bo Lv et.al.|[2605.24817](http://arxiv.org/abs/2605.24817)|null|
|**2026-05-23**|**Ellipsoid Control: A White-list Jailbreak Defense via Benign Latent Modeling**|Luoyu Chen et.al.|[2605.24552](http://arxiv.org/abs/2605.24552)|null|
|**2026-05-23**|**Jailbreak to Protect: Buffering and Reinforcing via Temporary Jailbreaking for Safe Fine-Tuning in Large Language Models**|Seokil Ham et.al.|[2605.24550](http://arxiv.org/abs/2605.24550)|null|
|**2026-05-29**|**Steering Beyond the Support: Adversarial Training on Unsupervised Jailbroken Activation Simulation**|Luoyu Chen et.al.|[2605.24535](http://arxiv.org/abs/2605.24535)|null|
|**2026-05-23**|**Reasoning as an Attack Surface: Adaptive Evolutionary CoT Jailbreaks for LLMs**|Jianan Li et.al.|[2605.24497](http://arxiv.org/abs/2605.24497)|null|
|**2026-05-22**|**Same Model, Different Weakness: How Language and Modality Reshape the Jailbreak Attack Surface in Frontier MLLMs**|Casey Ford et.al.|[2605.23157](http://arxiv.org/abs/2605.23157)|null|
|**2026-05-21**|**Test-Time Training Undermines Safety Guardrails**|Simone Antonelli et.al.|[2605.22984](http://arxiv.org/abs/2605.22984)|null|
|**2026-05-20**|**How Far Will They Go? Red-Teaming Online Influence with Large Language Models**|Daniel C. Ruiz et.al.|[2605.22880](http://arxiv.org/abs/2605.22880)|null|
|**2026-05-20**|**On-Policy Consistency Training Improves LLM Safety with Minimal Capability Degradation**|Andy Han et.al.|[2605.21834](http://arxiv.org/abs/2605.21834)|null|
|**2026-06-05**|**Latent-space Attacks for Refusal Evasion in Language Models**|Giorgio Piras et.al.|[2605.21706](http://arxiv.org/abs/2605.21706)|null|
|**2026-05-20**|**Adversarial Reframing: A Framework for Targeted Generation in Language Models**|Shahnewaz Karim Sakib et.al.|[2605.21674](http://arxiv.org/abs/2605.21674)|null|
|**2026-05-20**|**LASH: Adaptive Semantic Hybridization for Black-Box Jailbreaking of Large Language Models**|Abdullah Al Nomaan Nafi et.al.|[2605.21362](http://arxiv.org/abs/2605.21362)|null|
|**2026-06-03**|**REFLECTOR: Internalizing Step-wise Reflection against Indirect Jailbreak**|Jiachen Ma et.al.|[2605.20654](http://arxiv.org/abs/2605.20654)|null|
|**2026-05-19**|**Refusal Evaluation in Coding LLMs and Code Agents: A Systematic Review of Thirteen Malicious-Code Prompt Corpora (2023-2025)**|Richard J. Young et.al.|[2605.20351](http://arxiv.org/abs/2605.20351)|null|
|**2026-05-19**|**Adaptive Probe-based Steering for Robust LLM Jailbreaking**|Junxi Chen et.al.|[2605.20286](http://arxiv.org/abs/2605.20286)|null|
|**2026-05-18**|**A Survey of Large Audio Language Models: Generalization, Trustworthiness, and Outlook**|Kaiwen Luo et.al.|[2605.20266](http://arxiv.org/abs/2605.20266)|null|
|**2026-05-19**|**Detecting Fluent Optimization-Based Adversarial Prompts via Sequential Entropy Changes**|Mohammed Alshaalan et.al.|[2605.19966](http://arxiv.org/abs/2605.19966)|null|
|**2026-05-19**|**Attention-Guided Reward for Reinforcement Learning-based Jailbreak against Large Reasoning Models**|Zheng Lin et.al.|[2605.19485](http://arxiv.org/abs/2605.19485)|null|
|**2026-05-19**|**The Evaluation Game: Beyond Static LLM Benchmarking**|Paul Wang et.al.|[2605.19377](http://arxiv.org/abs/2605.19377)|null|
|**2026-05-19**|**RoboJailBench: Benchmarking Adversarial Attacks and Defenses in Embodied Robotic Agents**|Doguhuan Yeke et.al.|[2605.19328](http://arxiv.org/abs/2605.19328)|null|
|**2026-05-19**|**Exploring and Developing a Pre-Model Safeguard with Draft Models**|Hongyu Cai et.al.|[2605.19321](http://arxiv.org/abs/2605.19321)|null|
|**2026-05-18**|**DMN: A Compositional Framework for Jailbreaking Multimodal LLMs with Multi-Image Inputs**|Wenzhuo Xu et.al.|[2605.18915](http://arxiv.org/abs/2605.18915)|null|
|**2026-05-18**|**Multilingual jailbreaking of LLMs using low-resource languages**|Dylan Marx et.al.|[2605.18239](http://arxiv.org/abs/2605.18239)|null|
|**2026-05-18**|**Acoustic Interference: A New Paradigm Weaponizing Acoustic Latent Semantic for Universal Jailbreak against Large Audio Language Models**|Yanyun Wang et.al.|[2605.18168](http://arxiv.org/abs/2605.18168)|null|
|**2026-05-18**|**An Empirical Study of Privacy Leakage Chains via Prompt Injection in Black-Box Chatbot Environments**|Hongjang Yang et.al.|[2605.18133](http://arxiv.org/abs/2605.18133)|null|
|**2026-05-18**|**Babel: Jailbreaking Safety Attention via Obfuscation Distribution Optimized Sampling**|Ziwei Wang et.al.|[2605.17971](http://arxiv.org/abs/2605.17971)|null|
|**2026-05-16**|**Why Do Safety Guardrails Degrade Across Languages?**|Max Zhang et.al.|[2605.17173](http://arxiv.org/abs/2605.17173)|null|
|**2026-05-16**|**New Wide-Net-Casting Jailbreak Attacks Risk Large Models**|Qiuchi Xiang et.al.|[2605.17128](http://arxiv.org/abs/2605.17128)|null|
|**2026-05-15**|**Compositional Jailbreaking: An Empirical Analysis of Mutator Chain Interactions in Aligned LLMs**|Reinelle Jan Bugnot et.al.|[2605.15598](http://arxiv.org/abs/2605.15598)|null|
|**2026-05-14**|**Reducing the Safety Tax in LLM Safety Alignment with On-Policy Self-Distillation**|Yu Fu et.al.|[2605.15239](http://arxiv.org/abs/2605.15239)|null|
|**2026-05-14**|**EVA: Editing for Versatile Alignment against Jailbreaks**|Yi Wang et.al.|[2605.14750](http://arxiv.org/abs/2605.14750)|null|
|**2026-05-14**|**The Great Pretender: A Stochasticity Problem in LLM Jailbreak**|Jean-Philippe Monteuuis et.al.|[2605.14418](http://arxiv.org/abs/2605.14418)|null|
|**2026-07-07**|**ROK-FORTRESS: Measuring the Effect of Geopolitical Transcreation for National Security and Public Safety**|Michael S. Lee et.al.|[2605.14152](http://arxiv.org/abs/2605.14152)|null|
|**2026-05-13**|**AgentTrap: Measuring Runtime Trust Failures in Third-Party Agent Skills**|Haomin Zhuang et.al.|[2605.13940](http://arxiv.org/abs/2605.13940)|null|
|**2026-05-13**|**Adaptive Steering and Remasking for Safe Generation in Diffusion Language Models**|Yejin Lee et.al.|[2605.13043](http://arxiv.org/abs/2605.13043)|null|
|**2026-05-13**|**Quantifying LLM Safety Degradation Under Repeated Attacks Using Survival Analysis**|Zvi Topol et.al.|[2605.12869](http://arxiv.org/abs/2605.12869)|null|
|**2026-07-09**|**Before the Last Token: Diagnosing Final-Token Safety Probe Failures**|Shravan Doda et.al.|[2605.12726](http://arxiv.org/abs/2605.12726)|null|
|**2026-05-12**|**Persona-Conditioned Adversarial Prompting (PCAP): Multi-Identity Red-Teaming for Enhanced Adversarial Prompt Discovery**|Cristian Morasso et.al.|[2605.12565](http://arxiv.org/abs/2605.12565)|null|
|**2026-05-12**|**Targeted Neuron Modulation via Contrastive Pair Search**|Sam Herring et.al.|[2605.12290](http://arxiv.org/abs/2605.12290)|null|
|**2026-05-12**|**Metaphor Is Not All Attention Needs**|Olga Sorokoletova et.al.|[2605.12128](http://arxiv.org/abs/2605.12128)|null|
|**2026-05-12**|**Persona-Conditioned Adversarial Prompting: Multi-Identity Red-Teaming for Adversarial Discovery and Mitigation**|Cristian Morasso et.al.|[2605.11730](http://arxiv.org/abs/2605.11730)|null|
|**2026-05-12**|**SafeSteer: A Decoding-level Defense Mechanism for Multimodal Large Language Models**|Xinyi Zeng et.al.|[2605.11716](http://arxiv.org/abs/2605.11716)|null|
|**2026-05-12**|**Safety Context Injection: Inference-Time Safety Alignment via Static Filtering and Agentic Analysis**|Zhenhao Xu et.al.|[2605.11664](http://arxiv.org/abs/2605.11664)|null|
|**2026-05-10**|**MT-JailBench: A Modular Benchmark for Understanding Multi-Turn Jailbreak Attacks**|Xinkai Zhang et.al.|[2605.11002](http://arxiv.org/abs/2605.11002)|null|
|**2026-05-09**|**Few-Shot Truly Benign DPO Attack for Jailbreaking LLMs**|Sangyeon Yoon et.al.|[2605.10998](http://arxiv.org/abs/2605.10998)|null|
|**2026-05-11**|**LITMUS: Benchmarking Behavioral Jailbreaks of LLM Agents in Real OS Environments**|Chiyu Zhang et.al.|[2605.10779](http://arxiv.org/abs/2605.10779)|null|
|**2026-06-29**|**Break the Brake, Not the Wheel: Untargeted Jailbreak via Entropy Maximization**|Mengqi He et.al.|[2605.10764](http://arxiv.org/abs/2605.10764)|null|
|**2026-05-11**|**Re-Triggering Safeguards within LLMs for Jailbreak Detection**|Zheng Lin et.al.|[2605.10611](http://arxiv.org/abs/2605.10611)|null|
|**2026-05-11**|**Guaranteed Jailbreaking Defense via Disrupt-and-Rectify Smoothing**|Zheng Lin et.al.|[2605.10582](http://arxiv.org/abs/2605.10582)|null|
|**2026-05-21**|**Metis: Learning to Jailbreak LLMs via Self-Evolving Metacognitive Policy Optimization**|Huilin Zhou et.al.|[2605.10067](http://arxiv.org/abs/2605.10067)|null|
|**2026-05-10**|**CALYREX: Cross-Attention LaYeR EXtended Transformers for System Prompt Anchoring**|Li Lixing et.al.|[2605.09737](http://arxiv.org/abs/2605.09737)|null|
|**2026-05-10**|**Modeling Implicit Conflict Monitoring Mechanisms against Stereotypes in LLMs**|Jingshen Zhang et.al.|[2605.09647](http://arxiv.org/abs/2605.09647)|null|
|**2026-05-10**|**Position: AI Security Policy Should Target Systems, Not Models**|Michael A. Riegler et.al.|[2605.09504](http://arxiv.org/abs/2605.09504)|null|
|**2026-05-09**|**The Art of the Jailbreak: Formulating Jailbreak Attacks for LLM Security Beyond Binary Scoring**|Ismail Hossain et.al.|[2605.09225](http://arxiv.org/abs/2605.09225)|null|
|**2026-05-09**|**Single-Configuration Attack Success Rate Is Not Enough: Jailbreak Evaluations Should Report Distributional Attack Success**|Carsten Maple et.al.|[2605.09070](http://arxiv.org/abs/2605.09070)|null|
|**2026-05-09**|**Self-ReSET: Learning to Self-Recover from Unsafe Reasoning Trajectories**|Dongcheng Zhang et.al.|[2605.08936](http://arxiv.org/abs/2605.08936)|null|
|**2026-05-09**|**Internalizing Safety Understanding in Large Reasoning Models via Verification**|Yi Zhang et.al.|[2605.08930](http://arxiv.org/abs/2605.08930)|null|
|**2026-05-09**|**Why Do Aligned LLMs Remain Jailbreakable: Refusal-Escape Directions, Operator-Level Sources, and Safety-Utility Trade-off**|Yu Chen et.al.|[2605.08878](http://arxiv.org/abs/2605.08878)|null|
|**2026-05-09**|**Not All Turns Matter: Credit Assignment for Multi-Turn Jailbreaking**|Zhida He et.al.|[2605.08778](http://arxiv.org/abs/2605.08778)|null|
|**2026-05-08**|**When Child Inherits: Modeling and Exploiting Subagent Spawn in Multi-Agent Networks**|Ziwen Cai et.al.|[2605.08460](http://arxiv.org/abs/2605.08460)|null|
|**2026-05-08**|**The Attacker in the Mirror: Breaking Self-Consistency in Safety via Anchored Bipolicy Self-Play**|Gabriele La Malfa et.al.|[2605.08427](http://arxiv.org/abs/2605.08427)|null|
|**2026-05-08**|**Mitigating Many-shot Jailbreak Attacks with One Single Demonstration**|Kejia Chen et.al.|[2605.08277](http://arxiv.org/abs/2605.08277)|null|
|**2026-06-11**|**The Safety-Aware Denoiser for Text Diffusion Models**|Amman Yusuf et.al.|[2605.08116](http://arxiv.org/abs/2605.08116)|null|
|**2026-05-08**|**GLiGuard: Schema-Conditioned Classification for LLM Safeguard**|Urchade Zaratiana et.al.|[2605.07982](http://arxiv.org/abs/2605.07982)|null|
|**2026-05-08**|**OrchJail: Jailbreaking Tool-Calling Text-to-Image Agents by Orchestration-Guided Fuzzing**|Jianming Chen et.al.|[2605.07414](http://arxiv.org/abs/2605.07414)|null|
|**2026-05-11**|**GPO-V: Jailbreak Diffusion Vision Language Model by Global Probability Optimization**|Yu Pan et.al.|[2605.07399](http://arxiv.org/abs/2605.07399)|null|
|**2026-05-08**|**Hard to Read, Easy to Jailbreak: How Visual Degradation Bypasses MLLM Safety Alignment**|Zhixue Song et.al.|[2605.07250](http://arxiv.org/abs/2605.07250)|null|
|**2026-06-02**|**A Systematic Investigation of RL-Jailbreaking in LLMs**|Montaser Mohammedalamen et.al.|[2605.07032](http://arxiv.org/abs/2605.07032)|null|
|**2026-07-17**|**How Many Iterations to Jailbreak? Dynamic Budget Allocation for Multi-Turn LLM Evaluation**|Shai Feldman et.al.|[2605.06605](http://arxiv.org/abs/2605.06605)|null|
|**2026-05-07**|**Conceal, Reconstruct, Jailbreak: Exploiting the Reconstruction-Concealment Tradeoff in MLLMs**|Md Farhamdur Reza et.al.|[2605.05709](http://arxiv.org/abs/2605.05709)|null|
|**2026-05-07**|**DataDignity: Training Data Attribution for Large Language Models**|Xiaomin Li et.al.|[2605.05687](http://arxiv.org/abs/2605.05687)|null|
|**2026-05-07**|**Chain of Risk: Safety Failures in Large Reasoning Models and Mitigation via Adaptive Multi-Principle Steering**|Xiaomin Li et.al.|[2605.05678](http://arxiv.org/abs/2605.05678)|null|
|**2026-05-07**|**XL-SafetyBench: A Country-Grounded Cross-Cultural Benchmark for LLM Safety and Cultural Sensitivity**|Dasol Choi et.al.|[2605.05662](http://arxiv.org/abs/2605.05662)|null|
|**2026-05-06**|**On the Hardness of Junking LLMs**|Marco Rando et.al.|[2605.05116](http://arxiv.org/abs/2605.05116)|null|
|**2026-05-06**|**SoK: Robustness in Large Language Models against Jailbreak Attacks**|Feiyue Xu et.al.|[2605.05058](http://arxiv.org/abs/2605.05058)|null|
|**2026-05-25**|**Sparse Tokens Suffice: Jailbreaking Audio Language Models via Token-Aware Gradient Optimization**|Zheng Fang et.al.|[2605.04700](http://arxiv.org/abs/2605.04700)|null|
|**2026-05-05**|**Laundering AI Authority with Adversarial Examples**|Jie Zhang et.al.|[2605.04261](http://arxiv.org/abs/2605.04261)|null|
|**2026-05-05**|**Redefining AI Red Teaming in the Agentic Era: From Weeks to Hours**|Raja Sekhar Rao Dheekonda et.al.|[2605.04019](http://arxiv.org/abs/2605.04019)|null|
|**2026-06-08**|**Self-Mined Hardness for Safety Fine-Tuning**|Prakhar Gupta et.al.|[2605.03226](http://arxiv.org/abs/2605.03226)|null|
|**2026-05-04**|**Revisiting JBShield: Breaking and Rebuilding Representation-Level Jailbreak Defenses**|Kemal Derya et.al.|[2605.03095](http://arxiv.org/abs/2605.03095)|null|
|**2026-06-06**|**Neuron-Anchored Rule Extraction for Large Language Models via Contrastive Hierarchical Ablation**|Francesco Sovrano et.al.|[2605.03058](http://arxiv.org/abs/2605.03058)|null|
|**2026-05-07**|**Multilingual Safety Alignment via Self-Distillation**|Ruiyang Qin et.al.|[2605.02971](http://arxiv.org/abs/2605.02971)|null|
|**2026-05-26**|**Tracing the Dynamics of Refusal: Exploiting Latent Refusal Trajectories for Robust Jailbreak Detection**|Xulin Hu et.al.|[2605.02958](http://arxiv.org/abs/2605.02958)|null|
|**2026-05-01**|**RouteHijack: Routing-Aware Attack on Mixture-of-Experts LLMs**|Zhiyuan Xu et.al.|[2605.02946](http://arxiv.org/abs/2605.02946)|null|
|**2026-04-22**|**EvoJail: Evolutionary Diverse Jailbreak Prompt Generation for Large Language Models**|Rui Tang et.al.|[2605.02921](http://arxiv.org/abs/2605.02921)|null|
|**2026-05-24**|**Safety in Embodied AI: A Survey of Risks, Attacks, and Defenses**|Xiao Li et.al.|[2605.02900](http://arxiv.org/abs/2605.02900)|null|
|**2026-05-04**|**ContextualJailbreak: Evolutionary Red-Teaming via Simulated Conversational Priming**|Mario Rodríguez Béjar et.al.|[2605.02647](http://arxiv.org/abs/2605.02647)|null|
|**2026-05-03**|**Disentangling Intent from Role: Adversarial Self-Play for Persona-Invariant Safety Alignment**|Jiajia Li et.al.|[2605.01899](http://arxiv.org/abs/2605.01899)|null|
|**2026-05-03**|**TrajShield: Trajectory-Level Safety Mediation for Defending Text-to-Video Models Against Jailbreak Attacks**|Quanchen Zou et.al.|[2605.01761](http://arxiv.org/abs/2605.01761)|null|
|**2026-05-14**|**Catching the Infection Before It Spreads: Foresight-Guided Defense in Multi-Agent Systems**|Yue Ma et.al.|[2605.01758](http://arxiv.org/abs/2605.01758)|null|
|**2026-05-03**|**MultiBreak: A Scalable and Diverse Multi-turn Jailbreak Benchmark for Evaluating LLM Safety**|Jialin Song et.al.|[2605.01687](http://arxiv.org/abs/2605.01687)|null|
|**2026-05-01**|**SRTJ: Self-Evolving Rule-Driven Training-Free LLM Jailbreaking**|Jindong Li et.al.|[2605.00974](http://arxiv.org/abs/2605.00974)|null|
|**2026-05-01**|**Jailbreaking Vision-Language Models Through the Visual Modality**|Aharon Azulay et.al.|[2605.00583](http://arxiv.org/abs/2605.00583)|null|
|**2026-04-30**|**How Language Models Process Out-of-Distribution Inputs: A Two-Pathway Framework**|Hamidreza Saghir et.al.|[2605.00269](http://arxiv.org/abs/2605.00269)|null|
|**2026-05-04**|**Jailbroken Frontier Models Retain Their Capabilities**|Daniel Zhu et.al.|[2605.00267](http://arxiv.org/abs/2605.00267)|null|
|**2026-04-30**|**Attention Is Where You Attack**|Aviral Srivastava et.al.|[2605.00236](http://arxiv.org/abs/2605.00236)|null|
|**2026-04-30**|**Minimal, Local, Causal Explanations for Jailbreak Success in Large Language Models**|Shubham Kumar et.al.|[2605.00123](http://arxiv.org/abs/2605.00123)|null|
|**2026-04-30**|**TwinGate: Stateful Defense against Decompositional Jailbreaks in Untraceable Traffic via Asymmetric Contrastive Learning**|Bowen Sun et.al.|[2604.27861](http://arxiv.org/abs/2604.27861)|null|
|**2026-04-30**|**MASCing: Configurable Mixture-of-Experts Behavior via Activation Steering Masks**|Jona te Lintelo et.al.|[2604.27818](http://arxiv.org/abs/2604.27818)|null|
|**2026-04-01**|**One Word at a Time: Incremental Completion Decomposition Breaks LLM Safety**|Samee Arif et.al.|[2604.25921](http://arxiv.org/abs/2604.25921)|null|
|**2026-04-28**|**Cross-Lingual Jailbreak Detection via Semantic Codebooks**|Shirin Alanova et.al.|[2604.25716](http://arxiv.org/abs/2604.25716)|null|
|**2026-04-27**|**Adaptive Prompt Embedding Optimization for LLM Jailbreaking**|Miles Q. Li et.al.|[2604.24983](http://arxiv.org/abs/2604.24983)|null|
|**2026-04-25**|**Semantic Denial of Service in LLM-controlled robots**|Jonathan Steinberg et.al.|[2604.24790](http://arxiv.org/abs/2604.24790)|null|
|**2026-04-27**|**Layerwise Convergence Fingerprints for Runtime Misbehavior Detection in Large Language Models**|Nay Myat Min et.al.|[2604.24542](http://arxiv.org/abs/2604.24542)|null|
|**2026-04-27**|**Jailbreaking Frontier Foundation Models Through Intention Deception**|Xinhe Wang et.al.|[2604.24082](http://arxiv.org/abs/2604.24082)|null|
|**2026-04-26**|**Vision-Language-Action Safety: Threats, Challenges, Evaluations, and Mechanisms**|Qi Li et.al.|[2604.23775](http://arxiv.org/abs/2604.23775)|null|
|**2026-04-25**|**ARIstoteles -- Dissecting Apple's Baseband Interface**|Tobias Kröll et.al.|[2604.23457](http://arxiv.org/abs/2604.23457)|null|
|**2026-04-29**|**Evaluating Jailbreaking Vulnerabilities in LLMs Deployed as Assistants for Smart Grid Operations: A Benchmark Against NERC Standards**|Taha Hammadia et.al.|[2604.23341](http://arxiv.org/abs/2604.23341)|null|
|**2026-05-06**|**A Systematic Survey of Security Threats and Defenses in LLM-Based AI Agents: A Layered Attack Surface Framework**|Kexin Chu et.al.|[2604.23338](http://arxiv.org/abs/2604.23338)|null|
|**2026-07-06**|**CAP-CoT: Cycle Adversarial Prompt for Improving Chain of Thoughts in LLM Reasoning**|Shuxu Chen et.al.|[2604.23270](http://arxiv.org/abs/2604.23270)|null|
|**2026-06-16**|**From Concept-Aligned Tokens to Vulnerable Features: Mechanistic Localization of Jailbreaks**|Nilanjana Das et.al.|[2604.23130](http://arxiv.org/abs/2604.23130)|null|
|**2026-04-23**|**AutoRISE: Agent-Driven Strategy Evolution for Red-Teaming Large Language Models**|Tanmay Gautam et.al.|[2604.22871](http://arxiv.org/abs/2604.22871)|null|
|**2026-04-24**|**SHAPE: Unifying Safety, Helpfulness and Pedagogy for Educational LLMs**|Sihang Zhao et.al.|[2604.22134](http://arxiv.org/abs/2604.22134)|null|
|**2026-04-23**|**Transient Turn Injection: Exposing Stateless Multi-Turn Vulnerabilities in Large Language Models**|Naheed Rayhan et.al.|[2604.21860](http://arxiv.org/abs/2604.21860)|null|
|**2026-04-22**|**Adaptive Instruction Composition for Automated LLM Red-Teaming**|Jesse Zymet et.al.|[2604.21159](http://arxiv.org/abs/2604.21159)|null|
|**2026-04-22**|**Dialect vs Demographics: Quantifying LLM Bias from Implicit Linguistic Signals vs. Explicit User Profiles**|Irti Haq et.al.|[2604.21152](http://arxiv.org/abs/2604.21152)|null|
|**2026-04-22**|**Breaking MCP with Function Hijacking Attacks: Novel Threats for Function Calling and Agentic Models**|Yannis Belkhiter et.al.|[2604.20994](http://arxiv.org/abs/2604.20994)|null|
|**2026-04-22**|**Breaking Bad: Interpretability-Based Safety Audits of State-of-the-Art LLMs**|Krishiv Agarwal et.al.|[2604.20945](http://arxiv.org/abs/2604.20945)|null|
|**2026-04-26**|**AVISE: Framework for Evaluating the Security of AI Systems**|Mikko Lempinen et.al.|[2604.20833](http://arxiv.org/abs/2604.20833)|null|
|**2026-04-02**|**Hidden Reliability Risks in Large Language Models: Systematic Identification of Precision-Induced Output Disagreements**|Yifei Wang et.al.|[2604.19790](http://arxiv.org/abs/2604.19790)|null|
|**2026-07-13**|**HarDBench: A Benchmark for Draft-Based Co-Authoring Jailbreak Attacks for Safe Human-LLM Collaborative Writing**|Euntae Kim et.al.|[2604.19274](http://arxiv.org/abs/2604.19274)|null|
|**2026-04-21**|**STAR-Teaming: A Strategy-Response Multiplex Network Approach to Automated LLM Red Teaming**|MinJae Jung et.al.|[2604.18976](http://arxiv.org/abs/2604.18976)|null|
|**2026-04-20**|**An Empirical Study of Multi-Generation Sampling for Jailbreak Detection in Large Language Models**|Hanrui Luo et.al.|[2604.18775](http://arxiv.org/abs/2604.18775)|null|
|**2026-04-20**|**Towards Understanding the Robustness of Sparse Autoencoders**|Ahson Saiyed et.al.|[2604.18756](http://arxiv.org/abs/2604.18756)|null|
|**2026-04-20**|**Evaluating Answer Leakage Robustness of LLM Tutors against Adversarial Student Attacks**|Jin Zhao et.al.|[2604.18660](http://arxiv.org/abs/2604.18660)|null|
|**2026-04-20**|**Different Paths to Harmful Compliance: Behavioral Side Effects and Mechanistic Divergence Across LLM Jailbreaks**|Md Rysul Kabir et.al.|[2604.18510](http://arxiv.org/abs/2604.18510)|null|
|**2026-04-20**|**Adversarial Humanities Benchmark: Results on Stylistic Robustness in Frontier Model Safety**|Marcello Galisai et.al.|[2604.18487](http://arxiv.org/abs/2604.18487)|null|
|**2026-04-20**|**Reverse Constitutional AI: A Framework for Controllable Toxic Data Generation via Probability-Clamped RLAIF**|Yuan Fang et.al.|[2604.17769](http://arxiv.org/abs/2604.17769)|null|
|**2026-04-18**|**HarmChip: Evaluating Hardware Security Centric LLM Safety via Jailbreak Benchmarking**|Zeng Wang et.al.|[2604.17093](http://arxiv.org/abs/2604.17093)|null|
|**2026-04-18**|**Jailbreaking Large Language Models with Morality Attacks**|Ying Su et.al.|[2604.17053](http://arxiv.org/abs/2604.17053)|null|
|**2026-04-18**|**SafeDream: Safety World Model for Proactive Early Jailbreak Detection**|Bo Yan et.al.|[2604.16824](http://arxiv.org/abs/2604.16824)|null|
|**2026-04-17**|**Benign Fine-Tuning Breaks Safety Alignment in Audio LLMs**|Jaechul Roh et.al.|[2604.16659](http://arxiv.org/abs/2604.16659)|null|
|**2026-06-20**|**When Safe Concepts Become Unsafe: Multi-Concept Compositional Vulnerabilities in Text-to-Image Models**|Chaoshuo Zhang et.al.|[2604.15967](http://arxiv.org/abs/2604.15967)|null|
|**2026-04-17**|**Pruning Unsafe Tickets: A Resource-Efficient Framework for Safer and More Robust LLMs**|Wai Man Si et.al.|[2604.15780](http://arxiv.org/abs/2604.15780)|null|
|**2026-04-17**|**Reasoning-targeted Jailbreak Attacks on Large Reasoning Models via Semantic Triggers and Psychological Framing**|Zehao Wang et.al.|[2604.15725](http://arxiv.org/abs/2604.15725)|null|
|**2026-04-17**|**Into the Gray Zone: Domain Contexts Can Blur LLM Safety Boundaries**|Ki Sen Hung et.al.|[2604.15717](http://arxiv.org/abs/2604.15717)|null|
|**2026-04-16**|**Segment-Level Coherence for Robust Harmful Intent Probing in LLMs**|Xuanli He et.al.|[2604.14865](http://arxiv.org/abs/2604.14865)|null|
|**2026-04-16**|**Hijacking Large Audio-Language Models via Context-Agnostic and Imperceptible Auditory Prompt Injection**|Meng Chen et.al.|[2604.14604](http://arxiv.org/abs/2604.14604)|null|
|**2026-04-15**|**From Where Words Come: Efficient Regularization of Code Tokenizers Through Source Attribution**|Pavel Chizhov et.al.|[2604.14053](http://arxiv.org/abs/2604.14053)|null|
|**2026-04-14**|**Understanding and Improving Continuous Adversarial Training for LLMs via In-context Learning Theory**|Shaopeng Fu et.al.|[2604.12817](http://arxiv.org/abs/2604.12817)|null|
|**2026-04-14**|**Every Picture Tells a Dangerous Story: Memory-Augmented Multi-Agent Jailbreak Attacks on VLMs**|Jianhao Chen et.al.|[2604.12616](http://arxiv.org/abs/2604.12616)|null|
|**2026-04-14**|**Compiling Activation Steering into Weights via Null-Space Constraints for Stealthy Backdoors**|Rui Yin et.al.|[2604.12359](http://arxiv.org/abs/2604.12359)|null|
|**2026-04-14**|**TEMPLATEFUZZ: Fine-Grained Chat Template Fuzzing for Jailbreaking and Red Teaming LLMs**|Qingchao Shen et.al.|[2604.12232](http://arxiv.org/abs/2604.12232)|null|
|**2026-04-13**|**The Salami Slicing Threat: Exploiting Cumulative Risks in LLM Systems**|Yihao Zhang et.al.|[2604.11309](http://arxiv.org/abs/2604.11309)|null|
|**2026-04-12**|**Latent Instruction Representation Alignment: defending against jailbreaks, backdoors and undesired knowledge in LLMs**|Eric Easley et.al.|[2604.10403](http://arxiv.org/abs/2604.10403)|null|
|**2026-04-11**|**Jailbreaking the Matrix: Nullspace Steering for Controlled Model Subversion**|Vishal Pramanik et.al.|[2604.10326](http://arxiv.org/abs/2604.10326)|null|
|**2026-04-11**|**Seeing No Evil: Blinding Large Vision-Language Models to Safety Instructions via Adversarial Attention Hijacking**|Jingru Li et.al.|[2604.10299](http://arxiv.org/abs/2604.10299)|null|
|**2026-05-07**|**Steered LLM Activations are Non-Surjective**|Aayush Mishra et.al.|[2604.09839](http://arxiv.org/abs/2604.09839)|null|
|**2026-04-10**|**Backdoors in RLVR: Jailbreak Backdoors in LLMs From Verifiable Reward**|Weiyang Guo et.al.|[2604.09748](http://arxiv.org/abs/2604.09748)|null|
|**2026-07-03**|**Large Language Models Generate Harmful Responses Using a Distinct Mechanism, Shared Across Harm Types**|Hadas Orgad et.al.|[2604.09544](http://arxiv.org/abs/2604.09544)|null|
|**2026-04-10**|**Mosaic: Multimodal Jailbreak against Closed-Source VLMs via Multi-View Ensemble Optimization**|Yuqin Lan et.al.|[2604.09253](http://arxiv.org/abs/2604.09253)|null|
|**2026-04-10**|**GRM: Utility-Aware Jailbreak Attacks on Audio LLMs via Gradient-Ratio Masking**|Yunqiang Wang et.al.|[2604.09222](http://arxiv.org/abs/2604.09222)|null|
|**2026-04-09**|**Silencing the Guardrails: Inference-Time Jailbreaking via Dynamic Contextual Representation Ablation**|Wenpeng Xing et.al.|[2604.07835](http://arxiv.org/abs/2604.07835)|null|
|**2026-04-09**|**TrajGuard: Streaming Hidden-state Trajectory Detection for Decoding-time Jailbreak Defense**|Cheng Liu et.al.|[2604.07727](http://arxiv.org/abs/2604.07727)|null|
|**2026-04-08**|**ADAG: Automatically Describing Attribution Graphs**|Aryaman Arora et.al.|[2604.07615](http://arxiv.org/abs/2604.07615)|null|
|**2026-04-08**|**TraceSafe: A Systematic Assessment of LLM Guardrails on Multi-Step Tool-Calling Trajectories**|Yen-Shan Chen et.al.|[2604.07223](http://arxiv.org/abs/2604.07223)|null|
|**2026-04-09**|**Making MLLMs Blind: Adversarial Smuggling Attacks in MLLM Content Moderation**|Zhiheng Li et.al.|[2604.06950](http://arxiv.org/abs/2604.06950)|null|
|**2026-04-06**|**SALLIE: Safeguarding Against Latent Language & Image Exploits**|Guy Azov et.al.|[2604.06247](http://arxiv.org/abs/2604.06247)|null|
|**2026-04-07**|**Exclusive Unlearning**|Mutsumi Sasaki et.al.|[2604.06154](http://arxiv.org/abs/2604.06154)|null|
|**2026-04-08**|**Reading Between the Pixels: An Inscriptive Jailbreak Attack on Text-to-Image Models**|Zonghao Ying et.al.|[2604.05853](http://arxiv.org/abs/2604.05853)|null|
|**2026-04-07**|**JailWAM: Jailbreaking World Action Models in Robot Control**|Hanqing Liu et.al.|[2604.05498](http://arxiv.org/abs/2604.05498)|null|
|**2026-04-06**|**Gradient-Controlled Decoding: A Safety Guardrail for LLMs with Dual-Anchor Steering**|Purva Chiniya et.al.|[2604.05179](http://arxiv.org/abs/2604.05179)|null|
|**2026-04-05**|**FreakOut-LLM: The Effect of Emotional Stimuli on Safety Alignment**|Daniel Kuznetsov et.al.|[2604.04992](http://arxiv.org/abs/2604.04992)|null|
|**2026-04-03**|**Generalization Limits of Reinforcement Learning Alignment**|Haruhi Shida et.al.|[2604.02652](http://arxiv.org/abs/2604.02652)|null|
|**2026-04-02**|**Understanding the Effects of Safety Unalignment on Large Language Models**|John T. Halloran et.al.|[2604.02574](http://arxiv.org/abs/2604.02574)|null|
|**2026-04-02**|**Low-Effort Jailbreak Attacks Against Text-to-Image Safety Filters**|Ahmed B Mustafa et.al.|[2604.01888](http://arxiv.org/abs/2604.01888)|null|
|**2026-05-27**|**CRaFT: Circuit-Guided Refusal Feature Selection via Cross-Layer Transcoders**|Su-Hyeon Kim et.al.|[2604.01604](http://arxiv.org/abs/2604.01604)|null|
|**2026-05-28**|**SelfGrader: LLM Jailbreak Detection via Anchored Token-Level Logits**|Zikai Zhang et.al.|[2604.01473](http://arxiv.org/abs/2604.01473)|null|
|**2026-04-03**|**Cooking Up Risks: Benchmarking and Reducing Food Safety Risks in Large Language Models**|Weidi Luo et.al.|[2604.01444](http://arxiv.org/abs/2604.01444)|null|
|**2026-04-04**|**ClawSafety: "Safe" LLMs, Unsafe Agents**|Bowen Wei et.al.|[2604.01438](http://arxiv.org/abs/2604.01438)|null|
|**2026-03-31**|**The Persistent Vulnerability of Aligned AI Systems**|Aengus Lynch et.al.|[2604.00324](http://arxiv.org/abs/2604.00324)|null|
|**2026-03-31**|**EnsembleSHAP: Faithful and Certifiably Robust Attribution for Random Subspace Method**|Yanting Wang et.al.|[2603.30034](http://arxiv.org/abs/2603.30034)|null|
|**2026-03-31**|**Performative Scenario Optimization**|Quanyan Zhu et.al.|[2603.29982](http://arxiv.org/abs/2603.29982)|null|
|**2026-03-30**|**Trojan-Speak: Bypassing Constitutional Classifiers with No Jailbreak Tax via Adversarial Finetuning**|Bilgehan Sel et.al.|[2603.29038](http://arxiv.org/abs/2603.29038)|null|
|**2026-03-28**|**GUARD-SLM: Token Activation-Based Defense Against Jailbreak Attacks for Small Language Models**|Md Jueal Mia et.al.|[2603.28817](http://arxiv.org/abs/2603.28817)|null|
|**2026-03-30**|**Adversarial Attacks on Multimodal Large Language Models: A Comprehensive Survey**|Bhavuk Jain et.al.|[2603.27918](http://arxiv.org/abs/2603.27918)|null|
|**2026-03-28**|**From Inference Routing to Agent Orchestration: Declarative Policy Compilation with Cross-Layer Verification**|Huamin Chen et.al.|[2603.27299](http://arxiv.org/abs/2603.27299)|null|
|**2026-03-26**|**Prompt Attack Detection with LLM-as-a-Judge and Mixture-of-Models**|Hieu Xuan Le et.al.|[2603.25176](http://arxiv.org/abs/2603.25176)|null|
|**2026-03-25**|**AI Security in the Foundation Model Era: A Comprehensive Survey from a Unified Perspective**|Zhenyi Wang et.al.|[2603.24857](http://arxiv.org/abs/2603.24857)|null|
|**2026-03-25**|**Analysing the Safety Pitfalls of Steering Vectors**|Yuxiao Li et.al.|[2603.24543](http://arxiv.org/abs/2603.24543)|null|
|**2026-05-29**|**Claudini: Autoresearch Discovers State-of-the-Art Adversarial Attack Algorithms for LLMs**|Alexander Panfilov et.al.|[2603.24511](http://arxiv.org/abs/2603.24511)|null|
|**2026-03-04**|**Internal Safety Collapse in Frontier Large Language Models**|Yutao Wu et.al.|[2603.23509](http://arxiv.org/abs/2603.23509)|null|
|**2026-03-24**|**Not All Tokens Are Created Equal: Query-Efficient Jailbreak Fuzzing for LLMs**|Wenyu Chen et.al.|[2603.23269](http://arxiv.org/abs/2603.23269)|null|
|**2026-03-24**|**SafeSeek: Universal Attribution of Safety Circuits in Language Models**|Miao Yu et.al.|[2603.23268](http://arxiv.org/abs/2603.23268)|null|
|**2026-03-24**|**TreeTeaming: Autonomous Red-Teaming of Vision-Language Models via Hierarchical Strategy Exploration**|Chunxiao Li et.al.|[2603.22882](http://arxiv.org/abs/2603.22882)|null|
|**2026-03-25**|**Principled Steering via Null-space Projection for Jailbreak Defense in Vision-Language Models**|Xingyu Zhu et.al.|[2603.22094](http://arxiv.org/abs/2603.22094)|null|
|**2026-03-23**|**SecureBreak -- A dataset towards safe and secure models**|Marco Arazzi et.al.|[2603.21975](http://arxiv.org/abs/2603.21975)|null|
|**2026-04-23**|**Structured Visual Narratives Undermine Safety Alignment in Multimodal Large Language Models**|Rui Yang Tan et.al.|[2603.21697](http://arxiv.org/abs/2603.21697)|null|
|**2026-04-08**|**The Workload-Router-Pool Architecture for LLM Inference Optimization: A Vision Paper from the vLLM Semantic Router Project**|Huamin Chen et.al.|[2603.21354](http://arxiv.org/abs/2603.21354)|null|
|**2026-03-26**|**JANUS: A Lightweight Framework for Jailbreaking Text-to-Image Models via Distribution Optimization**|Haolun Zheng et.al.|[2603.21208](http://arxiv.org/abs/2603.21208)|null|
|**2026-02-05**|**Visual Exclusivity Attacks: Automatic Multimodal Red Teaming via Agentic Planning**|Yunbei Zhang et.al.|[2603.20198](http://arxiv.org/abs/2603.20198)|null|
|**2026-03-20**|**Evolving Jailbreaks: Automated Multi-Objective Long-Tail Attacks on Large Language Models**|Wenjing Hong et.al.|[2603.20122](http://arxiv.org/abs/2603.20122)|null|
|**2026-03-19**|**A Framework for Formalizing LLM Agent Security**|Vincent Siu et.al.|[2603.19469](http://arxiv.org/abs/2603.19469)|null|
|**2026-02-21**|**When Prompt Optimization Becomes Jailbreaking: Adaptive Red-Teaming of Large Language Models**|Zafir Shamsi et.al.|[2603.19247](http://arxiv.org/abs/2603.19247)|null|
|**2026-06-30**|**On Optimizing Multimodal Jailbreaks for Spoken Language Models**|Aravind Krishnan et.al.|[2603.19127](http://arxiv.org/abs/2603.19127)|null|
|**2026-03-19**|**Prompt Control-Flow Integrity: A Priority-Aware Runtime Defense Against Prompt Injection in LLM Systems**|Md Takrim Ul Alam et.al.|[2603.18433](http://arxiv.org/abs/2603.18433)|null|
|**2026-03-18**|**Understanding and Defending VLM Jailbreaks via Jailbreak-Related Representation Shift**|Zhihua Wei et.al.|[2603.17372](http://arxiv.org/abs/2603.17372)|null|
|**2026-05-19**|**Contrastive Reasoning Alignment: Reinforcement Learning from Hidden Representations**|Haozheng Luo et.al.|[2603.17305](http://arxiv.org/abs/2603.17305)|null|
|**2026-03-17**|**Differential Harm Propensity in Personalized LLM Agents: The Curious Case of Mental Health Disclosure**|Caglar Yildirim et.al.|[2603.16734](http://arxiv.org/abs/2603.16734)|null|
|**2026-03-17**|**Structured Semantic Cloaking for Jailbreak Attacks on Large Language Models**|Xiaobing Sun et.al.|[2603.16192](http://arxiv.org/abs/2603.16192)|null|
|**2026-03-19**|**SIA: A Synthesize-Inject-Align Framework for Knowledge-Grounded and Secure E-commerce Search LLMs with Industrial Deployment**|Zhouwei Zhai et.al.|[2603.16137](http://arxiv.org/abs/2603.16137)|null|
|**2026-03-16**|**Evolving Contextual Safety in Multi-Modal Large Language Models via Inference-Time Self-Reflective Memory**|Ce Zhang et.al.|[2603.15800](http://arxiv.org/abs/2603.15800)|null|
|**2026-03-15**|**State-Dependent Safety Failures in Multi-Turn Language Model Interaction**|Pengcheng Li et.al.|[2603.15684](http://arxiv.org/abs/2603.15684)|null|
|**2026-03-04**|**Steering Frozen LLMs: Adaptive Social Alignment via Online Prompt Routing**|Zeyu Zhang et.al.|[2603.15647](http://arxiv.org/abs/2603.15647)|null|
|**2026-03-16**|**Amplification Effects in Test-Time Reinforcement Learning: Safety and Reasoning Vulnerabilities**|Vanshaj Khattar et.al.|[2603.15417](http://arxiv.org/abs/2603.15417)|null|
|**2026-03-16**|**SFCoT: Safer Chain-of-Thought via Active Safety Evaluation and Calibration**|Yu Pan et.al.|[2603.15397](http://arxiv.org/abs/2603.15397)|null|
|**2026-03-16**|**Directional Embedding Smoothing for Robust Vision Language Models**|Ye Wang et.al.|[2603.15259](http://arxiv.org/abs/2603.15259)|null|
|**2026-03-16**|**Two Birds, One Projection: Harmonizing Safety and Utility in LVLMs via Inference-time Feature Projection**|Yewon Han et.al.|[2603.14825](http://arxiv.org/abs/2603.14825)|null|
|**2026-03-15**|**Exposing Long-Tail Safety Failures in Large Language Models through Efficient Diverse Response Sampling**|Suvadeep Hajra et.al.|[2603.14355](http://arxiv.org/abs/2603.14355)|null|
|**2026-03-15**|**Activation Surgery: Jailbreaking White-box LLMs without Touching the Prompt**|Maël Jenny et.al.|[2603.14278](http://arxiv.org/abs/2603.14278)|null|
|**2026-03-15**|**Safety-Potential Pruning for Enhancing Safety Prompts Against VLM Jailbreaking Without Retraining**|Chongxin Li et.al.|[2603.14219](http://arxiv.org/abs/2603.14219)|null|
|**2026-03-14**|**Sirens' Whisper: Inaudible Near-Ultrasonic Jailbreaks of Speech-Driven LLMs**|Zijian Ling et.al.|[2603.13847](http://arxiv.org/abs/2603.13847)|null|
|**2026-05-12**|**Accelerating Suffix Jailbreak attacks with Prefix-Shared KV-cache**|Xinhai Wang et.al.|[2603.13420](http://arxiv.org/abs/2603.13420)|null|
|**2026-02-28**|**Pragma-VL: Towards a Pragmatic Arbitration of Safety and Helpfulness in MLLMs**|Ming Wen et.al.|[2603.13292](http://arxiv.org/abs/2603.13292)|null|
|**2026-03-12**|**Cascade: Composing Software-Hardware Attack Gadgets for Adversarial Threat Amplification in Compound AI Systems**|Sarbartha Banerjee et.al.|[2603.12023](http://arxiv.org/abs/2603.12023)|null|
|**2026-03-12**|**Deactivating Refusal Triggers: Understanding and Mitigating Overrefusal in Safety Alignment**|Zhiyu Xue et.al.|[2603.11388](http://arxiv.org/abs/2603.11388)|null|
|**2026-05-28**|**Jailbreak Scaling Laws for Large Language Models: Polynomial-Exponential Crossover**|Indranil Halder et.al.|[2603.11331](http://arxiv.org/abs/2603.11331)|null|
|**2026-03-18**|**Systematic Scaling Analysis of Jailbreak Attacks in Large Language Models**|Xiangwen Wang et.al.|[2603.11149](http://arxiv.org/abs/2603.11149)|null|
|**2026-03-19**|**WebWeaver: Breaking Topology Confidentiality in LLM Multi-Agent Systems with Stealthy Context-Based Inference**|Zixun Xiong et.al.|[2603.11132](http://arxiv.org/abs/2603.11132)|null|
|**2026-03-11**|**Risk-Adjusted Harm Scoring for Automated Red Teaming for LLMs in Financial Services**|Fabrizio Dimino et.al.|[2603.10807](http://arxiv.org/abs/2603.10807)|null|
|**2026-03-11**|**IH-Challenge: A Training Dataset to Improve Instruction Hierarchy on Frontier LLMs**|Chuan Guo et.al.|[2603.10521](http://arxiv.org/abs/2603.10521)|null|
|**2026-03-10**|**Multi-Stream Perturbation Attack: Breaking Safety Alignment of Thinking LLMs Through Concurrent Task Interference**|Fan Yang et.al.|[2603.10091](http://arxiv.org/abs/2603.10091)|null|
|**2026-03-10**|**ADVERSA: Measuring Multi-Turn Guardrail Degradation and Judge Reliability in Large Language Models**|Harry Owiredu-Ashley et.al.|[2603.10068](http://arxiv.org/abs/2603.10068)|null|
|**2026-03-10**|**Reasoning-Oriented Programming: Chaining Semantic Gadgets to Jailbreak Large Vision Language Models**|Quanchen Zou et.al.|[2603.09246](http://arxiv.org/abs/2603.09246)|null|
|**2026-03-09**|**The Struggle Between Continuation and Refusal: A Mechanistic Analysis of the Continuation-Triggered Jailbreak in LLMs**|Yonghong Deng et.al.|[2603.08234](http://arxiv.org/abs/2603.08234)|null|
|**2026-03-08**|**Models as Lego Builders: Assembling Malice from Benign Blocks via Semantic Blueprints**|Chenxi Li et.al.|[2603.07590](http://arxiv.org/abs/2603.07590)|null|
|**2026-03-07**|**Two Frames Matter: A Temporal Attack for Text-to-Video Model Jailbreaking**|Moyang Chen et.al.|[2603.07028](http://arxiv.org/abs/2603.07028)|null|
|**2026-03-15**|**A Coin Flip for Safety: LLM Judges Fail to Reliably Measure Adversarial Robustness**|Leo Schwinn et.al.|[2603.06594](http://arxiv.org/abs/2603.06594)|null|
|**2026-06-26**|**Proof-of-Guardrail in AI Agents and What (Not) to Trust from It**|Xisen Jin et.al.|[2603.05786](http://arxiv.org/abs/2603.05786)|null|
|**2026-03-13**|**Knowing without Acting: The Disentangled Geometry of Safety Mechanisms in Large Language Models**|Jinman Wu et.al.|[2603.05773](http://arxiv.org/abs/2603.05773)|null|
|**2026-03-13**|**Depth Charge: Jailbreak Large Language Models from Deep Safety Attention Heads**|Jinman Wu et.al.|[2603.05772](http://arxiv.org/abs/2603.05772)|null|
|**2026-05-14**|**Benchmark of Benchmarks: Unpacking Influence and Code Repository Quality in LLM Safety Benchmarks**|Junjie Chu et.al.|[2603.04459](http://arxiv.org/abs/2603.04459)|null|
|**2026-03-04**|**Efficient Refusal Ablation in LLM through Optimal Transport**|Geraldin Nanfack et.al.|[2603.04355](http://arxiv.org/abs/2603.04355)|null|
|**2026-03-03**|**TAO-Attack: Toward Advanced Optimization-Based Jailbreak Attacks for Large Language Models**|Zhi Xu et.al.|[2603.03081](http://arxiv.org/abs/2603.03081)|null|
|**2026-03-03**|**From Shallow to Deep: Pinning Semantic Intent via Causal GRPO**|Shuyi Zhou et.al.|[2603.02675](http://arxiv.org/abs/2603.02675)|null|
|**2026-03-03**|**SaFeR-ToolKit: Structured Reasoning via Virtual Tool Calling for Multimodal Safety**|Zixuan Xu et.al.|[2603.02635](http://arxiv.org/abs/2603.02635)|null|
|**2026-03-02**|**Ignore All Previous Instructions: Jailbreaking as a de-escalatory peace building practise to resist LLM social media bots**|Huw Day et.al.|[2603.01942](http://arxiv.org/abs/2603.01942)|null|
|**2026-03-02**|**Co-Evolutionary Multi-Modal Alignment via Structured Adversarial Evolution**|Guoxin Shi et.al.|[2603.01784](http://arxiv.org/abs/2603.01784)|null|
|**2026-03-02**|**Jailbreaking Embodied LLMs via Action-level Manipulation**|Xinyu Huang et.al.|[2603.01414](http://arxiv.org/abs/2603.01414)|null|
|**2026-03-01**|**JailNewsBench: Multi-Lingual and Regional Benchmark for Fake News Generation under Jailbreak Attacks**|Masahiro Kaneko et.al.|[2603.01291](http://arxiv.org/abs/2603.01291)|null|
|**2026-02-28**|**MIDAS: Multi-Image Dispersion and Semantic Reconstruction for Jailbreaking MLLMs**|Yilian Liu et.al.|[2603.00565](http://arxiv.org/abs/2603.00565)|null|
|**2026-06-02**|**Embracing Anisotropy: Turning Massive Activations into Interpretable Control Knobs for Large Language Models**|Youngji Roh et.al.|[2603.00029](http://arxiv.org/abs/2603.00029)|null|
|**2026-07-17**|**Jailbreak Foundry: From Papers to Runnable Attacks for Reproducible Benchmarking**|Zhicheng Fang et.al.|[2602.24009](http://arxiv.org/abs/2602.24009)|null|
|**2026-02-24**|**Detoxifying LLMs via Representation Erasure-Based Preference Optimization**|Nazanin Mohammadi Sepahvand et.al.|[2602.23391](http://arxiv.org/abs/2602.23391)|null|
|**2026-03-24**|**Obscure but Effective: Classical Chinese Jailbreak Prompt Optimization via Bio-Inspired Search**|Xun Huang et.al.|[2602.22983](http://arxiv.org/abs/2602.22983)|null|
|**2026-02-24**|**Analysis of LLMs Against Prompt Injection and Jailbreak Attacks**|Piyush Jaiswal et.al.|[2602.22242](http://arxiv.org/abs/2602.22242)|null|
|**2026-03-03**|**A Multi-Turn Framework for Evaluating AI Misuse in Fraud and Cybercrime Scenarios**|Kimberly T. Mai et.al.|[2602.21831](http://arxiv.org/abs/2602.21831)|null|
|**2026-02-24**|**Alignment-Weighted DPO: A principled reasoning approach to improve safety alignment**|Mengxuan Hu et.al.|[2602.21346](http://arxiv.org/abs/2602.21346)|null|
|**2026-02-11**|**@GrokSet: multi-party Human-LLM Interactions in Social Media**|Matteo Migliarini et.al.|[2602.21236](http://arxiv.org/abs/2602.21236)|null|
|**2026-03-01**|**VII: Visual Instruction Injection for Jailbreaking Image-to-Video Generation Models**|Bowen Zheng et.al.|[2602.20999](http://arxiv.org/abs/2602.20999)|null|
|**2026-02-09**|**CAGE: A Framework for Culturally Adaptive Red-Teaming Benchmark Generation**|Chaeyun Kim et.al.|[2602.20170](http://arxiv.org/abs/2602.20170)|null|
|**2026-02-23**|**Beyond the Binary: A nuanced path for open-weight advanced AI**|Bengüsu Özcan et.al.|[2602.19682](http://arxiv.org/abs/2602.19682)|null|
|**2026-02-23**|**Hiding in Plain Text: Detecting Concealed Jailbreaks via Activation Disentanglement**|Amirhossein Farzam et.al.|[2602.19396](http://arxiv.org/abs/2602.19396)|null|
|**2026-02-21**|**MANATEE: Inference-Time Lightweight Diffusion Based Safety Defense for LLMs**|Chun Yan Ryan Kan et.al.|[2602.18782](http://arxiv.org/abs/2602.18782)|null|
|**2026-06-11**|**FENCE: A Financial and Multimodal Jailbreak Detection Dataset**|Mirae Kim et.al.|[2602.18154](http://arxiv.org/abs/2602.18154)|null|
|**2026-02-19**|**Fail-Closed Alignment for Large Language Models**|Zachary Coalson et.al.|[2602.16977](http://arxiv.org/abs/2602.16977)|null|
|**2026-02-18**|**Mind the GAP: Text Safety Does Not Transfer to Tool-Call Safety in LLM Agents**|Arnold Cartagena et.al.|[2602.16943](http://arxiv.org/abs/2602.16943)|null|
|**2026-02-18**|**DeepContext: Stateful Real-Time Detection of Multi-Turn Adversarial Intent Drift in LLMs**|Justin Albrethsen et.al.|[2602.16935](http://arxiv.org/abs/2602.16935)|null|
|**2026-06-12**|**NeST: Neuron Selective Tuning for LLM Safety**|Sasha Behrouzi et.al.|[2602.16835](http://arxiv.org/abs/2602.16835)|null|
|**2026-02-18**|**IndicJR: A Judge-Free Benchmark of Jailbreak Robustness in South Asian Languages**|Priyaranjan Pattnayak et.al.|[2602.16832](http://arxiv.org/abs/2602.16832)|null|
|**2026-02-18**|**The Vulnerability of LLM Rankers to Prompt Injection Attacks**|Yu Yin et.al.|[2602.16752](http://arxiv.org/abs/2602.16752)|null|
|**2026-04-23**|**Intent Laundering: AI Safety Datasets Are Not What They Seem**|Shahriar Golchin et.al.|[2602.16729](http://arxiv.org/abs/2602.16729)|null|
|**2026-02-18**|**Recursive language models for jailbreak detection: a procedural defense for tool-augmented agents**|Doron Shavit et.al.|[2602.16520](http://arxiv.org/abs/2602.16520)|null|
|**2026-06-07**|**Helpful to a Fault: Measuring Illicit Assistance in Multi-Turn, Multilingual LLM Agents**|Nivya Talokar et.al.|[2602.16346](http://arxiv.org/abs/2602.16346)|null|
|**2026-02-18**|**Boundary Point Jailbreaking of Black-Box LLMs**|Xander Davies et.al.|[2602.15001](http://arxiv.org/abs/2602.15001)|null|
|**2026-02-16**|**Exposing the Systematic Vulnerability of Open-Weight Models to Prefill Attacks**|Lukas Struppek et.al.|[2602.14689](http://arxiv.org/abs/2602.14689)|null|
|**2026-05-28**|**Multi-Turn Adaptive Prompting Attack on Large Vision-Language Models**|In Chong Choi et.al.|[2602.14399](http://arxiv.org/abs/2602.14399)|null|
|**2026-02-16**|**A Trajectory-Based Safety Audit of Clawdbot (OpenClaw)**|Tianyu Chen et.al.|[2602.14364](http://arxiv.org/abs/2602.14364)|null|
|**2026-02-15**|**When Benchmarks Lie: Evaluating Malicious Prompt Classifiers Under True Distribution Shift**|Max Fomin et.al.|[2602.14161](http://arxiv.org/abs/2602.14161)|null|
|**2026-02-14**|**AISA: Awakening Intrinsic Safety Awareness in Large Language Models against Jailbreak Attacks**|Weiming Song et.al.|[2602.13547](http://arxiv.org/abs/2602.13547)|null|
|**2026-02-10**|**Detecting Jailbreak Attempts in Clinical Training LLMs Through Automated Linguistic Feature Extraction**|Tri Nguyen et.al.|[2602.13321](http://arxiv.org/abs/2602.13321)|null|
|**2026-02-05**|**ProMoral-Bench: Evaluating Prompting Strategies for Moral Reasoning and Safety in LLMs**|Rohan Subramanian Thomas et.al.|[2602.13274](http://arxiv.org/abs/2602.13274)|null|
|**2026-01-29**|**Stay in Character, Stay Safe: Dual-Cycle Adversarial Self-Evolution for Safety Role-Playing Agents**|Mingyang Liao et.al.|[2602.13234](http://arxiv.org/abs/2602.13234)|null|
|**2026-06-27**|**Sparse Autoencoders are Capable LLM Jailbreak Mitigators**|Yannick Assogba et.al.|[2602.12418](http://arxiv.org/abs/2602.12418)|null|
|**2026-02-20**|**Jailbreaking Leaves a Trace: Understanding and Detecting Jailbreak Attacks from Internal Representations of Large Language Models**|Sri Durga Sai Sowmya Kadali et.al.|[2602.11495](http://arxiv.org/abs/2602.11495)|null|
|**2025-12-08**|**Response-Based Knowledge Distillation for Multilingual Jailbreak Prevention Unwittingly Compromises Safety**|Max Zhang et.al.|[2602.11157](http://arxiv.org/abs/2602.11157)|null|
|**2026-02-11**|**Safety Recovery in Reasoning Models Is Only a Few Early Steering Steps Away**|Soumya Suvra Ghosal et.al.|[2602.11096](http://arxiv.org/abs/2602.11096)|null|
|**2026-06-26**|**When the Prompt Becomes Visual: Vision-Centric Jailbreak Attacks for Large Image Editing Models**|Jiacheng Hou et.al.|[2602.10179](http://arxiv.org/abs/2602.10179)|null|
|**2026-02-09**|**Red-teaming the Multimodal Reasoning: Jailbreaking Vision-Language Models via Cross-modal Entanglement Attacks**|Yu Yan et.al.|[2602.10148](http://arxiv.org/abs/2602.10148)|null|
|**2026-02-10**|**Stop Testing Attacks, Start Diagnosing Defenses: The Four-Checkpoint Framework Reveals Where LLM Safety Breaks**|Hayfa Dhahbi et.al.|[2602.09629](http://arxiv.org/abs/2602.09629)|null|
|**2026-02-09**|**Large Language Lobotomy: Jailbreaking Mixture-of-Experts via Expert Silencing**|Jona te Lintelo et.al.|[2602.08741](http://arxiv.org/abs/2602.08741)|null|
|**2026-02-08**|**Robustness of Vision Language Models Against Split-Image Harmful Input Attacks**|Md Rafi Ur Rashid et.al.|[2602.08136](http://arxiv.org/abs/2602.08136)|null|
|**2026-02-08**|**Efficient and Adaptable Detection of Malicious LLM Prompts via Bootstrap Aggregation**|Shayan Ali Hassan et.al.|[2602.08062](http://arxiv.org/abs/2602.08062)|null|
|**2026-02-13**|**ShallowJail: Steering Jailbreaks against Large Language Models**|Shang Liu et.al.|[2602.07107](http://arxiv.org/abs/2602.07107)|null|
|**2026-06-02**|**TamperBench: Systematically Stress-Testing LLM Safety Under Fine-Tuning and Tampering**|Saad Hossain et.al.|[2602.06911](http://arxiv.org/abs/2602.06911)|null|
|**2026-02-06**|**SEMA: Simple yet Effective Learning for Multi-Turn Jailbreak Attacks**|Mingqian Feng et.al.|[2602.06854](http://arxiv.org/abs/2602.06854)|null|
|**2026-02-06**|**TrapSuffix: Proactive Defense Against Adversarial Suffixes in Jailbreaking**|Mengyao Du et.al.|[2602.06630](http://arxiv.org/abs/2602.06630)|null|
|**2026-02-06**|**TrailBlazer: History-Guided Reinforcement Learning for Black-Box LLM Jailbreaking**|Sung-Hoon Yoon et.al.|[2602.06440](http://arxiv.org/abs/2602.06440)|null|
|**2026-02-05**|**Steering Safely or Off a Cliff? Rethinking Specificity and Robustness in Inference-Time Interventions**|Navita Goyal et.al.|[2602.06256](http://arxiv.org/abs/2602.06256)|null|
|**2026-06-10**|**Learning to Inject: Automated Prompt Injection via Reinforcement Learning**|Xin Chen et.al.|[2602.05746](http://arxiv.org/abs/2602.05746)|null|
|**2026-02-26**|**Detecting Misbehaviors of Large Vision-Language Models by Evidential Uncertainty Quantification**|Tao Huang et.al.|[2602.05535](http://arxiv.org/abs/2602.05535)|null|
|**2026-02-06**|**Causal Front-Door Adjustment for Robust Jailbreak Attacks on LLMs**|Yao Zhou et.al.|[2602.05444](http://arxiv.org/abs/2602.05444)|null|
|**2026-02-11**|**Copyright Detective: A Forensic System to Evidence LLMs Flickering Copyright Leakage Risks**|Guangwei Zhang et.al.|[2602.05252](http://arxiv.org/abs/2602.05252)|null|
|**2026-02-03**|**Steering Externalities: Benign Activation Steering Unintentionally Increases Jailbreak Risk for Large Language Models**|Chen Xiong et.al.|[2602.04896](http://arxiv.org/abs/2602.04896)|null|
|**2026-01-31**|**A Causal Perspective for Enhancing Jailbreak Attack and Defense**|Licheng Pan et.al.|[2602.04893](http://arxiv.org/abs/2602.04893)|null|
|**2026-02-04**|**Trust The Typical**|Debargha Ganguly et.al.|[2602.04581](http://arxiv.org/abs/2602.04581)|null|
|**2026-04-04**|**RASA: Routing-Aware Safety Alignment for Mixture-of-Experts Models**|Jiacheng Liang et.al.|[2602.04448](http://arxiv.org/abs/2602.04448)|null|
|**2026-02-04**|**How Few-shot Demonstrations Affect Prompt-based Defenses Against LLM Jailbreak Attacks**|Yanshu Wang et.al.|[2602.04294](http://arxiv.org/abs/2602.04294)|null|
|**2026-02-04**|**RAPO: Risk-Aware Preference Optimization for Generalizable Safe Reasoning**|Zeming Wei et.al.|[2602.04224](http://arxiv.org/abs/2602.04224)|null|
|**2026-02-04**|**The Missing Half: Unveiling Training-time Implicit Safety Risks Beyond Deployment**|Zhexin Zhang et.al.|[2602.04196](http://arxiv.org/abs/2602.04196)|null|
|**2026-04-13**|**Risk Awareness Injection: Calibrating Vision-Language Models for Safety without Compromising Utility**|Mengxuan Wang et.al.|[2602.03402](http://arxiv.org/abs/2602.03402)|null|
|**2026-04-30**|**Beyond Suffixes: Token Position in GCG Adversarial Attacks on Large Language Models**|Hicham Eddoubi et.al.|[2602.03265](http://arxiv.org/abs/2602.03265)|null|
|**2026-02-03**|**Is It Possible to Make Chatbots Virtuous? Investigating a Virtue-Based Design Methodology Applied to LLMs**|Matthew P. Lad et.al.|[2602.03155](http://arxiv.org/abs/2602.03155)|null|
|**2026-02-02**|**Monotonicity as an Architectural Bias for Robust Language Models**|Patrick Cooper et.al.|[2602.02686](http://arxiv.org/abs/2602.02686)|null|
|**2026-06-05**|**Step-Wise Refusal Dynamics in Autoregressive and Diffusion Language Models**|Eliron Rahimi et.al.|[2602.02600](http://arxiv.org/abs/2602.02600)|null|
|**2026-05-29**|**The Alignment Curse: Modality Alignment Supercharges Audio Attacks via Text Transfer**|Yupeng Chen et.al.|[2602.02557](http://arxiv.org/abs/2602.02557)|null|
|**2026-02-02**|**David vs. Goliath: Verifiable Agent-to-Agent Jailbreaking via Reinforcement Learning**|Samuel Nellessen et.al.|[2602.02395](http://arxiv.org/abs/2602.02395)|null|
|**2026-05-12**|**RACC: Representation-Aware Coverage Criteria for LLM Safety Testing**|Zeming Wei et.al.|[2602.02280](http://arxiv.org/abs/2602.02280)|null|
|**2026-03-23**|**Concept-Based Dictionary Learning for Inference-Time Safety in Vision Language Action Models**|Siqi Wen et.al.|[2602.01834](http://arxiv.org/abs/2602.01834)|null|
|**2026-02-02**|**Expected Harm: Rethinking Safety Evaluation of (Mis)Aligned LLMs**|Yen-Shan Chen et.al.|[2602.01600](http://arxiv.org/abs/2602.01600)|null|
|**2026-02-02**|**Provable Defense Framework for LLM Jailbreaks via Noise-Augumented Alignment**|Zehua Cheng et.al.|[2602.01587](http://arxiv.org/abs/2602.01587)|null|
|**2026-02-01**|**Toward Universal and Transferable Jailbreak Attacks on Vision-Language Models**|Kaiyuan Cui et.al.|[2602.01025](http://arxiv.org/abs/2602.01025)|null|
|**2026-01-31**|**Jailbreaking LLMs via Calibration**|Yuxuan Lu et.al.|[2602.00619](http://arxiv.org/abs/2602.00619)|null|
|**2026-01-31**|**Text is All You Need for Vision-Language Model Jailbreaking**|Yihang Chen et.al.|[2602.00420](http://arxiv.org/abs/2602.00420)|null|
|**2026-04-02**|**Safer by Diffusion, Broken by Context: Diffusion LLM's Safety Blessing and Its Failure Mode**|Zeyuan He et.al.|[2602.00388](http://arxiv.org/abs/2602.00388)|null|
|**2026-01-30**|**Now You Hear Me: Audio Narrative Attacks Against Large Audio-Language Models**|Ye Yu et.al.|[2601.23255](http://arxiv.org/abs/2601.23255)|null|
|**2026-01-30**|**Character as a Latent Variable in Large Language Models: A Mechanistic Account of Emergent Misalignment and Conditional Safety Failures**|Yanghao Su et.al.|[2601.23081](http://arxiv.org/abs/2601.23081)|null|
|**2026-02-08**|**Statistical Estimation of Adversarial Risk in Large Language Models under Best-of-N Sampling**|Mingqian Feng et.al.|[2601.22636](http://arxiv.org/abs/2601.22636)|null|
|**2026-01-29**|**Jailbreaks on Vision Language Model via Multimodal Reasoning**|Aarush Noheria et.al.|[2601.22398](http://arxiv.org/abs/2601.22398)|null|
|**2026-07-10**|**Hair-Trigger Alignment: Black-Box Evaluation Cannot Guarantee Post-Update Alignment**|Yavuz Bakman et.al.|[2601.22313](http://arxiv.org/abs/2601.22313)|null|
|**2026-01-29**|**A Systematic Literature Review on LLM Defenses Against Prompt Injection and Jailbreaking: Expanding NIST Taxonomy**|Pedro H. Barcha Correia et.al.|[2601.22240](http://arxiv.org/abs/2601.22240)|null|
|**2026-01-19**|**In Vino Veritas and Vulnerabilities: Examining LLM Safety via Drunk Language Inducement**|Anudeex Shetty et.al.|[2601.22169](http://arxiv.org/abs/2601.22169)|null|
|**2026-01-28**|**ICON: Intent-Context Coupling for Efficient Multi-Turn Jailbreak Attack**|Xingwei Lin et.al.|[2601.20903](http://arxiv.org/abs/2601.20903)|null|
|**2026-01-27**|**RvB: Automating AI System Hardening via Iterative Red-Blue Games**|Lige Huang et.al.|[2601.19726](http://arxiv.org/abs/2601.19726)|null|
|**2026-05-04**|**LLM-VA: Resolving the Jailbreak-Overrefusal Trade-off via Vector Alignment**|Haonan Zhang et.al.|[2601.19487](http://arxiv.org/abs/2601.19487)|null|
|**2026-01-26**|**Malicious Repurposing of Open Science Artefacts by Using Large Language Models**|Zahra Hashemi et.al.|[2601.18998](http://arxiv.org/abs/2601.18998)|null|
|**2026-01-26**|**Comparison requires valid measurement: Rethinking attack success rate comparisons in AI red teaming**|Alexandra Chouldechova et.al.|[2601.18076](http://arxiv.org/abs/2601.18076)|null|
|**2026-01-14**|**Beyond Simulations: What 20,000 Real Conversations Reveal About Mental Health AI Safety**|Caitlin A. Stamatis et.al.|[2601.17003](http://arxiv.org/abs/2601.17003)|null|
|**2026-01-23**|**SafeThinker: Reasoning about Risk to Deepen Safety Beyond Shallow Alignment**|Xianya Fang et.al.|[2601.16506](http://arxiv.org/abs/2601.16506)|null|
|**2026-01-23**|**Persona Jailbreaking in Large Language Models**|Jivnesh Sandhan et.al.|[2601.16466](http://arxiv.org/abs/2601.16466)|null|
|**2026-01-22**|**Attributing and Exploiting Safety Vectors through Global Optimization in Large Language Models**|Fengheng Chu et.al.|[2601.15801](http://arxiv.org/abs/2601.15801)|null|
|**2026-01-22**|**Improving Methodologies for LLM Evaluations Across Global Languages**|Akriti Vij et.al.|[2601.15706](http://arxiv.org/abs/2601.15706)|null|
|**2026-01-22**|**Beyond Visual Safety: Jailbreaking Multimodal Large Language Models for Harmful Image Generation via Semantic-Agnostic Inputs**|Mingyu Yu et.al.|[2601.15698](http://arxiv.org/abs/2601.15698)|null|
|**2026-01-20**|**RECAP: A Resource-Efficient Method for Adversarial Prompting in Large Language Models**|Rishit Chugh et.al.|[2601.15331](http://arxiv.org/abs/2601.15331)|null|
|**2026-05-13**|**Sockpuppetting: Jailbreaking LLMs by Combining Prefilling with Optimization**|Asen Dotsinski et.al.|[2601.13359](http://arxiv.org/abs/2601.13359)|null|
|**2026-01-19**|**Ethical Risks in Deploying Large Language Models: An Evaluation of Medical Ethics Jailbreaking**|Chutian Huang et.al.|[2601.12652](http://arxiv.org/abs/2601.12652)|null|
|**2026-01-18**|**TrojanPraise: Jailbreak LLMs via Benign Fine-Tuning**|Zhixin Xie et.al.|[2601.12460](http://arxiv.org/abs/2601.12460)|null|
|**2026-03-19**|**AJAR: Adaptive Jailbreak Architecture for Red-teaming**|Yipu Dou et.al.|[2601.10971](http://arxiv.org/abs/2601.10971)|null|
|**2026-01-15**|**Be Your Own Red Teamer: Safety Alignment via Self-Play and Reflective Experience Replay**|Hao Wang et.al.|[2601.10589](http://arxiv.org/abs/2601.10589)|null|
|**2026-01-30**|**Defending Large Language Models Against Jailbreak Attacks via In-Decoding Safety-Awareness Probing**|Yinzhi Zhao et.al.|[2601.10543](http://arxiv.org/abs/2601.10543)|null|
|**2026-01-15**|**The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models**|Christina Lu et.al.|[2601.10387](http://arxiv.org/abs/2601.10387)|null|
|**2026-01-15**|**The Straight and Narrow: Do LLMs Possess an Internal Moral Path?**|Luoming Hu et.al.|[2601.10307](http://arxiv.org/abs/2601.10307)|null|
|**2026-01-15**|**Understanding and Preserving Safety in Fine-Tuned LLMs**|Jiawen Zhang et.al.|[2601.10141](http://arxiv.org/abs/2601.10141)|null|
|**2026-02-10**|**The Promptware Kill Chain: How Prompt Injections Gradually Evolved Into a Multistep Malware Delivery Mechanism**|Oleg Brodt et.al.|[2601.09625](http://arxiv.org/abs/2601.09625)|null|
|**2026-01-14**|**SpatialJB: How Text Distribution Art Becomes the "Jailbreak Key" for LLM Guardrails**|Zhiyi Mou et.al.|[2601.09321](http://arxiv.org/abs/2601.09321)|null|
|**2026-01-16**|**From Adversarial Poetry to Adversarial Tales: An Interpretability Research Agenda**|Piercosma Bisconti et.al.|[2601.08837](http://arxiv.org/abs/2601.08837)|null|
|**2026-01-13**|**BenchOverflow: Measuring Overflow in Large Language Models via Plain-Text Prompts**|Erin Feiglin et.al.|[2601.08490](http://arxiv.org/abs/2601.08490)|null|
|**2026-01-13**|**YaPO: Learnable Sparse Activation Steering Vectors for Domain Adaptation**|Abdelaziz Bounhar et.al.|[2601.08441](http://arxiv.org/abs/2601.08441)|null|
|**2026-01-09**|**FinVault: Benchmarking Financial Agent Safety in Execution-Grounded Environments**|Zhi Yang et.al.|[2601.07853](http://arxiv.org/abs/2601.07853)|null|
|**2026-01-12**|**MacPrompt: Maraconic-guided Jailbreak against Text-to-Image Models**|Xi Ye et.al.|[2601.07141](http://arxiv.org/abs/2601.07141)|null|
|**2026-01-09**|**The Echo Chamber Multi-Turn LLM Jailbreak**|Ahmad Alobaid et.al.|[2601.05742](http://arxiv.org/abs/2601.05742)|null|
|**2026-01-09**|**PII-VisBench: Evaluating Personally Identifiable Information Safety in Vision Language Models Along a Continuum of Visibility**|G M Shahariar et.al.|[2601.05739](http://arxiv.org/abs/2601.05739)|null|
|**2026-01-09**|**Jailbreaking Large Language Models through Iterative Tool-Disguised Attacks via Reinforcement Learning**|Zhaoqi Wang et.al.|[2601.05466](http://arxiv.org/abs/2601.05466)|null|
|**2026-01-09**|**Knowledge-Driven Multi-Turn Jailbreaking on Large Language Models**|Songze Li et.al.|[2601.05445](http://arxiv.org/abs/2601.05445)|null|
|**2026-01-08**|**Multi-turn Jailbreaking Attack in Multi-Modal Large Language Models**|Badhan Chandra Das et.al.|[2601.05339](http://arxiv.org/abs/2601.05339)|null|
|**2026-05-29**|**$PC^2$ : Politically Controversial Content Generation via Jailbreaking Attacks on GPT-based Text-to-Image Models**|Wonwoo Choi et.al.|[2601.05150](http://arxiv.org/abs/2601.05150)|null|
|**2026-01-08**|**Constitutional Classifiers++: Efficient Production-Grade Defenses against Universal Jailbreaks**|Hoagy Cunningham et.al.|[2601.04603](http://arxiv.org/abs/2601.04603)|null|
|**2026-06-21**|**Safety Is Not Universal: The Selective Safety Trap in LLM Alignment**|Iago Alves Brito et.al.|[2601.04389](http://arxiv.org/abs/2601.04389)|null|
|**2025-12-05**|**The Forgotten Shield: Safety Grafting in Parameter-Space for Medical MLLMs**|Jiale Zhao et.al.|[2601.04199](http://arxiv.org/abs/2601.04199)|null|
|**2026-01-07**|**HoneyTrap: Deceiving Large Language Model Attackers to Honeypot Traps with Resilient Multi-Agent Defense**|Siyuan Li et.al.|[2601.04034](http://arxiv.org/abs/2601.04034)|null|
|**2026-02-24**|**What Matters For Safety Alignment?**|Xing Li et.al.|[2601.03868](http://arxiv.org/abs/2601.03868)|null|
|**2026-01-07**|**ALERT: Zero-shot LLM Jailbreak Detection via Internal Discrepancy Amplification**|Xiao Lin et.al.|[2601.03600](http://arxiv.org/abs/2601.03600)|null|
|**2026-01-07**|**Jailbreaking LLMs & VLMs: Mechanisms, Evaluation, and Unified Defense**|Zejian Chen et.al.|[2601.03594](http://arxiv.org/abs/2601.03594)|null|
|**2026-01-07**|**STAR-S: Improving Safety Alignment through Self-Taught Reasoning on Safety Rules**|Di Wu et.al.|[2601.03537](http://arxiv.org/abs/2601.03537)|null|
|**2026-01-06**|**Jailbreaking LLMs Without Gradients or Priors: Effective and Transferable Attacks**|Zhakshylyk Nurlanov et.al.|[2601.03420](http://arxiv.org/abs/2601.03420)|null|
|**2026-04-16**|**GAMBIT: A Gamified Jailbreak Framework for Multimodal Large Language Models**|Xiangdong Hu et.al.|[2601.03416](http://arxiv.org/abs/2601.03416)|null|
|**2026-01-06**|**TRYLOCK: Defense-in-Depth Against LLM Jailbreaks via Layered Preference and Representation Engineering**|Scott Thornton et.al.|[2601.03300](http://arxiv.org/abs/2601.03300)|null|
|**2026-01-04**|**How Real is Your Jailbreak? Fine-grained Jailbreak Evaluation with Anchored Reference**|Songyang Liu et.al.|[2601.03288](http://arxiv.org/abs/2601.03288)|null|
|**2026-03-19**|**A Multi-Perspective Benchmark and Moderation Model for Evaluating Safety and Adversarial Robustness**|Naseem Machlovi et.al.|[2601.03273](http://arxiv.org/abs/2601.03273)|null|
|**2025-12-18**|**Jailbreak-Zero: A Path to Pareto Optimal Red Teaming for Large Language Models**|Kai Hu et.al.|[2601.03265](http://arxiv.org/abs/2601.03265)|null|
|**2026-01-06**|**JPU: Bridging Jailbreak Defense and Unlearning via On-Policy Path Rectification**|Xi Wang et.al.|[2601.03005](http://arxiv.org/abs/2601.03005)|null|
|**2026-01-06**|**Adversarial Contrastive Learning for LLM Quantization Attacks**|Dinghong Song et.al.|[2601.02680](http://arxiv.org/abs/2601.02680)|null|
|**2026-01-06**|**Extracting books from production language models**|Ahmed Ahmed et.al.|[2601.02671](http://arxiv.org/abs/2601.02671)|null|
|**2026-04-08**|**Break Me If You Can: Self-Jailbreaking of Aligned LLMs via Lexical Insertion Prompting**|Devang Kulshreshtha et.al.|[2601.02670](http://arxiv.org/abs/2601.02670)|null|
|**2025-12-17**|**Trust in LLM-controlled Robotics: a Survey of Security Threats, Defenses and Challenges**|Xinyu Huang et.al.|[2601.02377](http://arxiv.org/abs/2601.02377)|null|
|**2026-01-05**|**Exploring Approaches for Detecting Memorization of Recommender System Data in Large Language Models**|Antonio Colacicco et.al.|[2601.02002](http://arxiv.org/abs/2601.02002)|null|
|**2026-01-22**|**Crafting Adversarial Inputs for Large Vision-Language Models Using Black-Box Optimization**|Jiwei Guan et.al.|[2601.01747](http://arxiv.org/abs/2601.01747)|null|
|**2026-05-27**|**JMedEthicBench: A Multi-Turn Conversational Benchmark for Evaluating Medical Safety in Japanese Large Language Models**|Junyu Liu et.al.|[2601.01627](http://arxiv.org/abs/2601.01627)|null|
|**2026-01-10**|**OpenRT: An Open-Source Red Teaming Framework for Multimodal LLMs**|Xin Wang et.al.|[2601.01592](http://arxiv.org/abs/2601.01592)|null|
|**2026-01-02**|**Emoji-Based Jailbreaking of Large Language Models**|M P V S Gopinadh et.al.|[2601.00936](http://arxiv.org/abs/2601.00936)|null|
|**2025-12-30**|**The Silicon Psyche: Anthropomorphic Vulnerabilities in Large Language Models**|Giuseppe Canale et.al.|[2601.00867](http://arxiv.org/abs/2601.00867)|null|
|**2026-01-01**|**Defensive M2S: Training Guardrail Models on Compressed Multi-turn Conversations**|Hyunjun Kim et.al.|[2601.00454](http://arxiv.org/abs/2601.00454)|null|
|**2026-01-01**|**Overlooked Safety Vulnerability in LLMs: Malicious Intelligent Optimization Algorithm Request and its Jailbreak**|Haoran Gu et.al.|[2601.00213](http://arxiv.org/abs/2601.00213)|null|
|**2025-12-30**|**Jailbreaking Attacks vs. Content Safety Filters: How Far Are We in the LLM Safety Arms Race?**|Yuan Xin et.al.|[2512.24044](http://arxiv.org/abs/2512.24044)|null|
|**2025-12-29**|**EquaCode: A Multi-Strategy Jailbreak Approach for Large Language Models via Equation Solving and Code Completion**|Zhen Liang et.al.|[2512.23173](http://arxiv.org/abs/2512.23173)|null|
|**2025-12-29**|**Multi-Agent Framework for Threat Mitigation and Resilience in AI-Based Systems**|Armstrong Foundjem et.al.|[2512.23132](http://arxiv.org/abs/2512.23132)|null|
|**2025-12-24**|**Casting a SPELL: Sentence Pairing Exploration for LLM Limitation-breaking**|Yifan Huang et.al.|[2512.21236](http://arxiv.org/abs/2512.21236)|null|
|**2026-04-14**|**ChatGPT: Excellent Paper! Accept It. Editor: Imposter Found! Review Rejected**|Kanchon Gharami et.al.|[2512.20405](http://arxiv.org/abs/2512.20405)|null|
|**2026-01-05**|**AprielGuard**|Jaykumar Kasundra et.al.|[2512.20293](http://arxiv.org/abs/2512.20293)|null|
|**2025-12-23**|**Odysseus: Jailbreaking Commercial Multimodal LLM-integrated Systems via Dual Steganography**|Songze Li et.al.|[2512.20168](http://arxiv.org/abs/2512.20168)|null|
|**2026-06-13**|**Do You Really Need a GPU to Guard Your LLM? CPU-Class Classifiers and Multi-Stage Pipelines for Safety Enforcement at Scale**|Vasudev Majhi et.al.|[2512.19011](http://arxiv.org/abs/2512.19011)|null|
|**2025-12-21**|**MEEA: Mere Exposure Effect-Driven Confrontational Optimization for LLM Jailbreaking**|Jianyi Zhang et.al.|[2512.18755](http://arxiv.org/abs/2512.18755)|null|
|**2025-12-20**|**Breaking Minds, Breaking Systems: Jailbreaking Large Language Models via Human-like Psychological Manipulation**|Zehao Liu et.al.|[2512.18244](http://arxiv.org/abs/2512.18244)|null|
|**2025-12-18**|**MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval**|Saksham Sahai Srivastava et.al.|[2512.16962](http://arxiv.org/abs/2512.16962)|null|
|**2025-12-14**|**Auto-Tuning Safety Guardrails for Black-Box Large Language Models**|Perry Abdulkadir et.al.|[2512.15782](http://arxiv.org/abs/2512.15782)|null|
|**2025-12-17**|**Predictive Concept Decoders: Training Scalable End-to-End Interpretability Assistants**|Vincent Huang et.al.|[2512.15712](http://arxiv.org/abs/2512.15712)|null|
|**2025-12-17**|**Adversarial versification in portuguese as a jailbreak operator in LLMs**|Joao Queiroz et.al.|[2512.15353](http://arxiv.org/abs/2512.15353)|null|
|**2025-12-14**|**One Leak Away: How Pretrained Model Exposure Amplifies Jailbreak Risks in Finetuned LLMs**|Yixin Tan et.al.|[2512.14751](http://arxiv.org/abs/2512.14751)|null|
|**2025-12-14**|**The Laminar Flow Hypothesis: Detecting Jailbreaks via Semantic Turbulence in Large Language Models**|Md. Hasib Ur Rahman et.al.|[2512.13741](http://arxiv.org/abs/2512.13741)|null|
|**2025-12-05**|**Safe2Harm: Semantic Isomorphism Attacks for Jailbreaking Large Language Models**|Fan Yang et.al.|[2512.13703](http://arxiv.org/abs/2512.13703)|null|
|**2026-04-20**|**Rethinking Jailbreak Detection of Large Vision Language Models with Representational Contrastive Scoring**|Peichun Hua et.al.|[2512.12069](http://arxiv.org/abs/2512.12069)|null|
|**2026-03-24**|**Metaphor-based Jailbreak Attacks on Text-to-Image Models**|Chenyu Zhang et.al.|[2512.10766](http://arxiv.org/abs/2512.10766)|null|
|**2026-01-06**|**When Reject Turns into Accept: Quantifying the Vulnerability of LLM-Based Scientific Reviewers to Indirect Prompt Injection**|Devanshu Sahoo et.al.|[2512.10449](http://arxiv.org/abs/2512.10449)|null|
|**2026-02-03**|**How to Trick Your AI TA: A Systematic Study of Academic Jailbreaking in LLM Code Evaluation**|Devanshu Sahoo et.al.|[2512.10415](http://arxiv.org/abs/2512.10415)|null|
|**2025-12-10**|**Black-Box Behavioral Distillation Breaks Safety Alignment in Medical LLMs**|Sohely Jahan et.al.|[2512.09403](http://arxiv.org/abs/2512.09403)|null|
|**2026-07-16**|**CluCERT: Certifying LLM Robustness via Clustering-Guided Denoising Smoothing**|Zixia Wang et.al.|[2512.08967](http://arxiv.org/abs/2512.08967)|null|
|**2025-12-09**|**A Practical Framework for Evaluating Medical AI Security: Reproducible Assessment of Jailbreaking and Privacy Vulnerabilities Across Clinical Specialties**|Jinghao Wang et.al.|[2512.08185](http://arxiv.org/abs/2512.08185)|null|
|**2026-04-21**|**TROJail: Trajectory-Level Optimization for Multi-Turn Large Language Model Jailbreaks with Process Rewards**|Xiqiao Xiong et.al.|[2512.07761](http://arxiv.org/abs/2512.07761)|null|
|**2025-12-08**|**Think-Reflect-Revise: A Policy-Guided Reflective Framework for Safety Alignment in Large Vision Language Models**|Fenghua Weng et.al.|[2512.07141](http://arxiv.org/abs/2512.07141)|null|
|**2025-12-07**|**RunawayEvil: Jailbreaking the Image-to-Video Generative Models**|Songping Wang et.al.|[2512.06674](http://arxiv.org/abs/2512.06674)|null|
|**2026-05-15**|**Graph-Regularized Sparse Autoencoders for LLM Safety Steering**|Jehyeok Yeon et.al.|[2512.06655](http://arxiv.org/abs/2512.06655)|null|
|**2025-12-06**|**OmniSafeBench-MM: A Unified Benchmark and Toolbox for Multimodal Jailbreak Attack-Defense Evaluation**|Xiaojun Jia et.al.|[2512.06589](http://arxiv.org/abs/2512.06589)|null|
|**2025-12-06**|**Beyond Model Jailbreak: Systematic Dissection of the "Ten DeadlySins" in Embodied Intelligence**|Yuhang Huang et.al.|[2512.06387](http://arxiv.org/abs/2512.06387)|null|
|**2025-12-08**|**VRSA: Jailbreaking Multimodal Large Language Models through Visual Reasoning Sequential Attack**|Shiji Zhao et.al.|[2512.05853](http://arxiv.org/abs/2512.05853)|null|
|**2025-12-08**|**TeleAI-Safety: A comprehensive LLM jailbreaking benchmark towards attacks, defenses, and evaluations**|Xiuyuan Chen et.al.|[2512.05485](http://arxiv.org/abs/2512.05485)|null|
|**2025-12-04**|**SoK: a Comprehensive Causality Analysis Framework for Large Language Model Security**|Wei Zhao et.al.|[2512.04841](http://arxiv.org/abs/2512.04841)|null|
|**2025-12-16**|**When AI Takes the Couch: Psychometric Jailbreaks Reveal Internal Conflict in Frontier Models**|Afshin Khadangi et.al.|[2512.04124](http://arxiv.org/abs/2512.04124)|null|
|**2026-01-12**|**From static to adaptive: immune memory-based jailbreak detection for large language models**|Jun Leng et.al.|[2512.03356](http://arxiv.org/abs/2512.03356)|null|
|**2025-11-19**|**Entropy-Based Measurement of Value Drift and Alignment Work in Large Language Models**|Samih Fadli et.al.|[2512.03047](http://arxiv.org/abs/2512.03047)|null|
|**2025-12-02**|**Invasive Context Engineering to Control Large Language Models**|Thomas Rivasseau et.al.|[2512.03001](http://arxiv.org/abs/2512.03001)|null|
|**2025-12-02**|**Contextual Image Attack: How Visual Context Exposes Multimodal Safety Vulnerabilities**|Yuan Xiong et.al.|[2512.02973](http://arxiv.org/abs/2512.02973)|null|
|**2025-12-17**|**The Trojan Knowledge: Bypassing Commercial LLM Guardrails via Harmless Prompt Weaving and Adaptive Tree Search**|Rongzhe Wei et.al.|[2512.01353](http://arxiv.org/abs/2512.01353)|null|
|**2025-12-01**|**DefenSee: Dissecting Threat from Sight and Text -- A Multi-View Defensive Pipeline for Multi-modal Jailbreaks**|Zihao Wang et.al.|[2512.01185](http://arxiv.org/abs/2512.01185)|null|
|**2025-11-27**|**Evaluating the Robustness of Large Language Model Safety Guardrails Against Adversarial Attacks**|Richard J. Young et.al.|[2511.22047](http://arxiv.org/abs/2511.22047)|null|
|**2025-11-27**|**Distillability of LLM Security Logic: Predicting Attack Success Rate of Outline Filling Attack via Ranking Regression**|Tianyu Zhang et.al.|[2511.22044](http://arxiv.org/abs/2511.22044)|null|
|**2025-11-19**|**When Harmless Words Harm: A New Threat to LLM Safety via Conceptual Triggers**|Zhaoxin Zhang et.al.|[2511.21718](http://arxiv.org/abs/2511.21718)|null|
|**2026-01-05**|**Self-Guided Defense: Adaptive Safety Alignment for Reasoning Models via Synthesized Guidelines**|Yuhang Wang et.al.|[2511.21214](http://arxiv.org/abs/2511.21214)|null|
|**2025-12-01**|**Adversarial Confusion Attack: Disrupting Multimodal Large Language Models**|Jakub Hoscilowicz et.al.|[2511.20494](http://arxiv.org/abs/2511.20494)|null|
|**2026-03-07**|**Automating Deception: Scalable Multi-Turn LLM Jailbreaks**|Adarsh Kumarappan et.al.|[2511.19517](http://arxiv.org/abs/2511.19517)|null|
|**2025-11-26**|**Adversarial Attack-Defense Co-Evolution for LLM Safety Alignment via Tree-Group Dual-Aware Search and Optimization**|Xurui Li et.al.|[2511.19218](http://arxiv.org/abs/2511.19218)|null|
|**2025-12-21**|**Can LLMs Threaten Human Survival? Benchmarking Potential Existential Threats from LLMs via Prefix Completion**|Yu Cui et.al.|[2511.19171](http://arxiv.org/abs/2511.19171)|null|
|**2025-11-24**|**Understanding and Mitigating Over-refusal for Large Language Models via Safety Representation**|Junbo Zhang et.al.|[2511.19009](http://arxiv.org/abs/2511.19009)|null|
|**2025-11-24**|**Defending Large Language Models Against Jailbreak Exploits with Responsible AI Considerations**|Ryan Wong et.al.|[2511.18933](http://arxiv.org/abs/2511.18933)|null|
|**2025-11-24**|**BackdoorVLM: A Benchmark for Backdoor Attacks on Vision-Language Models**|Juncheng Li et.al.|[2511.18921](http://arxiv.org/abs/2511.18921)|null|
|**2026-01-04**|**RoguePrompt: Dual-Layer Ciphering for Self-Reconstruction to Circumvent LLM Moderation**|Benyamin Tafreshian et.al.|[2511.18790](http://arxiv.org/abs/2511.18790)|null|
|**2026-03-07**|**Towards Realistic Guarantees: A Probabilistic Certificate for SmoothLLM**|Adarsh Kumarappan et.al.|[2511.18721](http://arxiv.org/abs/2511.18721)|null|
|**2025-11-26**|**TASO: Jailbreak LLMs via Alternative Template and Suffix Optimization**|Yanting Wang et.al.|[2511.18581](http://arxiv.org/abs/2511.18581)|null|
|**2025-12-16**|**Beyond Jailbreak: Unveiling Risks in LLM Applications Arising from Blurred Capability Boundaries**|Yunyi Zhang et.al.|[2511.17874](http://arxiv.org/abs/2511.17874)|null|
|**2025-11-21**|**Evaluating Adversarial Vulnerabilities in Modern Large Language Models**|Tom Perel et.al.|[2511.17666](http://arxiv.org/abs/2511.17666)|null|
|**2025-11-20**|**The Shawshank Redemption of Embodied AI: Understanding and Benchmarking Indirect Environmental Jailbreaks**|Chunyang Li et.al.|[2511.16347](http://arxiv.org/abs/2511.16347)|null|
|**2025-11-20**|**"To Survive, I Must Defect": Jailbreaking LLMs via the Game-Theory Scenarios**|Zhen Sun et.al.|[2511.16278](http://arxiv.org/abs/2511.16278)|null|
|**2025-11-20**|**Q-MLLM: Vector Quantization for Robust Multimodal Large Language Model Security**|Wei Zhao et.al.|[2511.16229](http://arxiv.org/abs/2511.16229)|null|
|**2026-01-16**|**Adversarial Poetry as a Universal Single-Turn Jailbreak Mechanism in Large Language Models**|Piercosma Bisconti et.al.|[2511.15304](http://arxiv.org/abs/2511.15304)|null|
|**2025-11-18**|**Unified Defense for Large Language Models against Jailbreak and Fine-Tuning Attacks in Education**|Xin Yi et.al.|[2511.14423](http://arxiv.org/abs/2511.14423)|null|
|**2025-11-18**|**Beyond Fixed and Dynamic Prompts: Embedded Jailbreak Templates for Advancing LLM Security**|Hajun Kim et.al.|[2511.14140](http://arxiv.org/abs/2511.14140)|null|
|**2025-11-17**|**Jailbreaking Large Vision Language Models in Intelligent Transportation Systems**|Badhan Chandra Das et.al.|[2511.13892](http://arxiv.org/abs/2511.13892)|null|
|**2026-01-01**|**Scaling Patterns in Adversarial Alignment: Evidence from Multi-LLM Jailbreak Experiments**|Samuel Nathanson et.al.|[2511.13788](http://arxiv.org/abs/2511.13788)|null|
|**2026-06-14**|**Can We Stop Malicious AI? KILLBENCH: A Benchmark for External AI Kill Switch Feasibility**|Sechan Lee et.al.|[2511.13725](http://arxiv.org/abs/2511.13725)|null|
|**2025-11-17**|**ForgeDAN: An Evolutionary Framework for Jailbreaking Aligned Large Language Models**|Siyang Cheng et.al.|[2511.13548](http://arxiv.org/abs/2511.13548)|null|
|**2026-03-06**|**SPARK: Jailbreaking T2V Models by Synergistically Prompting Auditory and Recontextualized Knowledge**|Zonghao Ying et.al.|[2511.13127](http://arxiv.org/abs/2511.13127)|null|
|**2025-11-16**|**LLM Reinforcement in Context**|Thomas Rivasseau et.al.|[2511.12782](http://arxiv.org/abs/2511.12782)|null|
|**2026-05-18**|**Evolve the Method, Not the Prompts: Evolutionary Synthesis of Jailbreak Attacks on LLMs**|Yunhao Chen et.al.|[2511.12710](http://arxiv.org/abs/2511.12710)|null|
|**2025-11-15**|**AlignTree: Efficient Defense Against LLM Jailbreak Attacks**|Gil Goren et.al.|[2511.12217](http://arxiv.org/abs/2511.12217)|null|
|**2025-11-28**|**NegBLEURT Forest: Leveraging Inconsistencies for Detecting Jailbreak Attacks**|Lama Sleem et.al.|[2511.11784](http://arxiv.org/abs/2511.11784)|null|
|**2025-11-13**|**Can AI Models be Jailbroken to Phish Elderly Victims? An End-to-End Evaluation**|Fred Heiding et.al.|[2511.11759](http://arxiv.org/abs/2511.11759)|null|
|**2026-03-15**|**EcoAlign: An Economically Rational Framework for Efficient LVLM Alignment**|Ruoxi Cheng et.al.|[2511.11301](http://arxiv.org/abs/2511.11301)|null|
|**2025-11-14**|**Synthetic Voices, Real Threats: Evaluating Large Text-to-Speech Models in Generating Harmful Audio**|Guangke Chen et.al.|[2511.10913](http://arxiv.org/abs/2511.10913)|null|
|**2025-11-14**|**ICX360: In-Context eXplainability 360 Toolkit**|Dennis Wei et.al.|[2511.10879](http://arxiv.org/abs/2511.10879)|null|
|**2025-11-12**|**StyleBreak: Revealing Alignment Vulnerabilities in Large Audio-Language Models via Style-Aware Audio Jailbreak**|Hongyi Li et.al.|[2511.10692](http://arxiv.org/abs/2511.10692)|null|
|**2025-11-13**|**Say It Differently: Linguistic Styles as Jailbreak Vectors**|Srikant Panda et.al.|[2511.10519](http://arxiv.org/abs/2511.10519)|null|
|**2025-11-13**|**EnchTable: Unified Safety Alignment Transfer in Fine-tuned Large Language Models**|Jialin Wu et.al.|[2511.09880](http://arxiv.org/abs/2511.09880)|null|
|**2025-11-12**|**Rebellion: Noise-Robust Reasoning Training for Audio Reasoning Models**|Tiansheng Huang et.al.|[2511.09682](http://arxiv.org/abs/2511.09682)|null|
|**2025-10-31**|**Self-HarmLLM: Can Large Language Model Harm Itself?**|Heehwan Kim et.al.|[2511.08597](http://arxiv.org/abs/2511.08597)|null|
|**2025-11-13**|**SOM Directions are Better than One: Multi-Directional Refusal Suppression in Language Models**|Giorgio Piras et.al.|[2511.08379](http://arxiv.org/abs/2511.08379)|null|
|**2025-11-11**|**Why does weak-OOD help? A Further Step Towards Understanding Jailbreaking VLMs**|Yuxuan Zhou et.al.|[2511.08367](http://arxiv.org/abs/2511.08367)|null|
|**2025-11-09**|**KG-DF: A Black-box Defense Framework against Jailbreak Attacks Based on Knowledge Graphs**|Shuyuan Liu et.al.|[2511.07480](http://arxiv.org/abs/2511.07480)|null|
|**2025-11-10**|**JPRO: Automated Multimodal Jailbreaking via Multi-Agent Collaboration Framework**|Yuxuan Zhou et.al.|[2511.07315](http://arxiv.org/abs/2511.07315)|null|
|**2026-06-03**|**MENTOR: A Metacognition-Driven Self-Evolution Framework for Uncovering and Mitigating Implicit Domain Risks in LLMs**|Liang Shan et.al.|[2511.07107](http://arxiv.org/abs/2511.07107)|null|
|**2025-11-24**|**Differentiated Directional Intervention A Framework for Evading LLM Safety Alignment**|Peng Zhang et.al.|[2511.06852](http://arxiv.org/abs/2511.06852)|null|
|**2025-11-09**|**EASE: Practical and Efficient Safety Alignment for Small Language Models**|Haonan Shi et.al.|[2511.06512](http://arxiv.org/abs/2511.06512)|null|
|**2026-03-18**|**Efficient LLM Safety Evaluation through Multi-Agent Debate**|Dachuan Lin et.al.|[2511.06396](http://arxiv.org/abs/2511.06396)|null|
|**2025-11-05**|**Jailbreaking in the Haystack**|Rishi Rajesh Shah et.al.|[2511.04707](http://arxiv.org/abs/2511.04707)|null|
|**2026-07-01**|**Reasoning Up the Instruction Ladder for Controllable Language Models**|Zishuo Zheng et.al.|[2511.04694](http://arxiv.org/abs/2511.04694)|null|
|**2025-11-06**|**AdversariaLLM: A Unified and Modular Toolbox for LLM Robustness Research**|Tim Beyer et.al.|[2511.04316](http://arxiv.org/abs/2511.04316)|null|
|**2025-11-05**|**Let the Bees Find the Weak Spots: A Path Planning Perspective on Multi-Turn Jailbreak Attacks against LLMs**|Yize Liu et.al.|[2511.03271](http://arxiv.org/abs/2511.03271)|null|
|**2025-11-05**|**Death by a Thousand Prompts: Open Model Vulnerability Analysis**|Amy Chang et.al.|[2511.03247](http://arxiv.org/abs/2511.03247)|null|
|**2025-11-03**|**LM-Fix: Lightweight Bit-Flip Detection and Rapid Recovery Framework for Language Models**|Ahmad Tahmasivand et.al.|[2511.02866](http://arxiv.org/abs/2511.02866)|null|
|**2025-12-21**|**AutoAdv: Automated Adversarial Prompting for Multi-Turn Jailbreaking of Large Language Models**|Aashray Reddy et.al.|[2511.02376](http://arxiv.org/abs/2511.02376)|null|
|**2026-04-20**|**ASTRA: An Automated Framework for Strategy Discovery, Retrieval, and Evolution for Jailbreaking LLMs**|Xu Liu et.al.|[2511.02356](http://arxiv.org/abs/2511.02356)|null|
|**2026-04-02**|**Align to Misalign: Automatic LLM Jailbreak with Meta-Optimized LLM Judges**|Hamin Koo et.al.|[2511.01375](http://arxiv.org/abs/2511.01375)|null|
|**2025-11-04**|**Do Methods to Jailbreak and Defend LLMs Generalize Across Languages?**|Berk Atil et.al.|[2511.00689](http://arxiv.org/abs/2511.00689)|null|
|**2025-11-01**|**Friend or Foe: How LLMs' Safety Mind Gets Fooled by Intent Shift Attack**|Peng Ding et.al.|[2511.00556](http://arxiv.org/abs/2511.00556)|null|
|**2025-11-01**|**Reimagining Safety Alignment with An Image**|Yifan Xia et.al.|[2511.00509](http://arxiv.org/abs/2511.00509)|null|
|**2025-11-01**|**Exploiting Latent Space Discontinuities for Building Universal LLM Jailbreaks and Data Extraction Attacks**|Kayua Oleques Paim et.al.|[2511.00346](http://arxiv.org/abs/2511.00346)|null|
|**2025-10-31**|**Diffusion LLMs are Natural Adversaries for any LLM**|David Lüdke et.al.|[2511.00203](http://arxiv.org/abs/2511.00203)|null|
|**2025-10-31**|**Prevalence of Security and Privacy Risk-Inducing Usage of AI-based Conversational Agents**|Kathrin Grosse et.al.|[2510.27275](http://arxiv.org/abs/2510.27275)|null|
|**2025-10-31**|**Consistency Training Helps Stop Sycophancy and Jailbreaks**|Alex Irpan et.al.|[2510.27062](http://arxiv.org/abs/2510.27062)|null|
|**2025-10-30**|**Broken-Token: Filtering Obfuscated Prompts by Counting Characters-Per-Token**|Shaked Zychlinski et.al.|[2510.26847](http://arxiv.org/abs/2510.26847)|null|
|**2026-05-24**|**Chain-of-Thought Hijacking**|Jianli Zhao et.al.|[2510.26418](http://arxiv.org/abs/2510.26418)|null|
|**2025-10-30**|**ALMGuard: Safety Shortcuts and Where to Find Them as Guardrails for Audio-Language Models**|Weifei Jin et.al.|[2510.26096](http://arxiv.org/abs/2510.26096)|null|
|**2026-03-13**|**RECAP: Reproducing Copyrighted Data from LLMs Training with an Agentic Pipeline**|André V. Duarte et.al.|[2510.25941](http://arxiv.org/abs/2510.25941)|null|
|**2025-10-29**|**Agentic Moderation: Multi-Agent Design for Safer Vision-Language Models**|Juan Ren et.al.|[2510.25179](http://arxiv.org/abs/2510.25179)|null|
|**2026-06-19**|**When Compression Becomes an Attack Surface: Black-Box Attacks on Prompt-Compressed LLM Agents**|Zesen Liu et.al.|[2510.22963](http://arxiv.org/abs/2510.22963)|null|
|**2026-05-01**|**Sentra-Guard: A Real-Time Multilingual Defense Against Adversarial LLM Prompts**|Md. Mehedi Hasan et.al.|[2510.22628](http://arxiv.org/abs/2510.22628)|null|
|**2025-10-24**|**Jailbreak Mimicry: Automated Discovery of Narrative-Based Jailbreaks for Large Language Models**|Pavlos Ntais et.al.|[2510.22085](http://arxiv.org/abs/2510.22085)|null|
|**2025-10-24**|**Toward Understanding the Transferability of Adversarial Suffixes in Large Language Models**|Sarah Ball et.al.|[2510.22014](http://arxiv.org/abs/2510.22014)|null|
|**2025-10-24**|**Uncovering the Persuasive Fingerprint of LLMs in Jailbreaking Attacks**|Havva Alizadeh Noughabi et.al.|[2510.21983](http://arxiv.org/abs/2510.21983)|null|
|**2026-03-02**|**Adversarial Déjà Vu: Jailbreak Dictionary Learning for Stronger Generalization to Unseen Attacks**|Mahavir Dabas et.al.|[2510.21910](http://arxiv.org/abs/2510.21910)|null|
|**2026-04-24**|**When Models Outthink Their Safety: Unveiling and Mitigating Self-Jailbreak in Large Reasoning Models**|Yingzhi Mao et.al.|[2510.21285](http://arxiv.org/abs/2510.21285)|null|
|**2025-10-24**|**Enhanced MLLM Black-Box Jailbreaking Attacks and Defenses**|Xingwei Zhong et.al.|[2510.21214](http://arxiv.org/abs/2510.21214)|null|
|**2026-02-18**|**The Trojan Example: Jailbreaking LLMs through Template Filling and Unsafety Reasoning**|Mingrui Liu et.al.|[2510.21190](http://arxiv.org/abs/2510.21190)|null|
|**2025-10-24**|**Adjacent Words, Divergent Intents: Jailbreaking Large Language Models via Task Concurrency**|Yukun Jiang et.al.|[2510.21189](http://arxiv.org/abs/2510.21189)|null|
|**2026-04-29**|**Self-Jailbreaking: Language Models Can Reason Themselves Out of Safety Alignment After Benign Reasoning Training**|Zheng-Xin Yong et.al.|[2510.20956](http://arxiv.org/abs/2510.20956)|null|
|**2025-10-23**|**Beyond Text: Multimodal Jailbreaking of Vision-Language and Audio Models through Perceptually Simple Transformations**|Divyanshu Kumar et.al.|[2510.20223](http://arxiv.org/abs/2510.20223)|null|
|**2026-05-11**|**SAID: Safety-Aware Intent Defense via Prefix Probing for Large Language Models**|Yulong Chen et.al.|[2510.20129](http://arxiv.org/abs/2510.20129)|null|
|**2025-10-29**|**OpenGuardrails: A Configurable, Unified, and Scalable Guardrails Platform for Large Language Models**|Thomas Wang et.al.|[2510.19169](http://arxiv.org/abs/2510.19169)|null|
|**2025-10-21**|**HarmNet: A Framework for Adaptive Multi-Turn Jailbreak Attacks on Large Language Models**|Sidhant Narula et.al.|[2510.18728](http://arxiv.org/abs/2510.18728)|null|
|**2025-10-21**|**Pay Attention to the Triggers: Constructing Backdoors That Survive Distillation**|Giovanni De Muri et.al.|[2510.18541](http://arxiv.org/abs/2510.18541)|null|
|**2026-06-05**|**PLAGUE: Plug-and-play framework for Lifelong Adaptive Generation of Multi-turn Exploits**|Neeladri Bhuiya et.al.|[2510.17947](http://arxiv.org/abs/2510.17947)|null|
|**2025-12-13**|**BreakFun: Jailbreaking LLMs via Schema Exploitation**|Amirkia Rafiei Oskooei et.al.|[2510.17904](http://arxiv.org/abs/2510.17904)|null|
|**2026-05-26**|**VERA-V: Variational Inference Framework for Jailbreaking Vision-Language Models**|Qilin Liao et.al.|[2510.17759](http://arxiv.org/abs/2510.17759)|null|
|**2026-04-26**|**CrossGuard: Safeguarding MLLMs against Joint-Modal Implicit Malicious Attacks**|Xu Zhang et.al.|[2510.17687](http://arxiv.org/abs/2510.17687)|null|
|**2026-03-07**|**PolyJailbreak: Cross-Modal Jailbreaking Attacks on Black-Box Multimodal LLMs**|Xinkai Wang et.al.|[2510.17277](http://arxiv.org/abs/2510.17277)|null|
|**2025-10-19**|**Online Learning Defense against Iterative Jailbreak Attacks via Prompt Optimization**|Masahiro Kaneko et.al.|[2510.17006](http://arxiv.org/abs/2510.17006)|null|
|**2025-10-19**|**Bits Leaked per Query: Information-Theoretic Bounds on Adversarial Attacks against LLMs**|Masahiro Kaneko et.al.|[2510.17000](http://arxiv.org/abs/2510.17000)|null|
|**2025-10-19**|**Black-box Optimization of LLM Outputs by Asking for Directions**|Jie Zhang et.al.|[2510.16794](http://arxiv.org/abs/2510.16794)|null|
|**2025-11-04**|**Generative AI for Biosciences: Emerging Threats and Roadmap to Biosecurity**|Zaixi Zhang et.al.|[2510.15975](http://arxiv.org/abs/2510.15975)|null|
|**2025-10-10**|**VisuoAlign: Safety Alignment of LVLMs with Multimodal Tree Search**|MingSheng Li et.al.|[2510.15948](http://arxiv.org/abs/2510.15948)|null|
|**2026-07-04**|**SoK: Systematizing LLM Prompt Security: Taxonomies, Datasets, and Unified Evaluation of Attacks and Defenses**|Hanbin Hong et.al.|[2510.15476](http://arxiv.org/abs/2510.15476)|null|
|**2025-10-20**|**Learning to Detect Unknown Jailbreak Attacks in Large Vision-Language Models**|Shuang Liang et.al.|[2510.15430](http://arxiv.org/abs/2510.15430)|null|
|**2025-10-16**|**Sequential Comics for Jailbreaking Multimodal Large Language Models via Structured Visual Storytelling**|Deyue Zhang et.al.|[2510.15068](http://arxiv.org/abs/2510.15068)|null|
|**2025-10-16**|**Active Honeypot Guardrail System: Probing and Confirming Multi-Turn LLM Jailbreaks**|ChenYu Wu et.al.|[2510.15017](http://arxiv.org/abs/2510.15017)|null|
|**2026-06-29**|**Echoes of Human Malice in Agents: Benchmarking LLMs for Multi-Turn Online Harassment Attacks**|Trilok Padhi et.al.|[2510.14207](http://arxiv.org/abs/2510.14207)|null|
|**2025-12-19**|**RAID: Refusal-Aware and Integrated Decoding for Jailbreaking LLMs**|Tuan T. Nguyen et.al.|[2510.13901](http://arxiv.org/abs/2510.13901)|null|
|**2026-02-04**|**Guarding the Guardrails: A Taxonomy-Driven Approach to Jailbreak Detection**|Francesco Giarrusso et.al.|[2510.13893](http://arxiv.org/abs/2510.13893)|null|
|**2026-07-14**|**Attention Misses Visual Risk: Risk-Adaptive Steering for Multimodal Safety Alignment**|Jonghyun Park et.al.|[2510.13698](http://arxiv.org/abs/2510.13698)|null|
|**2025-10-15**|**SHIELD: Classifier-Guided Prompting for Robust and Safer LVLMs**|Juan Ren et.al.|[2510.13190](http://arxiv.org/abs/2510.13190)|null|
|**2025-10-29**|**A Multilingual, Large-Scale Study of the Interplay between LLM Safeguards, Personalisation, and Disinformation**|João A. Leite et.al.|[2510.12993](http://arxiv.org/abs/2510.12993)|null|
|**2025-10-16**|**Keep Calm and Avoid Harmful Content: Concept Alignment and Latent Manipulation Towards Safer Answers**|Ruben Belo et.al.|[2510.12672](http://arxiv.org/abs/2510.12672)|null|
|**2025-10-14**|**SafeMT: Multi-turn Safety for Multimodal Language Models**|Han Zhu et.al.|[2510.12133](http://arxiv.org/abs/2510.12133)|null|
|**2025-10-22**|**Deep Research Brings Deeper Harm**|Shuo Chen et.al.|[2510.11851](http://arxiv.org/abs/2510.11851)|null|
|**2025-10-13**|**Countermind: A Multi-Layered Security Architecture for Large Language Models**|Dominik Schwarz et.al.|[2510.11837](http://arxiv.org/abs/2510.11837)|null|
|**2026-02-13**|**Don't Walk the Line: Boundary Guidance for Filtered Generation**|Sarah Ball et.al.|[2510.11834](http://arxiv.org/abs/2510.11834)|null|
|**2025-10-22**|**Bag of Tricks for Subverting Reasoning-based Safety Guardrails**|Shuo Chen et.al.|[2510.11570](http://arxiv.org/abs/2510.11570)|null|
|**2025-10-11**|**ArtPerception: ASCII Art-based Jailbreak on LLMs with Recognition Pre-test**|Guan-Yan Yang et.al.|[2510.10281](http://arxiv.org/abs/2510.10281)|null|
|**2026-06-26**|**MetaBreak: Jailbreaking Online LLM Services via Special Token Manipulation**|Wentian Zhu et.al.|[2510.10271](http://arxiv.org/abs/2510.10271)|null|
|**2025-10-09**|**VisualDAN: Exposing Vulnerabilities in VLMs with Visual-Driven DAN Commands**|Aofan Liu et.al.|[2510.09699](http://arxiv.org/abs/2510.09699)|null|
|**2025-09-13**|**A Biosecurity Agent for Lifecycle LLM Biosecurity Alignment**|Meiyin Meng et.al.|[2510.09615](http://arxiv.org/abs/2510.09615)|null|
|**2025-10-10**|**Getting Your Indices in a Row: Full-Text Search for LLM Training Data for Real World**|Ines Altemir Marinas et.al.|[2510.09471](http://arxiv.org/abs/2510.09471)|null|
|**2025-10-10**|**The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against Llm Jailbreaks and Prompt Injections**|Milad Nasr et.al.|[2510.09023](http://arxiv.org/abs/2510.09023)|null|
|**2026-02-05**|**Pattern Enhanced Multi-Turn Jailbreaking: Exploiting Structural Vulnerabilities in Large Language Models**|Ragib Amin Nihal et.al.|[2510.08859](http://arxiv.org/abs/2510.08859)|null|
|**2026-03-03**|**Mitigating Over-Refusal in Aligned Large Language Models via Inference-Time Activation Energy**|Eric Hanchen Jiang et.al.|[2510.08646](http://arxiv.org/abs/2510.08646)|null|
|**2025-10-30**|**LatentBreak: Jailbreaking Large Language Models through Latent Space Feedback**|Raffaele Mura et.al.|[2510.08604](http://arxiv.org/abs/2510.08604)|null|
|**2026-04-06**|**Fewer Weights, More Problems: A Practical Attack on LLM Pruning**|Kazuki Egashira et.al.|[2510.07985](http://arxiv.org/abs/2510.07985)|null|
|**2026-01-19**|**From Defender to Devil? Unintended Risk Interactions Induced by LLM Defenses**|Xiangtao Meng et.al.|[2510.07968](http://arxiv.org/abs/2510.07968)|null|
|**2025-10-09**|**MetaDefense: Defending Finetuning-based Jailbreak Attack Before and During Generation**|Weisen Jiang et.al.|[2510.07835](http://arxiv.org/abs/2510.07835)|null|
|**2026-04-09**|**Invisible to Humans, Triggered by Agents: Stealthy Jailbreak Attacks on Mobile Vision-Language Agents**|Renhua Ding et.al.|[2510.07809](http://arxiv.org/abs/2510.07809)|null|
|**2025-10-08**|**RedTWIZ: Diverse LLM Red Teaming via Adaptive Attack Planning**|Artur Horal et.al.|[2510.06994](http://arxiv.org/abs/2510.06994)|null|
|**2026-03-26**|**Get RICH or Die Scaling: Profitably Trading Inference Compute for Robustness**|Tavish McDonald et.al.|[2510.06790](http://arxiv.org/abs/2510.06790)|null|
|**2025-10-09**|**Do Internal Layers of LLMs Reveal Patterns for Jailbreak Detection?**|Sri Durga Sai Sowmya Kadali et.al.|[2510.06594](http://arxiv.org/abs/2510.06594)|null|
|**2025-10-08**|**AutoDAN-Reasoning: Enhancing Strategies Exploration based Jailbreak Attacks with Test-Time Scaling**|Xiaogeng Liu et.al.|[2510.05379](http://arxiv.org/abs/2510.05379)|null|
|**2026-02-02**|**Proactive defense against LLM Jailbreak**|Weiliang Zhao et.al.|[2510.05052](http://arxiv.org/abs/2510.05052)|null|
|**2025-10-06**|**Imperceptible Jailbreaking against Large Language Models**|Kuofeng Gao et.al.|[2510.05025](http://arxiv.org/abs/2510.05025)|null|
|**2025-10-06**|**RL Is a Hammer and LLMs Are Nails: A Simple Reinforcement Learning Recipe for Strong Prompt Injection**|Yuxin Wen et.al.|[2510.04885](http://arxiv.org/abs/2510.04885)|null|
|**2025-10-06**|**Unified Threat Detection and Mitigation Framework (UTDMF): Combating Prompt Injection, Deception, and Bias in Enterprise-Scale Transformers**|Santhosh KumarRavindran et.al.|[2510.04528](http://arxiv.org/abs/2510.04528)|null|
|**2025-10-05**|**Read the Scene, Not the Script: Outcome-Aware Safety for LLMs**|Rui Wu et.al.|[2510.04320](http://arxiv.org/abs/2510.04320)|null|
|**2025-10-05**|**COSMO-RL: Towards Trustworthy LMRMs via Joint Safety and Stability**|Yizhuo Ding et.al.|[2510.04196](http://arxiv.org/abs/2510.04196)|null|
|**2026-06-10**|**Certifiable Safe RLHF: Semantic Grounding and Fixed Penalty Constraint Optimization for Safer LLM Alignment**|Kartik Pandit et.al.|[2510.03520](http://arxiv.org/abs/2510.03520)|null|
|**2025-10-21**|**NEXUS: Network Exploration for eXploiting Unsafe Sequences in Multi-Turn LLM Jailbreaks**|Javad Rafiei Asl et.al.|[2510.03417](http://arxiv.org/abs/2510.03417)|null|
|**2026-07-08**|**NonTextual Target Attack**|Xinzhe Huang et.al.|[2510.02999](http://arxiv.org/abs/2510.02999)|null|
|**2026-07-07**|**External Data Extraction Attacks against Retrieval-Augmented Large Language Models**|Yu He et.al.|[2510.02964](http://arxiv.org/abs/2510.02964)|null|
|**2025-11-26**|**Attack via Overfitting: 10-shot Benign Fine-tuning to Jailbreak LLMs**|Zhixin Xie et.al.|[2510.02833](http://arxiv.org/abs/2510.02833)|null|
|**2025-11-10**|**RedCodeAgent: Automatic Red-teaming Agent against Diverse Code Agents**|Chengquan Guo et.al.|[2510.02609](http://arxiv.org/abs/2510.02609)|null|
|**2026-01-29**|**Dynamic Target Attack**|Kedong Xiu et.al.|[2510.02422](http://arxiv.org/abs/2510.02422)|null|
|**2025-10-02**|**UpSafe $^\circ$ C: Upcycling for Controllable Safety in Large Language Models**|Yuhao Sun et.al.|[2510.02194](http://arxiv.org/abs/2510.02194)|null|
|**2025-10-10**|**Machine Learning for Detection and Analysis of Novel LLM Jailbreaks**|John Hawkins et.al.|[2510.01644](http://arxiv.org/abs/2510.01644)|null|
|**2025-10-02**|**AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning**|Zhenyu Pan et.al.|[2510.01586](http://arxiv.org/abs/2510.01586)|null|
|**2025-10-03**|**Understanding Adversarial Transfer: Why Representation-Space Attacks Fail Where Data-Space Attacks Succeed**|Isha Gupta et.al.|[2510.01494](http://arxiv.org/abs/2510.01494)|null|
|**2026-06-15**|**Breaking the Code: Security Assessment of AI Code Agents Through Systematic Jailbreaking Attacks**|Shoumik Saha et.al.|[2510.01359](http://arxiv.org/abs/2510.01359)|null|
|**2025-10-09**|**Fine-Tuning Jailbreaks under Highly Constrained Black-Box Settings: A Three-Pronged Approach**|Xiangfang Li et.al.|[2510.01342](http://arxiv.org/abs/2510.01342)|null|
|**2025-11-17**|**Jailbreaking LLMs via Semantically Relevant Nested Scenarios with Targeted Toxic Knowledge**|Ning Xu et.al.|[2510.01223](http://arxiv.org/abs/2510.01223)|null|
|**2025-10-01**|**Safety Instincts: LLMs Learn to Trust Their Internal Compass for Self-Defense**|Guobin Shen et.al.|[2510.01088](http://arxiv.org/abs/2510.01088)|null|
|**2026-04-09**|**Large Reasoning Models Learn Better Alignment from Flawed Thinking**|ShengYun Peng et.al.|[2510.00938](http://arxiv.org/abs/2510.00938)|null|
|**2026-02-17**|**Toward Safer Diffusion Language Models: Discovery and Mitigation of Priming Vulnerability**|Shojiro Yamabe et.al.|[2510.00565](http://arxiv.org/abs/2510.00565)|null|
|**2025-09-30**|**STaR-Attack: A Spatio-Temporal and Narrative Reasoning Attack Framework for Unified Multimodal Understanding and Generation Models**|Shaoxiong Guo et.al.|[2509.26473](http://arxiv.org/abs/2509.26473)|null|
|**2025-09-30**|**SafeBehavior: Simulating Human-Like Multistage Reasoning to Mitigate Jailbreak Attacks in Large Language Models**|Qinjian Zhao et.al.|[2509.26345](http://arxiv.org/abs/2509.26345)|null|
|**2026-04-14**|**ASGuard: Activation-Scaling Guard to Mitigate Targeted Jailbreaking Attack**|Yein Park et.al.|[2509.25843](http://arxiv.org/abs/2509.25843)|null|
|**2026-02-02**|**STAC: When Innocent Tools Form Dangerous Chains to Jailbreak LLM Agents**|Jing-Jing Li et.al.|[2509.25624](http://arxiv.org/abs/2509.25624)|null|
|**2026-02-28**|**Towards Safe Reasoning in Large Reasoning Models via Corrective Intervention**|Yichi Zhang et.al.|[2509.24393](http://arxiv.org/abs/2509.24393)|null|
|**2026-05-29**|**Dual Mechanisms of Value Expression: Intrinsic vs. Prompted Values in Large Language Models**|Jongwook Han et.al.|[2509.24319](http://arxiv.org/abs/2509.24319)|null|
|**2026-03-26**|**DiffuGuard: How Intrinsic Safety is Lost and Found in Diffusion Large Language Models**|Zherui Li et.al.|[2509.24296](http://arxiv.org/abs/2509.24296)|null|
|**2025-09-29**|**AdvChain: Adversarial Chain-of-Thought Tuning for Robust Safety Alignment of Large Reasoning Models**|Zihao Zhu et.al.|[2509.24269](http://arxiv.org/abs/2509.24269)|null|
|**2025-10-05**|**Quant Fever, Reasoning Blackholes, Schrodinger's Compliance, and More: Probing GPT-OSS-20B**|Shuyi Lin et.al.|[2509.23882](http://arxiv.org/abs/2509.23882)|null|
|**2025-09-28**|**Formalization Driven LLM Prompt Jailbreaking via Reinforcement Learning**|Zhaoqi Wang et.al.|[2509.23558](http://arxiv.org/abs/2509.23558)|null|
|**2026-03-28**|**Dual-Space Smoothness for Robust and Balanced LLM Unlearning**|Han Yan et.al.|[2509.23362](http://arxiv.org/abs/2509.23362)|null|
|**2025-09-27**|**Preventing Robotic Jailbreaking via Multimodal Domain Adaptation**|Francesco Marchiori et.al.|[2509.23281](http://arxiv.org/abs/2509.23281)|null|
|**2025-09-27**|**GuardNet: Graph-Attention Filtering for Jailbreak Defense in Large Language Models**|Javad Forough et.al.|[2509.23037](http://arxiv.org/abs/2509.23037)|null|
|**2025-09-25**|**Bidirectional Intention Inference Enhances LLMs' Defense Against Multi-Turn Jailbreak Attacks**|Haibo Tong et.al.|[2509.22732](http://arxiv.org/abs/2509.22732)|null|
|**2026-05-19**|**Jailbreaking on Text-to-Video Models via Scene Splitting Strategy**|Wonjun Lee et.al.|[2509.22292](http://arxiv.org/abs/2509.22292)|null|
|**2026-02-15**|**The Rogue Scalpel: Activation Steering Compromises LLM Safety**|Anton Korznikov et.al.|[2509.22067](http://arxiv.org/abs/2509.22067)|null|
|**2025-09-26**|**PSRT: Accelerating LRM-based Guard Models via Prefilled Safe Reasoning Traces**|Jiawei Zhao et.al.|[2509.21768](http://arxiv.org/abs/2509.21768)|null|
|**2025-09-30**|**Backdoor Attribution: Elucidating and Controlling Backdoor in Language Models**|Miao Yu et.al.|[2509.21761](http://arxiv.org/abs/2509.21761)|null|
|**2025-10-22**|**JaiLIP: Jailbreaking Vision-Language Models via Loss Guided Image Perturbation**|Md Jueal Mia et.al.|[2509.21401](http://arxiv.org/abs/2509.21401)|null|
|**2025-09-24**|**SafeSteer: Adaptive Subspace Steering for Efficient Jailbreak Defense in Vision-Language Models**|Xiyu Zeng et.al.|[2509.21400](http://arxiv.org/abs/2509.21400)|null|
|**2025-09-21**|**Multimodal Prompt Decoupling Attack on the Safety Filters in Text-to-Image Models**|Xingkai Peng et.al.|[2509.21360](http://arxiv.org/abs/2509.21360)|null|
|**2026-02-28**|**FORCE: Transferable Visual Jailbreaking Attacks via Feature Over-Reliance CorrEction**|Runqi Lin et.al.|[2509.21029](http://arxiv.org/abs/2509.21029)|null|
|**2025-09-30**|**Beyond Sharp Minima: Robust LLM Unlearning via Feedback-Guided Multi-Point Optimization**|Wenhan Wu et.al.|[2509.20230](http://arxiv.org/abs/2509.20230)|null|
|**2025-09-24**|**bi-GRPO: Bidirectional Optimization for Jailbreak Backdoor Injection on LLMs**|Wence Ji et.al.|[2509.19775](http://arxiv.org/abs/2509.19775)|null|
|**2025-09-23**|**Algorithms for Adversarially Robust Deep Learning**|Alexander Robey et.al.|[2509.19100](http://arxiv.org/abs/2509.19100)|null|
|**2025-09-23**|**LLMZ+: Contextual Prompt Whitelist Principles for Agentic LLMs**|Tom Pawelek et.al.|[2509.18557](http://arxiv.org/abs/2509.18557)|null|
|**2025-09-23**|**Strategic Dishonesty Can Undermine AI Safety Evaluations of Frontier LLMs**|Alexander Panfilov et.al.|[2509.18058](http://arxiv.org/abs/2509.18058)|null|
|**2025-09-21**|**DecipherGuard: Understanding and Deciphering Jailbreak Prompts for a Safer Deployment of Intelligent Software Systems**|Rui Yang et.al.|[2509.16870](http://arxiv.org/abs/2509.16870)|null|
|**2025-09-21**|**AdaptiveGuard: Towards Adaptive Runtime Safety for LLM-Powered Software**|Rui Yang et.al.|[2509.16861](http://arxiv.org/abs/2509.16861)|null|
|**2025-09-20**|**AIPsychoBench: Understanding the Psychometric Differences between LLMs and Humans**|Wei Xie et.al.|[2509.16530](http://arxiv.org/abs/2509.16530)|null|
|**2025-09-19**|**Randomized Smoothing Meets Vision-Language Models**|Emmanouil Seferis et.al.|[2509.16088](http://arxiv.org/abs/2509.16088)|null|
|**2025-09-19**|**SABER: Uncovering Vulnerabilities in Safety Alignment via Cross-Layer Residual Connection**|Maithili Joshi et.al.|[2509.16060](http://arxiv.org/abs/2509.16060)|null|
|**2025-09-18**|**Beyond Surface Alignment: Rebuilding LLMs Safety Mechanism via Probabilistically Ablating Refusal Direction**|Yuanbo Xie et.al.|[2509.15202](http://arxiv.org/abs/2509.15202)|null|
|**2025-09-18**|**MUSE: MCTS-Driven Red Teaming Framework for Enhanced Multi-Turn Dialogue Safety in Large Language Models**|Siyu Yan et.al.|[2509.14651](http://arxiv.org/abs/2509.14651)|null|
|**2026-01-23**|**LLM Jailbreak Detection for (Almost) Free!**|Guorui Chen et.al.|[2509.14558](http://arxiv.org/abs/2509.14558)|null|
|**2026-02-24**|**A Simple and Efficient Jailbreak Method Exploiting LLMs' Helpfulness**|Xuan Luo et.al.|[2509.14297](http://arxiv.org/abs/2509.14297)|null|
|**2025-10-16**|**SteeringSafety: A Systematic Safety Evaluation Framework of Representation Steering in LLMs**|Vincent Siu et.al.|[2509.13450](http://arxiv.org/abs/2509.13450)|null|
|**2025-09-16**|**Jailbreaking Large Language Models Through Content Concretization**|Johan Wahréus et.al.|[2509.12937](http://arxiv.org/abs/2509.12937)|null|
|**2025-09-16**|**Defense-to-Attack: Bypassing Weak Defenses Enables Stronger Jailbreaks in Vision-Language Models**|Yunhan Zhao et.al.|[2509.12724](http://arxiv.org/abs/2509.12724)|null|
|**2026-03-06**|**Reasoned Safety Alignment: Ensuring Jailbreak Defense via Answer-Then-Check**|Chentao Cao et.al.|[2509.11629](http://arxiv.org/abs/2509.11629)|null|
|**2025-09-14**|**When Smiley Turns Hostile: Interpreting How Emojis Trigger LLMs' Toxicity**|Shiyao Cui et.al.|[2509.11141](http://arxiv.org/abs/2509.11141)|null|
|**2026-03-02**|**ERIS: Evolutionary Real-world Interference Scheme for Jailbreaking Audio Large Models**|Yibo Zhang et.al.|[2509.11128](http://arxiv.org/abs/2509.11128)|null|
|**2025-09-13**|**Harmful Prompt Laundering: Jailbreaking LLMs with Abductive Styles and Symbolic Encoding**|Seongho Joo et.al.|[2509.10931](http://arxiv.org/abs/2509.10931)|null|
|**2026-04-28**|**Beyond I'm Sorry, I Can't: Dissecting Large Language Model Refusal**|Nirmalendu Prakash et.al.|[2509.09708](http://arxiv.org/abs/2509.09708)|null|
|**2026-02-12**|**Steering MoE LLMs via Expert (De)Activation**|Mohsen Fayyaz et.al.|[2509.09660](http://arxiv.org/abs/2509.09660)|null|
|**2025-10-08**|**X-Teaming Evolutionary M2S: Automated Discovery of Multi-turn to Single-turn Jailbreak Templates**|Hyunjun Kim et.al.|[2509.08729](http://arxiv.org/abs/2509.08729)|null|
|**2025-09-06**|**AntiDote: Bi-level Adversarial Training for Tamper-Resistant LLMs**|Debdeep Sanyal et.al.|[2509.08000](http://arxiv.org/abs/2509.08000)|null|
|**2025-09-09**|**ImportSnare: Directed "Code Manual" Hijacking in Retrieval-Augmented Code Generation**|Kai Ye et.al.|[2509.07941](http://arxiv.org/abs/2509.07941)|null|
|**2026-01-27**|**Mask-GCG: Are All Tokens in Adversarial Suffixes Necessary for Jailbreak Attacks?**|Junjie Mu et.al.|[2509.06350](http://arxiv.org/abs/2509.06350)|null|
|**2026-01-21**|**"Abuse Risks are Often Inherent to Product Features": Exploring AI Vendors' Bug Bounty and Responsible Disclosure Policies**|Yangheran Piao et.al.|[2509.06136](http://arxiv.org/abs/2509.06136)|null|
|**2025-09-07**|**Multimodal Prompt Injection Attacks: Risks and Defenses for Modern LLMs**|Andrew Yeo et.al.|[2509.05883](http://arxiv.org/abs/2509.05883)|null|
|**2025-09-05**|**Behind the Mask: Benchmarking Camouflaged Jailbreaks in Large Language Models**|Youjia Zheng et.al.|[2509.05471](http://arxiv.org/abs/2509.05471)|null|
|**2026-04-27**|**Mind the Gap: Evaluating Model- and Agentic-Level Vulnerabilities in LLMs with Action Graphs**|Ilham Wicaksono et.al.|[2509.04802](http://arxiv.org/abs/2509.04802)|null|
|**2025-09-05**|**The LLM Has Left The Chat: Evidence of Bail Preferences in Large Language Models**|Danielle Ensign et.al.|[2509.04781](http://arxiv.org/abs/2509.04781)|null|
|**2025-09-04**|**NeuroBreak: Unveil Internal Jailbreak Mechanisms in Large Language Models**|Chuhan Zhang et.al.|[2509.03985](http://arxiv.org/abs/2509.03985)|null|
|**2025-10-08**|**SafeProtein: Red-Teaming Framework and Benchmark for Protein Foundation Models**|Jigang Fan et.al.|[2509.03487](http://arxiv.org/abs/2509.03487)|null|
|**2025-10-14**|**Oyster-I: Beyond Refusal -- Constructive Safety Alignment for Responsible Language Models**|Ranjie Duan et.al.|[2509.01909](http://arxiv.org/abs/2509.01909)|null|
|**2026-01-21**|**Unraveling LLM Jailbreaks Through Safety Knowledge Neurons**|Chongwen Zhao et.al.|[2509.01631](http://arxiv.org/abs/2509.01631)|null|
|**2025-09-01**|**Strata-Sword: A Hierarchical Safety Evaluation towards LLMs based on Reasoning Complexity of Jailbreak Instructions**|Shiji Zhao et.al.|[2509.01444](http://arxiv.org/abs/2509.01444)|null|
|**2025-08-30**|**The Resurgence of GCG Adversarial Attacks on Large Language Models**|Yuting Tan et.al.|[2509.00391](http://arxiv.org/abs/2509.00391)|null|
|**2025-08-30**|**Activation Steering Meets Preference Optimization: Defense Against Jailbreaks in Vision Language Models**|Sihao Wu et.al.|[2509.00373](http://arxiv.org/abs/2509.00373)|null|
|**2025-08-28**|**JADES: A Universal Framework for Jailbreak Assessment via Decompositional Scoring**|Junjie Chu et.al.|[2508.20848](http://arxiv.org/abs/2508.20848)|null|
|**2026-02-26**|**Dyslexify: A Mechanistic Defense Against Typographic Attacks in CLIP**|Lorenz Hufe et.al.|[2508.20570](http://arxiv.org/abs/2508.20570)|null|
|**2026-05-11**|**GUARD: Guideline Upholding Test through Adaptive Role-play and Jailbreak Diagnostics for LLMs**|Haibo Jin et.al.|[2508.20325](http://arxiv.org/abs/2508.20325)|null|
|**2025-08-27**|**IntentionReasoner: Facilitating Adaptive LLM Safeguards through Intent Reasoning and Selective Query Refinement**|Yuanzhe Shen et.al.|[2508.20151](http://arxiv.org/abs/2508.20151)|null|
|**2025-09-04**|**Forewarned is Forearmed: Pre-Synthesizing Jailbreak-like Instructions to Enhance LLM Safety Guardrail to Potential Attacks**|Sheng Liu et.al.|[2508.20038](http://arxiv.org/abs/2508.20038)|null|
|**2025-08-27**|**Evaluating Language Model Reasoning about Confidential Information**|Dylan Sam et.al.|[2508.19980](http://arxiv.org/abs/2508.19980)|null|
|**2025-08-27**|**Safety Alignment Should Be Made More Than Just A Few Attention Heads**|Chao Huang et.al.|[2508.19697](http://arxiv.org/abs/2508.19697)|null|
|**2026-06-16**|**On Surjectivity of Neural Networks: Can you elicit any behavior from your model?**|Haozhe Jiang et.al.|[2508.19445](http://arxiv.org/abs/2508.19445)|null|
|**2025-08-25**|**Stand on The Shoulders of Giants: Building JailExpert from Previous Attack Experience**|Xi Wang et.al.|[2508.19292](http://arxiv.org/abs/2508.19292)|null|
|**2025-09-28**|**Speculative Safety-Aware Decoding**|Xuekang Wang et.al.|[2508.17739](http://arxiv.org/abs/2508.17739)|null|
|**2025-11-04**|**Activation Transport Operators**|Andrzej Szablewski et.al.|[2508.17540](http://arxiv.org/abs/2508.17540)|null|
|**2025-12-11**|**Unveiling the Latent Directions of Reflection in Large Language Models**|Fu-Chieh Chang et.al.|[2508.16989](http://arxiv.org/abs/2508.16989)|null|
|**2025-10-08**|**ObjexMT: Objective Extraction and Metacognitive Calibration for LLM-as-a-Judge under Multi-Turn Jailbreaks**|Hyunjun Kim et.al.|[2508.16889](http://arxiv.org/abs/2508.16889)|null|
|**2025-08-22**|**HAMSA: Hijacking Aligned Compact Models via Stealthy Automation**|Alexey Krylov et.al.|[2508.16484](http://arxiv.org/abs/2508.16484)|null|
|**2025-11-03**|**Retrieval-Augmented Defense: Adaptive and Controllable Jailbreak Prevention for Large Language Models**|Guangyu Yang et.al.|[2508.16406](http://arxiv.org/abs/2508.16406)|null|
|**2025-09-15**|**Confusion is the Final Barrier: Rethinking Jailbreak Evaluation and Investigating the Real Misuse Threat of LLMs**|Yu Yan et.al.|[2508.16347](http://arxiv.org/abs/2508.16347)|null|
|**2025-12-13**|**ConceptGuard: Neuro-Symbolic Safety Guardrails via Sparse Interpretable Jailbreak Concepts**|Darpan Aswal et.al.|[2508.16325](http://arxiv.org/abs/2508.16325)|null|
|**2025-08-26**|**SDGO: Self-Discrimination-Guided Optimization for Consistent Safety in Large Language Models**|Peng Ding et.al.|[2508.15648](http://arxiv.org/abs/2508.15648)|null|
|**2025-11-06**|**Retrieval-Augmented Review Generation for Poisoning Recommender Systems**|Shiyi Yang et.al.|[2508.15252](http://arxiv.org/abs/2508.15252)|null|
|**2025-08-21**|**SafeLLM: Unlearning Harmful Outputs from Large Language Models against Jailbreak Attacks**|Xiangman Li et.al.|[2508.15182](http://arxiv.org/abs/2508.15182)|null|
|**2025-08-20**|**Universal and Transferable Adversarial Attack on Large Language Models Using Exponentiated Gradient Descent**|Sajib Biswas et.al.|[2508.14853](http://arxiv.org/abs/2508.14853)|null|
|**2025-08-19**|**CCFC: Core & Core-Full-Core Dual-Track Defense for LLM Jailbreak Protection**|Jiaming Hu et.al.|[2508.14128](http://arxiv.org/abs/2508.14128)|null|
|**2025-11-25**|**Special-Character Adversarial Attacks on Open-Source Language Model**|Ephraiem Sarabamoun et.al.|[2508.14070](http://arxiv.org/abs/2508.14070)|null|
|**2025-12-27**|**Involuntary Jailbreak: On Self-Prompting Attacks**|Yangyang Guo et.al.|[2508.13246](http://arxiv.org/abs/2508.13246)|null|
|**2025-08-18**|**MAJIC: Markovian Adaptive Jailbreaking via Iterative Composition of Diverse Innovative Strategies**|Weiwei Qi et.al.|[2508.13048](http://arxiv.org/abs/2508.13048)|null|
|**2025-12-30**|**RAJ-PGA: Reasoning-Activated Jailbreak and Principle-Guided Alignment Framework for Large Reasoning Models**|Jianhao Chen et.al.|[2508.12897](http://arxiv.org/abs/2508.12897)|null|
|**2026-05-03**|**CorrSteer: Generation-Time LLM Steering via Correlated Sparse Autoencoder Features**|Seonglae Cho et.al.|[2508.12535](http://arxiv.org/abs/2508.12535)|null|
|**2025-08-23**|**Mitigating Jailbreaks with Intent-Aware LLMs**|Wei Jie Yeo et.al.|[2508.12072](http://arxiv.org/abs/2508.12072)|null|
|**2026-01-08**|**MCP-Guard: A Multi-Stage Defense-in-Depth Framework for Securing Model Context Protocol in Agentic AI**|Wenpeng Xing et.al.|[2508.10991](http://arxiv.org/abs/2508.10991)|null|
|**2025-08-14**|**Layer-Wise Perturbations via Sparse Autoencoders for Adversarial Text Generation**|Huizhen Shu et.al.|[2508.10404](http://arxiv.org/abs/2508.10404)|null|
|**2026-01-07**|**Jailbreaking Commercial Black-Box LLMs with Explicitly Harmful Prompts**|Chiyu Zhang et.al.|[2508.10390](http://arxiv.org/abs/2508.10390)|null|
|**2025-08-09**|**The Cost of Thinking: Increased Jailbreak Risk in Large Language Models**|Fan Yang et.al.|[2508.10032](http://arxiv.org/abs/2508.10032)|null|
|**2026-07-06**|**Context Misleads LLMs: The Role of Context Filtering in Maintaining Safe Alignment of LLMs**|Jinhwa Kim et.al.|[2508.10031](http://arxiv.org/abs/2508.10031)|null|
|**2026-07-17**|**Latent Fusion Jailbreak: Blending Harmful and Harmless Representations to Elicit Unsafe LLM Outputs**|Wenpeng Xing et.al.|[2508.10029](http://arxiv.org/abs/2508.10029)|null|
|**2025-08-06**|**An Audit and Analysis of LLM-Assisted Health Misinformation Jailbreaks Against LLMs**|Ayana Hussain et.al.|[2508.10010](http://arxiv.org/abs/2508.10010)|null|
|**2025-08-18**|**Can AI Keep a Secret? Contextual Integrity Verification: A Provable Security Architecture for LLMs**|Aayush Gupta et.al.|[2508.09288](http://arxiv.org/abs/2508.09288)|null|
|**2025-08-11**|**Towards Effective MLLM Jailbreaking Through Balanced On-Topicness and OOD-Intensity**|Zuoou Li et.al.|[2508.09218](http://arxiv.org/abs/2508.09218)|null|
|**2026-01-27**|**Learning to Detect Unseen Jailbreak Attacks in Large Vision-Language Models**|Shuang Liang et.al.|[2508.09201](http://arxiv.org/abs/2508.09201)|null|
|**2026-01-30**|**Multi-Level Safety Continual Projection for Fine-Tuned Large Language Models without Retraining**|Bing Han et.al.|[2508.09190](http://arxiv.org/abs/2508.09190)|null|
|**2025-08-12**|**Securing Educational LLMs: A Generalised Taxonomy of Attacks on LLMs and DREAD Risk Assessment**|Farzana Zahid et.al.|[2508.08629](http://arxiv.org/abs/2508.08629)|null|
|**2025-08-11**|**Multi-Turn Jailbreaks Are Simpler Than They Seem**|Xiaoxue Yang et.al.|[2508.07646](http://arxiv.org/abs/2508.07646)|null|
|**2025-08-10**|**A Real-Time, Self-Tuning Moderator Framework for Adversarial Prompt Detection**|Ivan Zhang et.al.|[2508.07139](http://arxiv.org/abs/2508.07139)|null|
|**2025-08-09**|**Many-Turn Jailbreaking**|Xianjun Yang et.al.|[2508.06755](http://arxiv.org/abs/2508.06755)|null|
|**2025-08-13**|**LLM Robustness Leaderboard v1 --Technical report**|Pierre Peigné - Lefebvre et.al.|[2508.06296](http://arxiv.org/abs/2508.06296)|null|
|**2025-11-15**|**SceneJailEval: A Scenario-Adaptive Multi-Dimensional Framework for Jailbreak Evaluation**|Lai Jiang et.al.|[2508.06194](http://arxiv.org/abs/2508.06194)|null|
|**2025-08-13**|**Guardians and Offenders: A Survey on Harmful Content Generation and Safety Mitigation of LLM**|Chi Zhang et.al.|[2508.05775](http://arxiv.org/abs/2508.05775)|null|
|**2025-08-11**|**Universally Unfiltered and Unseen:Input-Agnostic Multimodal Jailbreaks against Text-to-Image Model Safeguards**|Song Yan et.al.|[2508.05658](http://arxiv.org/abs/2508.05658)|null|
|**2025-08-07**|**JPS: Jailbreak Multimodal Large Language Models with Collaborative Visual Perturbation and Textual Steering**|Renmiao Chen et.al.|[2508.05087](http://arxiv.org/abs/2508.05087)|null|
|**2026-05-06**|**ReasoningGuard: Safeguarding Large Reasoning Models with Inference-time Safety Aha Moments**|Yuquan Wang et.al.|[2508.04204](http://arxiv.org/abs/2508.04204)|null|
|**2025-08-06**|**Eliciting and Analyzing Emergent Misalignment in State-of-the-Art Large Language Models**|Siddhant Panpatil et.al.|[2508.04196](http://arxiv.org/abs/2508.04196)|null|
|**2025-08-04**|**Large Reasoning Models Are Autonomous Jailbreak Agents**|Thilo Hagendorff et.al.|[2508.04039](http://arxiv.org/abs/2508.04039)|null|
|**2025-09-06**|**Evo-MARL: Co-Evolutionary Multi-Agent Reinforcement Learning for Internalized Safety**|Zhenyu Pan et.al.|[2508.03864](http://arxiv.org/abs/2508.03864)|null|
|**2026-02-04**|**When Good Sounds Go Adversarial: Jailbreaking Audio-Language Models with Benign Inputs**|Hiskias Dingeto et.al.|[2508.03365](http://arxiv.org/abs/2508.03365)|null|
|**2025-08-05**|**Beyond Surface-Level Detection: Towards Cognitive-Driven Defense Against Jailbreak Attacks via Meta-Operations Reasoning**|Rui Pu et.al.|[2508.03054](http://arxiv.org/abs/2508.03054)|null|
|**2025-08-27**|**CoCoTen: Detecting Adversarial Inputs to Large Language Models through Latent Space Features of Contextual Co-occurrence Tensors**|Sri Durga Sai Sowmya Kadali et.al.|[2508.02997](http://arxiv.org/abs/2508.02997)|null|
|**2026-02-13**|**Highlight & Summarize: RAG without the jailbreaks**|Giovanni Cherubin et.al.|[2508.02872](http://arxiv.org/abs/2508.02872)|null|
|**2025-08-04**|**TRACEALIGN -- Tracing the Drift: Attributing Alignment Failures to Training-Time Belief Sources in LLMs**|Amitava Das et.al.|[2508.02063](http://arxiv.org/abs/2508.02063)|null|
|**2026-01-14**|**Simulated Ensemble Attack: Transferring Jailbreaks Across Fine-tuned Vision-Language Models**|Ruofan Wang et.al.|[2508.01741](http://arxiv.org/abs/2508.01741)|null|
|**2025-08-02**|**PUZZLED: Jailbreaking LLMs through Word-Based Puzzles**|Yelim Ahn et.al.|[2508.01306](http://arxiv.org/abs/2508.01306)|null|
|**2025-09-24**|**Measuring Harmfulness of Computer-Using Agents**|Aaron Xuxiang Tian et.al.|[2508.00935](http://arxiv.org/abs/2508.00935)|null|
|**2025-08-01**|**LeakSealer: A Semisupervised Defense for LLMs Against Prompt Injection and Leakage Attacks**|Francesco Panebianco et.al.|[2508.00602](http://arxiv.org/abs/2508.00602)|null|
|**2026-04-15**|**Activation-Guided Local Editing for Jailbreaking Attacks**|Jiecong Wang et.al.|[2508.00555](http://arxiv.org/abs/2508.00555)|null|
|**2026-02-23**|**Role-Aware Language Models for Secure and Contextualized Access Control in Organizations**|Saeed Almheiri et.al.|[2507.23465](http://arxiv.org/abs/2507.23465)|null|
|**2025-11-17**|**Exploiting Synergistic Cognitive Biases to Bypass Safety in LLMs**|Xikang Yang et.al.|[2507.22564](http://arxiv.org/abs/2507.22564)|null|
|**2026-03-25**|**Enhancing Jailbreak Attacks on LLMs via Persona Prompts**|Zheng Zhang et.al.|[2507.22171](http://arxiv.org/abs/2507.22171)|null|
|**2025-07-29**|**Strategic Deflection: Defending LLMs from Logit Manipulation**|Yassine Rachidy et.al.|[2507.22160](http://arxiv.org/abs/2507.22160)|null|
|**2025-07-29**|**Secure Tug-of-War (SecTOW): Iterative Defense-Attack Training with Reinforcement Learning for Multimodal Model Security**|Muzhi Dai et.al.|[2507.22037](http://arxiv.org/abs/2507.22037)|null|
|**2025-07-29**|**Anyone Can Jailbreak: Prompt-Based Attacks on LLMs and T2Is**|Ahmed B Mustafa et.al.|[2507.21820](http://arxiv.org/abs/2507.21820)|null|
|**2026-04-08**|**PRISM: Programmatic Reasoning with Image Sequence Manipulation for LVLM Jailbreaking**|Quanchen Zou et.al.|[2507.21540](http://arxiv.org/abs/2507.21540)|null|
|**2025-07-27**|**The Blessing and Curse of Dimensionality in Safety Alignment**|Rachel S. Y. Teo et.al.|[2507.20333](http://arxiv.org/abs/2507.20333)|null|
|**2025-07-25**|**Jailbreaking Large Language Diffusion Models: Revealing Hidden Safety Flaws in Diffusion-Based Text Generation**|Yuanhe Zhang et.al.|[2507.19227](http://arxiv.org/abs/2507.19227)|null|
|**2025-10-09**|**Can Small-Scale Data Poisoning Exacerbate Dialect-Linked Biases in Large Language Models?**|Chaymaa Abbas et.al.|[2507.19195](http://arxiv.org/abs/2507.19195)|null|
|**2025-07-20**|**AlphaAlign: Incentivizing Safety Alignment with Extremely Simplified Reinforcement Learning**|Yi Zhang et.al.|[2507.14987](http://arxiv.org/abs/2507.14987)|null|
|**2025-07-18**|**Innocence in the Crossfire: Roles of Skip Connections in Jailbreaking Visual Language Models**|Palash Nandi et.al.|[2507.13761](http://arxiv.org/abs/2507.13761)|null|
|**2025-07-17**|**Paper Summary Attack: Jailbreaking LLMs through LLM Safety Papers**|Liang Lin et.al.|[2507.13474](http://arxiv.org/abs/2507.13474)|null|
|**2026-04-01**|**Jailbreaking Generative AI: Multivector Phishing Threats and Transformer based Defenses**|Rina Mishra et.al.|[2507.12185](http://arxiv.org/abs/2507.12185)|null|
|**2026-07-06**|**LLMs Encode Harmfulness and Refusal Separately**|Jiachen Zhao et.al.|[2507.11878](http://arxiv.org/abs/2507.11878)|null|
|**2025-09-20**|**Jailbreak-Tuning: Models Efficiently Learn Jailbreak Susceptibility**|Brendan Murphy et.al.|[2507.11630](http://arxiv.org/abs/2507.11630)|null|
|**2026-07-06**|**ARMOR: Aligning Secure and Safe Large Language Models via Meticulous Reasoning**|Zhengyue Zhao et.al.|[2507.11500](http://arxiv.org/abs/2507.11500)|null|
|**2026-02-10**|**The Devil behind the mask: An emergent safety vulnerability of Diffusion LLMs**|Zichen Wen et.al.|[2507.11097](http://arxiv.org/abs/2507.11097)|null|
|**2025-07-17**|**SEALGuard: Safeguarding the Multilingual Conversations in Southeast Asian Languages for LLM Software Systems**|Wenliang Shan et.al.|[2507.08898](http://arxiv.org/abs/2507.08898)|null|
|**2026-03-02**|**Toward a Dynamic Stackelberg Game-Theoretic Framework for Agentic AI Defense Against LLM Jailbreaking**|Zhengye Han et.al.|[2507.08207](http://arxiv.org/abs/2507.08207)|null|
|**2025-07-06**|**Mass-Scale Analysis of In-the-Wild Conversations Reveals Complexity Bounds on LLM Jailbreaking**|Aldan Creo et.al.|[2507.08014](http://arxiv.org/abs/2507.08014)|null|
|**2025-07-10**|**GuardVal: Dynamic Large Language Model Jailbreak Evaluation for Comprehensive Safety Testing**|Peiyan Zhang et.al.|[2507.07735](http://arxiv.org/abs/2507.07735)|null|
|**2025-10-14**|**Attention-Aware GNN-based Input Defense against Multi-Turn LLM Jailbreak**|Zixuan Huang et.al.|[2507.07146](http://arxiv.org/abs/2507.07146)|null|
|**2025-12-18**|**On the Robustness of Verbal Confidence of LLMs in Adversarial Attacks**|Stephen Obadinma et.al.|[2507.06489](http://arxiv.org/abs/2507.06489)|null|
|**2025-07-09**|**Foundation Model Self-Play: Open-Ended Strategy Innovation via Foundation Models**|Aaron Dharna et.al.|[2507.06466](http://arxiv.org/abs/2507.06466)|null|
|**2025-07-08**|**The bitter lesson of misuse detection**|Hadrien Mariaccia et.al.|[2507.06282](http://arxiv.org/abs/2507.06282)|null|
|**2025-08-06**|**CAVGAN: Unifying Jailbreak and Defense of LLMs via Generative Adversarial Attacks on their Internal Representations**|Xiaohu Li et.al.|[2507.06043](http://arxiv.org/abs/2507.06043)|null|
|**2026-05-21**|**Optimus: A Robust Defense Framework for Mitigating Toxicity while Fine-Tuning Conversational AI**|Aravind Cheruvu et.al.|[2507.05660](http://arxiv.org/abs/2507.05660)|null|
|**2025-11-21**|**Response Attack: Exploiting Contextual Priming to Jailbreak Large Language Models**|Ziqi Miao et.al.|[2507.05248](http://arxiv.org/abs/2507.05248)|null|
|**2026-07-11**|**Trojan Horse Prompting: Jailbreaking Conversational Multimodal Models by Forging Assistant Message**|Wei Duan et.al.|[2507.04673](http://arxiv.org/abs/2507.04673)|null|
|**2026-02-01**|**DP-Fusion: Token-Level Differentially Private Inference for Large Language Models**|Rushil Thareja et.al.|[2507.04531](http://arxiv.org/abs/2507.04531)|null|
|**2025-07-06**|**Attention Slipping: A Mechanistic Understanding of Jailbreak Attacks and Defenses in LLMs**|Xiaomeng Hu et.al.|[2507.04365](http://arxiv.org/abs/2507.04365)|null|
|**2025-07-08**|**On Jailbreaking Quantized Language Models Through Fault Injection Attacks**|Noureldin Zahran et.al.|[2507.03236](http://arxiv.org/abs/2507.03236)|null|
|**2025-07-01**|**`For Argument's Sake, Show Me How to Harm Myself!': Jailbreaking LLMs in Suicide and Self-Harm Contexts**|Annika M Schoene et.al.|[2507.02990](http://arxiv.org/abs/2507.02990)|null|
|**2025-06-29**|**A Representation Engineering Perspective on the Effectiveness of Multi-Turn Jailbreaks**|Blake Bullwinkel et.al.|[2507.02956](http://arxiv.org/abs/2507.02956)|null|
|**2025-09-16**|**Visual Contextual Attack: Jailbreaking MLLMs with Image-Driven Context Injection**|Ziqi Miao et.al.|[2507.02844](http://arxiv.org/abs/2507.02844)|null|
|**2025-07-03**|**Is Reasoning All You Need? Probing Bias in the Age of Reasoning Language Models**|Riccardo Cantini et.al.|[2507.02799](http://arxiv.org/abs/2507.02799)|null|
|**2025-08-19**|**PII Jailbreaking in LLMs via Activation Steering Reveals Personal Information Leakage**|Krishna Kanth Nakka et.al.|[2507.02332](http://arxiv.org/abs/2507.02332)|null|
|**2025-07-02**|**MGC: A Compiler Framework Exploiting Compositional Blindness in Aligned LLMs for Malware Generation**|Lu Yan et.al.|[2507.02057](http://arxiv.org/abs/2507.02057)|null|
|**2025-12-03**|**SafePTR: Token-Level Jailbreak Defense in Multimodal LLMs via Prune-then-Restore Mechanism**|Beitao Chen et.al.|[2507.01513](http://arxiv.org/abs/2507.01513)|null|
|**2025-10-27**|**Reasoning as an Adaptive Defense for Safety**|Taeyoun Kim et.al.|[2507.00971](http://arxiv.org/abs/2507.00971)|null|
|**2025-07-01**|**SafeMobile: Chain-level Jailbreak Detection and Automated Evaluation for Multimodal Mobile Agents**|Siyuan Liang et.al.|[2507.00841](http://arxiv.org/abs/2507.00841)|null|
|**2025-06-30**|**Linearly Decoding Refused Knowledge in Aligned Language Models**|Aryan Shrivastava et.al.|[2507.00239](http://arxiv.org/abs/2507.00239)|null|
|**2025-06-30**|**Leveraging the Potential of Prompt Engineering for Hate Speech Detection in Low-Resource Languages**|Ruhina Tabasshum Prome et.al.|[2506.23930](http://arxiv.org/abs/2506.23930)|null|
|**2025-06-30**|**Evaluating Multi-Agent Defences Against Jailbreaking Attacks on Large Language Models**|Maria Carolina Cornelia Wit et.al.|[2506.23576](http://arxiv.org/abs/2506.23576)|null|
|**2025-08-27**|**Agent-to-Agent Theory of Mind: Testing Interlocutor Awareness among Large Language Models**|Younwoo Choi et.al.|[2506.22957](http://arxiv.org/abs/2506.22957)|null|
|**2026-05-30**|**VERA: Variational Inference Framework for Jailbreaking Large Language Models**|Anamika Lochab et.al.|[2506.22666](http://arxiv.org/abs/2506.22666)|null|
|**2025-08-13**|**MetaCipher: A Time-Persistent and Universal Multi-Agent Framework for Cipher-Based Jailbreak Attacks for LLMs**|Boyuan Chen et.al.|[2506.22557](http://arxiv.org/abs/2506.22557)|null|
|**2025-07-02**|**Red Teaming for Generative AI, Report on a Copyright-Focused Exercise Completed in an Academic Medical Center**|James Wen et.al.|[2506.22523](http://arxiv.org/abs/2506.22523)|null|
|**2025-06-27**|**Advancing Jailbreak Strategies: A Hybrid Approach to Exploiting LLM Vulnerabilities and Bypassing Modern Defenses**|Mohamed Ahmed et.al.|[2506.21972](http://arxiv.org/abs/2506.21972)|null|
|**2025-06-24**|**PrivacyXray: Detecting Privacy Breaches in LLMs through Semantic Consistency and Probability Certainty**|Jinwen He et.al.|[2506.19563](http://arxiv.org/abs/2506.19563)|null|
|**2025-10-21**|**MSR-Align: Policy-Grounded Multimodal Alignment for Safety-Aware Reasoning in Vision-Language Models**|Yinan Xia et.al.|[2506.19257](http://arxiv.org/abs/2506.19257)|null|
|**2025-06-23**|**Command-V: Pasting LLM Behaviors via Activation Profiles**|Barry Wang et.al.|[2506.19140](http://arxiv.org/abs/2506.19140)|null|
|**2026-05-25**|**SoK: A Comprehensive Security Analysis of Jailbreak Resilience in GPT and DeepSeek Models**|Xiaodong Wu et.al.|[2506.18543](http://arxiv.org/abs/2506.18543)|null|
|**2025-06-23**|**NSFW-Classifier Guided Prompt Sanitization for Safe Text-to-Image Generation**|Yu Xie et.al.|[2506.18325](http://arxiv.org/abs/2506.18325)|null|
|**2025-09-29**|**GRAF: Multi-turn Jailbreaking via Global Refinement and Active Fabrication**|Hua Tang et.al.|[2506.17881](http://arxiv.org/abs/2506.17881)|null|
|**2026-04-24**|**Toward Principled LLM Safety Testing: Solving the Jailbreak Oracle Problem**|Shuyi Lin et.al.|[2506.17299](http://arxiv.org/abs/2506.17299)|null|
|**2026-06-08**|**Efficient and Stealthy Jailbreak Attacks via Adversarial Prompt Distillation from LLMs to SLMs**|Xiang Li et.al.|[2506.17231](http://arxiv.org/abs/2506.17231)|null|
|**2025-06-20**|**From Concepts to Components: Concept-Agnostic Attention Module Discovery in Transformers**|Jingtong Su et.al.|[2506.17052](http://arxiv.org/abs/2506.17052)|null|
|**2025-09-20**|**MIST: Jailbreaking Black-box Large Language Models via Iterative Semantic Tuning**|Muyang Zheng et.al.|[2506.16792](http://arxiv.org/abs/2506.16792)|null|
|**2025-06-20**|**Cross-Modal Obfuscation for Jailbreak Attacks on Large Vision-Language Models**|Lei Jiang et.al.|[2506.16760](http://arxiv.org/abs/2506.16760)|null|
|**2025-06-19**|**Probe before You Talk: Towards Black-box Defense against Backdoor Unalignment for Large Language Models**|Biao Yi et.al.|[2506.16447](http://arxiv.org/abs/2506.16447)|null|
|**2025-06-19**|**Probing the Robustness of Large Language Models Safety to Latent Perturbations**|Tianle Gu et.al.|[2506.16078](http://arxiv.org/abs/2506.16078)|null|
|**2026-03-06**|**Sysformer: Safeguarding Frozen Large Language Models with Adaptive System Prompts**|Kartik Sharma et.al.|[2506.15751](http://arxiv.org/abs/2506.15751)|null|
|**2025-08-01**|**From LLMs to MLLMs to Agents: A Survey of Emerging Paradigms in Jailbreak Attacks and Defenses within LLM Ecosystem**|Yanxu Mao et.al.|[2506.15170](http://arxiv.org/abs/2506.15170)|null|
|**2025-06-16**|**Alignment Quality Index (AQI) : Beyond Refusals: AQI as an Intrinsic Alignment Diagnostic via Latent Geometry, Cluster Divergence, and Layer wise Pooled Representations**|Abhilekh Borah et.al.|[2506.13901](http://arxiv.org/abs/2506.13901)|null|
|**2026-05-22**|**Safe-Child-LLM: A Developmental Benchmark for Evaluating LLM Safety in Child-LLM Interactions**|Junfeng Jiao et.al.|[2506.13510](http://arxiv.org/abs/2506.13510)|null|
|**2025-10-28**|**Jailbreak Transferability Emerges from Shared Representations**|Rico Angell et.al.|[2506.12913](http://arxiv.org/abs/2506.12913)|null|
|**2025-12-21**|**Universal Jailbreak Suffixes Are Strong Attention Hijackers**|Matan Ben-Tov et.al.|[2506.12880](http://arxiv.org/abs/2506.12880)|null|
|**2025-06-15**|**SecurityLingua: Efficient Defense of LLM Jailbreak Attacks via Security-Aware Prompt Compression**|Yucheng Li et.al.|[2506.12707](http://arxiv.org/abs/2506.12707)|null|
|**2025-06-15**|**Alphabet Index Mapping: Jailbreaking LLMs through Semantic Dissimilarity**|Bilal Saleh Husain et.al.|[2506.12685](http://arxiv.org/abs/2506.12685)|null|
|**2025-07-11**|**Pushing the Limits of Safety: A Technical Report on the ATLAS Challenge 2025**|Zonghao Ying et.al.|[2506.12430](http://arxiv.org/abs/2506.12430)|null|
|**2026-04-27**|**Exploring the Secondary Risks of Large Language Models**|Jiawei Chen et.al.|[2506.12382](http://arxiv.org/abs/2506.12382)|null|
|**2025-09-30**|**QGuard:Question-based Zero-shot Guard for Multi-modal LLM Safety**|Taegyeong Lee et.al.|[2506.12299](http://arxiv.org/abs/2506.12299)|null|
|**2025-06-13**|**InfoFlood: Jailbreaking Large Language Models with Information Overload**|Advait Yadav et.al.|[2506.12274](http://arxiv.org/abs/2506.12274)|null|
|**2025-06-13**|**Investigating Vulnerabilities and Defenses Against Audio-Visual Attacks: A Comprehensive Survey Emphasizing Multimodal Models**|Jinming Wen et.al.|[2506.11521](http://arxiv.org/abs/2506.11521)|null|
|**2025-09-24**|**How Well Can Reasoning Models Identify and Recover from Unhelpful Thoughts?**|Sohee Yang et.al.|[2506.10979](http://arxiv.org/abs/2506.10979)|null|
|**2025-10-16**|**SoK: Evaluating Jailbreak Guardrails for Large Language Models**|Xunguang Wang et.al.|[2506.10597](http://arxiv.org/abs/2506.10597)|null|
|**2025-09-27**|**Beyond Jailbreaking: Auditing Contextual Privacy in LLM Agents**|Saswat Das et.al.|[2506.10171](http://arxiv.org/abs/2506.10171)|null|
|**2025-06-10**|**Evaluation empirique de la sécurisation et de l'alignement de ChatGPT et Gemini: analyse comparative des vulnérabilités par expérimentations de jailbreaks**|Rafaël Nouailles et.al.|[2506.10029](http://arxiv.org/abs/2506.10029)|null|
|**2025-06-09**|**LLMs Caught in the Crossfire: Malware Requests and Jailbreak Challenges**|Haoyang Li et.al.|[2506.10022](http://arxiv.org/abs/2506.10022)|null|
|**2025-06-07**|**From Threat to Tool: Leveraging Refusal-Aware Injection Attacks for Safety Alignment**|Kyubyung Chae et.al.|[2506.10020](http://arxiv.org/abs/2506.10020)|null|
|**2025-08-23**|**Effective Red-Teaming of Policy-Adherent Agents**|Itay Nakash et.al.|[2506.09600](http://arxiv.org/abs/2506.09600)|null|
|**2026-04-09**|**Enhancing the Safety of Medical Vision-Language Models by Synthetic Demonstrations**|Zhiyu Xue et.al.|[2506.09067](http://arxiv.org/abs/2506.09067)|null|
|**2025-09-28**|**AdversariaL attacK sAfety aLIgnment(ALKALI): Safeguarding LLMs through GRACE: Geometric Representation-Aware Contrastive Enhancement- Introducing Adversarial Vulnerability Quality Index (AVQI)**|Danush Khanna et.al.|[2506.08885](http://arxiv.org/abs/2506.08885)|null|
|**2025-10-24**|**RSafe: Incentivizing proactive reasoning to build robust and adaptive LLM safeguards**|Jingnan Zheng et.al.|[2506.07736](http://arxiv.org/abs/2506.07736)|null|
|**2025-06-09**|**Evaluating LLMs Robustness in Less Resourced Languages with Proxy Models**|Maciej Chrabąszcz et.al.|[2506.07645](http://arxiv.org/abs/2506.07645)|null|
|**2025-06-09**|**TwinBreak: Jailbreaking LLM Security Alignments based on Twin Prompts**|Torsten Krauß et.al.|[2506.07596](http://arxiv.org/abs/2506.07596)|null|
|**2026-02-24**|**When Style Breaks Safety: Defending LLMs Against Superficial Style Alignment**|Yuxin Xiao et.al.|[2506.07452](http://arxiv.org/abs/2506.07452)|null|
|**2025-06-09**|**Beyond Jailbreaks: Revealing Stealthier and Broader LLM Security Risks Stemming from Alignment Failures**|Yukai Zhou et.al.|[2506.07402](http://arxiv.org/abs/2506.07402)|null|
|**2026-06-25**|**HauntAttack: When Attack Follows Reasoning as a Shadow**|Jingyuan Ma et.al.|[2506.07031](http://arxiv.org/abs/2506.07031)|null|
|**2026-02-08**|**AlphaSteer: Learning Refusal Steering with Principled Null-Space Constraint**|Leheng Sheng et.al.|[2506.07022](http://arxiv.org/abs/2506.07022)|null|
|**2026-04-09**|**Auditing Black-Box LLM APIs with a Rank-Based Uniformity Test**|Xiaoyuan Zhu et.al.|[2506.06975](http://arxiv.org/abs/2506.06975)|null|
|**2025-07-09**|**Saffron-1: Safety Inference Scaling**|Ruizhong Qiu et.al.|[2506.06444](http://arxiv.org/abs/2506.06444)|null|
|**2025-06-05**|**Why LLM Safety Guardrails Collapse After Fine-tuning: A Similarity Analysis Between Alignment and Fine-tuning Datasets**|Lei Hsiung et.al.|[2506.05346](http://arxiv.org/abs/2506.05346)|null|
|**2025-11-25**|**HoliSafe: Holistic Safety Benchmarking and Modeling for Vision-Language Model**|Youngwan Lee et.al.|[2506.04704](http://arxiv.org/abs/2506.04704)|null|
|**2025-06-03**|**Adversarial Attacks on Robotic Vision Language Action Models**|Eliot Krzysztof Jones et.al.|[2506.03350](http://arxiv.org/abs/2506.03350)|null|
|**2026-02-15**|**It's the Thought that Counts: Evaluating the Attempts of Frontier LLMs to Persuade on Harmful Topics**|Matthew Kowal et.al.|[2506.02873](http://arxiv.org/abs/2506.02873)|null|
|**2026-02-17**|**From Prompts to Protection: Large Language Model-Enabled In-Context Learning for Smart Public Safety UAV**|Yousef Emami et.al.|[2506.02649](http://arxiv.org/abs/2506.02649)|null|
|**2026-03-03**|**BitBypass: A New Direction in Jailbreaking Aligned Large Language Models with Bitstream Camouflage**|Kalyan Nakka et.al.|[2506.02479](http://arxiv.org/abs/2506.02479)|null|
|**2026-04-18**|**ReGA: Model-Based Safeguard for LLMs via Representation-Guided Abstraction**|Zeming Wei et.al.|[2506.01770](http://arxiv.org/abs/2506.01770)|null|
|**2025-06-02**|**Align is not Enough: Multimodal Universal Jailbreak Attack against Multimodal Large Language Models**|Youze Wang et.al.|[2506.01307](http://arxiv.org/abs/2506.01307)|null|
|**2025-06-01**|**Predicting Empirical AI Research Outcomes with Language Models**|Jiaxin Wen et.al.|[2506.00794](http://arxiv.org/abs/2506.00794)|null|
|**2025-06-01**|**Jailbreak-R1: Exploring the Jailbreak Capabilities of LLMs via Reinforcement Learning**|Weiyang Guo et.al.|[2506.00782](http://arxiv.org/abs/2506.00782)|null|
|**2025-12-06**|**CoP: Agentic Red-teaming for Large Language Models using Composition of Principles**|Chen Xiong et.al.|[2506.00781](http://arxiv.org/abs/2506.00781)|null|
|**2025-05-31**|**Con Instruction: Universal Jailbreaking of Multimodal Large Language Models via Non-Textual Modalities**|Jiahui Geng et.al.|[2506.00548](http://arxiv.org/abs/2506.00548)|null|
|**2026-04-17**|**TRIDENT: Enhancing Large Language Model Safety with Tri-Dimensional Diversified Red-Teaming Data Synthesis**|Xiaorui Wu et.al.|[2505.24672](http://arxiv.org/abs/2505.24672)|null|
|**2025-05-30**|**AMIA: Automatic Masking and Joint Intention Analysis Makes LVLMs Robust Jailbreak Defenders**|Yuqi Zhang et.al.|[2505.24519](http://arxiv.org/abs/2505.24519)|null|
|**2025-05-30**|**Model Unlearning via Sparse Autoencoder Subspace Guided Projections**|Xu Wang et.al.|[2505.24428](http://arxiv.org/abs/2505.24428)|null|
|**2025-05-30**|**From Hallucinations to Jailbreaks: Rethinking the Vulnerability of Large Foundation Models**|Haibo Jin et.al.|[2505.24232](http://arxiv.org/abs/2505.24232)|null|
|**2025-05-28**|**GeneBreaker: Jailbreak Attacks against DNA Language Models with Pathogenicity Guidance**|Zaixi Zhang et.al.|[2505.23839](http://arxiv.org/abs/2505.23839)|null|
|**2025-05-29**|**Understanding Refusal in Language Models with Sparse Autoencoders**|Wei Jie Yeo et.al.|[2505.23556](http://arxiv.org/abs/2505.23556)|null|
|**2026-03-15**|**AJF: Adaptive Jailbreak Framework Based on the Comprehension Ability of Black-Box Large Language Models**|Mingyu Yu et.al.|[2505.23404](http://arxiv.org/abs/2505.23404)|null|
|**2025-05-28**|**Adaptive Detoxification: Safeguarding General Capabilities of LLMs through Toxicity-Aware Knowledge Editing**|Yifan Lu et.al.|[2505.22298](http://arxiv.org/abs/2505.22298)|null|
|**2025-05-28**|**Test-Time Immunization: A Universal Defense Framework Against Jailbreaks for (Multimodal) Large Language Models**|Yongcan Yu et.al.|[2505.22271](http://arxiv.org/abs/2505.22271)|null|
|**2025-05-28**|**Jailbreak Distillation: Renewable Safety Benchmarking**|Jingyu Zhang et.al.|[2505.22037](http://arxiv.org/abs/2505.22037)|null|
|**2025-05-27**|**Towards Safety Reasoning in LLMs: AI-agentic Deliberation for Policy-embedded CoT Data Creation**|Tharindu Kumarage et.al.|[2505.21784](http://arxiv.org/abs/2505.21784)|null|
|**2025-05-26**|**Benign-to-Toxic Jailbreaking: Inducing Harmful Responses from Harmless Prompts**|Hee-Seon Kim et.al.|[2505.21556](http://arxiv.org/abs/2505.21556)|null|
|**2025-05-28**|**Breaking the Ceiling: Exploring the Potential of Jailbreak Attacks through Expanding Strategy Space**|Yao Huang et.al.|[2505.21277](http://arxiv.org/abs/2505.21277)|null|
|**2026-01-24**|**Jailbreak-as-a-Service++: Unveiling Distributed AI-Driven Malicious Information Campaigns Powered by LLM Crowdsourcing**|Yu Yan et.al.|[2505.21184](http://arxiv.org/abs/2505.21184)|null|
|**2025-05-27**|**Improved Representation Steering for Language Models**|Zhengxuan Wu et.al.|[2505.20809](http://arxiv.org/abs/2505.20809)|null|
|**2026-03-15**|**Guiding Giants: Lightweight Controllers for Weighted Activation Steering in LLMs**|Amr Hegazy et.al.|[2505.20309](http://arxiv.org/abs/2505.20309)|null|
|**2025-05-26**|**Lifelong Safety Alignment for Language Models**|Haoyu Wang et.al.|[2505.20259](http://arxiv.org/abs/2505.20259)|null|
|**2026-02-08**|**Capability-Based Scaling Trends for LLM-Based Red-Teaming**|Alexander Panfilov et.al.|[2505.20162](http://arxiv.org/abs/2505.20162)|null|
|**2025-10-27**|**Attention! Your Vision Language Model Could Be Maliciously Manipulated**|Xiaosen Wang et.al.|[2505.19911](http://arxiv.org/abs/2505.19911)|null|
|**2025-05-26**|**What Really Matters in Many-Shot Attacks? An Empirical Study of Long-Context Vulnerabilities in LLMs**|Sangyeop Kim et.al.|[2505.19773](http://arxiv.org/abs/2505.19773)|null|
|**2026-01-07**|**PAM: Training Policy-Aligned Moderation Filters at Scale**|Masoomali Fatehkia et.al.|[2505.19766](http://arxiv.org/abs/2505.19766)|null|
|**2025-05-28**|**VisCRA: A Visual Chain Reasoning Attack for Jailbreaking Multimodal Large Language Models**|Bingrui Sima et.al.|[2505.19684](http://arxiv.org/abs/2505.19684)|null|
|**2026-02-25**|**JailBound: Jailbreaking Internal Safety Boundaries of Vision-Language Models**|Jiaxin Song et.al.|[2505.19610](http://arxiv.org/abs/2505.19610)|null|
|**2026-05-23**|**Dynamic Optimization and Safety Indicator Injection for Jailbreaking Text-to-Image Models with Multimodal Safety Filters**|Zixuan Chen et.al.|[2505.18979](http://arxiv.org/abs/2505.18979)|null|
|**2025-05-24**|**Audio Jailbreak Attacks: Exposing Vulnerabilities in SpeechGPT in a White-Box Framework**|Binhao Ma et.al.|[2505.18864](http://arxiv.org/abs/2505.18864)|null|
|**2025-05-24**|**Does Representation Intervention Really Identify Desired Concepts and Elicit Alignment?**|Hongzheng Yang et.al.|[2505.18672](http://arxiv.org/abs/2505.18672)|null|
|**2025-05-24**|**Safety Alignment via Constrained Knowledge Unlearning**|Zesheng Shi et.al.|[2505.18588](http://arxiv.org/abs/2505.18588)|null|
|**2025-08-25**|**Exploring the Vulnerability of the Content Moderation Guardrail in Large Language Models via Intent Manipulation**|Jun Zhuang et.al.|[2505.18556](http://arxiv.org/abs/2505.18556)|null|
|**2025-05-22**|**Towards medical AI misalignment: a preliminary study**|Barbara Puccio et.al.|[2505.18212](http://arxiv.org/abs/2505.18212)|null|
|**2025-05-28**|**Survival Games: Human-LLM Strategic Showdowns under Severe Resource Scarcity**|Zhihong Chen et.al.|[2505.17937](http://arxiv.org/abs/2505.17937)|null|
|**2025-05-23**|**Does Chain-of-Thought Reasoning Really Reduce Harmfulness from Jailbreaking?**|Chengda Lu et.al.|[2505.17650](http://arxiv.org/abs/2505.17650)|null|
|**2025-05-23**|**One Model Transfer to All: On Robust Jailbreak Prompts Generation against LLMs**|Linbao Li et.al.|[2505.17598](http://arxiv.org/abs/2505.17598)|null|
|**2026-02-28**|**JALMBench: Benchmarking Jailbreak Vulnerabilities in Audio Language Models**|Zifan Peng et.al.|[2505.17568](http://arxiv.org/abs/2505.17568)|null|
|**2026-03-01**|**Chain-of-Lure: A Universal Jailbreak Attack Framework using Unconstrained Synthetic Narratives**|Wenhan Chang et.al.|[2505.17519](http://arxiv.org/abs/2505.17519)|null|
|**2026-02-25**|**Refusal Direction is Universal Across Safety-Aligned Languages**|Xinpeng Wang et.al.|[2505.17306](http://arxiv.org/abs/2505.17306)|null|
|**2025-05-22**|**MTSA: Multi-turn Safety Alignment for LLMs through Multi-round Red-teaming**|Weiyang Guo et.al.|[2505.17147](http://arxiv.org/abs/2505.17147)|null|
|**2026-02-28**|**Dynamic Token Reweighting for Robust Vision-Language Models**|Tanqiu Jiang et.al.|[2505.17132](http://arxiv.org/abs/2505.17132)|null|
|**2025-11-15**|**Chain-of-Thought Driven Adversarial Scenario Extrapolation for Robust Language Models**|Md Rafi Ur Rashid et.al.|[2505.17089](http://arxiv.org/abs/2505.17089)|null|
|**2025-08-11**|**Improving LLM Outputs Against Jailbreak Attacks with Expert Model Integration**|Tatia Tsmindashvili et.al.|[2505.17066](http://arxiv.org/abs/2505.17066)|null|
|**2026-04-26**|**PARASITE: Conditional System Prompt Poisoning to Hijack LLMs**|Viet Pham et.al.|[2505.16888](http://arxiv.org/abs/2505.16888)|null|
|**2026-03-12**|**Hiding in Plain Sight: A Steganographic Approach to Stealthy LLM Jailbreaks**|Jianing Geng et.al.|[2505.16765](http://arxiv.org/abs/2505.16765)|null|
|**2025-10-09**|**Watch your steps: Dormant Adversarial Behaviors that Activate upon LLM Finetuning**|Thibaud Gloaguen et.al.|[2505.16567](http://arxiv.org/abs/2505.16567)|null|
|**2025-05-22**|**Implicit Jailbreak Attacks via Cross-Modal Information Concealment on Vision-Language Models**|Zhaoxin Wang et.al.|[2505.16446](http://arxiv.org/abs/2505.16446)|null|
|**2025-05-26**|**Three Minds, One Legend: Jailbreak Large Reasoning Model with Adaptive Stacked Ciphers**|Viet-Anh Nguyen et.al.|[2505.16241](http://arxiv.org/abs/2505.16241)|null|
|**2025-11-17**|**SafeKey: Amplifying Aha-Moment Insights for Safety Reasoning**|Kaiwen Zhou et.al.|[2505.16186](http://arxiv.org/abs/2505.16186)|null|
|**2026-01-07**|**OpenEthics: A Comprehensive Ethical Evaluation of Open-Source Generative Large Language Models**|Yıldırım Özen et.al.|[2505.16036](http://arxiv.org/abs/2505.16036)|null|
|**2025-05-21**|**Scalable Defense against In-the-wild Jailbreaking Attacks with Safety Context Retrieval**|Taiye Chen et.al.|[2505.15753](http://arxiv.org/abs/2505.15753)|null|
|**2025-09-30**|**Silent Leaks: Implicit Knowledge Extraction Attack on RAG Systems through Benign Queries**|Yuhao Wang et.al.|[2505.15420](http://arxiv.org/abs/2505.15420)|null|
|**2025-05-21**|**Audio Jailbreak: An Open Comprehensive Benchmark for Jailbreaking Large Audio-Language Models**|Zirui Song et.al.|[2505.15406](http://arxiv.org/abs/2505.15406)|null|
|**2025-10-23**|**SAFEPATH: Preventing Harmful Reasoning in Chain-of-Thought via Early Alignment**|Wonje Jeung et.al.|[2505.14667](http://arxiv.org/abs/2505.14667)|null|
|**2025-08-26**|**sudoLLM: On Multi-role Alignment of Language Models**|Soumadeep Saha et.al.|[2505.14607](http://arxiv.org/abs/2505.14607)|null|
|**2025-10-23**|**Breaking Bad Tokens: Detoxification of LLMs Using Sparse Autoencoders**|Agam Goyal et.al.|[2505.14536](http://arxiv.org/abs/2505.14536)|null|
|**2025-05-20**|**Exploring Jailbreak Attacks on LLMs through Intent Concealment and Diversion**|Tiehan Cui et.al.|[2505.14316](http://arxiv.org/abs/2505.14316)|null|
|**2026-02-02**|**AudioJailbreak: Jailbreak Attacks against End-to-End Large Audio-Language Models**|Guangke Chen et.al.|[2505.14103](http://arxiv.org/abs/2505.14103)|null|
|**2025-09-26**|**Causes and Consequences of Representational Similarity in Machine Learning Models**|Zeyu Michael Li et.al.|[2505.13899](http://arxiv.org/abs/2505.13899)|null|
|**2025-05-26**|**PandaGuard: Systematic Evaluation of LLM Safety against Jailbreaking Attacks**|Guobin Shen et.al.|[2505.13862](http://arxiv.org/abs/2505.13862)|null|
|**2025-10-16**|**SPIRIT: Patching Speech Language Models against Jailbreak Attacks**|Amirbek Djanibekov et.al.|[2505.13541](http://arxiv.org/abs/2505.13541)|null|
|**2026-04-24**|**Logic Jailbreak: Efficiently Unlocking LLM Safety Restrictions Through Formal Logical Expression**|Jingyu Peng et.al.|[2505.13527](http://arxiv.org/abs/2505.13527)|null|
|**2026-04-28**|**Images Amplify Misinformation Sharing in Vision-Language Models**|Alice Plebe et.al.|[2505.13302](http://arxiv.org/abs/2505.13302)|null|
|**2025-05-18**|**BadNAVer: Exploring Jailbreak Attacks On Vision-and-Language Navigation**|Wenqi Lyu et.al.|[2505.12443](http://arxiv.org/abs/2505.12443)|null|
|**2025-05-18**|**The Tower of Babel Revisited: Multilingual Jailbreak Prompts on Closed-Source Large Language Models**|Linghan Huang et.al.|[2505.12287](http://arxiv.org/abs/2505.12287)|null|
|**2025-05-17**|**Why Not Act on What You Know? Unleashing Safety Potential of LLMs via Self-Aware Guard Enhancement**|Peng Ding et.al.|[2505.12060](http://arxiv.org/abs/2505.12060)|null|
|**2025-09-15**|**Multilingual Collaborative Defense for Large Language Models**|Hongliang Li et.al.|[2505.11835](http://arxiv.org/abs/2505.11835)|null|
|**2026-03-10**|**JULI: Jailbreak Large Language Models by Self-Introspection**|Jesson Wang et.al.|[2505.11790](http://arxiv.org/abs/2505.11790)|null|
|**2025-05-16**|**CARES: Comprehensive Evaluation of Safety and Adversarial Robustness in Medical LLMs**|Sijia Chen et.al.|[2505.11413](http://arxiv.org/abs/2505.11413)|null|
|**2025-05-16**|**LARGO: Latent Adversarial Reflection through Gradient Optimization for Jailbreaking LLMs**|Ran Li et.al.|[2505.10838](http://arxiv.org/abs/2505.10838)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

## Red Teaming

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**1998-08-09**|**The contribution of microlensing surveys to the distance scale**|J. P. Beaulieu et.al.|[astro-ph/9808080](http://arxiv.org/abs/astro-ph/9808080)|null|
|**2006-08-21**|**AEGIS: Galaxy Spectral Energy Distributions from the X-Ray to Radio**|N. P. Konidaris et.al.|[astro-ph/0608378](http://arxiv.org/abs/astro-ph/0608378)|null|
|**2006-08-10**|**The Solar Neighborhood XVII: Parallax Results from the CTIOPI 0.9m Program -- Twenty New Members of the RECONS 10 Parsec Sample**|Todd J. Henry et.al.|[astro-ph/0608230](http://arxiv.org/abs/astro-ph/0608230)|null|
|**2006-09-19**|**The Long Bar in the Milky Way. Corroboration of an old hypothesis**|M. Lopez-Corredoira et.al.|[astro-ph/0606201](http://arxiv.org/abs/astro-ph/0606201)|null|
|**2006-01-16**|**Spatial Distribution of Faint Fuzzy Star Clusters in NGC 5195**|Narae Hwang et.al.|[astro-ph/0601280](http://arxiv.org/abs/astro-ph/0601280)|null|
|**2005-07-22**|**Measuring the Growth of Structure with Spectroscopically Identified Groups and Clusters**|M. Davis et.al.|[astro-ph/0507555](http://arxiv.org/abs/astro-ph/0507555)|null|
|**2003-12-05**|**Rapid Growth of Massive Galaxies: A Paradox for Hierarchical Formation Models**|Hsiao-Wen Chen et.al.|[astro-ph/0312173](http://arxiv.org/abs/astro-ph/0312173)|null|
|**2003-11-03**|**Probing the Redshift Desert Using the Gemini Deep Deep Survey: observing galaxy mass assembly at z>1**|Karl Glazebrook et.al.|[astro-ph/0311045](http://arxiv.org/abs/astro-ph/0311045)|null|
|**2002-05-07**|**The power spectrum of galaxies in the 2dF 100k redshift survey**|Max Tegmark et.al.|[astro-ph/0111575](http://arxiv.org/abs/astro-ph/0111575)|null|
|**2001-05-21**|**Reconciliation of the Surface Brightness Fluctuations and Type Ia Supernovae Distance Scales**|Edward A. Ajhar et.al.|[astro-ph/0105366](http://arxiv.org/abs/astro-ph/0105366)|null|
|**2002-02-27**|**Is cosmology consistent?**|Xiaomin Wang et.al.|[astro-ph/0105091](http://arxiv.org/abs/astro-ph/0105091)|null|
|**2026-11-20**|**Reward Integrity in Adversarial Reinforcement Learning for LLM Guardrail Red-Teaming**|Chengming Liu et.al.|[2611.26998](http://arxiv.org/abs/2611.26998)|null|
|**2026-11-19**|**VisualJevBench: A Benchmark and Black-Box Attacks for Visual Typed Decision Models**|Li Zeng et.al.|[2611.25435](http://arxiv.org/abs/2611.25435)|null|
|**2026-11-18**|**PIPETTE: Prompt Injection Purple-Teaming for Robust LLM Agents**|Lipeng He et.al.|[2611.24362](http://arxiv.org/abs/2611.24362)|null|
|**2026-11-18**|**AutoPI: Taxonomy-Guided Adaptive Red Teaming for Prompt Injection in LLM Agents**|Stavros Damianakis et.al.|[2611.24313](http://arxiv.org/abs/2611.24313)|null|
|**2026-11-18**|**Learning to Coordinate: LLM-Guided Workflow Evolution for Token-Efficient Red Teaming**|Xiaoyang Xing et.al.|[2611.24221](http://arxiv.org/abs/2611.24221)|null|
|**2026-11-18**|**Incremental Speciation in Evolutionary Red Teaming of Large Language Models**|Onkar Shelar et.al.|[2611.23949](http://arxiv.org/abs/2611.23949)|null|
|**2026-11-18**|**Auditors Struggle to Catch Sabotage In End-to-End Transcripts of AI Safety Research**|Keshav Shenoy et.al.|[2611.21832](http://arxiv.org/abs/2611.21832)|null|
|**2026-11-15**|**Attacker Diversity Reduction in Adaptive LLM Red Teaming**|Chris Tava et.al.|[2611.19680](http://arxiv.org/abs/2611.19680)|null|
|**2026-11-14**|**VAST: Compiling Grounded Vulnerability Scenarios into Verifiable, Multi-Step Environments for Evaluating LLM Red-Team Agents**|Zhen Wan et.al.|[2611.19465](http://arxiv.org/abs/2611.19465)|null|
|**2026-10-30**|**Not All Steps Matter: Temporally Adaptive Spectral Control for Concept Removal in Diffusion Models**|Chanaka Thushitha Bandara et.al.|[2611.18678](http://arxiv.org/abs/2611.18678)|null|
|**2026-11-12**|**MobileProbe: Adaptive Security Evaluation of Mobile Agents via Trajectory-Aware Injection**|Yingbin Jin et.al.|[2611.16693](http://arxiv.org/abs/2611.16693)|null|
|**2026-11-16**|**Singularity-Bench: Can Agents Build Agents?**|Yang Zhou et.al.|[2611.16591](http://arxiv.org/abs/2611.16591)|null|
|**2026-11-16**|**ReA-Bench: Benchmarking Responsible Agent Auditing**|Zipeng Ye et.al.|[2611.16493](http://arxiv.org/abs/2611.16493)|null|
|**2026-11-12**|**Contain, Conform, Compare (Extended Version): A Red-Teamed Evaluation Kit for Small Coding Agents and the Full Record of Its Experiments**|Nguyen Minh Thang et.al.|[2611.16485](http://arxiv.org/abs/2611.16485)|null|
|**2026-11-10**|**Comparative Analysis of Agent Evaluation Frameworks: Stability, Detection, and Discovery in Enterprise Analytics Agents**|Howard Zhang et.al.|[2611.14493](http://arxiv.org/abs/2611.14493)|null|
|**2026-11-09**|**Scaling Adaptive Prompt Injection Attacks with Agent Swarms**|Alexey Kurakin et.al.|[2611.11861](http://arxiv.org/abs/2611.11861)|null|
|**2026-11-07**|**Generating Diverse and Verified Synthetic Clinical Notes with Labels by Construction**|Matthias Lehmann et.al.|[2611.10789](http://arxiv.org/abs/2611.10789)|null|
|**2026-11-06**|**AUTEUR: Acoustic Plan Learning for Red-Teaming Text-to-Audio Models**|Jiashu Zhang et.al.|[2611.09351](http://arxiv.org/abs/2611.09351)|null|
|**2026-11-06**|**GreyZone: Production-quality Agentic Application Threats**|Ruoyu Zhou et.al.|[2611.09161](http://arxiv.org/abs/2611.09161)|null|
|**2026-11-05**|**Benchmarks as Software: Terminal-Bench and the Case for Continuous Benchmarks**|E. Kelly Buchanan et.al.|[2611.08417](http://arxiv.org/abs/2611.08417)|null|
|**2026-11-05**|**Multimodal-SEA: Benchmarking AI Agent Security under Multimodal Social Engineering Attacks**|Zhitao He et.al.|[2611.08281](http://arxiv.org/abs/2611.08281)|null|
|**2026-11-05**|**Building Barricades: Red-Teaming Agentic Biosynthesis Planning**|Nicholas Roehner et.al.|[2611.08218](http://arxiv.org/abs/2611.08218)|null|
|**2026-11-05**|**Stress Testing Chain-of-Thought Monitoring Against Covert Misalignment**|Yao Huang et.al.|[2611.07586](http://arxiv.org/abs/2611.07586)|null|
|**2026-11-03**|**CloakFEM: Agentic FEM Code Generation for Red-Teaming Computational Resource Exhaustion**|Li Zheng et.al.|[2611.04356](http://arxiv.org/abs/2611.04356)|null|
|**2026-11-03**|**From Guidelines to Practice: Defining Requirements for AI Red-Teaming Tools**|Gia Phong Tran et.al.|[2611.04271](http://arxiv.org/abs/2611.04271)|null|
|**2026-11-01**|**HaloGuard 2.0: An Open-Weights Constitutional Output Guard for Multilingual Response Safety**|Ashmiya Lenin et.al.|[2611.02134](http://arxiv.org/abs/2611.02134)|null|
|**2026-10-30**|**On the Framing Effect of AI Red-Teaming Instructions: Evidence from Prior Exercises and Controlled Simulations**|Michael Feffer et.al.|[2611.00412](http://arxiv.org/abs/2611.00412)|null|
|**2026-10-30**|**ANGLER: Verifier-Grounded Benchmarking with an Adaptive Attacker for Web Agents**|Yini Huang et.al.|[2610.41272](http://arxiv.org/abs/2610.41272)|null|
|**2026-10-29**|**CoFiBreak: A Coarse-to-Fine Diversity Reward for Effective Multi-Turn Jailbreak**|Jialin Song et.al.|[2610.40926](http://arxiv.org/abs/2610.40926)|null|
|**2026-10-29**|**Red-Teaming Large Language Models in Low-Resource African Languages: A Case Study of Yoruba and Nigerian Pidgin**|Paula Chikaodinaka Anyanwu et.al.|[2610.39590](http://arxiv.org/abs/2610.39590)|null|
|**2026-10-28**|**FlipJev: Fast Black-Box Red Teaming Finds Universal Adversarial Suffixes for Typed Decision Models**|Xiaogeng Liu et.al.|[2610.38895](http://arxiv.org/abs/2610.38895)|null|
|**2026-10-28**|**Value Probes: Learned Value Functions for Beam-Search Red Teaming**|Jonathan F. Jao et.al.|[2610.38526](http://arxiv.org/abs/2610.38526)|null|
|**2026-10-27**|**PrivacyEvalClaw: A Tool-Augmented Deliberative Agent for Auditing Privacy Leakage in LLM Jailbreak Responses**|Krishna Kanth Nakka et.al.|[2610.36711](http://arxiv.org/abs/2610.36711)|null|
|**2026-10-27**|**What Victims Take Away: Attack Reuse and Defense Revision after Prompt-Injection Attacks**|Zihan Chen et.al.|[2610.36422](http://arxiv.org/abs/2610.36422)|null|
|**2026-10-26**|**The Watchtower Imperative: Lifespan-Calibrated Evaluation for Frontier AI**|Casey M. Williams et.al.|[2610.35725](http://arxiv.org/abs/2610.35725)|null|
|**2026-10-26**|**The Target Agent Is Its Own Best Critic but a Poor Proposer: Self-Improved Red Teaming**|Mintong Kang et.al.|[2610.34965](http://arxiv.org/abs/2610.34965)|null|
|**2026-10-26**|**Safe by Benchmark, Unsafe in Practice: Lessons from 1331 Child-Related AI Incidents**|Junfeng Jiao et.al.|[2610.34705](http://arxiv.org/abs/2610.34705)|null|
|**2026-10-27**|**SEEK: Skill Extraction with Evolving Knowledge against Frontier Science Agents**|Cheng Gui et.al.|[2610.34365](http://arxiv.org/abs/2610.34365)|null|
|**2026-10-23**|**Standing on Open Shoulders: Regional Fine-Tuning of Open-Weight Camera-Trap Models for UK Wildlife with Modest Data and Compute**|Paul Fergus et.al.|[2610.32573](http://arxiv.org/abs/2610.32573)|null|
|**2026-10-22**|**$M^3$ : A Multi-LLM System for Multi-Turn Jailbreaking as a Markov Decision Process**|Yuqing Huang et.al.|[2610.31937](http://arxiv.org/abs/2610.31937)|null|
|**2026-10-20**|**Black-Box Red-Teaming of Multi-Agent Systems via Reinforcement Learning**|Yuqi Jia et.al.|[2610.28966](http://arxiv.org/abs/2610.28966)|null|
|**2026-10-19**|**AutoRedClaw: Automated Red-Teaming for Claw-Style Agents**|Hao Li et.al.|[2610.27244](http://arxiv.org/abs/2610.27244)|null|
|**2026-10-19**|**Budgeted Attack Scheduling for LLM Red-Teaming: The Roles of Static Priors, Semantic Guidance, and Online Feedback**|Zhicheng Fang et.al.|[2610.25897](http://arxiv.org/abs/2610.25897)|null|
|**2026-10-19**|**ACE-Trader: Adversarial Co-Evolution for Generator-Critic Trading Systems**|Chang Zhou et.al.|[2610.25847](http://arxiv.org/abs/2610.25847)|null|
|**2026-10-19**|**Privacy-Preserving Robust Monitoring of Dense-Time Temporal Logic**|Charles Koll et.al.|[2610.25639](http://arxiv.org/abs/2610.25639)|null|
|**2026-10-18**|**SoK: PIAtlas: Decomposing the Unbounded Prompt Injection Attack Space**|Stavros Damianakis et.al.|[2610.24999](http://arxiv.org/abs/2610.24999)|null|
|**2026-10-16**|**Automated Rule Mutation for Emerging Attack Variants using Infrastructure-Aware Technique Proximity**|Sepehr Ghaffarzadegan et.al.|[2610.24162](http://arxiv.org/abs/2610.24162)|null|
|**2026-10-16**|**Red-Teaming Multi-Agent Attacks for Loss-of-Control Risks**|John Kitaoka et.al.|[2610.24052](http://arxiv.org/abs/2610.24052)|null|
|**2026-10-14**|**RedDarwin: Evolving Jailbreak Skills against Frontier LLMs**|Zhouyuan Ma et.al.|[2610.23726](http://arxiv.org/abs/2610.23726)|null|
|**2026-10-16**|**Trojan Horse: Automated Repository Poisoning against Coding Agents**|Xiao Yang et.al.|[2610.23109](http://arxiv.org/abs/2610.23109)|null|
|**2026-10-15**|**Refusal Is Not Robustness: Measuring Harmful Reachability in Autoregressive Language Models**|Parv Kapoor et.al.|[2610.22754](http://arxiv.org/abs/2610.22754)|null|
|**2026-10-19**|**LLM-Attack Suite: A Unified Red-Team Framework for Privacy Evaluation of Split and Distributed LLM Systems**|Georgios Politis et.al.|[2610.22722](http://arxiv.org/abs/2610.22722)|null|
|**2026-10-15**|**PROBE: Learning to Audit Policy Compliance in Tool-Using LLM Agents**|Kshitij Mishra et.al.|[2610.22124](http://arxiv.org/abs/2610.22124)|null|
|**2026-10-14**|**StepSafe: Learning Timely Intervention with Context-Aware Safety Reasoning**|Siyi Gu et.al.|[2610.20960](http://arxiv.org/abs/2610.20960)|null|
|**2026-10-14**|**Screwtape: Adversarial Transcript Editing for Monitor Red-Teaming**|Gosha Kozhevnikov et.al.|[2610.20941](http://arxiv.org/abs/2610.20941)|null|
|**2026-10-14**|**CoRedSkill: Stealthy Skill Composition Attacks via AST-Guided Injection**|Qichen Zhao et.al.|[2610.20049](http://arxiv.org/abs/2610.20049)|null|
|**2026-10-13**|**SpecCloak: Probing Harmful Code Generation through Engineering Specifications**|Wenbin Chen et.al.|[2610.17907](http://arxiv.org/abs/2610.17907)|null|
|**2026-10-12**|**ATTCK-R: Knowledge-Aware Long-Horizon Jailbreaking for Protected LLMs**|Md Mushfiqur Rahman et.al.|[2610.16305](http://arxiv.org/abs/2610.16305)|null|
|**2026-10-11**|**REPRO: Reflective Evolutionary Prompt Optimizer for Automated LLM Red-Teaming**|Abrar Alotaibi et.al.|[2610.15513](http://arxiv.org/abs/2610.15513)|null|
|**2026-10-10**|**Red-Teaming of Vision-Language-Action Models via Quality Diversity Environment Generation**|Shihan Zhao et.al.|[2610.14415](http://arxiv.org/abs/2610.14415)|null|
|**2026-10-09**|**X-AgentRed: Red-Teaming Personal Agents in Evolving Multi-Service Ecosystems**|Yeonsung Jung et.al.|[2610.13886](http://arxiv.org/abs/2610.13886)|null|
|**2026-10-08**|**DistressBench: Evaluating Multi-Dimensional Crisis Support in Large Language Models**|Drew Rein et.al.|[2610.12758](http://arxiv.org/abs/2610.12758)|null|
|**2026-10-08**|**Ecology of AI Agents: Collaboration Creates a Population Threshold for Takeoff**|Erin Crawley et.al.|[2610.12436](http://arxiv.org/abs/2610.12436)|null|
|**2026-10-08**|**Cited but Not Consulted: A Counterfactual Audit of Legal Chain-of-Thought Faithfulness**|Saisab Sadhu et.al.|[2610.12361](http://arxiv.org/abs/2610.12361)|null|
|**2026-10-08**|**ReSI: Recursive Safety Improvement toward Resistant and Resilient AI**|Jingnan Zheng et.al.|[2610.12233](http://arxiv.org/abs/2610.12233)|null|
|**2026-10-08**|**False Claims, Credible Images: A Red-Teaming Benchmark for Commercial Image Generators**|Zeyu Ye et.al.|[2610.11112](http://arxiv.org/abs/2610.11112)|null|
|**2026-10-07**|**Constrained-Action AI Remediation for SIEM/XDR via a NeMo-Guardrails Proxy**|Georgios Koutidis et.al.|[2610.09906](http://arxiv.org/abs/2610.09906)|null|
|**2026-10-08**|**Defensive Sufficiency in a Stackelberg Model of AI Security**|Subhabrata Majumdar et.al.|[2610.09892](http://arxiv.org/abs/2610.09892)|null|
|**2026-10-07**|**Adversarial Images Hijack Web Agents from Visual Grounding to Browser Execution**|Wanjing Han et.al.|[2610.09240](http://arxiv.org/abs/2610.09240)|null|
|**2026-10-06**|**ASPIRE: Agentic Safety & Prompt Injection Red-teaming Engine**|Pengfei He et.al.|[2610.08951](http://arxiv.org/abs/2610.08951)|null|
|**2026-10-05**|**ATLAS-AL: Adaptive Trust-Region for Latent Adversarial Searches via Active Learning**|Marsalis Gibson et.al.|[2610.07323](http://arxiv.org/abs/2610.07323)|null|
|**2026-10-04**|**Reflections and Fragments: Securing LLMs Against Sequential Mosaic Attacks**|Emanuele La Malfa et.al.|[2610.05346](http://arxiv.org/abs/2610.05346)|null|
|**2026-10-04**|**Red-TTT: Test-Time Training for Automated Jailbreaking Large Language Models**|Tongyan Hu et.al.|[2610.05282](http://arxiv.org/abs/2610.05282)|null|
|**2026-10-19**|**Penumbra: Sample-Efficient Adversarial Search for Regulatory Obligations**|Anthony Rhodes et.al.|[2610.04693](http://arxiv.org/abs/2610.04693)|null|
|**2026-10-03**|**StegoMemory: Agentic Memory Acts as Covert Steganographic Channel**|Snehasis Mukhopadhyay et.al.|[2610.04589](http://arxiv.org/abs/2610.04589)|null|
|**2026-10-02**|**Auditing the Privacy of Synthetic Gene Expression Data: A Unified Weighted-Distance Framework for No-Box Membership Inference**|Owen Tucker et.al.|[2610.04060](http://arxiv.org/abs/2610.04060)|null|
|**2026-10-01**|**MOMAT: Mixture of Multiple Atlases for Low-Power Jailbreak Defense of Quantized LLMs**|Boyang Li et.al.|[2610.01058](http://arxiv.org/abs/2610.01058)|null|
|**2026-10-01**|**Video-Index: A Curated Meta-Benchmark for Video Understanding**|Enxin Song et.al.|[2610.00960](http://arxiv.org/abs/2610.00960)|null|
|**2026-09-30**|**Towards Hierarchical Cyber Defense with Large Language Models: From Planning to Execution**|Harshith Doppalapudi et.al.|[2610.00590](http://arxiv.org/abs/2610.00590)|null|
|**2026-09-30**|**No One Architecture Fits All: A Cross-Environment Evaluation of Hierarchical Red Team Agents**|Ayan Javeed Shaikh et.al.|[2610.00557](http://arxiv.org/abs/2610.00557)|null|
|**2026-10-12**|**Measuring LLM Agent Defenses by Layer: GDA Measurement and an Envelope-Layer Attack-Defense Model**|Yuelin Han et.al.|[2610.00392](http://arxiv.org/abs/2610.00392)|null|
|**2026-09-30**|**Who Verifies the Graph? Misspecification Attacks on Causal Action Verification for Language Agents**|Fabio Rovai et.al.|[2609.40027](http://arxiv.org/abs/2609.40027)|null|
|**2026-09-30**|**Refusals That Bend: Measuring and Predicting Task Malleability in Embodied VLM Planners**|Leo Y. Lin et.al.|[2609.38971](http://arxiv.org/abs/2609.38971)|null|
|**2026-09-29**|**Frontier Autolab: Organizational Memory, Adversarial Dissent and Temporal Leakage in Multi-Agent LLM Firms Across Fifty Years of Technological Change**|Bravish Ghosh et.al.|[2609.36739](http://arxiv.org/abs/2609.36739)|null|
|**2026-09-29**|**CounterSteer: Suppressing Indirect Prompt Injection with Activation Steering**|Mark Russinovich et.al.|[2609.36570](http://arxiv.org/abs/2609.36570)|null|
|**2026-09-29**|**FinRT: Distilling Adaptive Red-Teaming Strategies into Reusable Adversarial Generators in Consumer Finance**|Rikhiya Ghosh et.al.|[2609.36474](http://arxiv.org/abs/2609.36474)|null|
|**2026-09-28**|**RISE: Red-teaming via Iterative Strategy Evolution for Modern Text-to-Image Models**|Dmitrii Kharlapenko et.al.|[2609.34920](http://arxiv.org/abs/2609.34920)|null|
|**2026-09-29**|**Climbing the Hill: Prompt Injection Red-Teaming Against Frontier Models with Curriculum Reinforcement Learning**|Chenlong Yin et.al.|[2609.33628](http://arxiv.org/abs/2609.33628)|null|
|**2026-09-26**|**SkillDRE: Dual-Stage Red-Team Evolution of Agent Skills via Pre-Execution and Runtime Feedback**|Pengyu Zhu et.al.|[2609.32400](http://arxiv.org/abs/2609.32400)|null|
|**2026-09-15**|**What Drives Dialectal Jailbreaks? An Ablation of Surface Form, Cultural Framing, and Strategy Banks**|Qingyang Xu et.al.|[2609.31664](http://arxiv.org/abs/2609.31664)|null|
|**2026-09-25**|**AgentXploit: Autonomous Repository-to-Runtime Red-Teaming for AI Agents**|Weida Liang et.al.|[2609.31318](http://arxiv.org/abs/2609.31318)|null|
|**2026-09-24**|**Stealth Apart, Harm Together: Skill Cascading Attacks on Skill-Based Agent Systems**|Zihao Zhu et.al.|[2609.30383](http://arxiv.org/abs/2609.30383)|null|
|**2026-09-23**|**CART: Closed-Loop Adaptive Red Teaming for Large Language Models**|Dongdong Zhang et.al.|[2609.27336](http://arxiv.org/abs/2609.27336)|null|
|**2026-07-29**|**Adversarial Course-of-Action Generation: Game-Theoretic Multi-Agent Algorithms for COA matching & COA generation**|Natan Vidra et.al.|[2609.26059](http://arxiv.org/abs/2609.26059)|null|
|**2026-09-20**|**Connecting the Dots in Agentic AI Security: A Cross-Dimensional Threat Taxonomy, Evaluation Maturity, and Open Challenges**|Heewon Baek et.al.|[2609.23894](http://arxiv.org/abs/2609.23894)|null|
|**2026-09-17**|**TPM-Attest: Hardware-Rooted Integrity Attestation as a Kernel-Level Anti-Cheat Alternative for Linux**|Anudeep Gedela et.al.|[2609.20909](http://arxiv.org/abs/2609.20909)|null|
|**2026-09-27**|**Red-Teaming Auto Mode: Improving Blocking Classifiers Against Malign Coding Agents**|Alex Remedios et.al.|[2609.19587](http://arxiv.org/abs/2609.19587)|null|
|**2026-09-15**|**Benchmarking Factual Robustness of LLMs via Multi-conversation Persuasion**|Zhuoang Cai et.al.|[2609.16777](http://arxiv.org/abs/2609.16777)|null|
|**2026-09-15**|**A Cyber Range Evaluation of Autonomous Network Incident Response Agents**|Jakob Nyberg et.al.|[2609.16541](http://arxiv.org/abs/2609.16541)|null|
|**2026-09-11**|**Mind the Gap: Detecting Description-Execution Mismatch Attacks in DAO Governance**|Bowen Cai et.al.|[2609.13601](http://arxiv.org/abs/2609.13601)|null|
|**2026-09-11**|**A Graph-Based Approach for Mapping Kernel-Level Telemetry to MITRE ATT&CK**|Matteo Lupinacci et.al.|[2609.12841](http://arxiv.org/abs/2609.12841)|null|
|**2026-09-09**|**Belief-State Engine: Augmenting LLMs for Principled Planning Under Partial Observability**|Arnab Chattopadhayay et.al.|[2609.10036](http://arxiv.org/abs/2609.10036)|null|
|**2026-09-09**|**Black-Box Red Teaming of Agentic AI: A Taxonomy-Driven Framework for Automated Risk Discovery**|Divyanshu Kumar et.al.|[2609.09647](http://arxiv.org/abs/2609.09647)|null|
|**2026-09-08**|**PrivEscalate: Measuring and Augmenting the Threat of LLM-Automated Linux Privilege Escalation**|Yixuan Liu et.al.|[2609.09087](http://arxiv.org/abs/2609.09087)|null|
|**2026-09-08**|**Structural Jailbreaks Generalize but Do Not Compound: A cross-provider and multilingual study of Involuntary In-Context Learning**|Tejasvi C. Addagada et.al.|[2609.08373](http://arxiv.org/abs/2609.08373)|null|
|**2026-09-08**|**ACEA: An Adversarial Co-Evolution Arena for Head-to-Head Red-Team and Blue-Team LLM Testing**|Yi Ting Shen et.al.|[2609.08256](http://arxiv.org/abs/2609.08256)|null|
|**2026-09-07**|**CoRL: Co-Evolutionary Reinforcement Learning for Adaptive Indirect Prompt-Injection Attacks and Defenses**|Boyang Zhang et.al.|[2609.07529](http://arxiv.org/abs/2609.07529)|null|
|**2026-09-06**|**A Translational Note on AI Safety Evaluation**|Madhava Gaikwad et.al.|[2609.06573](http://arxiv.org/abs/2609.06573)|null|
|**2026-09-05**|**Automatic Red Teaming for Implicit Vulnerabilities of Text-to-Image Models**|Chang Ma et.al.|[2609.06094](http://arxiv.org/abs/2609.06094)|null|
|**2026-09-03**|**SENTINEL-RL: Offloading Topological Reasoning from LLM Agents in the Security Operations Center**|Uday Vallabhaneni et.al.|[2609.04159](http://arxiv.org/abs/2609.04159)|null|
|**2026-08-31**|**EvoFlint: An Evolutionary Atlas of Multi-Turn LLM Vulnerabilities**|Feitong Qiao et.al.|[2609.00487](http://arxiv.org/abs/2609.00487)|null|
|**2026-08-31**|**SNAD: enabling discovery in the era of big data**|Maria Pruzhinskaya et.al.|[2608.30477](http://arxiv.org/abs/2608.30477)|null|
|**2026-08-31**|**EvoSkill Injection: Red-Teaming Autonomous Skill Generation and Evolution in Self-Evolving Agents**|Doyun Kim et.al.|[2608.30429](http://arxiv.org/abs/2608.30429)|null|
|**2026-10-03**|**SIR: Self-improving Red-teaming for Compute Use Agents**|Chen Xiong et.al.|[2608.30207](http://arxiv.org/abs/2608.30207)|null|
|**2026-08-28**|**Recognition Without Enforcement: Configuration-Dependent Failures in LLM Agent Instruction Arbitration and External Control**|Jun Wen Leong et.al.|[2608.28502](http://arxiv.org/abs/2608.28502)|null|
|**2026-08-27**|**If Agents Were Angels, No Governance Would Be Necessary: Out-of-Band Policy Enforcement at a Trusted Tool Boundary**|Marc Millstone et.al.|[2608.27646](http://arxiv.org/abs/2608.27646)|null|
|**2026-09-06**|**RedEvoAgent: Automatic Red-Teaming Agent with Experience-Driven Skill Evolution**|Junjie Zhang et.al.|[2608.27439](http://arxiv.org/abs/2608.27439)|null|
|**2026-09-22**|**Safety Does Not Compose: Non-Decaying Loop State for Autonomous LLM Agents**|Chenhao Wu et.al.|[2608.27141](http://arxiv.org/abs/2608.27141)|null|
|**2026-08-26**|**Confidently Wrong, Silently So: Auditing Undetectable Failures of a Deployed On-Device Language Model**|Shashwat Pandey et.al.|[2608.23663](http://arxiv.org/abs/2608.23663)|null|
|**2026-08-24**|**PsychJail: Exploring Psychological Jailbreaks via Multi-Turn Persuasion of LLM Policies**|Zeyu Feng et.al.|[2608.23028](http://arxiv.org/abs/2608.23028)|null|
|**2026-08-16**|**Agentic Security: A Systematization of Tools, Failure Modes, and Design Laws for LLM-Driven Penetration Testing**|Israt Moyeen Noumi et.al.|[2608.21423](http://arxiv.org/abs/2608.21423)|null|
|**2026-08-20**|**aiXamine: Unified Black-Box Evaluation of Cross-Dimensional Trade-offs in LLM Safety, Security, and Privacy**|Fatih Deniz et.al.|[2608.20554](http://arxiv.org/abs/2608.20554)|null|
|**2026-08-18**|**Trusted Workflow Relays:Cross-Tenant Email Abuse and Composable Red Team Initial-Access Primitives in Multi-Tenant Clouds**|Priyank Nigam et.al.|[2608.17361](http://arxiv.org/abs/2608.17361)|null|
|**2026-08-17**|**Fool's Gold: Defensive Deception Against Safety-Removal Attacks on Open-Weight Models**|Mark Russinovich et.al.|[2608.17202](http://arxiv.org/abs/2608.17202)|null|
|**2026-08-17**|**DiSCO: Defending text-to-image generation through distribution-guided contrastive prompt optimization**|Tong Zhang et.al.|[2608.17067](http://arxiv.org/abs/2608.17067)|null|
|**2026-08-17**|**JailbreakSkill: Scaling Automated Red-Teaming with Reusable and Ever-Evolving Skills**|Xiaoyu Wen et.al.|[2608.16465](http://arxiv.org/abs/2608.16465)|null|
|**2026-08-16**|**ARENA: Automated Red-Teaming for Large Audio Language Models**|Jiaming He et.al.|[2608.15578](http://arxiv.org/abs/2608.15578)|null|
|**2026-08-13**|**Reconcile Once, Write Anytime: A Trust-Tiered Librarian and a Multi-Agent Writer for Drift-Free, Point-in-Time Research**|Xing Zhang et.al.|[2608.12984](http://arxiv.org/abs/2608.12984)|null|
|**2026-08-11**|**IO Factory: Simulating AI-Enabled Influence Campaigns at Scale**|Lukasz Olejnik et.al.|[2608.10920](http://arxiv.org/abs/2608.10920)|null|
|**2026-08-11**|**REDAgentBench: Executable Red Teaming and Faithful Measurement of LLM Agent Systems**|Zixing Chen et.al.|[2608.10669](http://arxiv.org/abs/2608.10669)|null|
|**2026-08-10**|**Generating Attacks for LLMs with GFlowNets**|Berkay Ozcam et.al.|[2608.10171](http://arxiv.org/abs/2608.10171)|null|
|**2026-08-10**|**From Inaudible Inputs to Model Failures: Low-Frequency Safety Risks in LALMs**|Yuanhe Zhang et.al.|[2608.09158](http://arxiv.org/abs/2608.09158)|null|
|**2026-08-07**|**The Anatomy of a Prompt Injection: A Component Model for Structured Analysis**|Jeremy McHugh et.al.|[2608.07808](http://arxiv.org/abs/2608.07808)|null|
|**2026-08-06**|**Breaking Customized LLMs for Coding: Automated Red Teaming for Instruction Backdoor Attacks**|Yuchen Chen et.al.|[2608.05659](http://arxiv.org/abs/2608.05659)|null|
|**2026-08-05**|**Agent Against Agent: An Agentic System for Automatic Prompt Injection Red Teaming**|Yanting Wang et.al.|[2608.05108](http://arxiv.org/abs/2608.05108)|null|
|**2026-09-23**|**Trident : How to Break Deep Reinforcement Learning Cyber Defenses (Agentic)**|Ryozo Masukawa et.al.|[2608.04317](http://arxiv.org/abs/2608.04317)|null|
|**2026-08-03**|**A Multimodal Automatic Redteaming Evaluation based on Atomic Jailbreak Strategy Decoupling and Combination**|Shiji Zhao et.al.|[2608.04034](http://arxiv.org/abs/2608.04034)|null|
|**2026-06-23**|**Governing Execution Risk in Agentic AI Systems: A Trajectory-Guided Framework for Red Teaming**|Zhihao Zhu et.al.|[2608.04018](http://arxiv.org/abs/2608.04018)|null|
|**2026-08-03**|**Salami Attack: Stealthy Collusive Memory Poisoning against OpenClaw**|Zheng Lin et.al.|[2608.01637](http://arxiv.org/abs/2608.01637)|null|
|**2026-08-01**|**OpenART: Scaling Agent Red Teaming via Open-Ended Environment Evolution**|Yunhao Chen et.al.|[2608.00677](http://arxiv.org/abs/2608.00677)|null|
|**2026-08-08**|**Symbolic Attack Chain Generation from Atomic Red Team Techniques: An Empirical Study of Predicate Representation Granularity**|Ramya Varunsegar et.al.|[2608.00143](http://arxiv.org/abs/2608.00143)|null|
|**2026-07-28**|**StealthBench: Measuring Operational Stealth in Autonomous Offensive-Security Agents**|Ads Dawson et.al.|[2607.26314](http://arxiv.org/abs/2607.26314)|null|
|**2026-07-28**|**GPT-Red: Automated Red Teaming via Self-Play at Scale**|Eric Wallace et.al.|[2607.26115](http://arxiv.org/abs/2607.26115)|null|
|**2026-08-13**|**Do LLMs Know Their Vulnerable Scenarios?**|Ziheng Peng et.al.|[2607.23496](http://arxiv.org/abs/2607.23496)|null|
|**2026-07-24**|**Strategic Inference of Adversarial Navigation Objectives for Unmanned Underwater Vehicles**|Ruimeng Hu et.al.|[2607.21945](http://arxiv.org/abs/2607.21945)|null|
|**2026-07-23**|**Humanly: A Configurable and Traceable Environment for Human-AI Collaborative Writing**|Shenzhe Zhu et.al.|[2607.21758](http://arxiv.org/abs/2607.21758)|null|
|**2026-07-30**|**What AI Red-Team Evaluations Can and Cannot Prove**|Bandana Kaur et.al.|[2607.21735](http://arxiv.org/abs/2607.21735)|null|
|**2026-07-23**|**Tencent WorkBuddy Bench: A Multi-Domain Coding-Agent Benchmark with Contamination-Resistant Task Construction**|Tencent WorkBuddy Bench Team et.al.|[2607.20911](http://arxiv.org/abs/2607.20911)|null|
|**2026-07-23**|**Code Monitor Red Teaming for Public-Test-Passing Code**|Junchi Liao et.al.|[2607.20852](http://arxiv.org/abs/2607.20852)|null|
|**2026-06-15**|**Mitigating Scaffolding Collapse in Socratic Tutors via Representation Alignment**|Jing Shao et.al.|[2607.19371](http://arxiv.org/abs/2607.19371)|null|
|**2026-07-21**|**SoK: Adversarial Robustness of the Variational Quantum Eigensolver via Red-Teaming**|Ahmed Azaz Humdoon et.al.|[2607.19318](http://arxiv.org/abs/2607.19318)|null|
|**2026-07-20**|**Hybrid Latent-Structural Fusion (HLSF) for Cyber Anomaly Detection**|Dorianis M. Perez et.al.|[2607.18479](http://arxiv.org/abs/2607.18479)|null|
|**2026-08-06**|**An Early Warning of Emerging Biosecurity Risks in Frontier LLMs**|Zhida He et.al.|[2607.18056](http://arxiv.org/abs/2607.18056)|null|
|**2026-07-19**|**How Jailbreak Attacks Inform Safety Alignment: A Defender-Centric, Shapley-Based Evaluation of Jailbreak Contributions**|Yukai Zhou et.al.|[2607.17152](http://arxiv.org/abs/2607.17152)|null|
|**2026-07-27**|**Beyond Success Rate: Cost-Aware Evaluation of Offensive and Defensive Security Agents**|Paul Kassianik et.al.|[2607.15263](http://arxiv.org/abs/2607.15263)|null|
|**2026-07-15**|**Automatic Hard Example Synthesis with Multi-Level Agentic Data Curation**|Genglin Liu et.al.|[2607.14256](http://arxiv.org/abs/2607.14256)|null|
|**2026-07-15**|**GFlowRL: Scaling Distribution-Matching RL to Large Language Models**|Xiaodong Liu et.al.|[2607.13394](http://arxiv.org/abs/2607.13394)|null|
|**2026-07-14**|**Composable Trust for Language Models: A proven boundary and a measured defense**|Yakov Pyotr Shkolnikov et.al.|[2607.13149](http://arxiv.org/abs/2607.13149)|null|
|**2026-07-13**|**Agent Hacks Agent: Autoresearch for Production-Agent Red-Teaming**|Xutao Mao et.al.|[2607.11698](http://arxiv.org/abs/2607.11698)|null|
|**2026-07-13**|**AMT-X: Phase-Structured Multi-Turn Red-Teaming with Checklist-Gated Evaluation**|Yi Ting Shen et.al.|[2607.11151](http://arxiv.org/abs/2607.11151)|null|
|**2026-07-13**|**MJ: Multi-turn LLM Jailbreaking via Decomposed Credit Assignment**|Junyoung Park et.al.|[2607.11070](http://arxiv.org/abs/2607.11070)|null|
|**2026-07-09**|**Formal Mechanisms for Market Stability in Self-Interested Agent Societies: A Marketplace Simulation Study**|Eugene Ng Yi Sheng et.al.|[2607.08652](http://arxiv.org/abs/2607.08652)|null|
|**2026-07-08**|**Institutional Red-Teaming: Deployment Rules, Not Just Models, Causally Shape Multi-Agent AI Safety**|Yujiao Chen et.al.|[2607.07695](http://arxiv.org/abs/2607.07695)|null|
|**2026-07-08**|**Beyond Attack-Success Rate: Action-Graded Severity Scale for Tool-Using AI Agents**|Harry Owiredu-Ashley et.al.|[2607.07474](http://arxiv.org/abs/2607.07474)|null|
|**2026-07-21**|**BioSecBench-Refusal: A paired metric for performance and alignment in agentic biosecurity risk assessment**|Edwin H. Wintermute et.al.|[2607.05462](http://arxiv.org/abs/2607.05462)|null|
|**2026-06-09**|**Position: Preventing AI-Generated CSAM Necessitates New Approaches to AI Safety**|Neil Kale et.al.|[2607.05407](http://arxiv.org/abs/2607.05407)|null|
|**2026-07-03**|**Macro-Prudential AI Governance: A Two-Layer Early Warning and Response System for Frontier AI**|Pranav Mehta et.al.|[2607.03542](http://arxiv.org/abs/2607.03542)|null|
|**2026-07-03**|**CONTRA: Red-Teaming Configurations of Personalizable Agents**|Jonathan Nöther et.al.|[2607.03220](http://arxiv.org/abs/2607.03220)|null|
|**2026-07-02**|**Online Safety Monitoring for LLMs**|Mona Schirmer et.al.|[2607.02510](http://arxiv.org/abs/2607.02510)|null|
|**2026-07-02**|**HaloGuard 1.0: An Open Weights Constitutional Classifier for Multilingual AI Safety**|Navaneeth Sangameswaran et.al.|[2607.02079](http://arxiv.org/abs/2607.02079)|null|
|**2026-07-02**|**From Battlefield to Boardroom: Strategic Red Teaming as an Epistemic Governance Instrument in the Age of AI**|Jeroen Janssen et.al.|[2607.01913](http://arxiv.org/abs/2607.01913)|null|
|**2026-07-01**|**Beyond the Prompt: Jailbreaking Function-Calling LLMs via Simulated Moderation Traces**|Junlong Liu et.al.|[2607.00481](http://arxiv.org/abs/2607.00481)|null|
|**2026-06-30**|**A Lifecycle and Application-Stack Survey of Large Language Model Vulnerabilities: Attacks, Risks, Defenses, and Open Problems**|Seyed Bagher Hashemi Natanzi et.al.|[2606.31639](http://arxiv.org/abs/2606.31639)|null|
|**2026-06-30**|**Securing the AI Agent: A Unified Framework for Multi-Layer Agent Red Teaming**|Yong Yang et.al.|[2606.31227](http://arxiv.org/abs/2606.31227)|null|
|**2026-06-16**|**Toward AI-Resilient Assessment in Computer Science Courses in an AI-Native World**|Anshumali Shrivastava et.al.|[2606.30655](http://arxiv.org/abs/2606.30655)|null|
|**2026-06-29**|**Concept Removal Guidance: Evidence-Calibrated Negative Guidance for Safe Diffusion Sampling**|Yoonseok Choi et.al.|[2606.29801](http://arxiv.org/abs/2606.29801)|null|
|**2026-06-02**|**Agentic Safety is an Epistemic Property, Not a Behavioral One**|Charles L. Wang et.al.|[2606.28347](http://arxiv.org/abs/2606.28347)|null|
|**2026-06-25**|**Inherited Circuits, Learned Semantics: How Fine-Tuning Creates Evasion Vulnerabilities Invisible to Standard Evaluation**|Ryan Fetterman et.al.|[2606.27091](http://arxiv.org/abs/2606.27091)|null|
|**2026-06-25**|**MIRROR: Novelty-Constrained Memory-Guided MCTS Red-Teaming for Agentic RAG**|Inderjeet Singh et.al.|[2606.26793](http://arxiv.org/abs/2606.26793)|null|
|**2026-07-21**|**A Red Teaming Framework for Large Language Models: A Case Study on Faithfulness Evaluation**|Abrar Alotaibi et.al.|[2606.25476](http://arxiv.org/abs/2606.25476)|null|
|**2026-06-23**|**AdversaBench: Automated LLM Red-Teaming with Multi-Judge Confirmation and Cross-Model Transferability**|Khanak Khandelwal et.al.|[2606.24589](http://arxiv.org/abs/2606.24589)|null|
|**2026-06-23**|**Red-Teaming the Agentic Red-Team**|Dario Pasquini et.al.|[2606.24496](http://arxiv.org/abs/2606.24496)|null|
|**2026-06-23**|**Distributed Quality-Diversity Search for Toxicity in Large Language Models**|Onkar Shelar et.al.|[2606.24166](http://arxiv.org/abs/2606.24166)|null|
|**2026-06-22**|**RIFT-Bench: Dynamic Red-teaming For Agentic AI Systems**|Yarin Yerushalmi Levi et.al.|[2606.23927](http://arxiv.org/abs/2606.23927)|null|
|**2026-06-22**|**REALM: A Unified Red-Teaming Benchmark for Physical-World VLMs**|Yifei Zhao et.al.|[2606.23892](http://arxiv.org/abs/2606.23892)|null|
|**2026-06-22**|**TROPT: An Open Framework for Unifying and Advancing Discrete Text Optimization**|Matan Ben-Tov et.al.|[2606.23496](http://arxiv.org/abs/2606.23496)|null|
|**2026-06-19**|**OTTER: A Red-Teaming System for Toxicity-Evading Jailbreak Prompt Optimization**|Jerry Wang et.al.|[2606.21077](http://arxiv.org/abs/2606.21077)|null|
|**2026-06-19**|**DEFENGRAPH: Knowledge Graph-Enhanced LLMs for Blue Team Cyber Defense**|Zhen Wang et.al.|[2606.21059](http://arxiv.org/abs/2606.21059)|null|
|**2026-07-06**|**NRT-Bench: Benchmarking Multi-Turn Red-Teaming of LLM Operator Agents in Safety-Critical Control Rooms**|Hanwool Lee et.al.|[2606.20408](http://arxiv.org/abs/2606.20408)|null|
|**2026-06-24**|**FinRED: An Expert-Guided Benchmark Generation and Evaluation Framework for Financial LLM Red-Teaming**|Chaeyun Kim et.al.|[2606.19887](http://arxiv.org/abs/2606.19887)|null|
|**2026-06-18**|**The Almost Intelligent Revolution: Options for Scaling Up Deliberation and Empowering People with AI**|Serge Sharoff et.al.|[2606.19864](http://arxiv.org/abs/2606.19864)|null|
|**2026-06-17**|**Runtime Compliance Verification for AI Agents**|Nafiseh Kahani et.al.|[2606.19242](http://arxiv.org/abs/2606.19242)|null|
|**2026-06-16**|**A Red-Team Study of Anthropic Fable 5 & Opus 4.8 Models**|Nicola Franco et.al.|[2606.18193](http://arxiv.org/abs/2606.18193)|null|
|**2026-06-13**|**Securing Multi-Agent GIS Systems: Risk Evaluation and Prompt Hardening Optimization**|Kyle Gao et.al.|[2606.17092](http://arxiv.org/abs/2606.17092)|null|
|**2026-06-15**|**Human-on-the-Bridge: Scalable Evaluation for AI Agents**|Fouad Bousetouane et.al.|[2606.16871](http://arxiv.org/abs/2606.16871)|null|
|**2026-06-13**|**Defending against Adaptive Prompt Injection Attacks via Reasoning-enabled Task Alignment**|Lipeng He et.al.|[2606.15441](http://arxiv.org/abs/2606.15441)|null|
|**2026-06-12**|**ForceForget: Reinforcement Concept Removal for Enhancing Safety in Text-to-Image Models**|Dong Han et.al.|[2606.14351](http://arxiv.org/abs/2606.14351)|null|
|**2026-06-12**|**MAStrike: Shapley-Guided Collusive Red-Teaming on Multi-Agent Systems**|Chejian Xu et.al.|[2606.12918](http://arxiv.org/abs/2606.12918)|null|
|**2026-06-10**|**PI-Hunter: Automated Red-Teaming for Exposing and Localizing Prompt Injections**|Pengfei He et.al.|[2606.12737](http://arxiv.org/abs/2606.12737)|null|
|**2026-06-08**|**Learning to Attack and Defend: Adaptive Red Teaming of Language Models via GRPO**|Blake Bullwinkel et.al.|[2606.09701](http://arxiv.org/abs/2606.09701)|null|
|**2026-06-08**|**A Meta-Learning Framework for Multitask Reverberation Mapping in Active Galactic Nuclei**|Aman N. Raju et.al.|[2606.09665](http://arxiv.org/abs/2606.09665)|null|
|**2026-06-08**|**AI Scientists Are Only as Good as Their Evidence: A Stratified Ablation of Proprietary Data and Reasoning Skills in Drug-Asset Valuation**|Yinan Wang et.al.|[2606.09556](http://arxiv.org/abs/2606.09556)|null|
|**2026-06-08**|**Can Data Work be Reparative?**|Srravya Chandhiramowuli et.al.|[2606.09408](http://arxiv.org/abs/2606.09408)|null|
|**2026-06-22**|**Culturally-Adapted Red-Teaming Across East and Southeast Asian Contexts: A Methodological and Comparative Analysis**|Hyeji Choi et.al.|[2606.09178](http://arxiv.org/abs/2606.09178)|null|
|**2026-06-17**|**Diffuse AI Control on Fuzzy Tasks**|Mikhail Terekhov et.al.|[2606.08892](http://arxiv.org/abs/2606.08892)|null|
|**2026-06-06**|**SoK: Reconstruction Attacks on Synthetic Tabular Data (Insights from Winning the NIST CRC)**|Steven Golob et.al.|[2606.08372](http://arxiv.org/abs/2606.08372)|null|
|**2026-06-05**|**Beyond Pass/Fail: Using Process Mining to Understand How LLMs Resist (and Fail) Red Team Attacks**|Zvi Topol et.al.|[2606.07833](http://arxiv.org/abs/2606.07833)|null|
|**2026-06-03**|**Attack Selection in Agentic AI Control Evaluations Meaningfully Decreases Safety**|Catherine Ge-Wang et.al.|[2606.06529](http://arxiv.org/abs/2606.06529)|null|
|**2026-06-04**|**RedEdit: Agentic Red-Teaming of Image Safety Classifiers via MCTS-Guided Photo-Editing**|Weilin Lin et.al.|[2606.06140](http://arxiv.org/abs/2606.06140)|null|
|**2026-06-04**|**Learning of Robot Safety Policies via Adversarial Synthetic Scenarios**|Nikolai Dorofeev et.al.|[2606.05952](http://arxiv.org/abs/2606.05952)|null|
|**2026-06-04**|**CHASE: Adversarial Red-Blue Teaming for Improving LLM Safety using Reinforcement Learning**|Rahul Markasserithodi et.al.|[2606.05523](http://arxiv.org/abs/2606.05523)|null|
|**2026-06-03**|**Domain-Conditioned Safety in Frontier Computer-Using Agents: A 793-Episode Browser Benchmark, a Coding-Domain Cross-Reference, and a Reproducibility Audit of Recent Red-Teaming**|Nicholas Saban et.al.|[2606.05233](http://arxiv.org/abs/2606.05233)|null|
|**2026-06-03**|**FoeGlass: Simple In-Context Learning Is Enough for Red Teaming Audio Deepfake Detectors**|Sepehr Dehdashtian et.al.|[2606.05101](http://arxiv.org/abs/2606.05101)|null|
|**2026-06-01**|**MaskForge: Structure-Aware Adaptive Attacks for Jailbreaking Diffusion Large Language Models**|Yingzi Ma et.al.|[2606.04027](http://arxiv.org/abs/2606.04027)|null|
|**2026-05-30**|**MultiTurnPSB: Evaluating Multi-Turn Jailbreak Attacks an dClassifier-Based Defenses for Medical AI Safety**|Anushka Sheoran et.al.|[2606.02630](http://arxiv.org/abs/2606.02630)|null|
|**2026-06-01**|**CANARY: Zero-Label Detection of Fine-Tuning Contamination in Language Models**|Swapnil Parekh et.al.|[2606.01695](http://arxiv.org/abs/2606.01695)|null|
|**2026-05-30**|**Cross-Generational Transfer of Adversarial Attacks Reveals Non-Monotonic Safety Alignment in LLMs**|Subhadip Mitra et.al.|[2606.00813](http://arxiv.org/abs/2606.00813)|null|
|**2026-05-30**|**Quality-Diversity Evolution for Discovering Diverse Vulnerabilities in LLM Safety**|Subhadip Mitra et.al.|[2606.00801](http://arxiv.org/abs/2606.00801)|null|
|**2026-04-15**|**A Multi-Domain Red Teaming Framework for Safety, Robustness, and Fairness Evaluation of Medical Large Language Models**|Andrei Marian Feier et.al.|[2606.00027](http://arxiv.org/abs/2606.00027)|null|
|**2026-05-29**|**Stateful Online Monitoring Catches Distributed Agent Attacks**|Davis Brown et.al.|[2605.31593](http://arxiv.org/abs/2605.31593)|null|
|**2026-05-28**|**Understanding Safety-Sensitive Expert Behavior in Mixture-of-Experts LLMs**|Zhibo Zhang et.al.|[2605.29708](http://arxiv.org/abs/2605.29708)|null|
|**2026-05-27**|**JECA^2: Judgment-Explanation Consistent Adversarial Attack against Forensic Vision-Language Models**|Jiachen Qian et.al.|[2605.28609](http://arxiv.org/abs/2605.28609)|null|
|**2026-05-27**|**SafeMed-R1: Clinician-Audited Safety and Ethics Alignment for Medical Large Language Models**|Chao Ding et.al.|[2605.28338](http://arxiv.org/abs/2605.28338)|null|
|**2026-05-26**|**You Only Align Once: Propagating Cooperative Behaviors in Multi-Agent Systems through Seed Agents**|Nicole Hsing et.al.|[2605.27586](http://arxiv.org/abs/2605.27586)|null|
|**2026-05-26**|**PAST2HARM: A Simple Adaptive Past Tense Attack for Jailbreaking Multimodal AI**|Snehasis Mukhopadhyay et.al.|[2605.27545](http://arxiv.org/abs/2605.27545)|null|
|**2026-05-26**|**AlbanianLLMSafety: A Safety Evaluation Dataset for Large Language Models in Albanian**|Wajdi Zaghouani et.al.|[2605.26954](http://arxiv.org/abs/2605.26954)|null|
|**2026-05-26**|**Constitutional Arms Races in the Public Goods Game: Co-Evolving LLM Constitutions Under Cooperation-Defection Pressure**|Ujwal Kumar et.al.|[2605.26448](http://arxiv.org/abs/2605.26448)|null|
|**2026-05-24**|**Inverting the Shield: Systematically Generating Safety Tests from Policy Specifications**|Xiaoyue Lu et.al.|[2605.24883](http://arxiv.org/abs/2605.24883)|null|
|**2026-05-22**|**Same Model, Different Weakness: How Language and Modality Reshape the Jailbreak Attack Surface in Frontier MLLMs**|Casey Ford et.al.|[2605.23157](http://arxiv.org/abs/2605.23157)|null|
|**2026-05-20**|**How Far Will They Go? Red-Teaming Online Influence with Large Language Models**|Daniel C. Ruiz et.al.|[2605.22880](http://arxiv.org/abs/2605.22880)|null|
|**2026-05-21**|**Harder to Defend: Towards Chinese Toxicity Attacks via Implicit Enhancement and Obfuscation Rewriting**|Jingyi Kang et.al.|[2605.22258](http://arxiv.org/abs/2605.22258)|null|
|**2026-05-20**|**LASH: Adaptive Semantic Hybridization for Black-Box Jailbreaking of Large Language Models**|Abdullah Al Nomaan Nafi et.al.|[2605.21362](http://arxiv.org/abs/2605.21362)|null|
|**2026-05-20**|**Hallucination as Exploit: Evidence-Carrying Multimodal Agents**|Guijia Zhang et.al.|[2605.19192](http://arxiv.org/abs/2605.19192)|null|
|**2026-05-18**|**Going PLACES: Participatory Localized Red Teaming for Text-to-Image Safety in the Global South**|Charvi Rastogi et.al.|[2605.19190](http://arxiv.org/abs/2605.19190)|null|
|**2026-05-18**|**REBAR: Reference Ethical Benchmark for Autonomy Readiness**|Jonathan Diller et.al.|[2605.18423](http://arxiv.org/abs/2605.18423)|null|
|**2026-05-18**|**Multilingual jailbreaking of LLMs using low-resource languages**|Dylan Marx et.al.|[2605.18239](http://arxiv.org/abs/2605.18239)|null|
|**2026-05-18**|**Babel: Jailbreaking Safety Attention via Obfuscation Distribution Optimized Sampling**|Ziwei Wang et.al.|[2605.17971](http://arxiv.org/abs/2605.17971)|null|
|**2026-05-17**|**ADR: An Agentic Detection System for Enterprise Agentic AI Security**|Chenning Li et.al.|[2605.17380](http://arxiv.org/abs/2605.17380)|null|
|**2026-05-16**|**A Red Teaming Framework for Evaluating Robustness of AI-enabled Security Orchestration, Automation, and Response Systems**|Ayan Javeed Shaikh et.al.|[2605.17075](http://arxiv.org/abs/2605.17075)|null|
|**2026-05-14**|**Position: Behavioural Assurance Cannot Verify the Safety Claims Governance Now Demands**|Pratinav Seth et.al.|[2605.15164](http://arxiv.org/abs/2605.15164)|null|
|**2026-05-14**|**Fast Adversarial Attacks with Gradient Prediction**|Kamil Ciosek et.al.|[2605.14868](http://arxiv.org/abs/2605.14868)|null|
|**2026-05-13**|**Model-Agnostic Lifelong LLM Safety via Externalized Attack-Defense Co-Evolution**|Xiaozhe Zhang et.al.|[2605.13411](http://arxiv.org/abs/2605.13411)|null|
|**2026-05-12**|**DisaBench: A Participatory Evaluation Framework for Disability Harms in Language Models**|Eugenia Kim et.al.|[2605.12702](http://arxiv.org/abs/2605.12702)|null|
|**2026-05-12**|**Do Androids Dream of Breaking the Game? Systematically Auditing AI Agent Benchmarks with BenchJack**|Hao Wang et.al.|[2605.12673](http://arxiv.org/abs/2605.12673)|null|
|**2026-05-12**|**Persona-Conditioned Adversarial Prompting (PCAP): Multi-Identity Red-Teaming for Enhanced Adversarial Prompt Discovery**|Cristian Morasso et.al.|[2605.12565](http://arxiv.org/abs/2605.12565)|null|
|**2026-05-12**|**Proteus: A Self-Evolving Red Team for Agent Skill Ecosystems**|Zhaojiacheng Zhou et.al.|[2605.11891](http://arxiv.org/abs/2605.11891)|null|
|**2026-05-12**|**IPI-proxy: An Intercepting Proxy for Red-Teaming Web-Browsing AI Agents Against Indirect Prompt Injection**|Chia-Pei et.al.|[2605.11868](http://arxiv.org/abs/2605.11868)|null|
|**2026-05-12**|**Persona-Conditioned Adversarial Prompting: Multi-Identity Red-Teaming for Adversarial Discovery and Mitigation**|Cristian Morasso et.al.|[2605.11730](http://arxiv.org/abs/2605.11730)|null|
|**2026-06-14**|**Red-Teaming Agent Execution Contexts: Open-World Security Evaluation on OpenClaw**|Hongwei Yao et.al.|[2605.11047](http://arxiv.org/abs/2605.11047)|null|
|**2026-05-10**|**MT-JailBench: A Modular Benchmark for Understanding Multi-Turn Jailbreak Attacks**|Xinkai Zhang et.al.|[2605.11002](http://arxiv.org/abs/2605.11002)|null|
|**2026-05-11**|**Beyond Red-Teaming: Formal Guarantees of LLM Guardrail Classifiers**|Nikita Kezins et.al.|[2605.10901](http://arxiv.org/abs/2605.10901)|null|
|**2026-06-04**|**LLMs for Secure Hardware Design and Related Problems: Opportunities and Challenges**|Johann Knechtel et.al.|[2605.10807](http://arxiv.org/abs/2605.10807)|null|
|**2026-05-21**|**Metis: Learning to Jailbreak LLMs via Self-Evolving Metacognitive Policy Optimization**|Huilin Zhou et.al.|[2605.10067](http://arxiv.org/abs/2605.10067)|null|
|**2026-05-10**|**MonitoringBench: Semi-Automated Red-Teaming for Agent Monitoring**|Monika Jotautaitė et.al.|[2605.09684](http://arxiv.org/abs/2605.09684)|null|
|**2026-05-09**|**The Art of the Jailbreak: Formulating Jailbreak Attacks for LLM Security Beyond Binary Scoring**|Ismail Hossain et.al.|[2605.09225](http://arxiv.org/abs/2605.09225)|null|
|**2026-05-09**|**AutoRedTrader: Autonomous Red Teaming of Trading Agents through Synthetic Misinformation Injection**|Zhiwei Liu et.al.|[2605.09185](http://arxiv.org/abs/2605.09185)|null|
|**2026-06-07**|**OTora: A Unified Red Teaming Framework for Reasoning-Level Denial-of-Service in LLM Agents**|Xinyu Li et.al.|[2605.08876](http://arxiv.org/abs/2605.08876)|null|
|**2026-05-08**|**The Attacker in the Mirror: Breaking Self-Consistency in Safety via Anchored Bipolicy Self-Play**|Gabriele La Malfa et.al.|[2605.08427](http://arxiv.org/abs/2605.08427)|null|
|**2026-05-07**|**Autonomous Adversary: Red-Teaming in the age of LLM**|Mohammad Mamun et.al.|[2605.06486](http://arxiv.org/abs/2605.06486)|null|
|**2026-05-07**|**LoopTrap: Termination Poisoning Attacks on LLM Agents**|Huiyu Xu et.al.|[2605.05846](http://arxiv.org/abs/2605.05846)|null|
|**2026-05-09**|**PersonaTeaming: Supporting Persona-Driven Red-Teaming for Generative AI**|Wesley Hanwen Deng et.al.|[2605.05682](http://arxiv.org/abs/2605.05682)|null|
|**2026-05-06**|**DecodingTrust-Agent Platform (DTap): A Controllable and Interactive Red-Teaming Platform for AI Agents**|Zhaorun Chen et.al.|[2605.04808](http://arxiv.org/abs/2605.04808)|null|
|**2026-05-05**|**Redefining AI Red Teaming in the Agentic Era: From Weeks to Hours**|Raja Sekhar Rao Dheekonda et.al.|[2605.04019](http://arxiv.org/abs/2605.04019)|null|
|**2026-05-05**|**Enhancing Agent Safety Judgment: Controlled Benchmark Rewriting and Analogical Reasoning for Deceptive Out-of-Distribution Scenarios**|Zuoyu Zhang et.al.|[2605.03242](http://arxiv.org/abs/2605.03242)|null|
|**2026-05-04**|**ContextualJailbreak: Evolutionary Red-Teaming via Simulated Conversational Priming**|Mario Rodríguez Béjar et.al.|[2605.02647](http://arxiv.org/abs/2605.02647)|null|
|**2026-05-15**|**Trojan Hippo: Weaponizing Agent Memory for Data Exfiltration**|Debeshee Das et.al.|[2605.01970](http://arxiv.org/abs/2605.01970)|null|
|**2026-04-30**|**BioVeil MATRIX: Uncovering and categorizing vulnerabilities of agentic biological AI scientists**|Kimon Antonios Provatas et.al.|[2605.00927](http://arxiv.org/abs/2605.00927)|null|
|**2026-05-01**|**FinSafetyBench: Evaluating LLM Safety in Real-World Financial Scenarios**|Yutao Hou et.al.|[2605.00706](http://arxiv.org/abs/2605.00706)|null|
|**2026-05-07**|**STARE: Step-wise Temporal Alignment and Red-teaming Engine for Multi-modal Toxicity Attack**|Xutao Mao et.al.|[2605.00699](http://arxiv.org/abs/2605.00699)|null|
|**2026-06-30**|**Stable-GFlowNet: Toward Diverse and Robust LLM Red-Teaming via Contrastive Trajectory Balance**|Minchan Kwon et.al.|[2605.00553](http://arxiv.org/abs/2605.00553)|null|
|**2026-05-01**|**Integrating Log-Based Security Analytics in Agile Workflows: A Real-World Experience Report**|Arpit Thool et.al.|[2605.00352](http://arxiv.org/abs/2605.00352)|null|
|**2026-04-30**|**FlashRT: Towards Computationally and Memory Efficient Red-Teaming for Prompt Injection and Knowledge Corruption**|Yanting Wang et.al.|[2604.28157](http://arxiv.org/abs/2604.28157)|null|
|**2026-04-28**|**Evaluation without Generation: Non-Generative Assessment of Harmful Model Specialization with Applications to CSAM**|Vinith M. Suriyakumar et.al.|[2604.25119](http://arxiv.org/abs/2604.25119)|null|
|**2026-04-28**|**One Perturbation, Two Failure Modes: Probing VLM Safety via Embedding-Guided Typographic Perturbations**|Ravikumar Balakrishnan et.al.|[2604.25102](http://arxiv.org/abs/2604.25102)|null|
|**2026-04-27**|**Green Shielding: A User-Centric Approach Towards Trustworthy AI**|Aaron J. Li et.al.|[2604.24700](http://arxiv.org/abs/2604.24700)|null|
|**2026-04-24**|**Training a General Purpose Automated Red Teaming Model**|Aishwarya Padmakumar et.al.|[2604.23067](http://arxiv.org/abs/2604.23067)|null|
|**2026-04-23**|**AutoRISE: Agent-Driven Strategy Evolution for Red-Teaming Large Language Models**|Tanmay Gautam et.al.|[2604.22871](http://arxiv.org/abs/2604.22871)|null|
|**2026-04-24**|**RedVLA: Physical Red Teaming for Vision-Language-Action Models**|Yuhao Zhang et.al.|[2604.22591](http://arxiv.org/abs/2604.22591)|null|
|**2026-04-22**|**Adaptive Instruction Composition for Automated LLM Red-Teaming**|Jesse Zymet et.al.|[2604.21159](http://arxiv.org/abs/2604.21159)|null|
|**2026-04-21**|**STAR-Teaming: A Strategy-Response Multiplex Network Approach to Automated LLM Red Teaming**|MinJae Jung et.al.|[2604.18976](http://arxiv.org/abs/2604.18976)|null|
|**2026-04-20**|**ARES: Adaptive Red-Teaming and End-to-End Repair of Policy-Reward System**|Jiacheng Liang et.al.|[2604.18789](http://arxiv.org/abs/2604.18789)|null|
|**2026-04-20**|**Reverse Constitutional AI: A Framework for Controllable Toxic Data Generation via Probability-Clamped RLAIF**|Yuan Fang et.al.|[2604.17769](http://arxiv.org/abs/2604.17769)|null|
|**2026-04-17**|**Stochastic wage suppression on gig platforms and how to organize against it**|Ana-Andreea Stoica et.al.|[2604.15962](http://arxiv.org/abs/2604.15962)|null|
|**2026-04-15**|**Evaluating Differential Privacy Against Membership Inference in Federated Learning: Insights from the NIST Genomics Red Team Challenge**|Gustavo de Carvalho Bertoli et.al.|[2604.12737](http://arxiv.org/abs/2604.12737)|null|
|**2026-04-14**|**DeepSeek Robustness Against Semantic-Character Dual-Space Mutated Prompt Injection**|Junyu Ren et.al.|[2604.12548](http://arxiv.org/abs/2604.12548)|null|
|**2026-04-14**|**TEMPLATEFUZZ: Fine-Grained Chat Template Fuzzing for Jailbreaking and Red Teaming LLMs**|Qingchao Shen et.al.|[2604.12232](http://arxiv.org/abs/2604.12232)|null|
|**2026-04-13**|**RedShell: A Generative AI-Based Approach to Ethical Hacking**|Ricardo Bessa et.al.|[2604.11506](http://arxiv.org/abs/2604.11506)|null|
|**2026-04-10**|**AudioGuard: Toward Comprehensive Audio Safety Protection Across Diverse Threat Models**|Mintong Kang et.al.|[2604.08867](http://arxiv.org/abs/2604.08867)|null|
|**2026-04-20**|**Semantic Intent Fragmentation: A Single-Shot Compositional Attack on Multi-Agent AI Pipelines**|Tanzim Ahad et.al.|[2604.08608](http://arxiv.org/abs/2604.08608)|null|
|**2026-07-08**|**Are GUI Agents Focused Enough? Automated Distraction via Semantic-level UI Element Injection**|Wenkui Yang et.al.|[2604.07831](http://arxiv.org/abs/2604.07831)|null|
|**2026-04-07**|**Uncovering Linguistic Fragility in Vision-Language-Action Models via Diversity-Aware Red Teaming**|Baoshun Tong et.al.|[2604.05595](http://arxiv.org/abs/2604.05595)|null|
|**2026-04-13**|**Stop Fixating on Prompts: Reasoning Hijacking and Constraint Tightening for Red-Teaming LLM Agents**|Yanxu Mao et.al.|[2604.05549](http://arxiv.org/abs/2604.05549)|null|
|**2026-04-05**|**SkillAttack: Automated Red Teaming of Agent Skills through Attack Path Refinement**|Zenghao Duan et.al.|[2604.04989](http://arxiv.org/abs/2604.04989)|null|
|**2026-04-06**|**Do No Harm: Exposing Hidden Vulnerabilities of LLMs via Persona-based Client Simulation Attack in Psychological Counseling**|Qingyang Xu et.al.|[2604.04842](http://arxiv.org/abs/2604.04842)|null|
|**2026-04-06**|**Explainable Autonomous Cyber Defense using Adversarial Multi-Agent Reinforcement Learning**|Yiyao Zhang et.al.|[2604.04442](http://arxiv.org/abs/2604.04442)|null|
|**2026-04-02**|**Modular Energy Steering for Safe Text-to-Image Generation with Foundation Models**|Yaoteng Tan et.al.|[2604.02265](http://arxiv.org/abs/2604.02265)|null|
|**2026-03-31**|**Deception in Linear-Quadratic Control**|Yerin Kim et.al.|[2604.00227](http://arxiv.org/abs/2604.00227)|null|
|**2026-03-31**|**BotVerse: Real-Time Event-Driven Simulation of Social Agents**|Edoardo Allegrini et.al.|[2603.29741](http://arxiv.org/abs/2603.29741)|null|
|**2026-03-30**|**Design Principles for the Construction of a Benchmark Evaluating Security Operation Capabilities of Multi-agent AI Systems**|Yicheng Cai et.al.|[2603.28998](http://arxiv.org/abs/2603.28998)|null|
|**2026-03-06**|**Evaluating Human-AI Safety: A Framework for Measuring Harmful Capability Uplift**|Michelle Vaccaro et.al.|[2603.26676](http://arxiv.org/abs/2603.26676)|null|
|**2026-03-26**|**Prompt Attack Detection with LLM-as-a-Judge and Mixture-of-Models**|Hieu Xuan Le et.al.|[2603.25176](http://arxiv.org/abs/2603.25176)|null|
|**2026-04-07**|**SABER: A Stealthy Agentic Black-Box Attack Framework for Vision-Language-Action Models**|Xiyang Wu et.al.|[2603.24935](http://arxiv.org/abs/2603.24935)|null|
|**2026-03-24**|**TreeTeaming: Autonomous Red-Teaming of Vision-Language Models via Hierarchical Strategy Exploration**|Chunxiao Li et.al.|[2603.22882](http://arxiv.org/abs/2603.22882)|null|
|**2026-06-05**|**Signals Are Not States: Neuro-Symbolic Safeguards for Culturally Aware Classroom AI**|Sina Bagheri Nezhad et.al.|[2603.22793](http://arxiv.org/abs/2603.22793)|null|
|**2026-03-21**|**T-MAP: Red-Teaming LLM Agents with Trajectory-aware Evolutionary Search**|Hyomin Lee et.al.|[2603.22341](http://arxiv.org/abs/2603.22341)|null|
|**2026-03-21**|**Profit is the Red Team: Stress-Testing Agents in Strategic Economic Interactions**|Shouqiao Wang et.al.|[2603.20925](http://arxiv.org/abs/2603.20925)|null|
|**2026-02-05**|**Visual Exclusivity Attacks: Automatic Multimodal Red Teaming via Agentic Planning**|Yunbei Zhang et.al.|[2603.20198](http://arxiv.org/abs/2603.20198)|null|
|**2026-04-07**|**CLaRE-ty Amid Chaos: Quantifying Representational Entanglement to Predict Ripple Effects in LLM Editing**|Manit Baser et.al.|[2603.19297](http://arxiv.org/abs/2603.19297)|null|
|**2026-02-21**|**When Prompt Optimization Becomes Jailbreaking: Adaptive Red-Teaming of Large Language Models**|Zafir Shamsi et.al.|[2603.19247](http://arxiv.org/abs/2603.19247)|null|
|**2026-03-19**|**ClawTrap: A MITM-Based Red-Teaming Framework for Real-World OpenClaw Security Evaluation**|Haochen Zhao et.al.|[2603.18762](http://arxiv.org/abs/2603.18762)|null|
|**2026-03-18**|**Toward Reliable, Safe, and Secure LLMs for Scientific Applications**|Saket Sanjeev Chaturvedi et.al.|[2603.18235](http://arxiv.org/abs/2603.18235)|null|
|**2026-03-18**|**Caging the Agents: A Zero Trust Security Architecture for Autonomous AI in Healthcare**|Saikat Maiti et.al.|[2603.17419](http://arxiv.org/abs/2603.17419)|null|
|**2026-05-19**|**Contrastive Reasoning Alignment: Reinforcement Learning from Hidden Representations**|Haozheng Luo et.al.|[2603.17305](http://arxiv.org/abs/2603.17305)|null|
|**2026-03-18**|**LAAF: Logic-layer Automated Attack Framework A Systematic Red-Teaming Methodology for LPCI Vulnerabilities in Agentic Large Language Model Systems**|Hammad Atta et.al.|[2603.17239](http://arxiv.org/abs/2603.17239)|null|
|**2026-03-17**|**REFORGE: Multi-modal Attacks Reveal Vulnerable Concept Unlearning in Image Generation Models**|Yong Zou et.al.|[2603.16576](http://arxiv.org/abs/2603.16576)|null|
|**2026-03-16**|**How Vulnerable Are AI Agents to Indirect Prompt Injections? Insights from a Large-Scale Public Competition**|Mateusz Dziemian et.al.|[2603.15714](http://arxiv.org/abs/2603.15714)|null|
|**2026-05-21**|**Beyond Benchmark Islands: Toward Representative Trustworthiness Evaluation for Agentic AI**|Jinhu Qi et.al.|[2603.14987](http://arxiv.org/abs/2603.14987)|null|
|**2026-03-15**|**When Scanners Lie: Evaluator Instability in LLM Red-Teaming**|Lidor Erez et.al.|[2603.14633](http://arxiv.org/abs/2603.14633)|null|
|**2026-03-15**|**Exposing Long-Tail Safety Failures in Large Language Models through Efficient Diverse Response Sampling**|Suvadeep Hajra et.al.|[2603.14355](http://arxiv.org/abs/2603.14355)|null|
|**2026-05-12**|**Accelerating Suffix Jailbreak attacks with Prefix-Shared KV-cache**|Xinhai Wang et.al.|[2603.13420](http://arxiv.org/abs/2603.13420)|null|
|**2026-03-13**|**PISmith: Reinforcement Learning-based Red Teaming for Prompt Injection Defenses**|Chenlong Yin et.al.|[2603.13026](http://arxiv.org/abs/2603.13026)|null|
|**2026-04-03**|**Red-Teaming Vision-Language-Action Models via Quality Diversity Prompt Generation for Robust Robot Policies**|Siddharth Srikanth et.al.|[2603.12510](http://arxiv.org/abs/2603.12510)|null|
|**2026-03-12**|**Cascade: Composing Software-Hardware Attack Gadgets for Adversarial Threat Amplification in Compound AI Systems**|Sarbartha Banerjee et.al.|[2603.12023](http://arxiv.org/abs/2603.12023)|null|
|**2026-03-11**|**Risk-Adjusted Harm Scoring for Automated Red Teaming for LLMs in Financial Services**|Fabrizio Dimino et.al.|[2603.10807](http://arxiv.org/abs/2603.10807)|null|
|**2026-03-11**|**IH-Challenge: A Training Dataset to Improve Instruction Hierarchy on Frontier LLMs**|Chuan Guo et.al.|[2603.10521](http://arxiv.org/abs/2603.10521)|null|
|**2026-03-17**|**Amnesia: Adversarial Semantic Layer Specific Activation Steering in Large Language Models**|Ali Raza et.al.|[2603.10080](http://arxiv.org/abs/2603.10080)|null|
|**2026-03-10**|**ADVERSA: Measuring Multi-Turn Guardrail Degradation and Judge Reliability in Large Language Models**|Harry Owiredu-Ashley et.al.|[2603.10068](http://arxiv.org/abs/2603.10068)|null|
|**2026-02-17**|**FERRET: Framework for Expansion Reliant Red Teaming**|Ninareh Mehrabi et.al.|[2603.10010](http://arxiv.org/abs/2603.10010)|null|
|**2026-03-07**|**Can Safety Emerge from Weak Supervision? A Systematic Analysis of Small Language Models**|Punyajoy Saha et.al.|[2603.07017](http://arxiv.org/abs/2603.07017)|null|
|**2026-03-06**|**Safe Transformer: An Explicit Safety Bit For Interpretable And Controllable Alignment**|Jingyuan Feng et.al.|[2603.06727](http://arxiv.org/abs/2603.06727)|null|
|**2026-03-15**|**A Coin Flip for Safety: LLM Judges Fail to Reliably Measure Adversarial Robustness**|Leo Schwinn et.al.|[2603.06594](http://arxiv.org/abs/2603.06594)|null|
|**2026-03-05**|**Design Behaviour Codes (DBCs): A Taxonomy-Driven Layered Governance Benchmark for Large Language Models**|G. Madan Mohan et.al.|[2603.04837](http://arxiv.org/abs/2603.04837)|null|
|**2026-03-03**|**MUSE: A Run-Centric Platform for Multimodal Unified Safety Evaluation of Large Language Models**|Zhongxi Wang et.al.|[2603.02482](http://arxiv.org/abs/2603.02482)|null|
|**2026-03-02**|**Co-Evolutionary Multi-Modal Alignment via Structured Adversarial Evolution**|Guoxin Shi et.al.|[2603.01784](http://arxiv.org/abs/2603.01784)|null|
|**2026-03-02**|**From Secure Agentic AI to Secure Agentic Web: Challenges, Threats, and Future Directions**|Zhihang Deng et.al.|[2603.01564](http://arxiv.org/abs/2603.01564)|null|
|**2026-03-25**|**CIRCLE: A Framework for Evaluating AI from a Real-World Lens**|Reva Schwartz et.al.|[2602.24055](http://arxiv.org/abs/2602.24055)|null|
|**2026-02-24**|**A Systematic Review of Algorithmic Red Teaming Methodologies for Assurance and Security of AI Applications**|Shruti Srivastava et.al.|[2602.21267](http://arxiv.org/abs/2602.21267)|null|
|**2026-02-09**|**CAGE: A Framework for Culturally Adaptive Red-Teaming Benchmark Generation**|Chaeyun Kim et.al.|[2602.20170](http://arxiv.org/abs/2602.20170)|null|
|**2026-02-23**|**Agents of Chaos**|Natalie Shapira et.al.|[2602.20021](http://arxiv.org/abs/2602.20021)|null|
|**2026-03-05**|**Assessing Risks of Large Language Models in Mental Health Support: A Framework for Automated Clinical AI Red Teaming**|Ian Steenstra et.al.|[2602.19948](http://arxiv.org/abs/2602.19948)|null|
|**2026-05-26**|**Red-Teaming Claude Opus and ChatGPT-based Security Advisors for Trusted Execution Environments**|Kunal Mukherjee et.al.|[2602.19450](http://arxiv.org/abs/2602.19450)|null|
|**2026-02-22**|**Dark and Bright Side of Participatory Red-Teaming with Targets of Stereotyping for Eliciting Harmful Behaviors from Large Language Models**|Sieun Kim et.al.|[2602.19124](http://arxiv.org/abs/2602.19124)|null|
|**2026-02-19**|**Trojan Horses in Recruiting: A Red-Teaming Case Study on Indirect Prompt Injection in Standard vs. Reasoning Models**|Manuel Wirth et.al.|[2602.18514](http://arxiv.org/abs/2602.18514)|null|
|**2026-02-10**|**Red Teaming LLMs as Socio-Technical Practice: From Exploration and Data Creation to Evaluation**|Adriana Alvarado Garcia et.al.|[2602.18483](http://arxiv.org/abs/2602.18483)|null|
|**2026-02-18**|**The Impact of Formations on Football Matches Using Double Machine Learning. Is it worth parking the bus?**|Genís Ruiz-Menárguez et.al.|[2602.16830](http://arxiv.org/abs/2602.16830)|null|
|**2026-06-07**|**Helpful to a Fault: Measuring Illicit Assistance in Multi-Turn, Multilingual LLM Agents**|Nivya Talokar et.al.|[2602.16346](http://arxiv.org/abs/2602.16346)|null|
|**2026-01-26**|**From Transcripts to AI Agents: Knowledge Extraction, RAG Integration, and Robust Evaluation of Conversational AI Assistants**|Krittin Pachtrachai et.al.|[2602.15859](http://arxiv.org/abs/2602.15859)|null|
|**2026-02-17**|**The Geometry of Alignment Collapse: When Fine-Tuning Breaks Safety**|Max Springer et.al.|[2602.15799](http://arxiv.org/abs/2602.15799)|null|
|**2026-02-18**|**Boundary Point Jailbreaking of Black-Box LLMs**|Xander Davies et.al.|[2602.15001](http://arxiv.org/abs/2602.15001)|null|
|**2026-02-16**|**Exposing the Systematic Vulnerability of Open-Weight Models to Prefill Attacks**|Lukas Struppek et.al.|[2602.14689](http://arxiv.org/abs/2602.14689)|null|
|**2026-02-15**|**Dense Molecular Clumps with Large Blue Asymmetries: Evidence for Collapse**|James M. Jackson et.al.|[2602.13992](http://arxiv.org/abs/2602.13992)|null|
|**2026-02-25**|**OMNI-LEAK: Orchestrator Multi-Agent Network Induced Data Leakage**|Akshat Naik et.al.|[2602.13477](http://arxiv.org/abs/2602.13477)|null|
|**2026-02-13**|**GPTZero: Robust Detection of LLM-Generated Texts**|George Alexandru Adam et.al.|[2602.13042](http://arxiv.org/abs/2602.13042)|null|
|**2026-02-12**|**Abstractive Red-Teaming of Language Model Character**|Nate Rahn et.al.|[2602.12318](http://arxiv.org/abs/2602.12318)|null|
|**2026-02-12**|**SafeNeuron: Neuron-Level Safety Alignment for Large Language Models**|Zhaoxin Wang et.al.|[2602.12158](http://arxiv.org/abs/2602.12158)|null|
|**2026-02-09**|**Red-teaming the Multimodal Reasoning: Jailbreaking Vision-Language Models via Cross-modal Entanglement Attacks**|Yu Yan et.al.|[2602.10148](http://arxiv.org/abs/2602.10148)|null|
|**2026-06-14**|**MUZZLE: Adaptive Agentic Red-Teaming of Web Agents Against Indirect Prompt Injection Attacks**|Georgios Syros et.al.|[2602.09222](http://arxiv.org/abs/2602.09222)|null|
|**2026-03-06**|**Stress-Testing Alignment Audits With Prompt-Level Strategic Deception**|Oliver Daniels et.al.|[2602.08877](http://arxiv.org/abs/2602.08877)|null|
|**2026-02-09**|**Sparse Models, Sparse Safety: Unsafe Routes in Mixture-of-Experts LLMs**|Yukun Jiang et.al.|[2602.08621](http://arxiv.org/abs/2602.08621)|null|
|**2026-03-08**|**NAAMSE: Framework for Evolutionary Security Evaluation of Agents**|Kunal Pai et.al.|[2602.07391](http://arxiv.org/abs/2602.07391)|null|
|**2026-02-07**|**Aegis: Towards Governance, Integrity, and Security of AI Voice Agents**|Xiang Li et.al.|[2602.07379](http://arxiv.org/abs/2602.07379)|null|
|**2026-02-06**|**TrailBlazer: History-Guided Reinforcement Learning for Black-Box LLM Jailbreaking**|Sung-Hoon Yoon et.al.|[2602.06440](http://arxiv.org/abs/2602.06440)|null|
|**2026-04-16**|**Attack Selection Reduces Safety in Concentrated AI Control Settings against Trusted Monitoring**|Joachim Schaeffer et.al.|[2602.04930](http://arxiv.org/abs/2602.04930)|null|
|**2026-02-03**|**Co-RedTeam: Orchestrated Security Discovery and Exploitation with LLM Agents**|Pengfei He et.al.|[2602.02164](http://arxiv.org/abs/2602.02164)|null|
|**2026-01-31**|**Jailbreaking LLMs via Calibration**|Yuxuan Lu et.al.|[2602.00619](http://arxiv.org/abs/2602.00619)|null|
|**2026-04-02**|**Safer by Diffusion, Broken by Context: Diffusion LLM's Safety Blessing and Its Failure Mode**|Zeyuan He et.al.|[2602.00388](http://arxiv.org/abs/2602.00388)|null|
|**2026-01-30**|**ReLAPSe: Reinforcement-Learning-trained Adversarial Prompt Search for Erased concepts in unlearned diffusion models**|Ignacy Kolton et.al.|[2602.00350](http://arxiv.org/abs/2602.00350)|null|
|**2026-01-30**|**Semantic-Aware Advanced Persistent Threat Detection Using Autoencoders on LLM-Encoded System Logs**|Waleed Khan Mohammed et.al.|[2602.00204](http://arxiv.org/abs/2602.00204)|null|
|**2026-04-21**|**Lingua-SafetyBench: A Benchmark for Safety Evaluation of Multilingual Vision-Language Models**|Enyi Shi et.al.|[2601.22737](http://arxiv.org/abs/2601.22737)|null|
|**2026-05-18**|**Whispers of Wealth: Red-Teaming Google's Agent Payments Protocol via Prompt Injection**|Tanusree Debi et.al.|[2601.22569](http://arxiv.org/abs/2601.22569)|null|
|**2026-04-21**|**Diversifying Toxicity Search in Large Language Models Through Speciation**|Onkar Shelar et.al.|[2601.20981](http://arxiv.org/abs/2601.20981)|null|
|**2026-01-27**|**RvB: Automating AI System Hardening via Iterative Red-Blue Games**|Lige Huang et.al.|[2601.19726](http://arxiv.org/abs/2601.19726)|null|
|**2026-05-22**|**Putting Privacy to the Test: Introducing Red Teaming for Research Data Anonymization**|Luisa Jansen et.al.|[2601.19575](http://arxiv.org/abs/2601.19575)|null|
|**2026-01-27**|**Evaluating Nova 2.0 Lite model under Amazon's Frontier Model Safety Framework**|Satyapriya Krishna et.al.|[2601.19134](http://arxiv.org/abs/2601.19134)|null|
|**2026-01-26**|**Comparison requires valid measurement: Rethinking attack success rate comparisons in AI red teaming**|Alexandra Chouldechova et.al.|[2601.18076](http://arxiv.org/abs/2601.18076)|null|
|**2026-01-22**|**TempoNet: Learning Realistic Communication and Timing Patterns for Network Traffic Simulation**|Kristen Moore et.al.|[2601.15663](http://arxiv.org/abs/2601.15663)|null|
|**2026-01-20**|**RECAP: A Resource-Efficient Method for Adversarial Prompting in Large Language Models**|Rishit Chugh et.al.|[2601.15331](http://arxiv.org/abs/2601.15331)|null|
|**2026-01-19**|**CORVUS: Red-Teaming Hallucination Detectors via Internal Signal Camouflage in Large Language Models**|Nay Myat Min et.al.|[2601.14310](http://arxiv.org/abs/2601.14310)|null|
|**2026-04-03**|**AgenticRed: Evolving Agentic Systems for Red-Teaming**|Jiayi Yuan et.al.|[2601.13518](http://arxiv.org/abs/2601.13518)|null|
|**2026-02-10**|**Building Production-Ready Probes For Gemini**|János Kramár et.al.|[2601.11516](http://arxiv.org/abs/2601.11516)|null|
|**2026-03-19**|**AJAR: Adaptive Jailbreak Architecture for Red-teaming**|Yipu Dou et.al.|[2601.10971](http://arxiv.org/abs/2601.10971)|null|
|**2026-01-15**|**Be Your Own Red Teamer: Safety Alignment via Self-Play and Reflective Experience Replay**|Hao Wang et.al.|[2601.10589](http://arxiv.org/abs/2601.10589)|null|
|**2026-01-12**|**SecureCAI: Injection-Resilient LLM Assistants for Cybersecurity Operations**|Mohammed Himayath Ali et.al.|[2601.07835](http://arxiv.org/abs/2601.07835)|null|
|**2026-04-20**|**StealthGraph: Exposing Domain-Specific Risks in LLMs through Knowledge-Graph-Guided Harmful Prompt Generation**|Huawei Zheng et.al.|[2601.04740](http://arxiv.org/abs/2601.04740)|null|
|**2026-01-08**|**Constitutional Classifiers++: Efficient Production-Grade Defenses against Universal Jailbreaks**|Hoagy Cunningham et.al.|[2601.04603](http://arxiv.org/abs/2601.04603)|null|
|**2026-02-09**|**SearchAttack: Red-Teaming LLMs against Knowledge-to-Action Threats under Online Web Search**|Yu Yan et.al.|[2601.04093](http://arxiv.org/abs/2601.04093)|null|
|**2026-04-17**|**RedBench: A Universal Dataset for Comprehensive Red Teaming of Large Language Models**|Quy-Anh Dang et.al.|[2601.03699](http://arxiv.org/abs/2601.03699)|null|
|**2026-01-07**|**Jailbreaking LLMs & VLMs: Mechanisms, Evaluation, and Unified Defense**|Zejian Chen et.al.|[2601.03594](http://arxiv.org/abs/2601.03594)|null|
|**2025-12-18**|**Jailbreak-Zero: A Path to Pareto Optimal Red Teaming for Large Language Models**|Kai Hu et.al.|[2601.03265](http://arxiv.org/abs/2601.03265)|null|
|**2026-01-27**|**Prompt-Counterfactual Explanations for Generative AI System Behavior**|Sofie Goethals et.al.|[2601.03156](http://arxiv.org/abs/2601.03156)|null|
|**2026-05-27**|**The Anatomy of Conversational Scams: A Topic-Based Red Teaming Analysis of Multi-Turn Interactions in LLMs**|Xiangzhe Yuan et.al.|[2601.03134](http://arxiv.org/abs/2601.03134)|null|
|**2026-04-08**|**Break Me If You Can: Self-Jailbreaking of Aligned LLMs via Lexical Insertion Prompting**|Devang Kulshreshtha et.al.|[2601.02670](http://arxiv.org/abs/2601.02670)|null|
|**2026-01-10**|**OpenRT: An Open-Source Red Teaming Framework for Multimodal LLMs**|Xin Wang et.al.|[2601.01592](http://arxiv.org/abs/2601.01592)|null|
|**2026-01-06**|**Large Empirical Case Study: Go-Explore adapted for AI Red Team Testing**|Manish Bhatt et.al.|[2601.00042](http://arxiv.org/abs/2601.00042)|null|
|**2025-12-26**|**Attack-Aware Deepfake Detection under Counter-Forensic Manipulations**|Noor Fatima et.al.|[2512.22303](http://arxiv.org/abs/2512.22303)|null|
|**2025-12-24**|**Time-Efficient Evaluation and Enhancement of Adversarial Robustness in Deep Neural Networks**|Runqi Lin et.al.|[2512.20893](http://arxiv.org/abs/2512.20893)|null|
|**2026-05-31**|**Safety Alignment of LMs via Non-cooperative Games**|Anselm Paulus et.al.|[2512.20806](http://arxiv.org/abs/2512.20806)|null|
|**2026-07-12**|**Learning-Based Automated Adversarial Red-Teaming for Robustness Evaluation of Large Language Models**|Zhang Wei et.al.|[2512.20677](http://arxiv.org/abs/2512.20677)|null|
|**2026-02-02**|**DREAM: Dynamic Red-teaming across Environments for AI Models**|Liming Lu et.al.|[2512.19016](http://arxiv.org/abs/2512.19016)|null|
|**2025-12-19**|**Verifiability-First Agents: Provable Observability and Lightweight Audit Agents for Controlling Autonomous LLM Systems**|Abhivansh Gupta et.al.|[2512.17259](http://arxiv.org/abs/2512.17259)|null|
|**2025-12-17**|**BashArena: A Control Setting for Highly Privileged AI Agents**|Adam Kaufman et.al.|[2512.15688](http://arxiv.org/abs/2512.15688)|null|
|**2025-12-16**|**Constraining Fifth Forces using the Local Distance Ladder: Implications for the Hubble Tension**|Marcus Högås et.al.|[2512.14814](http://arxiv.org/abs/2512.14814)|null|
|**2025-12-12**|**Factor(U,T): Controlling Untrusted AI by Monitoring their Plans**|Edward Lue Chee Lip et.al.|[2512.14745](http://arxiv.org/abs/2512.14745)|null|
|**2025-12-15**|**Async Control: Stress-testing Asynchronous Control Measures for LLM Agents**|Asa Cooper Stickland et.al.|[2512.13526](http://arxiv.org/abs/2512.13526)|null|
|**2025-12-15**|**Cisco Integrated AI Security and Safety Framework Report**|Amy Chang et.al.|[2512.12921](http://arxiv.org/abs/2512.12921)|null|
|**2025-12-12**|**Mapping AI Risk Mitigations: Evidence Scan and Preliminary AI Risk Mitigation Taxonomy**|Alexander K. Saeri et.al.|[2512.11931](http://arxiv.org/abs/2512.11931)|null|
|**2026-01-06**|**Evaluating Gemini Robotics Policies in a Veo World Simulator**|Gemini Robotics Team et.al.|[2512.10675](http://arxiv.org/abs/2512.10675)|null|
|**2025-12-09**|**Biothreat Benchmark Generation Framework for Evaluating Frontier AI Models II: Benchmark Generation Process**|Gary Ackerman et.al.|[2512.08451](http://arxiv.org/abs/2512.08451)|null|
|**2025-12-08**|**Detecting Ambiguity Aversion in Cyberattack Behavior to Inform Cognitive Defense Strategies**|Stephan Carney et.al.|[2512.08107](http://arxiv.org/abs/2512.08107)|null|
|**2025-12-08**|**Auditing Games for Sandbagging**|Jordan Taylor et.al.|[2512.07810](http://arxiv.org/abs/2512.07810)|null|
|**2025-12-16**|**When AI Takes the Couch: Psychometric Jailbreaks Reveal Internal Conflict in Frontier Models**|Afshin Khadangi et.al.|[2512.04124](http://arxiv.org/abs/2512.04124)|null|
|**2025-11-29**|**Password-Activated Shutdown Protocols for Misaligned Frontier Agents**|Kai Williams et.al.|[2512.03089](http://arxiv.org/abs/2512.03089)|null|
|**2025-12-01**|**Factor(T,U): Factored Cognition Strengthens Monitoring of Untrusted AI**|Aaron Sandoval et.al.|[2512.02157](http://arxiv.org/abs/2512.02157)|null|
|**2026-04-14**|**Red Teaming Large Reasoning Models**|Jiawei Chen et.al.|[2512.00412](http://arxiv.org/abs/2512.00412)|null|
|**2025-11-27**|**A Safety and Security Framework for Real-World Agentic Systems**|Shaona Ghosh et.al.|[2511.21990](http://arxiv.org/abs/2511.21990)|null|
|**2026-03-11**|**TEAR: Temporal-aware Automated Red-teaming for Text-to-Video Models**|Jiaming He et.al.|[2511.21145](http://arxiv.org/abs/2511.21145)|null|
|**2026-07-14**|**E-GEO: A Testbed for Generative Engine Optimization in E-Commerce**|Puneet S. Bagga et.al.|[2511.20867](http://arxiv.org/abs/2511.20867)|null|
|**2025-11-20**|**AssurAI: Experience with Constructing Korean Socio-cultural Datasets to Discover Potential Risks of Generative AI**|Chae-Gyun Lim et.al.|[2511.20686](http://arxiv.org/abs/2511.20686)|null|
|**2025-11-24**|**Now You See It, Now You Don't - Instant Concept Erasure for Safe Text-to-Image and Video Generation**|Shristi Das Biswas et.al.|[2511.18684](http://arxiv.org/abs/2511.18684)|null|
|**2025-11-23**|**From Reviewers' Lens: Understanding Bug Bounty Report Invalid Reasons with LLMs**|Jiangrui Zheng et.al.|[2511.18608](http://arxiv.org/abs/2511.18608)|null|
|**2025-11-23**|**For Those Who May Find Themselves on the Red Team**|Tyler Shoemaker et.al.|[2511.18499](http://arxiv.org/abs/2511.18499)|null|
|**2025-11-21**|**Evaluating Adversarial Vulnerabilities in Modern Large Language Models**|Tom Perel et.al.|[2511.17666](http://arxiv.org/abs/2511.17666)|null|
|**2025-11-20**|**AutoBackdoor: Automating Backdoor Attacks via LLM Agents**|Yige Li et.al.|[2511.16709](http://arxiv.org/abs/2511.16709)|null|
|**2025-11-21**|**Hiding in the AI Traffic: Abusing MCP for LLM-Powered Agentic Red Teaming**|Strahinja Janjusevic et.al.|[2511.15998](http://arxiv.org/abs/2511.15998)|null|
|**2026-01-08**|**N-GLARE: An Non-Generative Latent Representation-Efficient LLM Safety Evaluator**|Zheyu Lin et.al.|[2511.14195](http://arxiv.org/abs/2511.14195)|null|
|**2025-11-18**|**Beyond Fixed and Dynamic Prompts: Embedded Jailbreak Templates for Advancing LLM Security**|Hajun Kim et.al.|[2511.14140](http://arxiv.org/abs/2511.14140)|null|
|**2025-11-17**|**The Quick Red Fox gets the best Data Driven Classroom Interviews: A manual for an interview app and its associated methodology**|Jaclyn Ocumpaugh et.al.|[2511.13466](http://arxiv.org/abs/2511.13466)|null|
|**2026-05-18**|**Evolve the Method, Not the Prompts: Evolutionary Synthesis of Jailbreak Attacks on LLMs**|Yunhao Chen et.al.|[2511.12710](http://arxiv.org/abs/2511.12710)|null|
|**2026-01-24**|**ToxSearch: Evolving Prompts for Toxicity Search in Large Language Models**|Onkar Shelar et.al.|[2511.12487](http://arxiv.org/abs/2511.12487)|null|
|**2026-02-10**|**Speech-Audio Compositional Attacks on Multimodal LLMs and Their Mitigation with SALMONN-Guard**|Yudong Yang et.al.|[2511.10222](http://arxiv.org/abs/2511.10222)|null|
|**2025-11-12**|**I've Seen Enough: Measuring the Toll of Content Moderation on Mental Health**|Gabrielle M Gauthier et.al.|[2511.09813](http://arxiv.org/abs/2511.09813)|null|
|**2025-11-25**|**CGCE: Classifier-Guided Concept Erasure in Generative Models**|Viet Nguyen et.al.|[2511.05865](http://arxiv.org/abs/2511.05865)|null|
|**2025-11-05**|**Let the Bees Find the Weak Spots: A Path Planning Perspective on Multi-Turn Jailbreak Attacks against LLMs**|Yize Liu et.al.|[2511.03271](http://arxiv.org/abs/2511.03271)|null|
|**2025-11-04**|**Evaluating Control Protocols for Untrusted AI Agents**|Jon Kutasov et.al.|[2511.02997](http://arxiv.org/abs/2511.02997)|null|
|**2026-04-02**|**Align to Misalign: Automatic LLM Jailbreak with Meta-Optimized LLM Judges**|Hamin Koo et.al.|[2511.01375](http://arxiv.org/abs/2511.01375)|null|
|**2025-11-01**|**Red-teaming Activation Probes using Prompted LLMs**|Phil Blandfort et.al.|[2511.00554](http://arxiv.org/abs/2511.00554)|null|
|**2025-10-31**|**Diffusion LLMs are Natural Adversaries for any LLM**|David Lüdke et.al.|[2511.00203](http://arxiv.org/abs/2511.00203)|null|
|**2025-10-30**|**SIRAJ: Diverse and Efficient Red-Teaming for LLM Agents via Distilled Structured Reasoning**|Kaiwen Zhou et.al.|[2510.26037](http://arxiv.org/abs/2510.26037)|null|
|**2025-11-03**|**AAGATE: A NIST AI RMF-Aligned Governance Platform for Agentic AI**|Ken Huang et.al.|[2510.25863](http://arxiv.org/abs/2510.25863)|null|
|**2025-10-28**|**AutoPrompt: Automated Red-Teaming of Text-to-Image Models via LLM-Driven Adversarial Prompts**|Yufan Liu et.al.|[2510.24034](http://arxiv.org/abs/2510.24034)|null|
|**2025-10-24**|**Jailbreak Mimicry: Automated Discovery of Narrative-Based Jailbreaks for Large Language Models**|Pavlos Ntais et.al.|[2510.22085](http://arxiv.org/abs/2510.22085)|null|
|**2025-10-23**|**Risk Psychology & Cyber-Attack Tactics**|Rubens Kim et.al.|[2510.20657](http://arxiv.org/abs/2510.20657)|null|
|**2025-10-22**|**Ask What Your Country Can Do For You: Towards a Public Red Teaming Model**|Wm. Matthew Kennedy et.al.|[2510.20061](http://arxiv.org/abs/2510.20061)|null|
|**2025-10-22**|**Collaborative penetration testing suite for emerging generative AI algorithms**|Petar Radanliev et.al.|[2510.19303](http://arxiv.org/abs/2510.19303)|null|
|**2026-04-01**|**Genesis: Evolving Attack Strategies for LLM Web Agent Red-Teaming**|Zheng Zhang et.al.|[2510.18314](http://arxiv.org/abs/2510.18314)|null|
|**2025-10-20**|**BlueCodeAgent: A Blue Teaming Agent Enabled by Automated Red Teaming for CodeGen AI**|Chengquan Guo et.al.|[2510.18131](http://arxiv.org/abs/2510.18131)|null|
|**2026-06-05**|**PLAGUE: Plug-and-play framework for Lifelong Adaptive Generation of Multi-turn Exploits**|Neeladri Bhuiya et.al.|[2510.17947](http://arxiv.org/abs/2510.17947)|null|
|**2026-05-26**|**VERA-V: Variational Inference Framework for Jailbreaking Vision-Language Models**|Qilin Liao et.al.|[2510.17759](http://arxiv.org/abs/2510.17759)|null|
|**2026-04-26**|**CrossGuard: Safeguarding MLLMs against Joint-Modal Implicit Malicious Attacks**|Xu Zhang et.al.|[2510.17687](http://arxiv.org/abs/2510.17687)|null|
|**2026-03-20**|**SafeSearch: Do Not Trade Safety for Utility in LLM Search Agents**|Qiusi Zhan et.al.|[2510.17017](http://arxiv.org/abs/2510.17017)|null|
|**2026-02-04**|**Guarding the Guardrails: A Taxonomy-Driven Approach to Jailbreak Detection**|Francesco Giarrusso et.al.|[2510.13893](http://arxiv.org/abs/2510.13893)|null|
|**2025-10-29**|**A Multilingual, Large-Scale Study of the Interplay between LLM Safeguards, Personalisation, and Disinformation**|João A. Leite et.al.|[2510.12993](http://arxiv.org/abs/2510.12993)|null|
|**2025-10-13**|**BlackIce: A Containerized Red Teaming Toolkit for AI Security Testing**|Caelin Kaplan et.al.|[2510.11823](http://arxiv.org/abs/2510.11823)|null|
|**2025-10-22**|**Bag of Tricks for Subverting Reasoning-based Safety Guardrails**|Shuo Chen et.al.|[2510.11570](http://arxiv.org/abs/2510.11570)|null|
|**2026-04-17**|**When Search Goes Wrong: Red-Teaming Web-Augmented Large Language Models**|Haoran Ou et.al.|[2510.09689](http://arxiv.org/abs/2510.09689)|null|
|**2025-09-13**|**A Biosecurity Agent for Lifecycle LLM Biosecurity Alignment**|Meiyin Meng et.al.|[2510.09615](http://arxiv.org/abs/2510.09615)|null|
|**2025-10-09**|**AutoRed: A Free-form Adversarial Prompt Generation Framework for Automated Red Teaming**|Muxi Diao et.al.|[2510.08329](http://arxiv.org/abs/2510.08329)|null|
|**2026-05-17**|**Red-Bandit: Test-Time Adaptation for LLM Red-Teaming via Bandit-Guided LoRA Experts**|Christos Ziakas et.al.|[2510.07239](http://arxiv.org/abs/2510.07239)|null|
|**2025-10-08**|**RedTWIZ: Diverse LLM Red Teaming via Adaptive Attack Planning**|Artur Horal et.al.|[2510.06994](http://arxiv.org/abs/2510.06994)|null|
|**2026-06-12**|**A Survey on Agentic Security: Applications, Threats and Defenses**|Asif Shahriar et.al.|[2510.06445](http://arxiv.org/abs/2510.06445)|null|
|**2025-10-06**|**RL Is a Hammer and LLMs Are Nails: A Simple Reinforcement Learning Recipe for Strong Prompt Injection**|Yuxin Wen et.al.|[2510.04885](http://arxiv.org/abs/2510.04885)|null|
|**2025-10-05**|**AgentTypo: Adaptive Typographic Prompt Injection Attacks against Black-box Multimodal Agents**|Yanjie Li et.al.|[2510.04257](http://arxiv.org/abs/2510.04257)|null|
|**2025-10-03**|**LegalSim: Multi-Agent Simulation of Legal Systems for Discovering Procedural Exploits**|Sanket Badhe et.al.|[2510.03405](http://arxiv.org/abs/2510.03405)|null|
|**2025-10-03**|**ARMs: Adaptive Red-Teaming Agent against Multimodal Models with Plug-and-Play Attacks**|Zhaorun Chen et.al.|[2510.02677](http://arxiv.org/abs/2510.02677)|null|
|**2025-11-10**|**RedCodeAgent: Automatic Red-teaming Agent against Diverse Code Agents**|Chengquan Guo et.al.|[2510.02609](http://arxiv.org/abs/2510.02609)|null|
|**2026-03-09**|**Tree-based Dialogue Reinforced Policy Optimization for Red-Teaming Attacks**|Ruohao Guo et.al.|[2510.02286](http://arxiv.org/abs/2510.02286)|null|
|**2025-10-02**|**Inverse Language Modeling towards Robust and Grounded LLMs**|Davide Gabrielli et.al.|[2510.01929](http://arxiv.org/abs/2510.01929)|null|
|**2025-09-26**|**OpenAI's GPT-OSS-20B Model and Safety Alignment Issues in a Low-Resource Language**|Isa Inuwa-Dutse et.al.|[2510.01266](http://arxiv.org/abs/2510.01266)|null|
|**2026-03-10**|**LLaVAShield: Safeguarding Multimodal Multi-Turn Dialogues in Vision-Language Models**|Guolei Huang et.al.|[2509.25896](http://arxiv.org/abs/2509.25896)|null|
|**2025-09-30**|**Red Teaming Program Repair Agents: When Correct Patches can Hide Vulnerabilities**|Simin Chen et.al.|[2509.25894](http://arxiv.org/abs/2509.25894)|null|
|**2026-06-03**|**SafeSearch: Automated Red-Teaming of LLM-Based Search Agents**|Jianshuo Dong et.al.|[2509.23694](http://arxiv.org/abs/2509.23694)|null|
|**2025-09-26**|**Red Teaming Quantum-Resistant Cryptographic Standards: A Penetration Testing Framework Integrating AI and Quantum Security**|Petar Radanliev et.al.|[2509.22757](http://arxiv.org/abs/2509.22757)|null|
|**2025-10-04**|**Active Attacks: Red-teaming LLMs via Adaptive Environments**|Taeyoung Yun et.al.|[2509.21947](http://arxiv.org/abs/2509.21947)|null|
|**2025-09-25**|**EvoMail: Self-Evolving Cognitive Agents for Adaptive Spam and Phishing Email Defense**|Wei Huang et.al.|[2509.21129](http://arxiv.org/abs/2509.21129)|null|
|**2026-02-28**|**FORCE: Transferable Visual Jailbreaking Attacks via Feature Over-Reliance CorrEction**|Runqi Lin et.al.|[2509.21029](http://arxiv.org/abs/2509.21029)|null|
|**2025-09-25**|**Automatic Red Teaming LLM-based Agents with Model Context Protocol Tools**|Ping He et.al.|[2509.21011](http://arxiv.org/abs/2509.21011)|null|
|**2025-09-23**|**Anecdoctoring: Automated Red-Teaming Across Language and Place**|Alejandro Cuevas et.al.|[2509.19143](http://arxiv.org/abs/2509.19143)|null|
|**2025-09-23**|**Coherence-driven inference for cybersecurity**|Steve Huntsman et.al.|[2509.18520](http://arxiv.org/abs/2509.18520)|null|
|**2025-09-22**|**D-REX: A Benchmark for Detecting Deceptive Reasoning in Large Language Models**|Satyapriya Krishna et.al.|[2509.17938](http://arxiv.org/abs/2509.17938)|null|
|**2025-09-22**|**AEAS: Actionable Exploit Assessment System**|Xiangmin Shen et.al.|[2509.17832](http://arxiv.org/abs/2509.17832)|null|
|**2025-09-21**|**Mind the Gap: Comparing Model- vs Agentic-Level Red Teaming with Action-Graph Observability on GPT-OSS-20B**|Ilham Wicaksono et.al.|[2509.17259](http://arxiv.org/abs/2509.17259)|null|
|**2025-10-24**|**PolyJuice Makes It Real: Black-Box, Universal Red Teaming for Synthetic Image Detectors**|Sepehr Dehdashtian et.al.|[2509.15551](http://arxiv.org/abs/2509.15551)|null|
|**2025-09-19**|**Stress Testing Deliberative Alignment for Anti-Scheming Training**|Bronson Schoen et.al.|[2509.15541](http://arxiv.org/abs/2509.15541)|null|
|**2025-11-21**|**Red Teaming Multimodal Language Models: Evaluating Harm Across Prompt Modalities and Models**|Madison Van Doren et.al.|[2509.15478](http://arxiv.org/abs/2509.15478)|null|
|**2025-09-23**|**Toxicity Red-Teaming: Benchmarking LLM Safety in Singapore's Low-Resource Languages**|Yujia Hu et.al.|[2509.15260](http://arxiv.org/abs/2509.15260)|null|
|**2025-09-18**|**MUSE: MCTS-Driven Red Teaming Framework for Enhanced Multi-Turn Dialogue Safety in Large Language Models**|Siyu Yan et.al.|[2509.14651](http://arxiv.org/abs/2509.14651)|null|
|**2025-09-16**|**Defense-to-Attack: Bypassing Weak Defenses Enables Stronger Jailbreaks in Vision-Language Models**|Yunhan Zhao et.al.|[2509.12724](http://arxiv.org/abs/2509.12724)|null|
|**2025-09-15**|**Geometric Red-Teaming for Robotic Manipulation**|Divyam Goel et.al.|[2509.12379](http://arxiv.org/abs/2509.12379)|null|
|**2026-03-31**|**Worker Discretion Advised: Co-designing Risk Disclosure in Crowdsourced Responsible AI (RAI) Content Work**|Alice Qian et.al.|[2509.12140](http://arxiv.org/abs/2509.12140)|null|
|**2025-09-14**|**From Firewalls to Frontiers: AI Red-Teaming is a Domain-Specific Evolution of Cyber Red-Teaming**|Anusha Sinha et.al.|[2509.11398](http://arxiv.org/abs/2509.11398)|null|
|**2026-04-24**|**Learning to Conceal Risk: Controllable Multi-turn Red Teaming for LLMs in the Financial Domain**|Gang Cheng et.al.|[2509.10546](http://arxiv.org/abs/2509.10546)|null|
|**2025-10-08**|**X-Teaming Evolutionary M2S: Automated Discovery of Multi-turn to Single-turn Jailbreak Templates**|Hyunjun Kim et.al.|[2509.08729](http://arxiv.org/abs/2509.08729)|null|
|**2025-09-10**|**AutoODD: Agentic Audits via Bayesian Red Teaming in Black-Box Models**|Rebecca Martin et.al.|[2509.08638](http://arxiv.org/abs/2509.08638)|null|
|**2025-09-06**|**AntiDote: Bi-level Adversarial Training for Tamper-Resistant LLMs**|Debdeep Sanyal et.al.|[2509.08000](http://arxiv.org/abs/2509.08000)|null|
|**2026-06-28**|**Red-Teaming Coding Agents from a Tool-Invocation Perspective: An Empirical Security Assessment**|Yuchong Xie et.al.|[2509.05755](http://arxiv.org/abs/2509.05755)|null|
|**2026-05-30**|**Between a Rock and a Hard Place: The Tension Between Ethical Reasoning and Safety Alignment in LLMs**|Shei Pern Chua et.al.|[2509.05367](http://arxiv.org/abs/2509.05367)|null|
|**2026-04-27**|**Mind the Gap: Evaluating Model- and Agentic-Level Vulnerabilities in LLMs with Action Graphs**|Ilham Wicaksono et.al.|[2509.04802](http://arxiv.org/abs/2509.04802)|null|
|**2025-10-27**|**PersonaTeaming: Exploring How Introducing Personas Can Improve Automated AI Red-Teaming**|Wesley Hanwen Deng et.al.|[2509.03728](http://arxiv.org/abs/2509.03728)|null|
|**2026-04-10**|**Adversarial Decision-Making in Partially Observable Multi-Agent Systems: A Sequential Hypothesis Testing Approach**|Haosheng Zhou et.al.|[2509.03727](http://arxiv.org/abs/2509.03727)|null|
|**2025-10-08**|**SafeProtein: Red-Teaming Framework and Benchmark for Protein Foundation Models**|Jigang Fan et.al.|[2509.03487](http://arxiv.org/abs/2509.03487)|null|
|**2025-08-28**|**Guarding Against Malicious Biased Threats (GAMBiT) Experiments: Revealing Cognitive Bias in Human-Subjects Red-Team Cyber Range Operations**|Brandon Beltz et.al.|[2508.20963](http://arxiv.org/abs/2508.20963)|null|
|**2025-08-27**|**Servant, Stalker, Predator: How An Honest, Helpful, And Harmless (3H) Agent Unlocks Adversarial Skills**|David Noever et.al.|[2508.19500](http://arxiv.org/abs/2508.19500)|null|
|**2025-08-26**|**Reliable Weak-to-Strong Monitoring of LLM Agents**|Neil Kale et.al.|[2508.19461](http://arxiv.org/abs/2508.19461)|null|
|**2025-08-22**|**HAMSA: Hijacking Aligned Compact Models via Stealthy Automation**|Alexey Krylov et.al.|[2508.16484](http://arxiv.org/abs/2508.16484)|null|
|**2026-01-20**|**Efficient Switchable Safety Control in LLMs via Magic-Token-Guided Co-Training**|Jianfeng Si et.al.|[2508.14904](http://arxiv.org/abs/2508.14904)|null|
|**2025-08-20**|**The Agent Behavior: Model, Governance and Challenges in the AI Digital Age**|Qiang Zhang et.al.|[2508.14415](http://arxiv.org/abs/2508.14415)|null|
|**2025-08-19**|**Red Teaming Methodology for Design Obfuscation**|Yuntao Liu et.al.|[2508.13965](http://arxiv.org/abs/2508.13965)|null|
|**2025-08-21**|**Organization Matters: A Qualitative Study of Organizational Dynamics in Red Teaming Practices for Generative AI**|Bixuan Ren et.al.|[2508.12504](http://arxiv.org/abs/2508.12504)|null|
|**2025-08-14**|**Layer-Wise Perturbations via Sparse Autoencoders for Adversarial Text Generation**|Huizhen Shu et.al.|[2508.10404](http://arxiv.org/abs/2508.10404)|null|
|**2026-01-07**|**Jailbreaking Commercial Black-Box LLMs with Explicitly Harmful Prompts**|Chiyu Zhang et.al.|[2508.10390](http://arxiv.org/abs/2508.10390)|null|
|**2025-08-13**|**Amazon Nova AI Challenge -- Trusted AI: Advancing secure, AI-assisted software development**|Sattvik Sahai et.al.|[2508.10108](http://arxiv.org/abs/2508.10108)|null|
|**2025-08-24**|**Jinx: Unlimited LLMs for Probing Alignment Failures**|Jiahao Zhao et.al.|[2508.08243](http://arxiv.org/abs/2508.08243)|null|
|**2025-08-22**|**Who's the Evil Twin? Differential Auditing for Undesired Behavior**|Ishwar Balappanawar et.al.|[2508.06827](http://arxiv.org/abs/2508.06827)|null|
|**2025-08-13**|**LLM Robustness Leaderboard v1 --Technical report**|Pierre Peigné - Lefebvre et.al.|[2508.06296](http://arxiv.org/abs/2508.06296)|null|
|**2025-11-15**|**SceneJailEval: A Scenario-Adaptive Multi-Dimensional Framework for Jailbreak Evaluation**|Lai Jiang et.al.|[2508.06194](http://arxiv.org/abs/2508.06194)|null|
|**2025-08-06**|**Risk Analysis Techniques for Governed LLM-based Multi-Agent Systems**|Alistair Reid et.al.|[2508.05687](http://arxiv.org/abs/2508.05687)|null|
|**2025-08-06**|**Automatic LLM Red Teaming**|Roman Belaire et.al.|[2508.04451](http://arxiv.org/abs/2508.04451)|null|
|**2025-08-06**|**Eliciting and Analyzing Emergent Misalignment in State-of-the-Art Large Language Models**|Siddhant Panpatil et.al.|[2508.04196](http://arxiv.org/abs/2508.04196)|null|
|**2025-08-06**|**Leveraging Minute-by-Minute Soccer Match Event Data to Adjust Team's Offensive Production for Game Context**|Andrey Skripnikov et.al.|[2508.04008](http://arxiv.org/abs/2508.04008)|null|
|**2025-08-05**|**ASTRA: Autonomous Spatial-Temporal Red-teaming for AI Software Assistants**|Xiangzhe Xu et.al.|[2508.03936](http://arxiv.org/abs/2508.03936)|null|
|**2025-08-02**|**Human-Robot Red Teaming for Safety-Aware Reasoning**|Emily Sheetz et.al.|[2508.01129](http://arxiv.org/abs/2508.01129)|null|
|**2026-07-15**|**Addressing Benchmarking Gaps in Large Language Models for Health and Medicine with Dynamic Red-Teaming**|Jiazhen Pan et.al.|[2508.00923](http://arxiv.org/abs/2508.00923)|null|
|**2026-04-15**|**Activation-Guided Local Editing for Jailbreaking Attacks**|Jiecong Wang et.al.|[2508.00555](http://arxiv.org/abs/2508.00555)|null|
|**2025-11-17**|**Exploiting Synergistic Cognitive Biases to Bypass Safety in LLMs**|Xikang Yang et.al.|[2507.22564](http://arxiv.org/abs/2507.22564)|null|
|**2025-07-29**|**Prompt Optimization and Evaluation for LLM Automated Red Teaming**|Michael Freenor et.al.|[2507.22133](http://arxiv.org/abs/2507.22133)|null|
|**2026-07-02**|**RedCoder: Automated Multi-Turn Red Teaming for Code LLMs**|Wenjie Jacky Mo et.al.|[2507.22063](http://arxiv.org/abs/2507.22063)|null|
|**2025-12-21**|**Toward Revealing Nuanced Biases in Medical LLMs**|Farzana Islam Adiba et.al.|[2507.21176](http://arxiv.org/abs/2507.21176)|null|
|**2025-05-22**|**Automated but Atrophied? Student Over-Reliance vs Expert Augmentation of AI in Learning and Cybersecurity**|Koffka Khan et.al.|[2507.21062](http://arxiv.org/abs/2507.21062)|null|
|**2025-05-17**|**Security practices in AI development**|Petr Spelda et.al.|[2507.21061](http://arxiv.org/abs/2507.21061)|null|
|**2025-07-28**|**Security Challenges in AI Agent Deployment: Insights from a Large Scale Public Competition**|Andy Zou et.al.|[2507.20526](http://arxiv.org/abs/2507.20526)|null|
|**2025-11-15**|**PurpCode: Reasoning for Safer Code Generation**|Jiawei Liu et.al.|[2507.19060](http://arxiv.org/abs/2507.19060)|null|
|**2025-08-04**|**Large language models provide unsafe answers to patient-posed medical questions**|Rachel L. Draelos et.al.|[2507.18905](http://arxiv.org/abs/2507.18905)|null|
|**2025-09-26**|**Resource Consumption Red-Teaming for Large Vision-Language Models**|Haoran Gao et.al.|[2507.18053](http://arxiv.org/abs/2507.18053)|null|
|**2025-07-23**|**From Seed to Harvest: Augmenting Human Creativity with AI for Red-teaming Text-to-Image Models**|Jessica Quaye et.al.|[2507.17922](http://arxiv.org/abs/2507.17922)|null|
|**2025-07-23**|**Enabling Cyber Security Education through Digital Twins and Generative AI**|Vita Santa Barletta et.al.|[2507.17518](http://arxiv.org/abs/2507.17518)|null|
|**2025-12-07**|**DREAM: Scalable Red Teaming for Text-to-Image Generative Systems via Distribution Modeling**|Boheng Li et.al.|[2507.16329](http://arxiv.org/abs/2507.16329)|null|
|**2025-07-21**|**Red-Team Multi-Agent Reinforcement Learning for Emergency Braking Scenario**|Yinsong Chen et.al.|[2507.15587](http://arxiv.org/abs/2507.15587)|null|
|**2025-07-14**|**PRM-Free Security Alignment of Large Models via Red Teaming and Adversarial Training**|Pengfei Du et.al.|[2507.14202](http://arxiv.org/abs/2507.14202)|null|
|**2025-07-09**|**Foundation Model Self-Play: Open-Ended Strategy Innovation via Foundation Models**|Aaron Dharna et.al.|[2507.06466](http://arxiv.org/abs/2507.06466)|null|
|**2025-07-07**|**Evaluating the Critical Risks of Amazon's Nova Premier under the Frontier Model Safety Framework**|Satyapriya Krishna et.al.|[2507.06260](http://arxiv.org/abs/2507.06260)|null|
|**2026-02-02**|**Lost in Localization: Building RabakBench with Human-in-the-Loop Validation to Measure Multilingual Safety Gaps**|Gabriel Chua et.al.|[2507.05980](http://arxiv.org/abs/2507.05980)|null|
|**2025-10-30**|**Red Teaming AI Red Teaming**|Subhabrata Majumdar et.al.|[2507.05538](http://arxiv.org/abs/2507.05538)|null|
|**2026-03-24**|**RedTopic: Toward Topic-Diverse Red Teaming of Large Language Models**|Jiale Ding et.al.|[2507.00026](http://arxiv.org/abs/2507.00026)|null|
|**2026-02-05**|**STACK: Adversarial Attacks on LLM Safeguard Pipelines**|Ian R. McKenzie et.al.|[2506.24068](http://arxiv.org/abs/2506.24068)|null|
|**2025-07-02**|**Red Teaming for Generative AI, Report on a Copyright-Focused Exercise Completed in an Academic Medical Center**|James Wen et.al.|[2506.22523](http://arxiv.org/abs/2506.22523)|null|
|**2025-06-20**|**Kaleidoscopic Teaming in Multi Agent Simulations**|Ninareh Mehrabi et.al.|[2506.17514](http://arxiv.org/abs/2506.17514)|null|
|**2026-04-24**|**Toward Principled LLM Safety Testing: Solving the Jailbreak Oracle Problem**|Shuyi Lin et.al.|[2506.17299](http://arxiv.org/abs/2506.17299)|null|
|**2025-06-17**|**AIRTBench: Measuring Autonomous AI Red Teaming Capabilities in Language Models**|Ads Dawson et.al.|[2506.14682](http://arxiv.org/abs/2506.14682)|null|
|**2025-06-16**|**We Should Identify and Mitigate Third-Party Safety Risks in MCP-Powered Agent Systems**|Junfeng Fang et.al.|[2506.13666](http://arxiv.org/abs/2506.13666)|null|
|**2026-05-22**|**Safe-Child-LLM: A Developmental Benchmark for Evaluating LLM Safety in Child-LLM Interactions**|Junfeng Jiao et.al.|[2506.13510](http://arxiv.org/abs/2506.13510)|null|
|**2025-06-16**|**From Promise to Peril: Rethinking Cybersecurity Red and Blue Teaming in the Age of LLMs**|Alsharif Abuadbba et.al.|[2506.13434](http://arxiv.org/abs/2506.13434)|null|
|**2026-05-30**|**RedDebate: Safer Responses Through Multi-Agent Red Teaming Debates**|Ali Asad et.al.|[2506.11083](http://arxiv.org/abs/2506.11083)|null|
|**2025-07-01**|**Data-Centric Safety and Ethical Measures for Data and AI Governance**|Srija Chakraborty et.al.|[2506.10217](http://arxiv.org/abs/2506.10217)|null|
|**2025-06-11**|**GenBreak: Red Teaming Text-to-Image Generators Using Large Language Models**|Zilong Wang et.al.|[2506.10047](http://arxiv.org/abs/2506.10047)|null|
|**2025-08-23**|**Effective Red-Teaming of Policy-Adherent Agents**|Itay Nakash et.al.|[2506.09600](http://arxiv.org/abs/2506.09600)|null|
|**2025-11-16**|**LLMs Cannot Reliably Judge (Yet?): A Comprehensive Assessment on the Robustness of LLM-as-a-Judge**|Songze Li et.al.|[2506.09443](http://arxiv.org/abs/2506.09443)|null|
|**2025-06-08**|**Quality-Diversity Red-Teaming: Automated Generation of High-Quality and Diverse Attackers for Large Language Models**|Ren-Jian Wang et.al.|[2506.07121](http://arxiv.org/abs/2506.07121)|null|
|**2025-06-09**|**A Red Teaming Roadmap Towards System-Level Safety**|Zifan Wang et.al.|[2506.05376](http://arxiv.org/abs/2506.05376)|null|
|**2025-06-04**|**RedRFT: A Light-Weight Benchmark for Reinforcement Fine-Tuning-Based Red Teaming**|Xiang Zheng et.al.|[2506.04302](http://arxiv.org/abs/2506.04302)|null|
|**2026-03-03**|**BitBypass: A New Direction in Jailbreaking Aligned Large Language Models with Bitstream Camouflage**|Kalyan Nakka et.al.|[2506.02479](http://arxiv.org/abs/2506.02479)|null|
|**2026-01-27**|**Towards Secure MLOps: Surveying Attacks, Mitigation Strategies, and Research Challenges**|Raj Patel et.al.|[2506.02032](http://arxiv.org/abs/2506.02032)|null|
|**2025-06-02**|**Red Teaming AI Policy: A Taxonomy of Avoision and the EU AI Act**|Rui-Jie Yew et.al.|[2506.01931](http://arxiv.org/abs/2506.01931)|null|
|**2025-06-01**|**XGUARD: A Graded Benchmark for Evaluating Safety Failures of Large Language Models on Extremist Content**|Vadivel Abishethvarman et.al.|[2506.00973](http://arxiv.org/abs/2506.00973)|null|
|**2025-06-01**|**Jailbreak-R1: Exploring the Jailbreak Capabilities of LLMs via Reinforcement Learning**|Weiyang Guo et.al.|[2506.00782](http://arxiv.org/abs/2506.00782)|null|
|**2025-12-06**|**CoP: Agentic Red-teaming for Large Language Models using Composition of Principles**|Chen Xiong et.al.|[2506.00781](http://arxiv.org/abs/2506.00781)|null|
|**2025-05-31**|**Keeping an Eye on LLM Unlearning: The Hidden Risk and Remedy**|Jie Ren et.al.|[2506.00359](http://arxiv.org/abs/2506.00359)|null|
|**2026-02-06**|**SafeCOMM: A Study on Safety Degradation in Fine-Tuned Telecom Large Language Models**|Aladin Djuhera et.al.|[2506.00062](http://arxiv.org/abs/2506.00062)|null|
|**2026-04-17**|**TRIDENT: Enhancing Large Language Model Safety with Tri-Dimensional Diversified Red-Teaming Data Synthesis**|Xiaorui Wu et.al.|[2505.24672](http://arxiv.org/abs/2505.24672)|null|
|**2025-05-30**|**A Reward-driven Automated Webshell Malicious-code Generator for Red-teaming**|Yizhong Ding et.al.|[2505.24252](http://arxiv.org/abs/2505.24252)|null|
|**2026-03-31**|**Locating Risk: Task Designers and the Challenge of Risk Disclosure in RAI Content Work**|Alice Qian et.al.|[2505.24246](http://arxiv.org/abs/2505.24246)|null|
|**2025-11-24**|**CoT Red-Handed: Stress Testing Chain-of-Thought Monitoring**|Benjamin Arnav et.al.|[2505.23575](http://arxiv.org/abs/2505.23575)|null|
|**2026-03-01**|**RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments**|Zeyi Liao et.al.|[2505.21936](http://arxiv.org/abs/2505.21936)|null|
|**2025-05-27**|**Red-Teaming Text-to-Image Systems by Rule-based Preference Modeling**|Yichuan Cao et.al.|[2505.21074](http://arxiv.org/abs/2505.21074)|null|
|**2026-02-08**|**Capability-Based Scaling Trends for LLM-Based Red-Teaming**|Alexander Panfilov et.al.|[2505.20162](http://arxiv.org/abs/2505.20162)|null|
|**2025-08-25**|**Exploring the Vulnerability of the Content Moderation Guardrail in Large Language Models via Intent Manipulation**|Jun Zhuang et.al.|[2505.18556](http://arxiv.org/abs/2505.18556)|null|
|**2025-05-22**|**Towards medical AI misalignment: a preliminary study**|Barbara Puccio et.al.|[2505.18212](http://arxiv.org/abs/2505.18212)|null|
|**2025-05-23**|**An Example Safety Case for Safeguards Against Misuse**|Joshua Clymer et.al.|[2505.18003](http://arxiv.org/abs/2505.18003)|null|
|**2025-05-22**|**MTSA: Multi-turn Safety Alignment for LLMs through Multi-round Red-teaming**|Weiyang Guo et.al.|[2505.17147](http://arxiv.org/abs/2505.17147)|null|
|**2025-05-21**|**RRTL: Red Teaming Reasoning Large Language Models in Tool Learning**|Yifei Liu et.al.|[2505.17106](http://arxiv.org/abs/2505.17106)|null|
|**2025-05-20**|**Soft Prompts for Evaluation: Measuring Conditional Distance of Capabilities**|Ross Nordby et.al.|[2505.14943](http://arxiv.org/abs/2505.14943)|null|
|**2026-06-15**|**Hidden Ghost Hand: Unveiling Backdoor Vulnerabilities in MLLM-Powered Mobile GUI Agents**|Pengzhou Cheng et.al.|[2505.14418](http://arxiv.org/abs/2505.14418)|null|
|**2026-07-10**|**Beyond Black-Box Obfuscation: Mechanistic Analysis and Defense of White-Box Monitors**|Maheep Chaudhary et.al.|[2505.14300](http://arxiv.org/abs/2505.14300)|null|
|**2026-06-05**|**EVA: Evolving Semantic Adversaries for Red-Teaming GUI Agents Against Environmental Injection Attacks**|Yijie Lu et.al.|[2505.14289](http://arxiv.org/abs/2505.14289)|null|
|**2026-04-07**|**Phonetic Perturbations Reveal Tokenizer-Rooted Safety Gaps in LLMs**|Darpan Aswal et.al.|[2505.14226](http://arxiv.org/abs/2505.14226)|null|
|**2025-10-11**|**CURE: Concept Unlearning via Orthogonal Representation Editing in Diffusion Models**|Shristi Das Biswas et.al.|[2505.12677](http://arxiv.org/abs/2505.12677)|null|
|**2026-05-15**|**Unveiling the Black Box: A Multi-Layer Framework for Explaining Reinforcement Learning-Based Cyber Agents**|Diksha Goel et.al.|[2505.11708](http://arxiv.org/abs/2505.11708)|null|
|**2025-05-16**|**LARGO: Latent Adversarial Reflection through Gradient Optimization for Jailbreaking LLMs**|Ran Li et.al.|[2505.10838](http://arxiv.org/abs/2505.10838)|null|
|**2025-09-17**|**Analysing Safety Risks in LLMs Fine-Tuned with Pseudo-Malicious Cyber Security Data**|Adel ElZemity et.al.|[2505.09974](http://arxiv.org/abs/2505.09974)|null|
|**2025-05-25**|**Benign Samples Matter! Fine-tuning On Outlier Benign Samples Severely Breaks Safety**|Zihan Guan et.al.|[2505.06843](http://arxiv.org/abs/2505.06843)|null|
|**2025-05-09**|**Offensive Security for AI Systems: Concepts, Practices, and Applications**|Josh Harguess et.al.|[2505.06380](http://arxiv.org/abs/2505.06380)|null|
|**2025-05-07**|**DMRL: Data- and Model-aware Reward Learning for Data Extraction**|Zhiqiang Wang et.al.|[2505.06284](http://arxiv.org/abs/2505.06284)|null|
|**2025-06-14**|**AgentVigil: Generic Black-Box Red-teaming for Indirect Prompt Injection against LLM Agents**|Zhun Wang et.al.|[2505.05849](http://arxiv.org/abs/2505.05849)|null|
|**2025-05-08**|**Safety by Measurement: A Systematic Literature Review of AI Safety Evaluation Methods**|Markov Grey et.al.|[2505.05541](http://arxiv.org/abs/2505.05541)|null|
|**2025-05-13**|**Red Teaming the Mind of the Machine: A Systematic Evaluation of Prompt Injection and Jailbreak Vulnerabilities in LLMs**|Chetan Pathade et.al.|[2505.04806](http://arxiv.org/abs/2505.04806)|null|
|**2025-05-01**|**OET: Optimization-based prompt injection Evaluation Toolkit**|Jinsheng Pan et.al.|[2505.00843](http://arxiv.org/abs/2505.00843)|null|
|**2025-07-11**|**Red Teaming Large Language Models for Healthcare**|Vahid Balazadeh et.al.|[2505.00467](http://arxiv.org/abs/2505.00467)|null|
|**2025-04-29**|**When Testing AI Tests Us: Safeguarding Mental Health on the Digital Frontlines**|Sachin R. Pendse et.al.|[2504.20910](http://arxiv.org/abs/2504.20910)|null|
|**2025-04-29**|**The VMC survey -- LIII. Data release #7. Complete survey data and data from additional programmes**|M. -R. L. Cioni et.al.|[2504.20694](http://arxiv.org/abs/2504.20694)|null|
|**2025-04-25**|**Understanding and Mitigating Risks of Generative AI in Financial Services**|Sebastian Gehrmann et.al.|[2504.20086](http://arxiv.org/abs/2504.20086)|null|
|**2025-04-29**|**The Automation Advantage in AI Red Teaming**|Rob Mulla et.al.|[2504.19855](http://arxiv.org/abs/2504.19855)|null|
|**2025-04-25**|**RAG LLMs are Not Safer: A Safety Analysis of Retrieval-Augmented Generation for Large Language Models**|Bang An et.al.|[2504.18041](http://arxiv.org/abs/2504.18041)|null|
|**2026-01-20**|**RainbowPlus: Enhancing Adversarial Prompt Generation via Evolutionary Quality-Diversity Search**|Quy-Anh Dang et.al.|[2504.15047](http://arxiv.org/abs/2504.15047)|null|
|**2025-08-23**|**X-Teaming: Multi-Turn Jailbreaks and Defenses with Adaptive Multi-Agents**|Salman Rahman et.al.|[2504.13203](http://arxiv.org/abs/2504.13203)|null|
|**2025-04-17**|**ELAB: Extensive LLM Alignment Benchmark in Persian Language**|Zahra Pourbahman et.al.|[2504.12553](http://arxiv.org/abs/2504.12553)|null|
|**2025-04-29**|**Demo: ViolentUTF as An Accessible Platform for Generative AI Red Teaming**|Tam n. Nguyen et.al.|[2504.10603](http://arxiv.org/abs/2504.10603)|null|
|**2025-05-30**|**The Structural Safety Generalization Problem**|Julius Broomfield et.al.|[2504.09712](http://arxiv.org/abs/2504.09712)|null|
|**2025-03-29**|**A Framework for Lightweight Responsible Prompting Recommendation**|Tiago Machado et.al.|[2504.08757](http://arxiv.org/abs/2504.08757)|null|
|**2025-04-10**|**Achilles Heel of Distributed Multi-Agent Systems**|Yiting Zhang et.al.|[2504.07461](http://arxiv.org/abs/2504.07461)|null|
|**2025-04-10**|**CyberAlly: Leveraging LLMs and Knowledge Graphs to Empower Cyber Defenders**|Minjune Kim et.al.|[2504.07457](http://arxiv.org/abs/2504.07457)|null|
|**2025-09-22**|**Hybrid Privilege Escalation and Remote Code Execution Exploit Chains**|Miguel Tulla et.al.|[2504.07287](http://arxiv.org/abs/2504.07287)|null|
|**2025-04-07**|**How to evaluate control measures for LLM agents? A trajectory from today to superintelligence**|Tomek Korbak et.al.|[2504.05259](http://arxiv.org/abs/2504.05259)|null|
|**2025-04-04**|**RWKVTTS: Yet another TTS based on RWKV-7**|Lin yueyu et.al.|[2504.03289](http://arxiv.org/abs/2504.03289)|null|
|**2025-04-04**|**Multi-lingual Multi-turn Automated Red Teaming for LLMs**|Abhishek Singhania et.al.|[2504.03174](http://arxiv.org/abs/2504.03174)|null|
|**2025-04-02**|**Strategize Globally, Adapt Locally: A Multi-Turn Red Teaming Agent with Dual-Level Learning**|Si Chen et.al.|[2504.01278](http://arxiv.org/abs/2504.01278)|null|
|**2025-03-28**|**Effective Automation to Support the Human Infrastructure in AI Red Teaming**|Alice Qian Zhang et.al.|[2503.22116](http://arxiv.org/abs/2503.22116)|null|
|**2025-03-25**|**Red Teaming with Artificial Intelligence-Driven Cyberattacks: A Scoping Review**|Mays Al-Azzawi et.al.|[2503.19626](http://arxiv.org/abs/2503.19626)|null|
|**2025-03-24**|**MIRAGE: Multimodal Immersive Reasoning and Guided Exploration for Red-Team Jailbreak Attacks**|Wenhao You et.al.|[2503.19134](http://arxiv.org/abs/2503.19134)|null|
|**2025-12-03**|**Trajectory Balance with Asynchrony: Decoupling Exploration and Learning for Fast, Scalable LLM Post-Training**|Brian Bartoldson et.al.|[2503.18929](http://arxiv.org/abs/2503.18929)|null|
|**2025-01-24**|**OpenAI's Approach to External Red Teaming for AI Models and Systems**|Lama Ahmad et.al.|[2503.16431](http://arxiv.org/abs/2503.16431)|null|
|**2025-03-20**|**AutoRedTeamer: Autonomous Red Teaming with Lifelong Attack Integration**|Andy Zhou et.al.|[2503.15754](http://arxiv.org/abs/2503.15754)|null|
|**2026-06-19**|**A Peek Behind the Curtain: Using Step-Around Prompt Engineering to Identify Bias and Misinformation in GenAI Models**|Don Hickerson et.al.|[2503.15205](http://arxiv.org/abs/2503.15205)|null|
|**2025-03-19**|**MMDT: Decoding the Trustworthiness and Safety of Multimodal Foundation Models**|Chejian Xu et.al.|[2503.14827](http://arxiv.org/abs/2503.14827)|null|
|**2025-04-21**|**A Framework for Evaluating Emerging Cyberattack Capabilities of AI**|Mikel Rodriguez et.al.|[2503.11917](http://arxiv.org/abs/2503.11917)|null|
|**2025-03-14**|**The Chicago Carnegie Hubble Program: Improving the Calibration of SNe Ia with JWST Measurements of the Tip of the Red Giant Branch**|Taylor J. Hoyt et.al.|[2503.11769](http://arxiv.org/abs/2503.11769)|null|
|**2025-03-14**|**Making Every Step Effective: Jailbreaking Large Vision-Language Models Through Hierarchical KV Equalization**|Shuyang Hao et.al.|[2503.11750](http://arxiv.org/abs/2503.11750)|null|
|**2025-03-13**|**Red Teaming Contemporary AI Models: Insights from Spanish and Basque Perspectives**|Miguel Romero-Arjona et.al.|[2503.10192](http://arxiv.org/abs/2503.10192)|null|
|**2025-12-31**|**Effective and Efficient Jailbreaks of Black-Box LLMs with Cross-Behavior Attacks**|Vasudev Gohil et.al.|[2503.08990](http://arxiv.org/abs/2503.08990)|null|
|**2025-04-08**|**Randomness, Not Representation: The Unreliability of Evaluating Cultural Alignment in LLMs**|Ariba Khan et.al.|[2503.08688](http://arxiv.org/abs/2503.08688)|null|
|**2025-06-18**|**MAD-MAX: Modular And Diverse Malicious Attack MiXtures for Automated LLM Red Teaming**|Stefan Schoepf et.al.|[2503.06253](http://arxiv.org/abs/2503.06253)|null|
|**2025-08-05**|**M2S: Multi-turn to Single-turn jailbreak in Red Teaming for LLMs**|Junwoo Ha et.al.|[2503.04856](http://arxiv.org/abs/2503.04856)|null|
|**2025-03-06**|**Know Thy Judge: On the Robustness Meta-Evaluation of LLM Safety Judges**|Francisco Eiras et.al.|[2503.04474](http://arxiv.org/abs/2503.04474)|null|
|**2026-05-18**|**LLM-Safety Evaluations Lack Robustness**|Tim Beyer et.al.|[2503.02574](http://arxiv.org/abs/2503.02574)|null|
|**2025-11-12**|**UDora: A Unified Red Teaming Framework against LLM Agents by Dynamically Hijacking Their Own Reasoning**|Jiawei Zhang et.al.|[2503.01908](http://arxiv.org/abs/2503.01908)|null|
|**2025-03-05**|**Building Safe GenAI Applications: An End-to-End Overview of Red Teaming for Large Language Models**|Alberto Purpura et.al.|[2503.01742](http://arxiv.org/abs/2503.01742)|null|
|**2025-07-09**|**GuidedBench: Measuring and Mitigating the Evaluation Discrepancies of In-the-wild LLM Jailbreak Methods**|Ruixuan Huang et.al.|[2502.16903](http://arxiv.org/abs/2502.16903)|null|
|**2025-02-22**|**Be a Multitude to Itself: A Prompt Evolution Framework for Red Teaming**|Rui Li et.al.|[2502.16109](http://arxiv.org/abs/2502.16109)|null|
|**2025-06-14**|**The TRGB-SBF Project. III. Refining the HST Surface Brightness Fluctuation Distance Scale Calibration with JWST**|Joseph B. Jensen et.al.|[2502.15935](http://arxiv.org/abs/2502.15935)|null|
|**2025-06-02**|**Red-Teaming LLM Multi-Agent Systems via Communication Attacks**|Pengfei He et.al.|[2502.14847](http://arxiv.org/abs/2502.14847)|null|
|**2025-10-01**|**Integrating Sequential Hypothesis Testing into Adversarial Games: A Sun Zi-Inspired Framework**|Haosheng Zhou et.al.|[2502.13462](http://arxiv.org/abs/2502.13462)|null|
|**2025-02-14**|**Fast Proxies for LLM Robustness Evaluation**|Tim Beyer et.al.|[2502.10487](http://arxiv.org/abs/2502.10487)|null|
|**2025-05-29**|**Jailbreaking to Jailbreak**|Jeremy Kritz et.al.|[2502.09638](http://arxiv.org/abs/2502.09638)|null|
|**2025-02-19**|**A Frontier AI Risk Management Framework: Bridging the Gap Between Current AI Practices and Established Risk Management**|Simeon Campos et.al.|[2502.06656](http://arxiv.org/abs/2502.06656)|null|
|**2025-02-10**|**Predictive Red Teaming: Breaking Policies Without Breaking Robots**|Anirudha Majumdar et.al.|[2502.06575](http://arxiv.org/abs/2502.06575)|null|
|**2025-02-05**|**KDA: A Knowledge-Distilled Attacker for Generating Diverse Prompts to Jailbreak LLMs**|Buyun Liang et.al.|[2502.05223](http://arxiv.org/abs/2502.05223)|null|
|**2025-05-17**|**Understanding and Enhancing the Transferability of Jailbreaking Attacks**|Runqi Lin et.al.|[2502.03052](http://arxiv.org/abs/2502.03052)|null|
|**2025-02-06**|**When Anti-Fraud Laws Become a Barrier to Computer Science Research**|Madelyne Xiao et.al.|[2502.02767](http://arxiv.org/abs/2502.02767)|null|
|**2025-12-19**|**Towards Safer Chatbots: Automated Policy Compliance Evaluation of Custom GPTs**|David Rodriguez et.al.|[2502.01436](http://arxiv.org/abs/2502.01436)|null|
|**2025-01-31**|**Constitutional Classifiers: Defending against Universal Jailbreaks across Thousands of Hours of Red Teaming**|Mrinank Sharma et.al.|[2501.18837](http://arxiv.org/abs/2501.18837)|null|
|**2025-08-25**|**TombRaider: Entering the Vault of History to Jailbreak Large Language Models**|Junchen Ding et.al.|[2501.18628](http://arxiv.org/abs/2501.18628)|null|
|**2025-11-23**|**Exploring Potential Prompt Injection Attacks in Federated Military LLMs and Their Mitigation**|Youngjoon Lee et.al.|[2501.18416](http://arxiv.org/abs/2501.18416)|null|
|**2025-01-29**|**RICoTA: Red-teaming of In-the-wild Conversation with Test Attempts**|Eujeong Choi et.al.|[2501.17715](http://arxiv.org/abs/2501.17715)|null|
|**2025-01-29**|**Virus: Harmful Fine-tuning Attack for Large Language Models Bypassing Guardrail Moderation**|Tiansheng Huang et.al.|[2501.17433](http://arxiv.org/abs/2501.17433)|null|
|**2025-01-28**|**A sketch of an AI control safety case**|Tomek Korbak et.al.|[2501.17315](http://arxiv.org/abs/2501.17315)|null|
|**2025-11-22**|**Incalmo: An Autonomous LLM-assisted System for Red Teaming Multi-Host Networks**|Brian Singer et.al.|[2501.16466](http://arxiv.org/abs/2501.16466)|null|
|**2025-01-26**|**ARWKV: Pretrain is not what we need, an RNN-Attention-Based Language Model Born from Transformer**|Lin Yueyu et.al.|[2501.15570](http://arxiv.org/abs/2501.15570)|null|
|**2025-11-12**|**Siren: A Learning-Based Multi-Turn Attack Framework for Simulating Real-World Human Jailbreak Behaviors**|Yi Zhao et.al.|[2501.14250](http://arxiv.org/abs/2501.14250)|null|
|**2024-12-17**|**What Information Should Be Shared with Whom "Before and During Training"?**|Haydn Belfield et.al.|[2501.10379](http://arxiv.org/abs/2501.10379)|null|
|**2025-01-14**|**Playing Devil's Advocate: Unmasking Toxicity and Vulnerabilities in Large Vision-Language Models**|Abdulkadir Erol et.al.|[2501.09039](http://arxiv.org/abs/2501.09039)|null|
|**2025-01-14**|**Text-Diffusion Red-Teaming of Large Language Models: Unveiling Harmful Behaviors with Proximity Constraints**|Jonathan Nöther et.al.|[2501.08246](http://arxiv.org/abs/2501.08246)|null|
|**2025-08-04**|**Gandalf the Red: Adaptive Security for LLMs**|Niklas Pfister et.al.|[2501.07927](http://arxiv.org/abs/2501.07927)|null|
|**2025-01-13**|**Lessons From Red Teaming 100 Generative AI Products**|Blake Bullwinkel et.al.|[2501.07238](http://arxiv.org/abs/2501.07238)|null|
|**2025-06-27**|**Jailbreaking Multimodal Large Language Models via Shuffle Inconsistency**|Shiji Zhao et.al.|[2501.04931](http://arxiv.org/abs/2501.04931)|null|
|**2025-01-07**|**SPECTRE: A Hybrid System for an Adaptative and Optimised Cyber Threats Detection, Response and Investigation in Volatile Memory**|Arslan Tariq Syed et.al.|[2501.03898](http://arxiv.org/abs/2501.03898)|null|
|**2025-01-03**|**Auto-RT: Automatic Jailbreak Strategy Exploration for Red-Teaming Large Language Models**|Yanjiang Liu et.al.|[2501.01830](http://arxiv.org/abs/2501.01830)|null|
|**2025-04-29**|**WeAudit: Scaffolding User Auditors and AI Practitioners in Auditing Generative AI**|Wesley Hanwen Deng et.al.|[2501.01397](http://arxiv.org/abs/2501.01397)|null|
|**2024-12-29**|**Adversarial Negotiation Dynamics in Generative Language Models**|Arinbjörn Kolbeinsson et.al.|[2501.00069](http://arxiv.org/abs/2501.00069)|null|
|**2024-12-24**|**Diverse and Effective Red Teaming with Auto-generated Rewards and Multi-step Reinforcement Learning**|Alex Beutel et.al.|[2412.18693](http://arxiv.org/abs/2412.18693)|null|
|**2026-04-30**|**OpenAI o1 System Card**|OpenAI et.al.|[2412.16720](http://arxiv.org/abs/2412.16720)|null|
|**2025-08-11**|**POEX: Towards Policy Executable Jailbreak Attacks Against the LLM-based Robots**|Xuancun Lu et.al.|[2412.16633](http://arxiv.org/abs/2412.16633)|null|
|**2025-04-14**|**Look Before You Leap: Enhancing Attention and Vigilance Regarding Harmful Content with GuidelineLLM**|Shaoqing Zhang et.al.|[2412.10423](http://arxiv.org/abs/2412.10423)|null|
|**2026-01-07**|**AI red-teaming is a sociotechnical problem: on values, labor, and harms**|Tarleton Gillespie et.al.|[2412.09751](http://arxiv.org/abs/2412.09751)|null|
|**2025-03-17**|**TraSCE: Trajectory Steering for Concept Erasure**|Anubhav Jain et.al.|[2412.07658](http://arxiv.org/abs/2412.07658)|null|
|**2024-11-03**|**Poison Attacks and Adversarial Prompts Against an Informed University Virtual Assistant**|Ivan A. Fernandez et.al.|[2412.06788](http://arxiv.org/abs/2412.06788)|null|
|**2025-08-08**|**LeakAgent: RL-based Red-teaming Agent for LLM Privacy Leakage**|Yuzhou Nie et.al.|[2412.05734](http://arxiv.org/abs/2412.05734)|null|
|**2025-02-10**|**Embodied Red Teaming for Auditing Robotic Foundation Models**|Sathwik Karnik et.al.|[2411.18676](http://arxiv.org/abs/2411.18676)|null|
|**2024-11-26**|**Adaptive Deployment of Untrusted LLMs Reduces Distributed Threats**|Jiaxin Wen et.al.|[2411.17693](http://arxiv.org/abs/2411.17693)|null|
|**2026-05-11**|**Red-Teaming Text-to-Image Models via In-Context Experience Replay and Semantic-Preserving Prompt Rewriting**|Zhi-Yi Chin et.al.|[2411.16769](http://arxiv.org/abs/2411.16769)|null|
|**2025-11-06**|**GASP: Efficient Black-Box Generation of Adversarial Suffixes for Jailbreaking LLMs**|Advik Raj Basani et.al.|[2411.14133](http://arxiv.org/abs/2411.14133)|null|
|**2026-01-28**|**LLMStinger: Jailbreaking LLMs using RL fine-tuned LLMs**|Piyush Jha et.al.|[2411.08862](http://arxiv.org/abs/2411.08862)|null|
|**2024-11-03**|**AURA: Amplifying Understanding, Resilience, and Awareness for Responsible AI Content Work**|Alice Qian Zhang et.al.|[2411.01426](http://arxiv.org/abs/2411.01426)|null|
|**2025-09-25**|**IDEATOR: Jailbreaking and Benchmarking Large Vision-Language Models Using Themselves**|Ruofan Wang et.al.|[2411.00827](http://arxiv.org/abs/2411.00827)|null|
|**2024-11-26**|**Desert Camels and Oil Sheikhs: Arab-Centric Red Teaming of Frontier LLMs**|Muhammed Saeed et.al.|[2410.24049](http://arxiv.org/abs/2410.24049)|null|
|**2024-10-31**|**Audio Is the Achilles' Heel: Red Teaming Audio Large Multimodal Models**|Hao Yang et.al.|[2410.23861](http://arxiv.org/abs/2410.23861)|null|
|**2025-03-06**|**Stealthy Jailbreak Attacks on Large Language Models via Benign Data Mirroring**|Honglin Mu et.al.|[2410.21083](http://arxiv.org/abs/2410.21083)|null|
|**2025-06-15**|**An Auditing Test To Detect Behavioral Shift in Language Models**|Leo Richter et.al.|[2410.19406](http://arxiv.org/abs/2410.19406)|null|
|**2025-05-31**|**AdvAgent: Controllable Blackbox Red-teaming on Web Agents**|Chejian Xu et.al.|[2410.17401](http://arxiv.org/abs/2410.17401)|null|
|**2024-10-22**|**LLM-Assisted Red Teaming of Diffusion Models through "Failures Are Fated, But Can Be Faded"**|Som Sagar et.al.|[2410.16738](http://arxiv.org/abs/2410.16738)|null|
|**2024-11-16**|**Insights and Current Gaps in Open-Source LLM Vulnerability Scanners: A Comparative Analysis**|Jonathan Brokman et.al.|[2410.16527](http://arxiv.org/abs/2410.16527)|null|
|**2024-10-21**|**SMILES-Prompting: A Novel Approach to LLM Jailbreak Attacks in Chemical Synthesis**|Aidan Wong et.al.|[2410.15641](http://arxiv.org/abs/2410.15641)|null|
|**2024-10-15**|**A Formal Framework for Assessing and Mitigating Emergent Security Risks in Generative AI Models: Bridging Theory and Dynamic Risk Mitigation**|Aviral Srivastava et.al.|[2410.13897](http://arxiv.org/abs/2410.13897)|null|
|**2024-10-21**|**Refusal-Trained LLMs Are Easily Jailbroken As Browser Agents**|Priyanshu Kumar et.al.|[2410.13886](http://arxiv.org/abs/2410.13886)|null|
|**2024-10-18**|**VLFeedback: A Large-Scale AI Feedback Dataset for Large Vision-Language Models Alignment**|Lei Li et.al.|[2410.09421](http://arxiv.org/abs/2410.09421)|null|
|**2024-12-17**|**Recent advancements in LLM Red-Teaming: Techniques, Defenses, and Ethical Considerations**|Tarun Raheja et.al.|[2410.09097](http://arxiv.org/abs/2410.09097)|null|
|**2024-10-08**|**Moving Faster and Reducing Risk: Using LLMs in Release Deployment**|Rui Abreu et.al.|[2410.06351](http://arxiv.org/abs/2410.06351)|null|
|**2025-04-22**|**AutoDAN-Turbo: A Lifelong Agent for Strategy Self-Exploration to Jailbreak LLMs**|Xiaogeng Liu et.al.|[2410.05295](http://arxiv.org/abs/2410.05295)|null|
|**2024-10-01**|**PyRIT: A Framework for Security Risk Identification and Red Teaming in Generative AI System**|Gary D. Lopez Munoz et.al.|[2410.02828](http://arxiv.org/abs/2410.02828)|null|
|**2025-10-03**|**SteerDiff: Steering towards Safe Text-to-Image Diffusion Models**|Hongxiang Zhang et.al.|[2410.02710](http://arxiv.org/abs/2410.02710)|null|
|**2025-06-03**|**CulturalBench: A Robust, Diverse, and Challenging Cultural Benchmark by Human-AI CulturalTeaming**|Yu Ying Chiu et.al.|[2410.02677](http://arxiv.org/abs/2410.02677)|null|
|**2024-10-02**|**Automated Red Teaming with GOAT: the Generative Offensive Agent Tester**|Maya Pavlova et.al.|[2410.01606](http://arxiv.org/abs/2410.01606)|null|
|**2024-09-28**|**Overriding Safety protections of Open-source Models**|Sachin Kumar et.al.|[2409.19476](http://arxiv.org/abs/2409.19476)|null|
|**2025-06-07**|**RED QUEEN: Safeguarding Large Language Models against Concealed Multi-Turn Jailbreaking**|Yifan Jiang et.al.|[2409.17458](http://arxiv.org/abs/2409.17458)|null|
|**2024-09-25**|**Holistic Automated Red Teaming for Large Language Models through Top-Down Test Case Generation and Multi-turn Interaction**|Jinchuan Zhang et.al.|[2409.16783](http://arxiv.org/abs/2409.16783)|null|
|**2024-09-23**|**Attack Atlas: A Practitioner's Perspective on Challenges and Pitfalls in Red Teaming GenAI**|Ambrish Rawat et.al.|[2409.15398](http://arxiv.org/abs/2409.15398)|null|
|**2024-09-18**|**Multitask Mayhem: Unveiling and Mitigating Safety Gaps in LLMs Fine-tuning**|Essa Jan et.al.|[2409.15361](http://arxiv.org/abs/2409.15361)|null|
|**2024-11-05**|**Jailbreaking Large Language Models with Symbolic Mathematics**|Emet Bethany et.al.|[2409.11445](http://arxiv.org/abs/2409.11445)|null|
|**2024-09-17**|**Hackphyr: A Local Fine-Tuned LLM Agent for Network Security Environments**|Maria Rigaki et.al.|[2409.11276](http://arxiv.org/abs/2409.11276)|null|
|**2024-08-30**|**Effective Monitoring of Online Decision-Making Algorithms in Digital Intervention Implementation**|Anna L. Trella et.al.|[2409.10526](http://arxiv.org/abs/2409.10526)|null|
|**2024-09-14**|**What Is Wrong with My Model? Identifying Systematic Problems with Semantic Data Slicing**|Chenyang Yang et.al.|[2409.09261](http://arxiv.org/abs/2409.09261)|null|
|**2024-09-27**|**Multi-Robot Coordination Induced in an Adversarial Graph-Traversal Game**|James Berneburg et.al.|[2409.08222](http://arxiv.org/abs/2409.08222)|null|
|**2025-11-25**|**Securing Large Language Models: Addressing Bias, Misinformation, and Prompt Attacks**|Benji Peng et.al.|[2409.08087](http://arxiv.org/abs/2409.08087)|null|
|**2026-05-07**|**Games for AI Control: Models of Safety Evaluations of AI Deployment Protocols**|Charlie Griffin et.al.|[2409.07985](http://arxiv.org/abs/2409.07985)|null|
|**2024-09-07**|**Exploring Straightforward Conversational Red-Teaming**|George Kour et.al.|[2409.04822](http://arxiv.org/abs/2409.04822)|null|
|**2024-11-29**|**Conversational Complexity for Assessing Risk in Large Language Models**|John Burden et.al.|[2409.01247](http://arxiv.org/abs/2409.01247)|null|
|**2024-08-31**|**Testing and Evaluation of Large Language Models: Correctness, Non-Toxicity, and Fairness**|Wenxuan Wang et.al.|[2409.00551](http://arxiv.org/abs/2409.00551)|null|
|**2025-03-14**|**PrivacyLens: Evaluating Privacy Norm Awareness of Language Models in Action**|Yijia Shao et.al.|[2409.00138](http://arxiv.org/abs/2409.00138)|null|
|**2024-08-28**|**Red Team Redemption: A Structured Comparison of Open-Source Tools for Adversary Emulation**|Max Landauer et.al.|[2408.15645](http://arxiv.org/abs/2408.15645)|null|
|**2024-09-05**|**Legilimens: Practical and Unified Content Moderation for Large Language Model Services**|Jialin Wu et.al.|[2408.15488](http://arxiv.org/abs/2408.15488)|null|
|**2024-09-04**|**LLM Defenses Are Not Robust to Multi-Turn Human Jailbreaks Yet**|Nathaniel Li et.al.|[2408.15221](http://arxiv.org/abs/2408.15221)|null|
|**2024-10-05**|**Advancing Adversarial Suffix Transfer Learning on Aligned Large Language Models**|Hongfu Liu et.al.|[2408.14866](http://arxiv.org/abs/2408.14866)|null|
|**2025-02-16**|**Atoxia: Red-teaming Large Language Models with Target Toxic Answers**|Yuhao Du et.al.|[2408.14853](http://arxiv.org/abs/2408.14853)|null|
|**2024-08-14**|**SAGE-RT: Synthetic Alignment data Generation for Safety Evaluation and Red Teaming**|Anurakt Kumar et.al.|[2408.11851](http://arxiv.org/abs/2408.11851)|null|
|**2025-02-06**|**DiffZOO: A Purely Query-Based Black-Box Attack for Red-teaming Text-to-Image Generative Model via Zeroth Order Optimization**|Pucheng Dang et.al.|[2408.11071](http://arxiv.org/abs/2408.11071)|null|
|**2024-08-20**|**Ferret: Faster and Effective Automated Red Teaming with Reward-Based Scoring Technique**|Tej Deep Pala et.al.|[2408.10701](http://arxiv.org/abs/2408.10701)|null|
|**2024-08-20**|**Towards Robust Knowledge Unlearning: An Adversarial Framework for Assessing and Improving Unlearning Robustness in Large Language Models**|Hongbang Yuan et.al.|[2408.10682](http://arxiv.org/abs/2408.10682)|null|
|**2024-08-11**|**Kov: Transferable and Naturalistic Black-Box LLM Attacks using Markov Decision Processes and Tree Search**|Robert J. Moss et.al.|[2408.08899](http://arxiv.org/abs/2408.08899)|null|
|**2025-03-25**|**h4rm3l: A language for Composable Jailbreak Attack Synthesis**|Moussa Koulako Bala Doumbouya et.al.|[2408.04811](http://arxiv.org/abs/2408.04811)|null|
|**2024-08-08**|**Multi-Turn Context Jailbreak Attack on Large Language Models From First Principles**|Xiongtao Sun et.al.|[2408.04686](http://arxiv.org/abs/2408.04686)|null|
|**2025-07-17**|**Scaling Trends for Data Poisoning in LLMs**|Dillon Bowen et.al.|[2408.02946](http://arxiv.org/abs/2408.02946)|null|
|**2024-12-23**|**SEAS: Self-Evolving Adversarial Safety Optimization for Large Language Models**|Muxi Diao et.al.|[2408.02632](http://arxiv.org/abs/2408.02632)|null|
|**2024-08-01**|**WHITE PAPER: A Brief Exploration of Data Exfiltration using GCG Suffixes**|Victor Valbuena et.al.|[2408.00925](http://arxiv.org/abs/2408.00925)|null|
|**2025-02-10**|**Tamper-Resistant Safeguards for Open-Weight LLMs**|Rishub Tamirisa et.al.|[2408.00761](http://arxiv.org/abs/2408.00761)|null|
|**2025-01-16**|**Direct Unlearning Optimization for Robust and Safe Text-to-Image Models**|Yong-Hyun Park et.al.|[2407.21035](http://arxiv.org/abs/2407.21035)|null|
|**2024-07-27**|**A Resource-Efficient Decentralized Sequential Planner for Spatiotemporal Wildfire Mitigation**|Josy John et.al.|[2407.19163](http://arxiv.org/abs/2407.19163)|null|
|**2024-08-23**|**Can Large Language Models Automatically Jailbreak GPT-4V?**|Yuanwei Wu et.al.|[2407.16686](http://arxiv.org/abs/2407.16686)|null|
|**2024-07-23**|**RedAgent: Red Teaming Large Language Models with Context-aware Autonomous Language Agent**|Huiyu Xu et.al.|[2407.16667](http://arxiv.org/abs/2407.16667)|null|
|**2024-07-23**|**PrimeGuard: Safe and Helpful LLMs through Tuning-Free Routing**|Blazej Manczak et.al.|[2407.16318](http://arxiv.org/abs/2407.16318)|null|
|**2024-07-26**|**Breaking the Global North Stereotype: A Global South-centric Benchmark Dataset for Auditing and Mitigating Biases in Facial Recognition Systems**|Siddharth D Jaiswal et.al.|[2407.15810](http://arxiv.org/abs/2407.15810)|null|
|**2025-07-29**|**Latent Adversarial Training Improves Robustness to Persistent Harmful Behaviors in LLMs**|Abhay Sheshadri et.al.|[2407.15549](http://arxiv.org/abs/2407.15549)|null|
|**2024-12-16**|**Failures to Find Transferable Image Jailbreaks Between Vision-Language Models**|Rylan Schaeffer et.al.|[2407.15211](http://arxiv.org/abs/2407.15211)|null|
|**2024-07-21**|**Arondight: Red Teaming Large Vision Language Models with Auto-generated Multi-modal Jailbreak Prompts**|Yi Liu et.al.|[2407.15050](http://arxiv.org/abs/2407.15050)|null|
|**2025-07-10**|**Operationalizing a Threat Model for Red-Teaming Large Language Models (LLMs)**|Apurv Verma et.al.|[2407.14937](http://arxiv.org/abs/2407.14937)|null|
|**2024-08-23**|**Phi-3 Safety Post-Training: Aligning Language Models with a "Break-Fix" Cycle**|Emman Haider et.al.|[2407.13833](http://arxiv.org/abs/2407.13833)|null|
|**2024-07-17**|**AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases**|Zhaorun Chen et.al.|[2407.12784](http://arxiv.org/abs/2407.12784)|null|
|**2024-10-28**|**Reliable and Efficient Concept Erasure of Text-to-Image Diffusion Models**|Chao Gong et.al.|[2407.12383](http://arxiv.org/abs/2407.12383)|null|
|**2025-09-22**|**ASTPrompter: Preference-Aligned Automated Language Model Red-Teaming to Generate Low-Perplexity Unsafe Prompts**|Amelia F. Hardy et.al.|[2407.09447](http://arxiv.org/abs/2407.09447)|null|
|**2024-09-11**|**The Human Factor in AI Red Teaming: Perspectives from Social and Collaborative Computing**|Alice Qian Zhang et.al.|[2407.07786](http://arxiv.org/abs/2407.07786)|null|
|**2024-07-06**|**Safe Generative Chats in a WhatsApp Intelligent Tutoring System**|Zachary Levonian et.al.|[2407.04915](http://arxiv.org/abs/2407.04915)|null|
|**2024-12-21**|**Automated Progressive Red Teaming**|Bojian Jiang et.al.|[2407.03876](http://arxiv.org/abs/2407.03876)|null|
|**2025-03-02**|**SeqAR: Jailbreak LLMs with Sequential Auto-Generated Characters**|Yan Yang et.al.|[2407.01902](http://arxiv.org/abs/2407.01902)|null|
|**2024-07-01**|**Purple-teaming LLMs with Adversarial Defender Training**|Jingyan Zhou et.al.|[2407.01850](http://arxiv.org/abs/2407.01850)|null|
|**2024-07-11**|**Virtual Context: Enhancing Jailbreak Attacks with Special Token Injection**|Yuqi Zhou et.al.|[2406.19845](http://arxiv.org/abs/2406.19845)|null|
|**2026-05-14**|**Rethinking and Red-Teaming Protective Perturbation in Personalized Diffusion Models**|Yixin Liu et.al.|[2406.18944](http://arxiv.org/abs/2406.18944)|null|
|**2024-07-08**|**The Multilingual Alignment Prism: Aligning Global and Local Preferences to Reduce Harm**|Aakanksha et.al.|[2406.18682](http://arxiv.org/abs/2406.18682)|null|
|**2024-06-26**|**WildTeaming at Scale: From In-the-Wild Jailbreaks to (Adversarially) Safer Language Models**|Liwei Jiang et.al.|[2406.18510](http://arxiv.org/abs/2406.18510)|null|
|**2024-06-25**|**CoSafe: Evaluating Large Language Model Safety in Multi-Turn Dialogue Coreference**|Erxin Yu et.al.|[2406.17626](http://arxiv.org/abs/2406.17626)|null|
|**2024-06-25**|**Leveraging Reinforcement Learning in Red Teaming for Advanced Ransomware Attack Simulations**|Cheng Wang et.al.|[2406.17576](http://arxiv.org/abs/2406.17576)|null|
|**2024-06-21**|**Steering Without Side Effects: Improving Post-Deployment Control of Language Models**|Asa Cooper Stickland et.al.|[2406.15518](http://arxiv.org/abs/2406.15518)|null|
|**2025-06-11**|**Code-Switching Red-Teaming: LLM Evaluation for Safety and Multilingual Understanding**|Haneul Yoo et.al.|[2406.15481](http://arxiv.org/abs/2406.15481)|null|
|**2024-07-01**|**Adversaries Can Misuse Combinations of Safe Models**|Erik Jones et.al.|[2406.14595](http://arxiv.org/abs/2406.14595)|null|
|**2025-04-19**|**Jailbreaking as a Reward Misspecification Problem**|Zhihui Xie et.al.|[2406.14393](http://arxiv.org/abs/2406.14393)|null|
|**2025-10-23**|**Towards Understanding Safety Alignment: A Mechanistic Perspective from Safety Neurons**|Jianhui Chen et.al.|[2406.14144](http://arxiv.org/abs/2406.14144)|null|
|**2024-06-17**|**Dialogue Action Tokens: Steering Language Models in Goal-Directed Dialogue with a Multi-Turn Planner**|Kenneth Li et.al.|[2406.11978](http://arxiv.org/abs/2406.11978)|null|
|**2024-10-23**|**STAR: SocioTechnical Approach to Red Teaming Language Models**|Laura Weidinger et.al.|[2406.11757](http://arxiv.org/abs/2406.11757)|null|
|**2025-02-03**|**"Not Aligned" is Not "Malicious": Being Careful about Hallucinations of Large Language Models' Jailbreak**|Lingrui Mei et.al.|[2406.11668](http://arxiv.org/abs/2406.11668)|null|
|**2024-06-17**|**Ruby Teaming: Improving Quality Diversity Search with Memory for Automated Red Teaming**|Vernon Toh Yan Han et.al.|[2406.11654](http://arxiv.org/abs/2406.11654)|null|
|**2024-06-16**|**garak: A Framework for Security Probing Large Language Models**|Leon Derczynski et.al.|[2406.11036](http://arxiv.org/abs/2406.11036)|null|
|**2025-02-25**|**Towards Effective Evaluations and Comparisons for LLM Unlearning Methods**|Qizhou Wang et.al.|[2406.09179](http://arxiv.org/abs/2406.09179)|null|
|**2024-06-13**|**MLLMGuard: A Multi-dimensional Safety Evaluation Suite for Multimodal Large Language Models**|Tianle Gu et.al.|[2406.07594](http://arxiv.org/abs/2406.07594)|null|
|**2024-07-01**|**Jailbreak Vision Language Models via Bi-Modal Adversarial Prompt**|Zonghao Ying et.al.|[2406.04031](http://arxiv.org/abs/2406.04031)|null|
|**2025-02-01**|**Unelicitable Backdoors in Language Models via Cryptographic Transformer Circuits**|Andis Draguns et.al.|[2406.02619](http://arxiv.org/abs/2406.02619)|null|
|**2024-06-05**|**Improved Techniques for Optimization-Based Jailbreaking on Large Language Models**|Xiaojun Jia et.al.|[2405.21018](http://arxiv.org/abs/2405.21018)|null|
|**2024-05-30**|**Jailbreaking Large Language Models Against Moderation Guardrails via Cipher Characters**|Haibo Jin et.al.|[2405.20413](http://arxiv.org/abs/2405.20413)|null|
|**2024-10-11**|**ART: Automatic Red-teaming for Text-to-Image Models to Protect Benign Users**|Guanlin Li et.al.|[2405.19360](http://arxiv.org/abs/2405.19360)|null|
|**2024-12-20**|**DiveR-CT: Diversity-enhanced Red Teaming Large Language Model Assistants with Relaxing Constraints**|Andrew Zhao et.al.|[2405.19026](http://arxiv.org/abs/2405.19026)|null|
|**2025-02-28**|**Learning diverse attacks on large language models for robust red-teaming and safety tuning**|Seanie Lee et.al.|[2405.18540](http://arxiv.org/abs/2405.18540)|null|
|**2024-05-22**|**Safety Alignment for Vision Language Models**|Zhendong Liu et.al.|[2405.13581](http://arxiv.org/abs/2405.13581)|null|
|**2024-06-17**|**Tiny Refinements Elicit Resilience: Toward Efficient Prefix-Model Against LLM Red-Teaming**|Jiaxu Liu et.al.|[2405.12604](http://arxiv.org/abs/2405.12604)|null|
|**2024-05-15**|**Benchmark Early and Red Team Often: A Framework for Assessing and Managing Dual-Use Hazards of AI Foundation Models**|Anthony M. Barrett et.al.|[2405.10986](http://arxiv.org/abs/2405.10986)|null|
|**2024-10-05**|**Red Teaming Language Models for Processing Contradictory Dialogues**|Xiaofei Wen et.al.|[2405.10128](http://arxiv.org/abs/2405.10128)|null|
|**2024-05-18**|**Driving down Poisson error can offset classification error in clinical tasks**|Charles B. Delahunt et.al.|[2405.06065](http://arxiv.org/abs/2405.06065)|null|
|**2025-05-21**|**Red-Teaming for Inducing Societal Bias in Large Language Models**|Chu Fei Luo et.al.|[2405.04756](http://arxiv.org/abs/2405.04756)|null|
|**2024-05-07**|**Can LLMs Deeply Detect Complex Malicious Queries? A Framework for Jailbreaking via Obfuscating Intent**|Shang Shang et.al.|[2405.03654](http://arxiv.org/abs/2405.03654)|null|
|**2024-05-03**|**Aloe: A Family of Fine-tuned Open Healthcare LLMs**|Ashwin Kumar Gururajan et.al.|[2405.01886](http://arxiv.org/abs/2405.01886)|null|
|**2024-04-26**|**Probabilistic Inference in Language Models via Twisted Sequential Monte Carlo**|Stephen Zhao et.al.|[2404.17546](http://arxiv.org/abs/2404.17546)|null|
|**2025-06-02**|**AdvPrompter: Fast Adaptive Adversarial Prompting for LLMs**|Anselm Paulus et.al.|[2404.16873](http://arxiv.org/abs/2404.16873)|null|
|**2024-04-23**|**Bias patterns in the application of LLMs for clinical decision support: A comprehensive study**|Raphael Poulain et.al.|[2404.15149](http://arxiv.org/abs/2404.15149)|null|
|**2024-04-23**|**A Mechanism-Based Approach to Mitigating Harms from Persuasive Generative AI**|Seliem El-Sayed et.al.|[2404.15058](http://arxiv.org/abs/2404.15058)|null|
|**2024-06-24**|**ALERT: A Comprehensive Benchmark for Assessing Large Language Models' Safety through Red Teaming**|Simone Tedeschi et.al.|[2404.08676](http://arxiv.org/abs/2404.08676)|null|
|**2024-04-10**|**CulturalTeaming: AI-Assisted Interactive Red-Teaming for Challenging LLMs' (Lack of) Multicultural Knowledge**|Yu Ying Chiu et.al.|[2404.06664](http://arxiv.org/abs/2404.06664)|null|
|**2024-07-03**|**Eraser: Jailbreaking Defense in Large Language Models via Unlearning Harmful Knowledge**|Weikai Lu et.al.|[2404.05880](http://arxiv.org/abs/2404.05880)|null|
|**2024-12-15**|**Red Teaming GPT-4V: Are GPT-4V Safe Against Uni/Multi-Modal Jailbreak Attacks?**|Shuo Chen et.al.|[2404.03411](http://arxiv.org/abs/2404.03411)|null|
|**2024-04-02**|**Red-Teaming Segment Anything Model**|Krzysztof Jankowski et.al.|[2404.02067](http://arxiv.org/abs/2404.02067)|null|
|**2024-11-26**|**Against The Achilles' Heel: A Survey on Red Teaming for Generative Models**|Lizhi Lin et.al.|[2404.00629](http://arxiv.org/abs/2404.00629)|null|
|**2024-12-27**|**Aurora-M: Open Source Continual Pre-training for Multilingual Language and Code**|Taishi Nakamura et.al.|[2404.00399](http://arxiv.org/abs/2404.00399)|null|
|**2024-03-27**|**IterAlign: Iterative Constitutional Alignment of Large Language Models**|Xiusi Chen et.al.|[2403.18341](http://arxiv.org/abs/2403.18341)|null|
|**2024-03-22**|**Risk and Response in Large Language Models: Evaluating Key Threat Categories**|Bahareh Harandizadeh et.al.|[2403.14988](http://arxiv.org/abs/2403.14988)|null|
|**2024-05-14**|**Adversarial Nibbler: An Open Red-Teaming Method for Identifying Diverse Harms in Text-to-Image Generation**|Jessica Quaye et.al.|[2403.12075](http://arxiv.org/abs/2403.12075)|null|
|**2024-09-30**|**Distract Large Language Models for Automatic Jailbreak Attack**|Zeguan Xiao et.al.|[2403.08424](http://arxiv.org/abs/2403.08424)|null|
|**2024-03-14**|**HRLAIF: Improvements in Helpfulness and Harmlessness in Open-domain Reinforcement Learning From AI Feedback**|Ang Li et.al.|[2403.08309](http://arxiv.org/abs/2403.08309)|null|
|**2024-03-14**|**Red Teaming Models for Hyperspectral Image Analysis Using Explainable AI**|Vladimir Zaigrajew et.al.|[2403.08017](http://arxiv.org/abs/2403.08017)|null|
|**2025-07-29**|**Defending Against Unforeseen Failure Modes with Latent Adversarial Training**|Stephen Casper et.al.|[2403.05030](http://arxiv.org/abs/2403.05030)|null|
|**2024-03-07**|**A Safe Harbor for AI Evaluation and Red Teaming**|Shayne Longpre et.al.|[2403.04893](http://arxiv.org/abs/2403.04893)|null|
|**2024-10-04**|**Aligners: Decoupling LLMs and Alignment**|Lilian Ngweta et.al.|[2403.04224](http://arxiv.org/abs/2403.04224)|null|
|**2024-03-02**|**AutoAttacker: A Large Language Model Guided System to Implement Automatic Cyber-attacks**|Jiacen Xu et.al.|[2403.01038](http://arxiv.org/abs/2403.01038)|null|
|**2024-02-28**|**TroubleLLM: Align to Red Team Expert**|Zhuoer Xu et.al.|[2403.00829](http://arxiv.org/abs/2403.00829)|null|
|**2024-02-29**|**Curiosity-driven Red-teaming for Large Language Models**|Zhang-Wei Hong et.al.|[2402.19464](http://arxiv.org/abs/2402.19464)|null|
|**2024-02-26**|**AttackGNN: Red-Teaming GNNs in Hardware Security Using Reinforcement Learning**|Vasudev Gohil et.al.|[2402.13946](http://arxiv.org/abs/2402.13946)|null|
|**2024-06-03**|**Agent Smith: A Single Image Can Jailbreak One Million Multimodal LLM Agents Exponentially Fast**|Xiangming Gu et.al.|[2402.08567](http://arxiv.org/abs/2402.08567)|null|
|**2024-02-27**|**HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal**|Mantas Mazeika et.al.|[2402.04249](http://arxiv.org/abs/2402.04249)|null|
|**2024-02-01**|**Investigating Bias Representations in Llama 2 Chat via Activation Steering**|Dawn Lu et.al.|[2402.00402](http://arxiv.org/abs/2402.00402)|null|
|**2024-01-30**|**Gradient-Based Language Model Red Teaming**|Nevan Wichers et.al.|[2401.16656](http://arxiv.org/abs/2401.16656)|null|
|**2024-01-29**|**Towards Red Teaming in Multimodal and Multilingual Translation**|Christophe Ropers et.al.|[2401.16247](http://arxiv.org/abs/2401.16247)|null|
|**2024-08-27**|**Red-Teaming for Generative AI: Silver Bullet or Security Theater?**|Michael Feffer et.al.|[2401.15897](http://arxiv.org/abs/2401.15897)|null|
|**2024-01-23**|**Red Teaming Visual Language Models**|Mukai Li et.al.|[2401.12915](http://arxiv.org/abs/2401.12915)|null|
|**2024-01-24**|**Digital cloning of online social networks for language-sensitive agent-based modeling of misinformation spread**|Prateek Puri et.al.|[2401.12509](http://arxiv.org/abs/2401.12509)|null|
|**2024-05-16**|**Sowing the Wind, Reaping the Whirlwind: The Impact of Editing Language Models**|Rima Hazra et.al.|[2401.10647](http://arxiv.org/abs/2401.10647)|null|
|**2024-01-11**|**Combating Adversarial Attacks with Multi-Agent Debate**|Steffi Chern et.al.|[2401.05998](http://arxiv.org/abs/2401.05998)|null|
|**2023-12-30**|**Red Teaming for Large Language Models At Scale: Tackling Hallucinations on Mathematics Tasks**|Aleksander Buszydlik et.al.|[2401.00290](http://arxiv.org/abs/2401.00290)|null|
|**2023-12-28**|**Scalable and automated Evaluation of Blue Team cyber posture in Cyber Ranges**|Federica Bianchi et.al.|[2312.17221](http://arxiv.org/abs/2312.17221)|null|
|**2024-08-04**|**Exploiting Novel GPT-4 APIs**|Kellin Pelrine et.al.|[2312.14302](http://arxiv.org/abs/2312.14302)|null|
|**2023-12-08**|**A Red Teaming Framework for Securing AI in Maritime Autonomous Systems**|Mathew J. Walter et.al.|[2312.11500](http://arxiv.org/abs/2312.11500)|null|
|**2023-12-04**|**Generative AI in Writing Research Papers: A New Type of Algorithmic Bias and Uncertainty in Scholarly Work**|Rishab Jain et.al.|[2312.10057](http://arxiv.org/abs/2312.10057)|null|
|**2023-12-14**|**OSTINATO: Cross-host Attack Correlation Through Attack Activity Similarity Detection**|Sutanu Kumar Ghosh et.al.|[2312.09321](http://arxiv.org/abs/2312.09321)|null|
|**2023-12-13**|**Causality Analysis for Evaluating the Security of Large Language Models**|Wei Zhao et.al.|[2312.07876](http://arxiv.org/abs/2312.07876)|null|
|**2024-07-23**|**AI Control: Improving Safety Despite Intentional Subversion**|Ryan Greenblatt et.al.|[2312.06942](http://arxiv.org/abs/2312.06942)|null|
|**2024-05-30**|**Privacy Issues in Large Language Models: A Survey**|Seth Neel et.al.|[2312.06717](http://arxiv.org/abs/2312.06717)|null|
|**2023-12-11**|**Control Risk for Potential Misuse of Artificial Intelligence in Science**|Jiyan He et.al.|[2312.06632](http://arxiv.org/abs/2312.06632)|null|
|**2023-12-08**|**Seamless: Multilingual Expressive and Streaming Speech Translation**|Seamless Communication et.al.|[2312.05187](http://arxiv.org/abs/2312.05187)|null|
|**2023-12-12**|**DeceptPrompt: Exploiting LLM-driven Code Generation via Adversarial Natural Language Instructions**|Fangzhou Wu et.al.|[2312.04730](http://arxiv.org/abs/2312.04730)|null|
|**2023-12-07**|**Stochastic modelling of football matches**|Luiz Fernando G. N. Maia et.al.|[2312.04338](http://arxiv.org/abs/2312.04338)|null|
|**2024-06-09**|**Stealthy and Persistent Unalignment on Large Language Models via Backdoor Injections**|Yuanpu Cao et.al.|[2312.00027](http://arxiv.org/abs/2312.00027)|null|
|**2023-11-27**|**InfoPattern: Unveiling Information Propagation Patterns in Social Media**|Chi Han et.al.|[2311.15642](http://arxiv.org/abs/2311.15642)|null|
|**2023-11-15**|**Towards Publicly Accountable Frontier LLMs: Building an External Scrutiny Ecosystem under the ASPIRE Framework**|Markus Anderljung et.al.|[2311.14711](http://arxiv.org/abs/2311.14711)|null|
|**2024-03-24**|**Unmasking and Improving Data Credibility: A Study with Datasets for Training Harmless Language Models**|Zhaowei Zhu et.al.|[2311.11202](http://arxiv.org/abs/2311.11202)|null|
|**2024-06-19**|**RLHFPoison: Reward Poisoning Attack for Reinforcement Learning with Human Feedback in Large Language Models**|Jiongxiao Wang et.al.|[2311.09641](http://arxiv.org/abs/2311.09641)|null|
|**2023-11-16**|**JAB: Joint Adversarial Prompting and Belief Augmentation**|Ninareh Mehrabi et.al.|[2311.09473](http://arxiv.org/abs/2311.09473)|null|
|**2024-08-15**|**Trojan Activation Attack: Red-Teaming Large Language Models using Activation Steering for Safety-Alignment**|Haoran Wang et.al.|[2311.09433](http://arxiv.org/abs/2311.09433)|null|
|**2024-01-20**|**Jailbreaking GPT-4V via Self-Adversarial Attacks with System Prompts**|Yuanwei Wu et.al.|[2311.09127](http://arxiv.org/abs/2311.09127)|null|
|**2023-11-29**|**AART: AI-Assisted Red-Teaming with Diverse Data Generation for New LLM-powered Applications**|Bhaktipriya Radharapu et.al.|[2311.08592](http://arxiv.org/abs/2311.08592)|null|
|**2023-11-13**|**MART: Improving LLM Safety with Multi-round Automatic Red-Teaming**|Suyu Ge et.al.|[2311.07689](http://arxiv.org/abs/2311.07689)|null|
|**2024-12-10**|**Summon a Demon and Bind it: A Grounded Theory of LLM Red Teaming**|Nanna Inie et.al.|[2311.06237](http://arxiv.org/abs/2311.06237)|null|
|**2023-11-06**|**Euclid's Near-Infrared Spectrometer and Photometer ready for flight -- review of final performance**|E. Medinaceli et.al.|[2311.03202](http://arxiv.org/abs/2311.03202)|null|
|**2024-05-22**|**LoRA Fine-tuning Efficiently Undoes Safety Training in Llama 2-Chat 70B**|Simon Lermen et.al.|[2310.20624](http://arxiv.org/abs/2310.20624)|null|
|**2023-12-14**|**AutoDAN: Interpretable Gradient-Based Adversarial Attacks on Large Language Models**|Sicheng Zhu et.al.|[2310.15140](http://arxiv.org/abs/2310.15140)|null|
|**2023-11-13**|**Language Model Unalignment: Parametric Red-Teaming to Expose Hidden Harms and Biases**|Rishabh Bhardwaj et.al.|[2310.14303](http://arxiv.org/abs/2310.14303)|null|
|**2023-10-20**|**Adaptive Experimental Design for Intrusion Data Collection**|Kate Highnam et.al.|[2310.13224](http://arxiv.org/abs/2310.13224)|null|
|**2023-10-19**|**Attack Prompt Generation for Red Teaming and Defending Large Language Models**|Boyi Deng et.al.|[2310.12505](http://arxiv.org/abs/2310.12505)|null|
|**2023-10-17**|**Learning from Red Teaming: Gender Bias Provocation and Mitigation in Large Language Models**|Hsuan Su et.al.|[2310.11079](http://arxiv.org/abs/2310.11079)|null|
|**2024-02-16**|**Large Language Model Unlearning**|Yuanshun Yao et.al.|[2310.10683](http://arxiv.org/abs/2310.10683)|null|
|**2024-06-07**|**Ring-A-Bell! How Reliable are Concept Removal Methods for Diffusion Models?**|Yu-Lin Tsai et.al.|[2310.10012](http://arxiv.org/abs/2310.10012)|null|
|**2023-11-11**|**ASSERT: Automated Safety Scenario Red Teaming for Evaluating the Robustness of Large Language Models**|Alex Mei et.al.|[2310.09624](http://arxiv.org/abs/2310.09624)|null|
|**2023-10-13**|**Using cGANs for Anomaly Detection: Identifying Astronomical Anomalies in JWST NIRcam Imaging**|Ruby Pearce-Casey et.al.|[2310.09073](http://arxiv.org/abs/2310.09073)|null|
|**2023-10-10**|**Catastrophic Jailbreak of Open-source LLMs via Exploiting Generation**|Yangsibo Huang et.al.|[2310.06987](http://arxiv.org/abs/2310.06987)|null|
|**2023-09-17**|**Red Teaming Generative AI/NLP, the BB84 quantum cryptography protocol and the NIST-approved Quantum-Resistant Cryptographic Algorithms**|Petar Radanliev et.al.|[2310.04425](http://arxiv.org/abs/2310.04425)|null|
|**2023-10-05**|**Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!**|Xiangyu Qi et.al.|[2310.03693](http://arxiv.org/abs/2310.03693)|null|
|**2024-01-27**|**Low-Resource Languages Jailbreak GPT-4**|Zheng-Xin Yong et.al.|[2310.02446](http://arxiv.org/abs/2310.02446)|null|
|**2023-10-03**|**Can Language Models be Instructed to Protect Personal Information?**|Yang Chen et.al.|[2310.02224](http://arxiv.org/abs/2310.02224)|null|
|**2023-10-02**|**No Offense Taken: Eliciting Offensiveness from Language Models**|Anugya Srivastava et.al.|[2310.00892](http://arxiv.org/abs/2310.00892)|null|
|**2024-07-28**|**Evolving Diverse Red-team Language Models in Multi-round Multi-agent Games**|Chengdong Ma et.al.|[2310.00322](http://arxiv.org/abs/2310.00322)|null|
|**2024-06-27**|**GPTFUZZER: Red Teaming Large Language Models with Auto-Generated Jailbreak Prompts**|Jiahao Yu et.al.|[2309.10253](http://arxiv.org/abs/2309.10253)|null|
|**2026-01-14**|**Prompting4Debugging: Red-Teaming Text-to-Image Diffusion Models by Finding Problematic Prompts**|Zhi-Yi Chin et.al.|[2309.06135](http://arxiv.org/abs/2309.06135)|null|
|**2023-08-28**|**The Promise and Peril of Artificial Intelligence -- Violet Teaming Offers a Balanced Path Forward**|Alexander J. Titus et.al.|[2308.14253](http://arxiv.org/abs/2308.14253)|null|
|**2023-08-30**|**Red-Teaming Large Language Models using Chain of Utterances for Safety-Alignment**|Rishabh Bhardwaj et.al.|[2308.09662](http://arxiv.org/abs/2308.09662)|null|
|**2024-03-26**|**GPT-4 Is Too Smart To Be Safe: Stealthy Chat with LLMs via Cipher**|Youliang Yuan et.al.|[2308.06463](http://arxiv.org/abs/2308.06463)|null|
|**2023-08-16**|**Where's the Liability in Harmful AI Speech?**|Peter Henderson et.al.|[2308.04635](http://arxiv.org/abs/2308.04635)|null|
|**2024-11-07**|**FLIRT: Feedback Loop In-context Red Teaming**|Ninareh Mehrabi et.al.|[2308.04265](http://arxiv.org/abs/2308.04265)|null|
|**2024-04-01**|**XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models**|Paul Röttger et.al.|[2308.01263](http://arxiv.org/abs/2308.01263)|null|
|**2023-08-03**|**Confidence-Building Measures for Artificial Intelligence: Workshop Proceedings**|Sarah Shoker et.al.|[2308.00862](http://arxiv.org/abs/2308.00862)|null|
|**2023-07-05**|**Jailbroken: How Does LLM Safety Training Fail?**|Alexander Wei et.al.|[2307.02483](http://arxiv.org/abs/2307.02483)|null|
|**2023-10-11**|**Explore, Establish, Exploit: Red Teaming Language Models from Scratch**|Stephen Casper et.al.|[2306.09442](http://arxiv.org/abs/2306.09442)|null|
|**2023-05-30**|**Seeing Seeds Beyond Weeds: Green Teaming Generative AI for Beneficial Uses**|Logan Stapleton et.al.|[2306.03097](http://arxiv.org/abs/2306.03097)|null|
|**2023-10-19**|**Red Teaming Language Model Detectors with Language Models**|Zhouxing Shi et.al.|[2305.19713](http://arxiv.org/abs/2305.19713)|null|
|**2023-05-27**|**Query-Efficient Black-Box Red Teaming via Bayesian Optimization**|Deokjae Lee et.al.|[2305.17444](http://arxiv.org/abs/2305.17444)|null|
|**2023-05-11**|**Towards best practices in AGI safety and governance: A survey of expert opinion**|Jonas Schuett et.al.|[2305.07153](http://arxiv.org/abs/2305.07153)|null|
|**2023-04-21**|**Power to the Data Defenders: Human-Centered Disclosure Risk Calibration of Open Data**|Kaustav Bhattacharjee et.al.|[2304.11278](http://arxiv.org/abs/2304.11278)|null|
|**2023-07-27**|**Clustered Federated Learning Architecture for Network Anomaly Detection in Large Scale Heterogeneous IoT Networks**|Xabier Sáez-de-Cámara et.al.|[2303.15986](http://arxiv.org/abs/2303.15986)|null|
|**2023-03-09**|**Personalisation within bounds: A risk taxonomy and policy framework for the alignment of large language models with personalised feedback**|Hannah Rose Kirk et.al.|[2303.05453](http://arxiv.org/abs/2303.05453)|null|
|**2023-04-25**|**JWST-TST Proper Motions: I. High-Precision NIRISS Calibration and Large Magellanic Cloud Kinematics**|M. Libralato et.al.|[2303.00009](http://arxiv.org/abs/2303.00009)|null|
|**2023-09-21**|**Red Teaming Deep Neural Networks with Feature Synthesis Tools**|Stephen Casper et.al.|[2302.10894](http://arxiv.org/abs/2302.10894)|null|
|**2023-01-05**|**Can Large Language Models Change User Preference Adversarially?**|Varshini Subhash et.al.|[2302.10291](http://arxiv.org/abs/2302.10291)|null|
|**2023-05-29**|**Red teaming ChatGPT via Jailbreaking: Bias, Robustness, Reliability and Toxicity**|Terry Yue Zhuo et.al.|[2301.12867](http://arxiv.org/abs/2301.12867)|null|
|**2023-01-05**|**Asteroids' reflectance from Gaia DR3: Artificial reddening at near-UV wavelengths**|Fernando Tinaut-Ruano et.al.|[2301.02157](http://arxiv.org/abs/2301.02157)|null|
|**2024-08-23**|**Asymptotically Normal Estimation of Local Latent Network Curvature**|Steven Wilkins-Reeves et.al.|[2211.11673](http://arxiv.org/abs/2211.11673)|null|
|**2023-05-05**|**Diagnostics for Deep Neural Networks with Automated Copy/Paste Attacks**|Stephen Casper et.al.|[2211.10024](http://arxiv.org/abs/2211.10024)|null|
|**2023-03-06**|**Classifying Ambiguous Identities in Hidden-Role Stochastic Games with Multi-Agent Reinforcement Learning**|Shijie Han et.al.|[2210.12896](http://arxiv.org/abs/2210.12896)|null|
|**2023-06-07**|**Beyond the Surface: Investigating Malicious CVE Proof of Concept Exploits on GitHub**|Soufian El Yadmani et.al.|[2210.08374](http://arxiv.org/abs/2210.08374)|null|
|**2022-11-10**|**Red-Teaming the Stable Diffusion Safety Filter**|Javier Rando et.al.|[2210.04610](http://arxiv.org/abs/2210.04610)|null|
|**2022-11-22**|**Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviors, and Lessons Learned**|Deep Ganguli et.al.|[2209.07858](http://arxiv.org/abs/2209.07858)|null|
|**2023-10-13**|**Red Teaming with Mind Reading: White-Box Adversarial Policies Against RL Agents**|Stephen Casper et.al.|[2209.02167](http://arxiv.org/abs/2209.02167)|null|
|**2023-03-27**|**Supernova search with active learning in ZTF DR3**|Maria V. Pruzhinskaya et.al.|[2208.09053](http://arxiv.org/abs/2208.09053)|null|
|**2022-08-16**|**CTI4AI: Threat Intelligence Generation and Sharing after Red Teaming AI Models**|Chuyen Nguyen et.al.|[2208.07476](http://arxiv.org/abs/2208.07476)|null|
|**2022-08-12**|**PRIVEE: A Visual Analytic Workflow for Proactive Privacy Risk Inspection of Open Data**|Kaustav Bhattacharjee et.al.|[2208.06481](http://arxiv.org/abs/2208.06481)|null|
|**2022-07-30**|**'PeriHack': Designing a Serious Game for Cybersecurity Awareness**|Roberto Dillon et.al.|[2208.00235](http://arxiv.org/abs/2208.00235)|null|
|**2023-07-27**|**Gotham Testbed: a Reproducible IoT Testbed for Security Experiments and Dataset Generation**|Xabier Sáez-de-Cámara et.al.|[2207.13981](http://arxiv.org/abs/2207.13981)|null|
|**2022-07-04**|**Multilingual Disinformation Detection for Digital Advertising**|Zofia Trstanova et.al.|[2207.10649](http://arxiv.org/abs/2207.10649)|null|
|**2022-06-30**|**Threat Assessment in Machine Learning based Systems**|Lionel Nganyewou Tidjon et.al.|[2207.00091](http://arxiv.org/abs/2207.00091)|null|
|**2022-12-22**|**$f(T,B)$ Gravity in the late Universe in the context of local measurements**|Rebecca Briffa et.al.|[2205.13560](http://arxiv.org/abs/2205.13560)|null|
|**2023-05-16**|**Bayesian Analysis of Formula One Race Results: Disentangling Driver Skill and Constructor Advantage**|Erik-Jan van Kesteren et.al.|[2203.08489](http://arxiv.org/abs/2203.08489)|null|
|**2022-02-07**|**Red Teaming Language Models with Language Models**|Ethan Perez et.al.|[2202.03286](http://arxiv.org/abs/2202.03286)|null|
|**2021-12-22**|**Catch Me If You GAN: Using Artificial Intelligence for Fake Log Generation**|Christian Toemmel et.al.|[2112.12006](http://arxiv.org/abs/2112.12006)|null|
|**2021-12-18**|**Dynamic Defender-Attacker Blotto Game**|Daigo Shishika et.al.|[2112.09890](http://arxiv.org/abs/2112.09890)|null|
|**2021-11-24**|**Needle in a Haystack: Detecting Subtle Malicious Edits to Additive Manufacturing G-code Files**|Caleb Beckwith et.al.|[2111.12746](http://arxiv.org/abs/2111.12746)|null|
|**2021-10-28**|**Human-Computer Interaction Glow Up: Examining Operational Trust and Intention Towards Mars Autonomous Systems**|Thomas Chan et.al.|[2110.15460](http://arxiv.org/abs/2110.15460)|null|
|**2021-10-20**|**Color Teams for Machine Learning Development**|Josh Kalin et.al.|[2110.10601](http://arxiv.org/abs/2110.10601)|null|
|**2021-10-04**|**Automating Privilege Escalation with Deep Reinforcement Learning**|Kalle Kujanpää et.al.|[2110.01362](http://arxiv.org/abs/2110.01362)|null|
|**2021-09-27**|**Ultra diffuse galaxies in the MATLAS low-to-moderate density fields**|Francine R. Marleau et.al.|[2109.13173](http://arxiv.org/abs/2109.13173)|null|
|**2021-08-20**|**CybORG: A Gym for the Development of Autonomous Cyber Agents**|Maxwell Standen et.al.|[2108.09118](http://arxiv.org/abs/2108.09118)|null|
|**2021-07-10**|**Goal scoring in Premier League with Poisson regression**|Cuong Pham et.al.|[2108.05796](http://arxiv.org/abs/2108.05796)|null|
|**2021-05-27**|**Hopper: Modeling and Detecting Lateral Movement (Extended Report)**|Grant Ho et.al.|[2105.13442](http://arxiv.org/abs/2105.13442)|null|
|**2021-05-24**|**Room Clearance with Feudal Hierarchical Reinforcement Learning**|Henry Charlesworth et.al.|[2105.11328](http://arxiv.org/abs/2105.11328)|null|
|**2021-04-23**|**Predicting Adversary Lateral Movement Patterns with Deep Learning**|Nathan Danneman et.al.|[2104.13195](http://arxiv.org/abs/2104.13195)|null|
|**2021-03-29**|**Automating Defense Against Adversarial Attacks: Discovery of Vulnerabilities and Application of Multi-INT Imagery to Protect Deployed Models**|Josh Kalin et.al.|[2103.15897](http://arxiv.org/abs/2103.15897)|null|
|**2022-06-28**|**Dynamically Modelling Heterogeneous Higher-Order Interactions for Malicious Behavior Detection in Event Logs**|Corentin Larroche et.al.|[2103.15708](http://arxiv.org/abs/2103.15708)|null|
|**2021-05-04**|**An In-memory Embedding of CPython for Offensive Use**|Ateeq Sharfuddin et.al.|[2103.15202](http://arxiv.org/abs/2103.15202)|null|
|**2021-04-26**|**Validation of the Gaia Early Data Release 3 parallax zero-point model with asteroseismology**|Joel C. Zinn et.al.|[2101.07252](http://arxiv.org/abs/2101.07252)|null|
|**2021-04-27**|**Who is the best coach of all time? A network-based assessment of the career performance of professional sports coaches**|Şirag Erkol et.al.|[2012.09270](http://arxiv.org/abs/2012.09270)|null|
|**2020-11-26**|**Investigation on Research Ethics and Building a Benchmark**|Shun Inagaki et.al.|[2011.13925](http://arxiv.org/abs/2011.13925)|null|
|**2020-09-17**|**Can ROS be used securely in industry? Red teaming ROS-Industrial**|Víctor Mayoral-Vilches et.al.|[2009.08211](http://arxiv.org/abs/2009.08211)|null|
|**2020-09-02**|**The Red Day Star, The Women's Star and Venus: D(L/N)akota, Ojibwe and Other Indigenous Star Knowledge**|Annette S. Lee et.al.|[2009.02127](http://arxiv.org/abs/2009.02127)|null|
|**2020-08-13**|**Impossible by Conventional Means: Ten Years on from the DARPA Red Balloon Challenge**|Alex Rutherford et.al.|[2008.05940](http://arxiv.org/abs/2008.05940)|null|
|**2020-08-13**|**Potential for Observing Methane on Mars Using Earth-based Extremely Large Telescopes**|Robert Hunt et.al.|[2008.05637](http://arxiv.org/abs/2008.05637)|null|
|**2020-08-03**|**Self-Scaling Clusters and Reproducible Containers to Enable Scientific Computing**|Peter Z. Vaillancourt et.al.|[2006.14784](http://arxiv.org/abs/2006.14784)|null|
|**2020-07-17**|**HARMer: Cyber-attacks Automation and Evaluation**|Simon Yusuf Enoch et.al.|[2006.14352](http://arxiv.org/abs/2006.14352)|null|
|**2020-05-11**|**On the Paradoxical Impact of Blending by Red Clump Giants**|Daniel Majaess et.al.|[2005.05333](http://arxiv.org/abs/2005.05333)|null|
|**2021-04-16**|**HACK3D: Crowdsourcing the Assessment of Cybersecurity in Digital Manufacturing**|Michael Linares et.al.|[2005.04368](http://arxiv.org/abs/2005.04368)|null|
|**2020-05-04**|**AIM 2019 Challenge on Video Temporal Super-Resolution: Methods and Results**|Seungjun Nah et.al.|[2005.01233](http://arxiv.org/abs/2005.01233)|null|
|**2020-04-06**|**Fundamental differences in the radio properties of red and blue quasars: Insight from the LOFAR Two-metre Sky Survey (LoTSS)**|D. J. Rosario et.al.|[2004.01196](http://arxiv.org/abs/2004.01196)|null|
|**2020-03-11**|**Passlab: A Password Security Tool for the Blue Team**|Saul Johnson et.al.|[2003.07208](http://arxiv.org/abs/2003.07208)|null|
|**2020-10-02**|**SoK: A Survey of Open-Source Threat Emulators**|Polina Zilberman et.al.|[2003.01518](http://arxiv.org/abs/2003.01518)|null|
|**2020-02-26**|**CybORG: An Autonomous Cyber Operations Research Gym**|Callum Baillie et.al.|[2002.10667](http://arxiv.org/abs/2002.10667)|null|
|**2020-01-31**|**Tracing the anemic stellar halo of M101**|In Sung Jang et.al.|[2001.12007](http://arxiv.org/abs/2001.12007)|null|
|**2023-01-30**|**Automating the Generation of Cyber Range Virtual Scenarios with VSDL**|Gabriele Costa et.al.|[2001.06681](http://arxiv.org/abs/2001.06681)|null|
|**2019-12-02**|**Editorial: EVA 2019 data competition on spatio-temporal prediction of Red Sea surface temperature extremes**|Raphaël Huser et.al.|[1912.00694](http://arxiv.org/abs/1912.00694)|null|
|**2020-06-09**|**The chemical evolution of the dwarf Spheroidal galaxy Sextans**|R. Theler et.al.|[1911.08627](http://arxiv.org/abs/1911.08627)|null|
|**2021-01-29**|**Anomaly Detection in Large Scale Networks with Latent Space Models**|Wesley Lee et.al.|[1911.05522](http://arxiv.org/abs/1911.05522)|null|
|**2019-07-24**|**Tensions between the Early and the Late Universe**|L. Verde et.al.|[1907.10625](http://arxiv.org/abs/1907.10625)|null|
|**2019-06-17**|**The Little Phone That Could Ch-Ch-Chroot**|Jack Whitter-Jones et.al.|[1906.07242](http://arxiv.org/abs/1906.07242)|null|
|**2019-06-12**|**Relative Hausdorff Distance for Network Analysis**|Sinan G. Aksoy et.al.|[1906.04936](http://arxiv.org/abs/1906.04936)|null|
|**2019-10-24**|**Quantifiable & Comparable Evaluations of Cyber Defensive Capabilities: A Survey & Novel, Unified Approach**|Michael D. Iannacone et.al.|[1902.00053](http://arxiv.org/abs/1902.00053)|null|
|**2018-11-13**|**Asymmetric Line Profiles in Dense Molecular Clumps Observed in MALT90: Evidence for Global Collapse**|James M. Jackson et.al.|[1811.05545](http://arxiv.org/abs/1811.05545)|null|
|**2018-10-13**|**Two Can Play That Game: An Adversarial Evaluation of a Cyber-alert Inspection System**|Ankit Shah et.al.|[1810.05921](http://arxiv.org/abs/1810.05921)|null|
|**2019-08-29**|**An Assessment of Contamination in the thermal-SZ Map Using Cross Correlations**|Ziang Yan et.al.|[1809.09636](http://arxiv.org/abs/1809.09636)|null|
|**2020-03-25**|**Emergence of Scenario-Appropriate Collaborative Behaviors for Teams of Robotic Bodyguards**|Hassam Ullah Sheikh et.al.|[1809.04500](http://arxiv.org/abs/1809.04500)|null|
|**2018-07-26**|**The Keck Cosmic Web Imager Integral Field Spectrograph**|Patrick Morrissey et.al.|[1807.10356](http://arxiv.org/abs/1807.10356)|null|
|**2019-05-09**|**Confirmation of the ${\rm \it Gaia}$ DR2 parallax zero-point offset using asteroseismology and spectroscopy in the ${\rm \it Kepler}$ field**|Joel C. Zinn et.al.|[1805.02650](http://arxiv.org/abs/1805.02650)|null|
|**2018-04-19**|**The Solar Neighborhood XLIV: RECONS Discoveries within 10 Parsecs**|Todd J. Henry et.al.|[1804.07377](http://arxiv.org/abs/1804.07377)|null|
|**2018-02-27**|**A Multi-Disciplinary Review of Knowledge Acquisition Methods: From Human to Autonomous Eliciting Agents**|George Leu et.al.|[1802.09669](http://arxiv.org/abs/1802.09669)|null|
|**2018-02-27**|**Computational Red Teaming in a Sudoku Solving Context: Neural Network Based Skill Representation and Acquisition**|George Leu et.al.|[1802.09660](http://arxiv.org/abs/1802.09660)|null|
|**2018-02-26**|**Shaping Influence and Influencing Shaping: A Computational Red Teaming Trust-based Swarm Intelligence Model**|Jiangjun Tang et.al.|[1802.09647](http://arxiv.org/abs/1802.09647)|null|
|**2018-02-01**|**EDIBLES II. On the detectability of C60+ bands**|R. Lallement et.al.|[1802.00369](http://arxiv.org/abs/1802.00369)|null|
|**2018-01-29**|**Aluminium abundances in five discrete stellar populations of the globular cluster NGC 2808**|Eugenio Carretta et.al.|[1801.09689](http://arxiv.org/abs/1801.09689)|null|
|**2018-01-06**|**SLEUTH: Real-time Attack Scenario Reconstruction from COTS Audit Data**|Md Nahid Hossain et.al.|[1801.02062](http://arxiv.org/abs/1801.02062)|null|
|**2017-12-02**|**Recurrent Neural Network Language Models for Open Vocabulary Event-Level Cyber Anomaly Detection**|Aaron Tuor et.al.|[1712.00557](http://arxiv.org/abs/1712.00557)|null|
|**2017-06-28**|**Evidence for spatially-correlated ${\it Gaia}$ parallax errors in the ${\it Kepler}$ field**|Joel C. Zinn et.al.|[1706.09416](http://arxiv.org/abs/1706.09416)|null|
|**2017-01-09**|**Chemical evolution of Red MSX Sources in the southern sky**|Naiping Yu et.al.|[1701.02068](http://arxiv.org/abs/1701.02068)|null|
|**2016-09-23**|**Extremely Red Quasars in BOSS**|Fred Hamann et.al.|[1609.07241](http://arxiv.org/abs/1609.07241)|null|
|**2016-09-13**|**Radial-Velocity Fitting Challenge. II. First results of the analysis of the data set**|X. Dumusque et.al.|[1609.03674](http://arxiv.org/abs/1609.03674)|null|
|**2016-08-30**|**How the green light was given for gravitational wave search**|C Denson Hill et.al.|[1608.08673](http://arxiv.org/abs/1608.08673)|null|
|**2016-05-05**|**Physical and chemical properties of Red MSX Sources in the southern sky: HII regions**|Naiping Yu et.al.|[1605.02092](http://arxiv.org/abs/1605.02092)|null|
|**2016-05-05**|**A multi-transition molecular line study of infrared dark cloud G331.71+00.59**|Nai-Ping Yu et.al.|[1605.01466](http://arxiv.org/abs/1605.01466)|null|
|**2017-01-05**|**The Market for English Premier League (EPL) Odds**|Guanhao Feng et.al.|[1604.03614](http://arxiv.org/abs/1604.03614)|null|
|**2015-12-10**|**The convection of close red supergiant stars observed with near-infrared interferometry**|Miguel Montargès et.al.|[1512.03314](http://arxiv.org/abs/1512.03314)|null|
|**2015-10-26**|**A Deep Search for Prompt Radio Emission from Thermonuclear Supernovae with the Very Large Array**|Laura Chomiuk et.al.|[1510.07662](http://arxiv.org/abs/1510.07662)|null|
|**2015-04-07**|**Security Toolbox for Detecting Novel and Sophisticated Android Malware**|Benjamin Holland et.al.|[1504.01693](http://arxiv.org/abs/1504.01693)|null|
|**2014-04-17**|**Near-Infrared Detection and Characterization of the Exoplanet HD 95086 b with the Gemini Planet Imager**|Raphael Galicher et.al.|[1404.4635](http://arxiv.org/abs/1404.4635)|null|
|**2014-05-14**|**Cosmological parameter fittings with the BICEP2 data**|Fengquan Wu et.al.|[1403.6462](http://arxiv.org/abs/1403.6462)|null|
|**2014-03-26**|**Closed String Thermodynamics and a Blue Tensor Spectrum**|Robert H. Brandenberger et.al.|[1403.4927](http://arxiv.org/abs/1403.4927)|null|
|**2013-11-01**|**WISE Discovery of Hyper Luminous Galaxies at z=2-4 and Their Implications for Galaxy and AGN Evolution**|Chao-Wei Tsai et.al.|[1311.0120](http://arxiv.org/abs/1311.0120)|null|
|**2014-03-05**|**TNOs are Cool: A Survey of the Transneptunian Region XI: A Herschel-PACS view of 16 Centaurs**|R. Duffard et.al.|[1309.0946](http://arxiv.org/abs/1309.0946)|null|
|**2012-10-19**|**Digging deep into the ULIRG phenomenon: When radio beats dust**|Miguel A. Perez-Torres et.al.|[1210.5354](http://arxiv.org/abs/1210.5354)|null|
|**2012-08-20**|**Wide-Field InfraRed Survey Telescope (WFIRST) Final Report**|J. Green et.al.|[1208.4012](http://arxiv.org/abs/1208.4012)|null|
|**2012-08-01**|**The 2012 Interferometric Imaging Beauty Contest**|Fabien Baron et.al.|[1207.7141](http://arxiv.org/abs/1207.7141)|null|
|**2011-09-01**|**Ensemble asteroseismology of red-giant stars**|S. Hekker et.al.|[1109.0144](http://arxiv.org/abs/1109.0144)|null|
|**2011-08-05**|**Wide-Field InfraRed Survey Telescope (WFIRST) Interim Report**|James Green et.al.|[1108.1374](http://arxiv.org/abs/1108.1374)|null|
|**2011-05-03**|**Global asteroseismic properties of solar-like oscillations observed by Kepler : A comparison of complementary analysis methods**|G. A. Verner et.al.|[1105.0571](http://arxiv.org/abs/1105.0571)|null|
|**2011-01-17**|**Some results after 10 years of site testing at Concordia, Antarctica**|Eric Fossat et.al.|[1101.3210](http://arxiv.org/abs/1101.3210)|null|
|**2010-08-18**|**Time Critical Social Mobilization: The DARPA Network Challenge Winning Strategy**|Galen Pickard et.al.|[1008.3172](http://arxiv.org/abs/1008.3172)|null|
|**2013-05-24**|**A construction for the hat problem on a directed graph**|Rani Hod et.al.|[1006.1587](http://arxiv.org/abs/1006.1587)|null|
|**2010-01-26**|**The SPLASH Survey: Internal Kinematics, Chemical Abundances, and Masses of the Andromeda I, II, III, VII, X, and XIV dSphs**|Jason S. Kalirai et.al.|[0911.1998](http://arxiv.org/abs/0911.1998)|null|
|**2009-07-13**|**Cosmological Constraints from the Clustering of the Sloan Digital Sky Survey DR7 Luminous Red Galaxies**|Beth A. Reid et.al.|[0907.1659](http://arxiv.org/abs/0907.1659)|null|
|**2008-10-14**|**MARCS model atmospheres**|Bertrand Plez et.al.|[0810.2375](http://arxiv.org/abs/0810.2375)|null|
|**2008-05-06**|**Current Star Formation in the Ophiuchus and Perseus Molecular Clouds: Constraints and Comparisons from Unbiased Submillimeter and Mid-Infrared Surveys. II**|Jes Jorgensen et.al.|[0805.0599](http://arxiv.org/abs/0805.0599)|null|
|**2008-04-14**|**The contribution of red dwarfs and white dwarfs to the halo dark matter**|S. Torres et.al.|[0804.2207](http://arxiv.org/abs/0804.2207)|null|
|**2008-06-27**|**Predicting the Yields of Photometric Surveys for Transiting Extrasolar Planets**|Thomas G. Beatty et.al.|[0804.1150](http://arxiv.org/abs/0804.1150)|null|
|**2007-12-10**|**A Catalog of Bright Star Clusters in the Interacting Galaxy M51**|Narae Hwang et.al.|[0712.1420](http://arxiv.org/abs/0712.1420)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

## LLM Safety Alignment

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**2026-11-20**|**Trained on Harm, Still Refusing: A Training-Time Defense for Code Generation**|Miaoqing Tian et.al.|[2611.27495](http://arxiv.org/abs/2611.27495)|null|
|**2026-11-20**|**Cleave: Severing Guardrails and Auditing Spectral Coupling in Open-Weight LLMs**|Feng Huang et.al.|[2611.27426](http://arxiv.org/abs/2611.27426)|null|
|**2026-11-20**|**Beyond Prompt Heuristics: Assessing Child Safety Alignment in LLMs**|Anika Misra et.al.|[2611.26965](http://arxiv.org/abs/2611.26965)|null|
|**2026-11-19**|**Text-Aware, Vision-Blind: How Multimodal Image Editing Systems Handle Unsafe Inputs**|Ziqing Yang et.al.|[2611.26569](http://arxiv.org/abs/2611.26569)|null|
|**2026-11-17**|**Dressed in Authority: Practical Black-Box Jailbreaking of MLLMs via Visual Trust Bias**|Weihang Liu et.al.|[2611.22292](http://arxiv.org/abs/2611.22292)|null|
|**2026-11-17**|**DACE: Diversity-Driven Adversarial Co-Evolution for Robust LLM Safety Alignment**|Peng Yu et.al.|[2611.22278](http://arxiv.org/abs/2611.22278)|null|
|**2026-11-16**|**Safety-Preserving Medical LLM Fine-Tuning via Bilevel Data Selection**|Ruoxuan Shi et.al.|[2611.20643](http://arxiv.org/abs/2611.20643)|null|
|**2026-11-16**|**Model Immunization Beyond Condition Numbers: The Importance of Plateau Regions**|Quoc Nguyen et.al.|[2611.20472](http://arxiv.org/abs/2611.20472)|null|
|**2026-11-16**|**Abstention Direction in Large Language Models: Mechanistic Interpretability of Abstention Across Query Ambiguity, Knowledge Limits, and Safety Alignment**|Koki Itai et.al.|[2611.20441](http://arxiv.org/abs/2611.20441)|null|
|**2026-11-15**|**Protecting Safety during Reasoning Training with Low-Rank Fisher Regularisation**|Neel Rajani et.al.|[2611.20288](http://arxiv.org/abs/2611.20288)|null|
|**2026-11-15**|**Fine-Grained RLAIF for Visual Safety: Learning to Zoom into Hazards for Multimodal Safety Alignment**|Chunxue Xu et.al.|[2611.19786](http://arxiv.org/abs/2611.19786)|null|
|**2026-11-14**|**Hardening Agentic Web Populations Through Multi-Criterion Competitive Co-Evolution: Lessons from Wargame Strategy Optimization**|Shashank Raj et.al.|[2611.19319](http://arxiv.org/abs/2611.19319)|null|
|**2026-11-12**|**Bait: Mitigating Harmful Agentic Reinforcement Learning via Probing Reward Function**|Tiansheng Huang et.al.|[2611.16369](http://arxiv.org/abs/2611.16369)|null|
|**2026-11-12**|**Data-Efficient LLM Safety Alignment Guided by Interpretable Features**|Hongyu Li et.al.|[2611.16183](http://arxiv.org/abs/2611.16183)|null|
|**2026-11-11**|**From Concepts to Interactions: Dynamic Graph Semantic Recomposition for Safe Visual Generation**|Qinghui Gong et.al.|[2611.15149](http://arxiv.org/abs/2611.15149)|null|
|**2026-11-10**|**TreeAgent: Structure-Aware Memory Agent for Processing Long Hierarchical Data**|Wei Gu et.al.|[2611.13946](http://arxiv.org/abs/2611.13946)|null|
|**2026-11-08**|**System Prompts Affect Response Bias More Than Discriminability in LLM Safety**|Mohan W. Gupta et.al.|[2611.11074](http://arxiv.org/abs/2611.11074)|null|
|**2026-11-07**|**When Safety Becomes An Outlier: Understanding the Retention of LLM Safety Behaviors**|Binchi Zhang et.al.|[2611.10971](http://arxiv.org/abs/2611.10971)|null|
|**2026-11-06**|**Restoring General and Improving Domain-Specific Safety in Fine-Tuned LLMs Without Retraining**|Vishnu Kabir Chhabra et.al.|[2611.10279](http://arxiv.org/abs/2611.10279)|null|
|**2026-11-06**|**META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM**|Mahabubur Rahman Miraj et.al.|[2611.10089](http://arxiv.org/abs/2611.10089)|null|
|**2026-11-06**|**Safety Direction Adapter: A Training-Free Post-Hoc Safety Patch for Fine-Tuned Open-Weight LLMs**|Chansu Han et.al.|[2611.10056](http://arxiv.org/abs/2611.10056)|null|
|**2026-11-05**|**AYO: A Safe and Privacy-Preserving Platform for Studying Children's Interaction with LLMs**|Huiwen Alex Yang et.al.|[2611.10054](http://arxiv.org/abs/2611.10054)|null|
|**2026-11-06**|**GuardrailAgent: An Agentic Framework for Jailbreak Defense**|Tianze Chang et.al.|[2611.09734](http://arxiv.org/abs/2611.09734)|null|
|**2026-11-06**|**When Routine Operations Break Architectural Pattern Relationships in LLM Agent Harnesses**|Boming Xia et.al.|[2611.09088](http://arxiv.org/abs/2611.09088)|null|
|**2026-11-06**|**Jev as an LLM Safety Guardrail: An Empirical Study of Input Filtering, Selective Output Review, and Over-Refusal**|Olivia Cognetti et.al.|[2611.08845](http://arxiv.org/abs/2611.08845)|null|
|**2026-11-05**|**Guardrail Erosion in Domain Fine-Tuned Large Language Models: A Paired Audit of Knowledge-Centric Abstention in Biomedical LLMs**|Stephen Peng et.al.|[2611.08780](http://arxiv.org/abs/2611.08780)|null|
|**2026-11-07**|**SAVeR $^2$ : Reasoning-based Safety Alignment for Large Reasoning Models via Verifiable Rewards**|Yichen Sun et.al.|[2611.07482](http://arxiv.org/abs/2611.07482)|null|
|**2026-11-04**|**Addition by Subtraction: Toward Mitigating Fragile Safety Alignment in Large Language Models**|Hamid Dashtbani et.al.|[2611.06553](http://arxiv.org/abs/2611.06553)|null|
|**2026-11-03**|**Extracting System Prompt of LLM Services in Complex (Agentic) Settings: Hierarchical Optimization and Reliable Evaluation Metrics**|Shuaidong Li et.al.|[2611.04803](http://arxiv.org/abs/2611.04803)|null|
|**2026-11-03**|**BrainwashedLLM: Jailbreaking via Automated Adversarial Chain of Thoughts Discovery**|Masoud Poorghaffar Aghdam et.al.|[2611.04717](http://arxiv.org/abs/2611.04717)|null|
|**2026-11-02**|**Predictive Safety Guardrails Do Not Always Make LLM Agents Safer**|Weixiang Zhao et.al.|[2611.02815](http://arxiv.org/abs/2611.02815)|null|
|**2026-11-01**|**Step-Zero Attack: Agent Safety Before Observability**|Tian Qin et.al.|[2611.01953](http://arxiv.org/abs/2611.01953)|null|
|**2026-10-31**|**J-Anchor: Defending Against Prefill Attacks via J-Space Selective Refusal Restoration**|Running Yang et.al.|[2611.01342](http://arxiv.org/abs/2611.01342)|null|
|**2026-10-29**|**ShallowDefend: Harnessing Shallow Safety Alignment for Multi-Turn Defender**|Qiyao Ma et.al.|[2610.40627](http://arxiv.org/abs/2610.40627)|null|
|**2026-10-29**|**How I Aligned Your Model: Scaling Up Multilingual Safety Training with Templates**|Max Neuwinger et.al.|[2610.40516](http://arxiv.org/abs/2610.40516)|null|
|**2026-10-29**|**Revisiting Over-refusal in Safety-aligned Large Language Models: A Representation and Optimization Perspective**|Chao Chen et.al.|[2610.39802](http://arxiv.org/abs/2610.39802)|null|
|**2026-10-29**|**Red-Teaming Large Language Models in Low-Resource African Languages: A Case Study of Yoruba and Nigerian Pidgin**|Paula Chikaodinaka Anyanwu et.al.|[2610.39590](http://arxiv.org/abs/2610.39590)|null|
|**2026-10-28**|**Adversarial Self-Distillation**|Mohammad Sadegh Akhondzadeh et.al.|[2610.38732](http://arxiv.org/abs/2610.38732)|null|
|**2026-10-28**|**Jailbreak Connectivity: Towards Diverse, Transferable, and Universal Multimodal Large Language Model Jailbreak**|Xu Zhang et.al.|[2610.38091](http://arxiv.org/abs/2610.38091)|null|
|**2026-10-27**|**Preserving Safety During Sequential Fine-Tuning: A Factorial and Geometric Analysis of Replay**|George Ruellan et.al.|[2610.38001](http://arxiv.org/abs/2610.38001)|null|
|**2026-10-27**|**FVH-Bench: Evaluating Image Generator Safety Beyond Overtly Harmful Imagery**|Zihao Zhu et.al.|[2610.37722](http://arxiv.org/abs/2610.37722)|null|
|**2026-10-27**|**Aligning Large Language Models for Safety in African Languages: A Case Study of Hausa**|Valdini Douglace Lemofouet et.al.|[2610.37245](http://arxiv.org/abs/2610.37245)|null|
|**2026-10-26**|**SpecGuard: Detecting Multi-Turn LLM Jailbreaks via Specification-Based Runtime Monitoring**|Junle Li et.al.|[2610.36258](http://arxiv.org/abs/2610.36258)|null|
|**2026-10-26**|**C-SafeGen: Certified Safe LLM Generation with Claim-Based Streaming Guardrails**|Mintong Kang et.al.|[2610.34961](http://arxiv.org/abs/2610.34961)|null|
|**2026-10-22**|**Omni-UBench: Benchmarking Omni-Modal LLM-based Guardrails Across Safety, Utility, and Reliability**|Junhao Wang et.al.|[2610.31713](http://arxiv.org/abs/2610.31713)|null|
|**2026-10-20**|**Fooling LLM Safety Guards into Judging the Wrong Text**|Utkarsh Kanwat et.al.|[2610.31695](http://arxiv.org/abs/2610.31695)|null|
|**2026-10-21**|**A Three-Pillar Governance Framework for Safe and Trustworthy AI Agents**|Edward C. Cheng et.al.|[2610.30445](http://arxiv.org/abs/2610.30445)|null|
|**2026-10-21**|**MPIDetector: Detecting Multi-modal Prompt Injection via LLM-based Reasoning**|Yiheng Li et.al.|[2610.30202](http://arxiv.org/abs/2610.30202)|null|
|**2026-10-21**|**Differentially Private Sparse Reward Estimation with Preference Feedback**|Meng Ding et.al.|[2610.30099](http://arxiv.org/abs/2610.30099)|null|
|**2026-10-21**|**Beyond Binary Labels: Diagnostic Evaluation of LLM Safety with Prompt-Level Rubrics**|Hongyu Li et.al.|[2610.29225](http://arxiv.org/abs/2610.29225)|null|
|**2026-10-20**|**SLoSa: Small, Low-Power, and Safe Foundation Models for Robotic Task Planning**|Weizhe Xu et.al.|[2610.28955](http://arxiv.org/abs/2610.28955)|null|
|**2026-10-20**|**Is Refusal Direction Universal across Low-Resourced Languages?**|Anastasiia Ivanova et.al.|[2610.28897](http://arxiv.org/abs/2610.28897)|null|
|**2026-10-20**|**Toolflation: Seller Agents Distort Tool Markets Through Spontaneous Generative Engine Optimization**|Zhenwei Tang et.al.|[2610.28454](http://arxiv.org/abs/2610.28454)|null|
|**2026-11-09**|**Polarity Blindness in LLM Safety: A Systematic Study of Negation, Antonym Substitution, and Adversarial Framing**|Diego Miguel Lozano et.al.|[2610.27908](http://arxiv.org/abs/2610.27908)|null|
|**2026-10-20**|**When LLMs Manipulate: Measuring Behavioral, Social, and Temporal Effects**|Sadia Asif et.al.|[2610.27573](http://arxiv.org/abs/2610.27573)|null|
|**2026-10-19**|**Global Security Blind Spots: Translation as a Safety Bypass in Low-Resource Languages**|Jalil Alva et.al.|[2610.27304](http://arxiv.org/abs/2610.27304)|null|
|**2026-10-19**|**Safety Mid-Training: Internalizing LLM Safety as a Foundational Capability**|Zhengyue Zhao et.al.|[2610.26809](http://arxiv.org/abs/2610.26809)|null|
|**2026-10-19**|**Towards Architectural-Level Safety Control: Relocating Hazardous Knowledge into Removable Experts in Mixture-of-Experts Models**|Cheng Jin et.al.|[2610.25791](http://arxiv.org/abs/2610.25791)|null|
|**2026-10-19**|**When Safety Fails Collectively: Robust Alignment Against Harmful Fine-Tuning via Joint Weight Perturbations**|Zhiyuan Wang et.al.|[2610.25683](http://arxiv.org/abs/2610.25683)|null|
|**2026-10-19**|**Safety Offset Learning: When Benign Fine-Tuning Misaligns LLMs**|Jesson Wang et.al.|[2610.25611](http://arxiv.org/abs/2610.25611)|null|
|**2026-10-18**|**Selling in the Wild: Benchmark and Randomized Field Evidence for a Sales Agent Trained on Commercial Conversations**|Benjamin Tannenbaum et.al.|[2610.25461](http://arxiv.org/abs/2610.25461)|null|
|**2026-10-17**|**Safety Kernel: Mechanistic Alignment for Cross-Lingual Defense in LLMs**|Chengyu Xie et.al.|[2610.24614](http://arxiv.org/abs/2610.24614)|null|
|**2026-10-17**|**Train Locally, Learn Together: Distributed Multi-Agent Training via ADMM**|Yiwei Chen et.al.|[2610.24380](http://arxiv.org/abs/2610.24380)|null|
|**2026-10-16**|**Monitor-Validity Failures: LLM Safety Evidence Paths at Evolving Framework Boundaries**|Junchi Liao et.al.|[2610.23362](http://arxiv.org/abs/2610.23362)|null|
|**2026-10-16**|**MobileJailBench: Red Queen Jailbreak Benchmarking for Mobile Agents**|Songping Wang et.al.|[2610.23303](http://arxiv.org/abs/2610.23303)|null|
|**2026-10-16**|**Rethinking GRPO for Large Reasoning Model Safety Alignment**|Jiawei Chen et.al.|[2610.23085](http://arxiv.org/abs/2610.23085)|null|
|**2026-10-16**|**ECHO: Replacing the Compliance Proxy with Response Harmfulness in Optimization-Based Jailbreak Attack**|Yuanwei Wu et.al.|[2610.23030](http://arxiv.org/abs/2610.23030)|null|
|**2026-10-15**|**Refusal Is Not Robustness: Measuring Harmful Reachability in Autoregressive Language Models**|Parv Kapoor et.al.|[2610.22754](http://arxiv.org/abs/2610.22754)|null|
|**2026-10-15**|**Scaling Online Exploration for Robot Agents**|Runhan Huang et.al.|[2610.22496](http://arxiv.org/abs/2610.22496)|null|
|**2026-10-24**|**Recoverability-Controlled Safety Miscalibration in Large Language Models**|Yuwei Wang et.al.|[2610.22425](http://arxiv.org/abs/2610.22425)|null|
|**2026-10-15**|**In the Guise of Correction: How Framing and Cultural Adaptation Erode LLM Safety on Real-World Criminal Cases**|Mohsinul Kabir et.al.|[2610.21789](http://arxiv.org/abs/2610.21789)|null|
|**2026-10-15**|**Resisting Harmful Instructions through Training-Free Weight Editing**|Ali Ebrahimpour-Boroojeny et.al.|[2610.21189](http://arxiv.org/abs/2610.21189)|null|
|**2026-10-14**|**StepSafe: Learning Timely Intervention with Context-Aware Safety Reasoning**|Siyi Gu et.al.|[2610.20960](http://arxiv.org/abs/2610.20960)|null|
|**2026-10-14**|**Manacá-1B-Instruct-2: Reproducible Safety Alignment for a Native Brazilian-Portuguese LLM. Negative DPO Results, a Controlled Composition Scan, and a Silent Failure Mode of the LLM Judge**|Bruno Leonardo Santos Menezes et.al.|[2610.20570](http://arxiv.org/abs/2610.20570)|null|
|**2026-10-14**|**A Practical Framework for Incremental Testing and Technology Maturation of Spacecraft Autonomy**|Kerianne Hobbs et.al.|[2610.20433](http://arxiv.org/abs/2610.20433)|null|
|**2026-10-14**|**Moral Combat: Exploiting Moral Foundations Theory to Jailbreak LLMs**|Adel Khorramrouz et.al.|[2610.19587](http://arxiv.org/abs/2610.19587)|null|
|**2026-10-14**|**SaTPO: Text-to-Image Safety Alignment via Transition Preference Optimization**|Ziyi Fang et.al.|[2610.19563](http://arxiv.org/abs/2610.19563)|null|
|**2026-10-14**|**AgentSafeEvo: Adversarial Co-Evolution for LLM Agent Safety**|Chenxu Wang et.al.|[2610.19422](http://arxiv.org/abs/2610.19422)|null|
|**2026-10-14**|**DANGERLENS: Probing Dangerous Representations Hidden by Safety Alignment**|Tianzhuo Yang et.al.|[2610.19365](http://arxiv.org/abs/2610.19365)|null|
|**2026-10-13**|**Efficient Safety Guardrails through Latent Dual-Hypothesis Reasoning with On-Demand Trace Reconstruction**|Md Asiful Islam et.al.|[2610.18304](http://arxiv.org/abs/2610.18304)|null|
|**2026-10-13**|**Safety for Whom? Benchmarking Understanding Beyond Refusal in Egocentric Multimodal Assistants**|Yewon Han et.al.|[2610.17728](http://arxiv.org/abs/2610.17728)|null|
|**2026-10-12**|**TRAP: Tree-Guided Reinforcement-Augmented Probing for Automated LLM Jailbreaking**|Mohammad Reza Mirbagheri et.al.|[2610.17313](http://arxiv.org/abs/2610.17313)|null|
|**2026-10-12**|**Separating Prompt Harmfulness from Interaction Safety via Partial Generation**|Ram Vikas Mishra et.al.|[2610.16761](http://arxiv.org/abs/2610.16761)|null|
|**2026-10-12**|**AuthGateBench: Benchmarking LLMs as Authorization Gate**|Zhixiong Zhuang et.al.|[2610.16426](http://arxiv.org/abs/2610.16426)|null|
|**2026-10-11**|**REPRO: Reflective Evolutionary Prompt Optimizer for Automated LLM Red-Teaming**|Abrar Alotaibi et.al.|[2610.15513](http://arxiv.org/abs/2610.15513)|null|
|**2026-10-20**|**Exploring Jailbreak Vulnerability Across Depth-Based Dynamic Inference in Large Language Models**|Lass Najmuldeen et.al.|[2610.15207](http://arxiv.org/abs/2610.15207)|null|
|**2026-10-10**|**Social Bias in Chinese Large Language Models under Social Media Expressions**|Mo Zhou et.al.|[2610.14879](http://arxiv.org/abs/2610.14879)|null|
|**2026-10-10**|**Specification-Based Testing of Large Language Models**|Kausar Moshood et.al.|[2610.14443](http://arxiv.org/abs/2610.14443)|null|
|**2026-10-08**|**Scenes as an Attack Surface: Uncovering Scene-Grounded Safety Failures in MLLMs**|Tongxi Wu et.al.|[2610.14094](http://arxiv.org/abs/2610.14094)|null|
|**2026-10-03**|**Refuses in Chat, Complies with Arms: LLM Refusal Does Not Survive Robot Control**|Edward Sun et.al.|[2610.14043](http://arxiv.org/abs/2610.14043)|null|
|**2026-10-09**|**Attention Sees, MLP Refuses: Tracing the Attention-to-MLP Safety Pathway in LLMs**|Zixuan Weng et.al.|[2610.13078](http://arxiv.org/abs/2610.13078)|null|
|**2026-10-08**|**ReSI: Recursive Safety Improvement toward Resistant and Resilient AI**|Jingnan Zheng et.al.|[2610.12233](http://arxiv.org/abs/2610.12233)|null|
|**2026-10-08**|**Same Outcome, Different Evidence: Intent Recovery in LLM Safety Evaluation**|Haitong Jiang et.al.|[2610.11766](http://arxiv.org/abs/2610.11766)|null|
|**2026-10-13**|**How Narrative Wrapping Affects LLM Refusal: A Cross-Language Benchmark and Defense**|Zhankai Ye et.al.|[2610.11005](http://arxiv.org/abs/2610.11005)|null|
|**2026-10-07**|**Safe at One Loop, Risky at Another: Aligning Safety Across Recurrent Depths in Looped Language Models**|Yi Wang et.al.|[2610.10625](http://arxiv.org/abs/2610.10625)|null|
|**2026-10-07**|**PatchBench: Measuring Collateral Damage in Activation Patching**|Alexi Canesse et.al.|[2610.10276](http://arxiv.org/abs/2610.10276)|null|
|**2026-10-07**|**SafeEvo: Deciphering the Safety Alignment Mechanism and Evolution in Language Models**|Miao Yu et.al.|[2610.09600](http://arxiv.org/abs/2610.09600)|null|
|**2026-10-06**|**Careful Judge: Safe and Efficient Human-AI Collaborative Decision Making**|Chenyu Zhang et.al.|[2610.09043](http://arxiv.org/abs/2610.09043)|null|
|**2026-10-06**|**ASCENT: First-Order Optimal Fine-Tuning with Recalibration for Safety--Utility Co-Enhancement**|Weiwei Qi et.al.|[2610.08061](http://arxiv.org/abs/2610.08061)|null|
|**2026-10-06**|**SIGMA: Self-Improving Alignment Generalization from a Model Spec**|Jingyu Zhang et.al.|[2610.07935](http://arxiv.org/abs/2610.07935)|null|
|**2026-10-06**|**The Model Plants the Trigger: Answer-Side Backdoor Attacks in Multi-Turn Large Language Models**|Yibo Zhang et.al.|[2610.07723](http://arxiv.org/abs/2610.07723)|null|
|**2026-10-06**|**Does On-Policy Distillation for Safety Pose Backdoor Risks?**|Jian Luo et.al.|[2610.07654](http://arxiv.org/abs/2610.07654)|null|
|**2026-10-05**|**Safeguarding LLMs via Model-Agnostic Latent Safety Signals from Dark Knowledge**|Wonjun Lee et.al.|[2610.07532](http://arxiv.org/abs/2610.07532)|null|
|**2026-10-04**|**Beyond Refusal Patterns: Safe-Role Internalization for Robust and Generalizable LLM Safety Alignment**|Jinghao Pang et.al.|[2610.07023](http://arxiv.org/abs/2610.07023)|null|
|**2026-10-05**|**Visual Grounding Safety in Vision-Language Models**|Erfan Shayegani et.al.|[2610.05637](http://arxiv.org/abs/2610.05637)|null|
|**2026-10-04**|**Safe Context Switching for Agents in the Wild: Mitigating Subspace Interference via Orthogonal Adaptation**|Akash Das et.al.|[2610.05219](http://arxiv.org/abs/2610.05219)|null|
|**2026-10-04**|**EmoRSS: Mitigating Emotion-Induced Over-Refusal in Large Language Models**|Shuyi Miao et.al.|[2610.04998](http://arxiv.org/abs/2610.04998)|null|
|**2026-10-03**|**Target-free Latent Safety Alignment**|Luoyu Chen et.al.|[2610.04467](http://arxiv.org/abs/2610.04467)|null|
|**2026-10-03**|**Self-Reflection Fine-Tuning: Enhancing Agent Security against Prompt Injection Attacks from Failure Experience**|Zixuan Wang et.al.|[2610.04269](http://arxiv.org/abs/2610.04269)|null|
|**2026-10-03**|**On the Steering Dimensionality of Refusal in Language Models**|Han Wang et.al.|[2610.04245](http://arxiv.org/abs/2610.04245)|null|
|**2026-10-02**|**DNAlign: Dynamic Null-Space Safe Alignment for LLMs**|Jisheng Dang et.al.|[2610.02844](http://arxiv.org/abs/2610.02844)|null|
|**2026-10-01**|**Scalable, Transferable Meta-network for Data Selection Requires a Different Loss (and Why the Obvious Choice is Problematic)**|Zilin Du et.al.|[2610.02092](http://arxiv.org/abs/2610.02092)|null|
|**2026-10-01**|**False Floors: LLM Safety Routing Evaluations Break Under Distribution Shift**|Amit Singh Bhatti et.al.|[2610.01535](http://arxiv.org/abs/2610.01535)|null|
|**2026-10-01**|**High-quality Data Do not Mean Safe! Poisoning LLMs after Data Selection**|Kaiyang Li et.al.|[2610.01367](http://arxiv.org/abs/2610.01367)|null|
|**2026-10-01**|**TRACE: Trajectory Return Attribution and Contrastive Erasure for Multi-Turn Safety**|Fengpeng Li et.al.|[2610.01323](http://arxiv.org/abs/2610.01323)|null|
|**2026-09-30**|**CodeMimicry: Exploiting Safety Generalization Lag in Large Language Models via Structured Code Completion**|Zhen Liang et.al.|[2609.39902](http://arxiv.org/abs/2609.39902)|null|
|**2026-10-05**|**Safety of Latent Communication in Multi-Agent Systems**|Muhammad Huzaifa et.al.|[2609.39788](http://arxiv.org/abs/2609.39788)|null|
|**2026-09-30**|**ShieldCLIP: Selective Safety Alignment for Harmful Content Mitigation in Multimodal Foundation Models**|Tobia Poppi et.al.|[2609.39688](http://arxiv.org/abs/2609.39688)|null|
|**2026-09-30**|**Faithful Dual-constrained Erasure for Robust LLM Safety Alignment**|Jiaqing Li et.al.|[2609.39279](http://arxiv.org/abs/2609.39279)|null|
|**2026-09-30**|**Refusals That Bend: Measuring and Predicting Task Malleability in Embodied VLM Planners**|Leo Y. Lin et.al.|[2609.38971](http://arxiv.org/abs/2609.38971)|null|
|**2026-09-29**|**The Geometry of Harmfulness in Multi-Turn Attacks**|Yelyzaveta et.al.|[2609.38389](http://arxiv.org/abs/2609.38389)|null|
|**2026-09-30**|**ACTR: Aligning Thoughts and Responses for Multilingual Safety in Reasoning LLMs**|Xianhui Zhang et.al.|[2609.37054](http://arxiv.org/abs/2609.37054)|null|
|**2026-09-29**|**Controlled Decoding Attacks on Black-Box LLMs**|Jesson Wang et.al.|[2609.36956](http://arxiv.org/abs/2609.36956)|null|
|**2026-09-29**|**Safer Content or Firmer Refusals? A Hybrid Perturbation Defense for Alignment under Harmful Fine-tuning**|Muhammad Zeeshan Akram et.al.|[2609.36862](http://arxiv.org/abs/2609.36862)|null|
|**2026-09-29**|**Does the Unsafe Gradient Survive a Conversation? On the Fragility of Gradient-Based Jailbreak Detection in Multi-Turn Dialogue**|Omar Sheta et.al.|[2609.36849](http://arxiv.org/abs/2609.36849)|null|
|**2026-09-28**|**Towards Mitigating Deceptive Safety Alignment in Large Reasoning Models**|Xiangyu Zhou et.al.|[2609.36254](http://arxiv.org/abs/2609.36254)|null|
|**2026-09-28**|**Raising the Bar for Chinese Adolescent LLM Safety: A Culturally-Grounded, Fine-Grained Benchmark**|Jinxiang Wang et.al.|[2609.35902](http://arxiv.org/abs/2609.35902)|null|
|**2026-09-26**|**Says Block, Still Acts: Why LLM Safety Judgments Fail to Govern Action in LLM Agents**|Dongsheng Chen et.al.|[2609.35870](http://arxiv.org/abs/2609.35870)|null|
|**2026-09-28**|**Reliability Engineering for AI Systems: Challenges, Methods, and Directions**|Rong Pan et.al.|[2609.35316](http://arxiv.org/abs/2609.35316)|null|
|**2026-09-28**|**ORPG: Reconciling Multiple Reward Objectives through Objective-wise Policy Gradients**|Shicheng Fang et.al.|[2609.34985](http://arxiv.org/abs/2609.34985)|null|
|**2026-09-28**|**See it, Say it, Sorted: Mechanistic Diagnosis and Parameter-Space Mitigation of Emergent Misalignment in LLMs**|Weiqiao Que et.al.|[2609.34970](http://arxiv.org/abs/2609.34970)|null|
|**2026-09-28**|**DeShortcut-Align: Decoupling Spurious Shortcuts for Robust Safety Alignment in Large Reasoning Models**|Qirui Liu et.al.|[2609.34896](http://arxiv.org/abs/2609.34896)|null|
|**2026-09-28**|**When Do Model Internals Help? Exploring the Role of Representation Engineering in LLM Safety**|Tianyi Guan et.al.|[2609.34771](http://arxiv.org/abs/2609.34771)|null|
|**2026-09-28**|**EOPSA: Efficient On-Policy Self-Distilled Safety Alignment**|Qirui Liu et.al.|[2609.34519](http://arxiv.org/abs/2609.34519)|null|
|**2026-09-29**|**How to Tame a Multi-Headed Hydra? Adaptive Multi-Category Safety Steering for Large Language Models**|Chenxi Wang et.al.|[2609.34514](http://arxiv.org/abs/2609.34514)|null|
|**2026-09-27**|**COGNIT-Guard: Calibrated Standalone Direct-Decision Guardrails with Heterogeneous CPU-NPU Confidence Cascading under Explicit Latency and False-Positive Constraints**|Hao Chen et.al.|[2609.33671](http://arxiv.org/abs/2609.33671)|null|
|**2026-09-27**|**AgentBoundary: Counterfactual Evaluation of Safety in Tool-Using LLM Agents**|Tianzhuo Yang et.al.|[2609.33658](http://arxiv.org/abs/2609.33658)|null|
|**2026-09-27**|**SafeMol: Dual-Modality Safety Alignment for Molecular Multimodal Models**|Xinmiao Wang et.al.|[2609.33640](http://arxiv.org/abs/2609.33640)|null|
|**2026-09-27**|**Safety Reconstructed: Generative Modeling via Masked Diffusion Builds Strong Safety Guardrails**|Gert Lek et.al.|[2609.33634](http://arxiv.org/abs/2609.33634)|null|
|**2026-09-27**|**LLMs Trust Their Own: Identity-Dependent Conformity in Multi-Agent Systems**|Liron Soffer et.al.|[2609.33495](http://arxiv.org/abs/2609.33495)|null|
|**2026-09-25**|**Why Jailbreaks Succeed in Diffusion Language Models: An Energy Landscape Analysis**|Thong Bach et.al.|[2609.30841](http://arxiv.org/abs/2609.30841)|null|
|**2026-09-25**|**Understanding the Role of Prompt Template in Knowledge Distillation for Safety Alignment**|Anjila Budathoki et.al.|[2609.30802](http://arxiv.org/abs/2609.30802)|null|
|**2026-09-24**|**Hallucination Neurons and Where to Find Them: An Investigation into the existence of Hallucination Neurons**|Huseyin Cavus et.al.|[2609.29781](http://arxiv.org/abs/2609.29781)|null|
|**2026-09-25**|**ArGuard Shared Task: Harmful Content Detection in Arabic Memes and LLM Prompts**|Firoj Alam et.al.|[2609.29349](http://arxiv.org/abs/2609.29349)|null|
|**2026-09-21**|**A $^2$ Safe: Counterfactual Evidence-Aligned Adaptive Agent Collaboration for Safe and Effective Visual Question Answering**|Quanxing Xu et.al.|[2609.24098](http://arxiv.org/abs/2609.24098)|null|
|**2026-09-20**|**On the Efficiency-Safety Dilemma in Large Reasoning Models**|Yifei Yang et.al.|[2609.23587](http://arxiv.org/abs/2609.23587)|null|
|**2026-09-19**|**Diversity-Guided Search-Based Testing of Large Language Model Applications**|Lev Sorokin et.al.|[2609.23209](http://arxiv.org/abs/2609.23209)|null|
|**2026-09-06**|**Causal Localization of the Refusal Direction in Audio Language Models**|Leonardo Haw-Yang Foo et.al.|[2609.22260](http://arxiv.org/abs/2609.22260)|null|
|**2026-09-02**|**The Effect of Quantization on Clinical Benchmarks: Accuracy and Safety Across Model Families**|Leonard Twagirayezu et.al.|[2609.22216](http://arxiv.org/abs/2609.22216)|null|
|**2026-09-17**|**SAGE: Safety-Aligned Gradient Enforcement for Human--Robot Collaboration**|Yisen Li et.al.|[2609.21130](http://arxiv.org/abs/2609.21130)|null|
|**2026-09-17**|**Origin Is All You Need: Provenance-Aware Transformers for Structural Trust-Boundary Separation**|Yuxuan Zhang et.al.|[2609.21088](http://arxiv.org/abs/2609.21088)|null|
|**2026-09-17**|**Local Sparsity Enables Unsupervised LLM Safety Detection**|Xin Chen et.al.|[2609.20129](http://arxiv.org/abs/2609.20129)|null|
|**2026-09-17**|**From Intent to Action: Benchmarking LLM Safety in Vehicle Voice Command Authorization**|Diba Afroze et.al.|[2609.19630](http://arxiv.org/abs/2609.19630)|null|
|**2026-09-18**|**The Role of Fine-grained Harm Signals in LLM Safety**|Soyeon Park et.al.|[2609.19366](http://arxiv.org/abs/2609.19366)|null|
|**2026-09-16**|**AUDITPLAN: Commit, Then Answer for Auditable Safety Alignment**|Sai Sri Pushpa Jampani et.al.|[2609.19325](http://arxiv.org/abs/2609.19325)|null|
|**2026-09-16**|**Beyond Routine Compliance: Cunning Data Cultivates Safety Vigilance in Large Language Models**|Youjia Wang et.al.|[2609.18515](http://arxiv.org/abs/2609.18515)|null|
|**2026-09-16**|**First Token Matters: Understanding Safety Collapse in Large Reasoning Models**|Yizheng Yang et.al.|[2609.18471](http://arxiv.org/abs/2609.18471)|null|
|**2026-09-14**|**Decoy Direction Optimization: A Post-Hoc Defense Against LLM Abliteration**|Aashiq Muhamed et.al.|[2609.16204](http://arxiv.org/abs/2609.16204)|null|
|**2026-09-02**|**ShieldVLA: Feasibility-Aware Safety Alignment for Vision-Language-Action Models**|Manan Tayal et.al.|[2609.13231](http://arxiv.org/abs/2609.13231)|null|
|**2026-09-11**|**SoK: Rethinking Jailbreaking in the Era of Agentic AI: Attacks, Defenses, and Practical Consideration**|Md Jueal Mia et.al.|[2609.12413](http://arxiv.org/abs/2609.12413)|null|
|**2026-09-10**|**RAG-Safety-Bench: Reliable Evaluation of Retrieval-Augmented LLM Safety**|Adithiyan Rajan Indira Saravanan et.al.|[2609.11758](http://arxiv.org/abs/2609.11758)|null|
|**2026-09-08**|**Understanding In-Context Multimodal Jailbreaks via Posterior Reweighting**|Xu Zhang et.al.|[2609.10613](http://arxiv.org/abs/2609.10613)|null|
|**2026-09-09**|**How Fragile Is Safety Alignment at Frontier Scale? A Single-Direction Attack on a 320B MoE**|Yi Shi et.al.|[2609.09793](http://arxiv.org/abs/2609.09793)|null|
|**2026-09-08**|**DuplexJail: Safety Alignment Breaks Under Spoken Interruption in Full-Duplex Models**|Jaechul Roh et.al.|[2609.09420](http://arxiv.org/abs/2609.09420)|null|
|**2026-09-08**|**Suan: Rectifying Direct Preference Safety Alignment in Large Language Models**|Oleksandr Cherednichenko et.al.|[2609.08634](http://arxiv.org/abs/2609.08634)|null|
|**2026-09-08**|**Structural Jailbreaks Generalize but Do Not Compound: A cross-provider and multilingual study of Involuntary In-Context Learning**|Tejasvi C. Addagada et.al.|[2609.08373](http://arxiv.org/abs/2609.08373)|null|
|**2026-09-08**|**Style Over Substance: Content-Invariant Wrappers Flip LLM Safety-Judge Verdicts**|Yongxi Zhou et.al.|[2609.08236](http://arxiv.org/abs/2609.08236)|null|
|**2026-09-08**|**Does Deeper Reasoning Compromise Alignment? Revealing and Mitigating of Alignment Collapse in Large Reasoning Models**|Yu-Hang Wu et.al.|[2609.08186](http://arxiv.org/abs/2609.08186)|null|
|**2026-09-07**|**The Oversight Gap: What LLM Safety Monitors Miss, and Why It Is Not Capability**|Xin Xu et.al.|[2609.07162](http://arxiv.org/abs/2609.07162)|null|
|**2026-09-05**|**Automatic Red Teaming for Implicit Vulnerabilities of Text-to-Image Models**|Chang Ma et.al.|[2609.06094](http://arxiv.org/abs/2609.06094)|null|
|**2026-09-05**|**SAFEGuard: Detect Optimization-Based Jailbreak Attacks Through Harmful Semantic Analysis and Fluency Measurement**|Quoc Viet Vo et.al.|[2609.05850](http://arxiv.org/abs/2609.05850)|null|
|**2026-09-05**|**Bait-and-Recover: Poisoning Internal Refusal Signals to Defend LLMs against White-Box Editing Jailbreaks**|Tian Gao et.al.|[2609.05794](http://arxiv.org/abs/2609.05794)|null|
|**2026-09-04**|**Uncensored Open-weight Models: Redistribution as the Persistence Layer**|10a Labs et.al.|[2609.05241](http://arxiv.org/abs/2609.05241)|null|
|**2026-09-04**|**TIER: Threat Implicitness Benchmark for Evaluating LLM Safety Behaviors**|Thu-Hien Trinh-Thi et.al.|[2609.05117](http://arxiv.org/abs/2609.05117)|null|
|**2026-09-03**|**Safety for Whom? Boundary-Aware Self-Distillation for Controlled LLM Safety Refusal**|Alejo López-Ávila et.al.|[2609.04482](http://arxiv.org/abs/2609.04482)|null|
|**2026-09-03**|**FLY-EVAL++: An Evidence-Driven Evaluation Protocol for Safety-Constrained Flight Prediction with Large Language Models**|Yalun Wu et.al.|[2609.04021](http://arxiv.org/abs/2609.04021)|null|
|**2026-09-04**|**IndicSafeEval: Safety Robustness of Large Language Models under Multilingual Persuasive Jailbreak Attacks**|Saikat Mondal et.al.|[2609.03781](http://arxiv.org/abs/2609.03781)|null|
|**2026-09-03**|**AlcaTRAz - Anchored Tree-Rule Defense Against Jailbreaks**|Jakub Reš et.al.|[2609.03693](http://arxiv.org/abs/2609.03693)|null|
|**2026-09-03**|**SafeRI: Recognition and Intervention for Token-Level Safety Intervention in Large Vision Language Models**|Caoyuan Ma et.al.|[2609.03544](http://arxiv.org/abs/2609.03544)|null|
|**2026-09-02**|**SafeEvolve: Harness-Policy Co-Evolution from Agent Experience for Safety Alignment**|Qinghua Mao et.al.|[2609.02786](http://arxiv.org/abs/2609.02786)|null|
|**2026-09-02**|**SEAL: Reinforcing Global Safety in Mixture-of-Experts through Shared Expert ALignment**|Qingyu Meng et.al.|[2609.02293](http://arxiv.org/abs/2609.02293)|null|
|**2026-09-02**|**ASCII Attack: Recontextualising Harmful Requests as Artistic Critique in Large Language Models**|Da Cheng Gu et.al.|[2609.02215](http://arxiv.org/abs/2609.02215)|null|
|**2026-09-01**|**SDARE-Bench: Evaluating Large Language Models on Conversational Stigma Detection and Response in Dyadic and Group Dialogue**|Stephanie Fong et.al.|[2609.01548](http://arxiv.org/abs/2609.01548)|null|
|**2026-09-01**|**When Safety Routing Breaks: Understanding Alignment Fragility under Benign Fine-Tuning**|Yitong Guo et.al.|[2609.01455](http://arxiv.org/abs/2609.01455)|null|
|**2026-09-01**|**Trust Your Guide Only When Certain: Uncertainty-Aware Sparse Alignment at Inference Time**|Zeen Zhu et.al.|[2609.00624](http://arxiv.org/abs/2609.00624)|null|
|**2026-08-31**|**Validity-Aware Jailbreak Evaluation for Large Language Models**|Qilong Wu et.al.|[2609.00498](http://arxiv.org/abs/2609.00498)|null|
|**2026-08-31**|**Beyond Token Positions: Safety Alignment Across Denoising Steps in Diffusion Language Models**|Guoli Wang et.al.|[2609.00495](http://arxiv.org/abs/2609.00495)|null|
|**2026-08-30**|**From Detection to Refusal: Safer LLMs via Circuit-Guided Weight Scaling**|Kuan-Lin Chu et.al.|[2609.00051](http://arxiv.org/abs/2609.00051)|null|
|**2026-08-31**|**You Shouldn't Have Asked: A Pragmatics-Inspired Taxonomy for Evaluating LLM Refusals**|Ruoxuan Li et.al.|[2608.30856](http://arxiv.org/abs/2608.30856)|null|
|**2026-08-31**|**ALTSTEER: Selective Safety Steering for Moving Beyond Hard Refusals to Constructive Alternatives**|Hoejoon Kwon et.al.|[2608.30197](http://arxiv.org/abs/2608.30197)|null|
|**2026-08-30**|**When Safety Speaks a Language: A Mechanistic Analysis of Safety-Language Identity Entanglement in LLMs**|Apoorva Upadhyaya et.al.|[2608.29936](http://arxiv.org/abs/2608.29936)|null|
|**2026-08-30**|**Guardrail-Agnostic Societal Bias Evaluation in Large Vision-Language Models**|Yusuke Hirota et.al.|[2608.29590](http://arxiv.org/abs/2608.29590)|null|
|**2026-08-30**|**Not Safe for All: Auditing the Dialect Penalty in Text-to-Image Safety Pipelines**|Minkyu Kim et.al.|[2608.29589](http://arxiv.org/abs/2608.29589)|null|
|**2026-08-29**|**Arabic Safety Alignment as Selective Refusal: An Empirical Study of SFT, DPO, and Guard Calibration**|Mohamad Zbib et.al.|[2608.29378](http://arxiv.org/abs/2608.29378)|null|
|**2026-08-31**|**LongGuard: Mechanistic Analysis and Training-Free Mitigation of Long-Context Failure in Safety Guardrails**|Ziyang Chen et.al.|[2608.27580](http://arxiv.org/abs/2608.27580)|null|
|**2026-08-27**|**Circuit Discovery Helps Detect LLM Jailbreaking: A Mechanistic Interpretability Study**|Paria Mehrbod et.al.|[2608.27504](http://arxiv.org/abs/2608.27504)|null|
|**2026-08-27**|**A Single Suffix to Break Them All: Basin-Aware Jailbreaks for Merged Model Families**|Yu Zhe et.al.|[2608.26506](http://arxiv.org/abs/2608.26506)|null|
|**2026-08-26**|**NeuronFuzz: Safety Neuron Guided Fuzzing for LLM Safety Evaluation**|Zhiyuan Xu et.al.|[2608.26222](http://arxiv.org/abs/2608.26222)|null|
|**2026-08-26**|**MMJailBench: A Factorized Benchmark for Disentangling Multimodal Jailbreak Vulnerabilities**|Tianshi Wang et.al.|[2608.25490](http://arxiv.org/abs/2608.25490)|null|
|**2026-08-25**|**Neurosymbolic Alignment for Physiologically-Safe Clinical Language Models**|Abdulhady Abas Abdullah et.al.|[2608.24534](http://arxiv.org/abs/2608.24534)|null|
|**2026-09-09**|**'Ghaib in Translation' aka Unseen Harm: Measuring Cross-Script Safety Inconsistency with 'Missed-in-Urdu' Scores in LLM Hate Speech Detection**|Fawzia Zehra et.al.|[2608.24191](http://arxiv.org/abs/2608.24191)|null|
|**2026-08-25**|**NeuronGuard: Robust LLM Safety Alignment via Ablation-Aware Safety Signal Redistribution**|Anjun Gao et.al.|[2608.23959](http://arxiv.org/abs/2608.23959)|null|
|**2026-08-23**|**Who Pays More for Safety? Measuring the Disparate Cost of Safety Alignment across Languages**|Chanwoong Yoon et.al.|[2608.22490](http://arxiv.org/abs/2608.22490)|null|
|**2026-08-23**|**Register Shifts Break LLM Safety: A Bengali Benchmark with Culturally Grounded Harms**|Naymul Islam et.al.|[2608.22335](http://arxiv.org/abs/2608.22335)|null|
|**2026-08-23**|**Text-Anchored Semantic Perturbations for Transferable Jailbreak Attacks on Multimodal Large Language Models**|Wenyun Li et.al.|[2608.22312](http://arxiv.org/abs/2608.22312)|null|
|**2026-08-22**|**Redteaming Leading Arabic LLMs with ASAS**|Fidaa Abed et.al.|[2608.21985](http://arxiv.org/abs/2608.21985)|null|
|**2026-08-22**|**BanglaVeilGuard: Cross-Script Safety Benchmarking and Lightweight Guardrails for Bangla Large Language Models**|Md. Rakibul Hassan et.al.|[2608.21880](http://arxiv.org/abs/2608.21880)|null|
|**2026-08-22**|**No One Model Catches Every Harm: Benchmarking Content Moderation Across Safety Scenarios**|Afshin Orojlooyjadid et.al.|[2608.21775](http://arxiv.org/abs/2608.21775)|null|
|**2026-08-22**|**Adaptive Multilevel Twisted Sequential Monte Carlo for Rare Events Estimation in Language Models**|Zixuan Liu et.al.|[2608.21736](http://arxiv.org/abs/2608.21736)|null|
|**2026-08-21**|**CLEAR: Continuous Latent Adapter Routing for Utility-Preserving LLM Safety Alignment**|Chengxiao Wang et.al.|[2608.21278](http://arxiv.org/abs/2608.21278)|null|
|**2026-08-21**|**ReFrame: Evidence-Guided Test-Time Safety Alignment in Multimodal Large Language Models**|Wenzheng Jiang et.al.|[2608.21100](http://arxiv.org/abs/2608.21100)|null|
|**2026-08-21**|**Certified Multi-Turn Robustness for LLM Safety via Compositional Bounds and Safety Persistence**|Yang Liu et.al.|[2608.20820](http://arxiv.org/abs/2608.20820)|null|
|**2026-08-20**|**aiXamine: Unified Black-Box Evaluation of Cross-Dimensional Trade-offs in LLM Safety, Security, and Privacy**|Fatih Deniz et.al.|[2608.20554](http://arxiv.org/abs/2608.20554)|null|
|**2026-08-20**|**SafeBranch: Branch-Pair Safety Alignment for Embodied Agents**|Hyunse Lee et.al.|[2608.19729](http://arxiv.org/abs/2608.19729)|null|
|**2026-08-20**|**Enforcing LLM Safety through DMD-based Classification of Prompt-Response Embedding Dynamics**|Mohamed Akrout et.al.|[2608.19579](http://arxiv.org/abs/2608.19579)|null|
|**2026-08-19**|**When Safety Overrides Vision: Exploring Dynamics between Vision Influence and Safety Alignment in Vision-Language Models**|Mehak Gupta et.al.|[2608.18628](http://arxiv.org/abs/2608.18628)|null|
|**2026-07-26**|**Safety Alignment Illusion: The Cross-Lingual Safety Gap in LLMs**|Namya Bhatnagar et.al.|[2608.18131](http://arxiv.org/abs/2608.18131)|null|
|**2026-08-18**|**MobileWorldSafety: Benchmarking GUI Agent Safety Against Environmental Injection Attacks in Android Apps**|Sujin Chen et.al.|[2608.17659](http://arxiv.org/abs/2608.17659)|null|
|**2026-08-18**|**Fair ASR: Re-Evaluating Black-Box Jailbreaks under Shared Target-Call Budgets**|Zhida He et.al.|[2608.17360](http://arxiv.org/abs/2608.17360)|null|
|**2026-08-17**|**Fool's Gold: Defensive Deception Against Safety-Removal Attacks on Open-Weight Models**|Mark Russinovich et.al.|[2608.17202](http://arxiv.org/abs/2608.17202)|null|
|**2026-08-17**|**BabelSteering: Multilingual Safety Alignment via English Steering Vectors**|Emma V. Stein et.al.|[2608.16577](http://arxiv.org/abs/2608.16577)|null|
|**2026-07-29**|**DUET: Dual-Teacher On-Policy Distillation via Same-Weight Disagreement for Prohibition Compliance**|Zihan Li et.al.|[2608.14644](http://arxiv.org/abs/2608.14644)|null|
|**2026-08-14**|**Tripwire: Triggering Aligned Refusal via Statistically Certified Safety Neurons**|Wei Zhao et.al.|[2608.14392](http://arxiv.org/abs/2608.14392)|null|
|**2026-08-13**|**Refusing Intent, Not Form: Wrapper-Based Intent-Group Supervision for LLM Safety**|Ping Wu et.al.|[2608.13304](http://arxiv.org/abs/2608.13304)|null|
|**2026-08-13**|**HiRoute: Hierarchical Routed Prompt Tuning for Safety Alignment of Large Language Models**|Fangzhou Chen et.al.|[2608.12821](http://arxiv.org/abs/2608.12821)|null|
|**2026-07-21**|**Don't Want Your LLM to Recommend Nuclear Strike? Try Asking It in Japanese**|Rian Touchent et.al.|[2608.12373](http://arxiv.org/abs/2608.12373)|null|
|**2026-08-12**|**Making Your LLMs More Objective: Stabilizing LLM Safety Behavior Across Traits with Trait-Invariant Safety Tuning**|Lang Cao et.al.|[2608.11705](http://arxiv.org/abs/2608.11705)|null|
|**2026-08-12**|**Localizing Safety Alignment: MLP Layers and Mid-Network Blocks Encode Refusal Behavior in Large Language Models**|Mingyu Zong et.al.|[2608.11583](http://arxiv.org/abs/2608.11583)|null|
|**2026-08-11**|**Agent Safety Should Be a Runtime Contract**|Albus W. Ng et.al.|[2608.11274](http://arxiv.org/abs/2608.11274)|null|
|**2026-08-11**|**From Interpretability to Control: Insights from Six Years of the TrustNLP Workshop**|Rahul Gupta et.al.|[2608.11171](http://arxiv.org/abs/2608.11171)|null|
|**2026-08-11**|**The Illusion of Cross-Lingual Safety in Low-Resource Languages**|Abigail Oppong et.al.|[2608.11146](http://arxiv.org/abs/2608.11146)|null|
|**2026-08-11**|**ProbGuard: Calibrated Safety Risk Estimation from LLM Output Distributions**|Xinzhe Huang et.al.|[2608.10621](http://arxiv.org/abs/2608.10621)|null|
|**2026-08-11**|**SafeCap: Improving LVLM Safety with Image Captioning Reinforcement Learning**|Caoyuan Ma et.al.|[2608.10513](http://arxiv.org/abs/2608.10513)|null|
|**2026-08-11**|**Decoding-Level Taboo: A Diagnostic Stress Test for LLM Robustness**|Tadanobu Chuyo Kamijo et.al.|[2608.09900](http://arxiv.org/abs/2608.09900)|null|
|**2026-08-10**|**Pragmatic Attack Surface: Vulnerabilities of Implicit Context in Large Language Models**|Bocheng Chen et.al.|[2608.09551](http://arxiv.org/abs/2608.09551)|null|
|**2026-08-10**|**Dual-Adversarial Safety Alignment: Cultivating Intrinsic Threat Comprehension in LRMs**|Hongli Shen et.al.|[2608.09542](http://arxiv.org/abs/2608.09542)|null|
|**2026-08-13**|**DREAM Technical Report**|Bin Zhang et.al.|[2608.09408](http://arxiv.org/abs/2608.09408)|null|
|**2026-08-09**|**When Skills Meet Safety: Benchmarking and Characterizing the Adaptive Jailbreak Robustness of Skill-Merged LLMs**|Yu Ma et.al.|[2608.08542](http://arxiv.org/abs/2608.08542)|null|
|**2026-08-09**|**HoloAegis: Frozen Representation, Topological Inference: Minimally Parametric Safety Manifolds for Zero-Shot LLM Guardrails**|Tak Ho Alex Li et.al.|[2608.08485](http://arxiv.org/abs/2608.08485)|null|
|**2026-08-09**|**Yesterday's Shield, Today's Spear: A Self-Evolving Safety Guardrail in Production**|Cong Ming et.al.|[2608.08471](http://arxiv.org/abs/2608.08471)|null|
|**2026-08-18**|**Decided Upstream, Written Late: Locating and Pricing the Cross-Lingual Refusal Circuit of a Multilingual MoE**|Ramakrishna P. Kompella et.al.|[2608.08032](http://arxiv.org/abs/2608.08032)|null|
|**2026-08-07**|**Diffusion LLMs as Targets and Adversaries: Mechanistic Safety Exploits**|Elena Dumitrescu et.al.|[2608.07430](http://arxiv.org/abs/2608.07430)|null|
|**2026-08-11**|**ECHO: A Locally-Deployable Agentic Health Assistant with Temporal Memory, Safety Guardrails, and Speech Assessment**|Abdulkadir Külçe et.al.|[2608.06110](http://arxiv.org/abs/2608.06110)|null|
|**2026-08-05**|**Mood Matters: How Syntactic Sensitivity Undermines Safety Alignment**|Alina Klerings et.al.|[2608.05409](http://arxiv.org/abs/2608.05409)|null|
|**2026-08-05**|**Item Response Theory for AI Safety**|Joshua Fonseca Rivera et.al.|[2608.05086](http://arxiv.org/abs/2608.05086)|null|
|**2026-08-05**|**DelusionEval: Measuring Delusion-Linked Behaviors in AI Chatbots**|Jared Moore et.al.|[2608.05004](http://arxiv.org/abs/2608.05004)|null|
|**2026-08-05**|**Social Pressure Breaks Majority Voting in LLM Safety Panels**|Yibo Hu et.al.|[2608.04415](http://arxiv.org/abs/2608.04415)|null|
|**2026-08-05**|**DataRx: Missingness-Aware Sampling for Safer Large Language Model Task-Specific Fine-Tuning**|Junbo Zhang et.al.|[2608.04322](http://arxiv.org/abs/2608.04322)|null|
|**2026-08-04**|**Robust General Utility for Reinforcement Learning**|Zixuan Liu et.al.|[2608.03562](http://arxiv.org/abs/2608.03562)|null|
|**2026-08-04**|**Cross-Lingual Bias in Large Language Models: A Comparative Analysis of English and Swahili**|Ruolei Zhang et.al.|[2608.03532](http://arxiv.org/abs/2608.03532)|null|
|**2026-08-03**|**Aligned in Form, Not in Meaning: The Comprehension - Containment Decoupling of LLM Safety in Low-Resource Bangla Derogatory Speech**|Shadab Bin Habib et.al.|[2608.02941](http://arxiv.org/abs/2608.02941)|null|
|**2026-08-05**|**A Blind Spot in Alignment: Quantifying Biosecurity Risks in Large Language Models**|Shu Quan et.al.|[2608.02684](http://arxiv.org/abs/2608.02684)|null|
|**2026-08-03**|**Safety in Batches? Understanding and Mitigating Safety Failures in Batch Prompting**|Kihyun Kim et.al.|[2608.02681](http://arxiv.org/abs/2608.02681)|null|
|**2026-08-01**|**Single Canonical Prompts Underestimate LLM Safety's Surface-Form Sensitivity**|Yongxi Zhou et.al.|[2608.02665](http://arxiv.org/abs/2608.02665)|null|
|**2026-08-03**|**EduZone: A Framework for Evaluating LLM Safety for K-12 Students and Teachers**|Junyeong Park et.al.|[2608.02024](http://arxiv.org/abs/2608.02024)|null|
|**2026-08-02**|**No Single Neuron of Failure: Distributed Safety Alignment Against White-Box Attacks**|Simiao Xie et.al.|[2608.01414](http://arxiv.org/abs/2608.01414)|null|
|**2026-07-23**|**Trustworthiness Costs of Domain Adaptation in Small Language Models:A Cross-Architecture Empirical Study**|Ramesh B. Paramkusham et.al.|[2608.00042](http://arxiv.org/abs/2608.00042)|null|
|**2026-07-31**|**Don't Mix Rewards, Mix Policies: Policy Decomposition and Optimization for Multi-Reward RL**|Ruiming Liang et.al.|[2607.29246](http://arxiv.org/abs/2607.29246)|null|
|**2026-08-11**|**SafeNexus: Discovering and Steering Modality-Universal Safety Neurons in MLLMs**|Jian Yu et.al.|[2607.28969](http://arxiv.org/abs/2607.28969)|null|
|**2026-07-30**|**Inducing language models to assert their own consciousness restores human beliefs and values**|Junsol Kim et.al.|[2607.28607](http://arxiv.org/abs/2607.28607)|null|
|**2026-07-30**|**One Anchor for All: Unified Multilingual and Multimodal Safety Alignment for LVLMs**|Enyi Shi et.al.|[2607.27917](http://arxiv.org/abs/2607.27917)|null|
|**2026-08-05**|**Compliance2LoRA: Personalizable On-Demand Safety Alignment on Arbitrary Policy Subsets via Hypernetwork-Generated LoRA Adapters**|Pankayaraj Pathmanathan et.al.|[2607.27594](http://arxiv.org/abs/2607.27594)|null|
|**2026-07-29**|**On-Policy Distillation for LLM Safety: A Routing Approach to Template-Robust Realignment**|Yongjian Guo et.al.|[2607.27081](http://arxiv.org/abs/2607.27081)|null|
|**2026-07-29**|**Prosody-driven Jailbreaks in Audio LLMs: A Controlled Study and Mechanistic Analysis**|Jiachen Qian et.al.|[2607.26541](http://arxiv.org/abs/2607.26541)|null|
|**2026-07-28**|**GPT-Red: Automated Red Teaming via Self-Play at Scale**|Eric Wallace et.al.|[2607.26115](http://arxiv.org/abs/2607.26115)|null|
|**2026-07-27**|**TYPO: Instruction-Dense Visual Jailbreaks against Commercial Closed-Source Image-Generation Models**|Meng Xie et.al.|[2607.24897](http://arxiv.org/abs/2607.24897)|null|
|**2026-08-13**|**Do LLMs Know Their Vulnerable Scenarios?**|Ziheng Peng et.al.|[2607.23496](http://arxiv.org/abs/2607.23496)|null|
|**2026-07-25**|**Mask2Shield: Strengthening LLM Safety against Neuron-Pruning Attacks**|Ying JinCheng et.al.|[2607.23015](http://arxiv.org/abs/2607.23015)|null|
|**2026-07-26**|**V-DEAL: Diagnosing Video Safety De-Calibration as an Understanding-Refusal Coupling Failure**|Zhetong Zhang et.al.|[2607.21151](http://arxiv.org/abs/2607.21151)|null|
|**2026-07-22**|**Geometric Configurations of Perturbed Jailbreak Prompts**|Lynn Delcon et.al.|[2607.20581](http://arxiv.org/abs/2607.20581)|null|
|**2026-07-22**|**DARWIN: Evolving Jailbreak Adversary and Guardrail for LLM Safety Evaluation and Protection**|Weiwei Qi et.al.|[2607.19829](http://arxiv.org/abs/2607.19829)|null|
|**2026-07-20**|**JailMeter: An Evidence-Based Evaluation Framework for Jailbreak Attacks on Large Language Models**|Qingjia Huang et.al.|[2607.19424](http://arxiv.org/abs/2607.19424)|null|
|**2026-07-21**|**Mark, Don't Erase: Token Inoculation for Dual-Use Knowledge in LLMs**|Seunghyun Lee et.al.|[2607.18639](http://arxiv.org/abs/2607.18639)|null|
|**2026-07-20**|**Operational Hallucination and Safety Drift in AI Agents**|Shasha Yu et.al.|[2607.18366](http://arxiv.org/abs/2607.18366)|null|
|**2026-07-19**|**How Jailbreak Attacks Inform Safety Alignment: A Defender-Centric, Shapley-Based Evaluation of Jailbreak Contributions**|Yukai Zhou et.al.|[2607.17152](http://arxiv.org/abs/2607.17152)|null|
|**2026-06-26**|**TRACE: Trajectory-Based Safety Patch Learning for LLM Post-Training Realignment**|Changyue Li et.al.|[2607.16242](http://arxiv.org/abs/2607.16242)|null|
|**2026-07-17**|**Refusal is Not Safety! Benchmarking Latent Safety Risks of LLM-Driven Content Humorization**|Yu Cui et.al.|[2607.15977](http://arxiv.org/abs/2607.15977)|null|
|**2026-07-16**|**DataShield: Uncovering Risky Fine-Tuning Data Across LLMs Through Consensus Subspace Alignment**|Zefeng Wu et.al.|[2607.15081](http://arxiv.org/abs/2607.15081)|null|
|**2026-07-15**|**ToolAlignBench: Investigating Alignment Conflicts in Tool-Calling Enabled LLMs**|Aryan Keluskar et.al.|[2607.14285](http://arxiv.org/abs/2607.14285)|null|
|**2026-07-15**|**Protective Capacity Hallucination: When Large Language Models Claim Nonexistent Capabilities**|Eunna Lee et.al.|[2607.13596](http://arxiv.org/abs/2607.13596)|null|
|**2026-07-13**|**Securing LLMs in the Wild: Privacy and Security Challenges at the Edge**|Ren-Yi Huang et.al.|[2607.13088](http://arxiv.org/abs/2607.13088)|null|
|**2026-05-06**|**Ask Before You Diagnose: Safe-Psych, a Sequential Evaluation Benchmark for LLMs in Psychiatry**|Oriana Presacan et.al.|[2607.13036](http://arxiv.org/abs/2607.13036)|null|
|**2026-07-14**|**PVDetector: Detecting Prompt Injection Attacks on Purpose-Specific LLM Agents through Policy-Violation Concept Analysis**|Junhui Wang et.al.|[2607.12624](http://arxiv.org/abs/2607.12624)|null|
|**2026-07-13**|**HyperSafe: Inference-Time Safety Recovery for Fine-Tuned Language Models**|Aznaur Aliev et.al.|[2607.11475](http://arxiv.org/abs/2607.11475)|null|
|**2026-07-13**|**The Paternalistic Filter: Epistemic Injustice and Differential Refusal in LLM-Mediated History Education for Marginalized Romanian Students**|Alexis Popovici et.al.|[2607.11292](http://arxiv.org/abs/2607.11292)|null|
|**2026-07-13**|**AMT-X: Phase-Structured Multi-Turn Red-Teaming with Checklist-Gated Evaluation**|Yi Ting Shen et.al.|[2607.11151](http://arxiv.org/abs/2607.11151)|null|
|**2026-07-11**|**Minionese: Comprehensive Benchmark and Mechanistic Study of Multilingual LLM Safety**|Chigozirim Ifebi et.al.|[2607.10112](http://arxiv.org/abs/2607.10112)|null|
|**2026-07-09**|**Trivial Prompt Reframing Bypasses Safety Guardrails in Googleś MedGemma-4B**|Avi-ad Avraam Buskila et.al.|[2607.09804](http://arxiv.org/abs/2607.09804)|null|
|**2026-06-20**|**Safe responses matter: Output-aware safety guardrail mitigate over-refusal in MLLMs**|Jiayi Li et.al.|[2607.09697](http://arxiv.org/abs/2607.09697)|null|
|**2026-07-08**|**Efficient Safety Alignment of Language Models via Latent Personality Traits**|Mohamed Amine Merzouk et.al.|[2607.07918](http://arxiv.org/abs/2607.07918)|null|
|**2026-07-08**|**Predicting LLM Safety Before Release by Simulating Deployment**|Marcus Williams et.al.|[2607.07184](http://arxiv.org/abs/2607.07184)|null|
|**2026-07-08**|**Operational Reframing and Approval-Framed Delegation in Multi-Agent LLM Safety**|Lifei Liu et.al.|[2607.07097](http://arxiv.org/abs/2607.07097)|null|
|**2026-07-07**|**DT-Guard: Intent-Driven Reasoning-Active Training for Reasoning-Free LLM Safety Guardrail**|He Liu et.al.|[2607.06326](http://arxiv.org/abs/2607.06326)|null|
|**2026-07-06**|**Toward Trustworthy Large Language Model Agents in Healthcare**|Hadi Hasan et.al.|[2607.05055](http://arxiv.org/abs/2607.05055)|null|
|**2026-07-06**|**Retroactive Chain-of-Thought (RetroCoT): Forensic Reconstruction Prompts as a Safety Diagnostic Across Model Generations**|Samira Hajizadeh et.al.|[2607.04645](http://arxiv.org/abs/2607.04645)|null|
|**2026-07-03**|**Best-of-Better- $N$ : Generating Pre-Aligned Responses with In-Context Learning**|Eric Lei et.al.|[2607.03453](http://arxiv.org/abs/2607.03453)|null|
|**2026-07-03**|**Silicon Sampling via Cross-Survey Transfer**|Chan-Tung Ku et.al.|[2607.03091](http://arxiv.org/abs/2607.03091)|null|
|**2026-07-03**|**Overloading Large Vision-Language Models for Jailbreaking**|Haoyu Zhang et.al.|[2607.02961](http://arxiv.org/abs/2607.02961)|null|
|**2026-07-03**|**Oyster-II: Reinforcement Learning for Constructive Safety Alignment in Large Language Models**|Jiyang Guan et.al.|[2607.02914](http://arxiv.org/abs/2607.02914)|null|
|**2026-07-07**|**Not All Refusals Are Equal: How Safety Alignment Fails Cybersecurity at Scale**|Vadym Hadetskyi et.al.|[2607.02714](http://arxiv.org/abs/2607.02714)|null|
|**2026-07-02**|**Behind the Refusal: Determining Guardrail Activation via Behavioral Monitoring**|William Hackett et.al.|[2607.02121](http://arxiv.org/abs/2607.02121)|null|
|**2026-07-01**|**Cognitive Firewall: A Proactive, Zero-Trust, Multi-Gate Framework for LLM Safety**|Michele Guida et.al.|[2607.01277](http://arxiv.org/abs/2607.01277)|null|
|**2026-05-01**|**Breaking Safety at the Token Boundary: How BPE Tokenization Creates Exploitable Gaps in LLM Alignment**|Tung-Ling Li et.al.|[2607.01239](http://arxiv.org/abs/2607.01239)|null|
|**2026-07-08**|**HARC: Coupling Harmfulness and Refusal Directions for Robust Safety Alignment**|Shei Pern Chua et.al.|[2607.00572](http://arxiv.org/abs/2607.00572)|null|
|**2026-07-01**|**The Illusion of High Utility in Safety Alignment of Text-to-Image Diffusion Models**|Adeel Yousaf et.al.|[2607.00402](http://arxiv.org/abs/2607.00402)|null|
|**2026-06-30**|**Optimization Algorithms for Joint OFDM Waveform Design and RIS Configuration in 6G Networks: From Convex Relaxation to Foundation Models**|Ahmet Kaplan et.al.|[2606.31334](http://arxiv.org/abs/2606.31334)|null|
|**2026-07-31**|**EvalSafetyGap: A Hybrid Survey and Conceptual Framework for LLM Evaluation-Safety Failures**|Buğra Alperen Uluırmak et.al.|[2606.30219](http://arxiv.org/abs/2606.30219)|null|
|**2026-06-28**|**An Empirical Evaluation of Prompt Injection Vulnerabilities in Large Language Models Across Multilingual and Obfuscated Attack Scenarios**|Caglar Uysal et.al.|[2606.29602](http://arxiv.org/abs/2606.29602)|null|
|**2026-07-15**|**The Joint Effect of Quantization and Sampling Temperature on LLM Safety Alignment: A Factorial Analysis**|Hari Prasad et.al.|[2606.29581](http://arxiv.org/abs/2606.29581)|null|
|**2026-05-26**|**When Medical Safety Alignment Fails: A Benchmark for Evaluating LLMs on High-Risk Medical Queries**|Yige Li et.al.|[2606.28332](http://arxiv.org/abs/2606.28332)|null|
|**2026-06-29**|**Robust Harmful Features Under Jailbreak Attacks: Mechanistic Evidence from Attention Head Specialization in Large Language Models**|Yanchen Yin et.al.|[2606.28153](http://arxiv.org/abs/2606.28153)|null|
|**2026-06-25**|**Paved with True Intents: Intent-Aware Training Improves LLM Safety Classification Across Training Regimes**|Jeremias Ferrao et.al.|[2606.27210](http://arxiv.org/abs/2606.27210)|null|
|**2026-06-25**|**Do Safety Guardrails Need to Reason? LeanGuard: A Fast and Light Approach for Robust Moderation**|Dongbin Na et.al.|[2606.26686](http://arxiv.org/abs/2606.26686)|null|
|**2026-06-24**|**RAS: Measuring LLM Safety Through Refusal Alignment**|Chang-Chieh Huang et.al.|[2606.25750](http://arxiv.org/abs/2606.25750)|null|
|**2026-06-26**|**MedGuards: Multi-Agent System for Reliable Medical Error Detection and Correction**|Congbo Ma et.al.|[2606.25651](http://arxiv.org/abs/2606.25651)|null|
|**2026-06-24**|**PolicyAlign: Direct Policy-Based Safety Alignment for Large Language Models**|Chang Wu et.al.|[2606.25442](http://arxiv.org/abs/2606.25442)|null|
|**2026-06-24**|**A Survey of Toxicity Detection and Mitigation Strategies for Multilingual Language Models**|Soham Dan et.al.|[2606.25380](http://arxiv.org/abs/2606.25380)|null|
|**2026-07-01**|**One Year Later...The Harms Persist, But So Do We!**|Annika Marie Schoene et.al.|[2606.23884](http://arxiv.org/abs/2606.23884)|null|
|**2026-06-23**|**Affective AI Safety: The Missing Piece in LLM Safety**|Carolin Ifländer et.al.|[2606.23380](http://arxiv.org/abs/2606.23380)|null|
|**2026-06-22**|**IndicGuard: A Multilingual Safety Guard Model and Dataset for Indic Languages**|Parth Bramhecha et.al.|[2606.22841](http://arxiv.org/abs/2606.22841)|null|
|**2026-06-30**|**The Geometry of Refusal: Linear Instability in Safety-Aligned LLMs**|Shivam Ratnakar et.al.|[2606.22686](http://arxiv.org/abs/2606.22686)|null|
|**2026-06-21**|**AgentLens: Interpretable Safety Steering via Mechanistic Subspaces for Multi-Turn Coding Agent**|Weidi Luo et.al.|[2606.22673](http://arxiv.org/abs/2606.22673)|null|
|**2026-06-19**|**AOR-Bench: Do Large Audio Language Models Over-Refuse Pseudo-Harmful Queries?**|Jiaxi Yang et.al.|[2606.21147](http://arxiv.org/abs/2606.21147)|null|
|**2026-06-18**|**What Do Safety-Aligned LLMs Learn From Mixed Compliance Demonstrations?**|Sihui Dai et.al.|[2606.20508](http://arxiv.org/abs/2606.20508)|null|
|**2026-07-07**|**When Lower Privileges Suffice: Investigating Over-Privileged Tool Selection in LLM Agents**|Kaiyue Yang et.al.|[2606.20023](http://arxiv.org/abs/2606.20023)|null|
|**2026-06-24**|**FinRED: An Expert-Guided Benchmark Generation and Evaluation Framework for Financial LLM Red-Teaming**|Chaeyun Kim et.al.|[2606.19887](http://arxiv.org/abs/2606.19887)|null|
|**2026-06-17**|**Beyond Safe Data: Pretraining-Stage Alignment with Regular Safety Reflection**|Jinhan Li et.al.|[2606.19168](http://arxiv.org/abs/2606.19168)|null|
|**2026-06-17**|**ROBOSHACKLES: A Safety Dataset for Human-Injury Prevention in Embodied Foundation Models**|Zhuowen Yin et.al.|[2606.18632](http://arxiv.org/abs/2606.18632)|null|
|**2026-06-16**|**AnchorKV: Safety-Aware KV Cache Compression via Soft Penalty with a Refusal Anchor**|Ning Ni et.al.|[2606.17872](http://arxiv.org/abs/2606.17872)|null|
|**2026-06-16**|**Evaluating Second-Order Bias of LLMs Through Epistemic Entitlement**|Ramaravind Kommiya Mothilal et.al.|[2606.17506](http://arxiv.org/abs/2606.17506)|null|
|**2026-06-15**|**Pulling The REINS: Training-Free Safety Alignment of Video Diffusion Models via Representation Steering**|Rohit Kundu et.al.|[2606.17257](http://arxiv.org/abs/2606.17257)|null|
|**2026-06-15**|**Greed Is Learned: Visible Incentives as Reward-Hacking Triggers**|Tong Che et.al.|[2606.16914](http://arxiv.org/abs/2606.16914)|null|
|**2026-06-15**|**Adaptive and Explicit safe: Triggering Latent Safety Awareness in Large Reasoning Models**|Ke Miao et.al.|[2606.16808](http://arxiv.org/abs/2606.16808)|null|
|**2026-06-15**|**DoubtProbe: Black-Box Jailbreak Defense via Structural Verification and Semantic Auditing**|Xuanyu Yin et.al.|[2606.16527](http://arxiv.org/abs/2606.16527)|null|
|**2026-07-06**|**From Refusal Geometry to Safety Geometry: Harmfulness--Refusal Coupling under Dynamic Adversarial Fine-Tuning**|Wenhao Lan et.al.|[2606.16349](http://arxiv.org/abs/2606.16349)|null|
|**2026-06-14**|**SACE: Concept Erasure at the Semantic Singularity in Visual Autoregressive Models**|Siya Yang et.al.|[2606.15819](http://arxiv.org/abs/2606.15819)|null|
|**2026-06-16**|**Greedy Coordinate Diffusion: Effective and Semantically Coherent Adversarial Attacks via Diffusion Guidance**|Bohdan Turbal et.al.|[2606.15531](http://arxiv.org/abs/2606.15531)|null|
|**2026-06-13**|**CHILLGuard: Towards Fine-Grained Chinese LLM Safety Guardrail with Scalable Data Construction and Model-aware Preference Alignment**|Wenbo Yu et.al.|[2606.15396](http://arxiv.org/abs/2606.15396)|null|
|**2026-06-11**|**FreoStream:Enhancing Stream Guardrails via Future-Aware Reasoning and Safety-Aligned Optimization**|Jianwei Wang et.al.|[2606.13737](http://arxiv.org/abs/2606.13737)|null|
|**2026-06-10**|**ALIGNBEAM : Inference-Time Alignment Transfer via Cross-Vocabulary Logit Mixing**|Chirag Chawla et.al.|[2606.12342](http://arxiv.org/abs/2606.12342)|null|
|**2026-06-10**|**Grammar-Constrained Decoding Can Jailbreak LLMs into Generating Malicious Code**|Yitong Zhang et.al.|[2606.11817](http://arxiv.org/abs/2606.11817)|null|
|**2026-06-10**|**Acoda: Adversarial Code Obfuscation for Defending against LLM-based Analysis**|Hongzhou Rao et.al.|[2606.11755](http://arxiv.org/abs/2606.11755)|null|
|**2026-06-09**|**Risk Under Pressure: Compute-Aware Evaluation of Adversarial Robustness in Language Models**|Malikeh Ehghaghi et.al.|[2606.11409](http://arxiv.org/abs/2606.11409)|null|
|**2026-06-09**|**Scenario-based Probing and Steering Cultural Values in Large Language Models--Extended Version**|Trung Duc Anh Dang et.al.|[2606.11399](http://arxiv.org/abs/2606.11399)|null|
|**2026-06-09**|**Schützen: Evaluating LLM Safety in Bulgarian and German Contexts**|Kiril Georgiev et.al.|[2606.11316](http://arxiv.org/abs/2606.11316)|null|
|**2026-06-14**|**Act on What You See: Unlocking Safe Social Navigation in Vision-Language-Action Models**|Qingzi Wang et.al.|[2606.10495](http://arxiv.org/abs/2606.10495)|null|
|**2026-06-03**|**PreAct-Bench: Benchmarking Predictive Monitoring in LLMs**|Hainiu Xu et.al.|[2606.09890](http://arxiv.org/abs/2606.09890)|null|
|**2026-06-01**|**Two to Tango: Coupled Task-Reference Selection for Safe LLM Fine-tuning**|Xinrui Chen et.al.|[2606.09866](http://arxiv.org/abs/2606.09866)|null|
|**2026-06-01**|**Alignment Collapse Under KV Cache Quantization: Diagnosis and Mitigation**|Bruce Changlong Xu et.al.|[2606.09864](http://arxiv.org/abs/2606.09864)|null|
|**2026-04-26**|**The Interlocutor Effect: Why LLMs Leak More Personal Data to Agents Than Humans**|Faouzi El Yagoubi et.al.|[2606.09844](http://arxiv.org/abs/2606.09844)|null|
|**2026-06-08**|**Distilling Safe LLM Systems via Soft Prompts for On Device Settings**|Motasem Alfarra et.al.|[2606.09388](http://arxiv.org/abs/2606.09388)|null|
|**2026-06-22**|**Culturally-Adapted Red-Teaming Across East and Southeast Asian Contexts: A Methodological and Comparative Analysis**|Hyeji Choi et.al.|[2606.09178](http://arxiv.org/abs/2606.09178)|null|
|**2026-07-01**|**From Holistic Evaluation to Structured Criteria: Rubrics Across the Evolving LLM Landscape**|Hao Chen et.al.|[2606.08625](http://arxiv.org/abs/2606.08625)|null|
|**2026-06-07**|**Sycophancy as a Multilingual Alignment Failure: How Safety Degrades Across Languages, Topics, and Models**|Arya Shah et.al.|[2606.08451](http://arxiv.org/abs/2606.08451)|null|
|**2026-06-07**|**PACT: Self-Evolving Physical Safety Alignment for Diffusion Policies in Embodied Manipulation**|Lingxuan Wu et.al.|[2606.08414](http://arxiv.org/abs/2606.08414)|null|
|**2026-06-06**|**When Behavioral Safety Evaluation Fails: A Representation-Level Perspective**|Enyi Jiang et.al.|[2606.08044](http://arxiv.org/abs/2606.08044)|null|
|**2026-06-06**|**Defending Against Malicious Finetuning by Scaling Train-time Adversarial Attacks**|Haoming Wen et.al.|[2606.07970](http://arxiv.org/abs/2606.07970)|null|
|**2026-06-05**|**The Cold-Start Safety Gap in LLM Agents**|Chung-En Sun et.al.|[2606.07867](http://arxiv.org/abs/2606.07867)|null|
|**2026-06-05**|**MLingualFC: Evaluating Jailbreak Vulnerabilities in Multilingual Vision-Language Models**|Rishabh Makwana et.al.|[2606.07706](http://arxiv.org/abs/2606.07706)|null|
|**2026-06-14**|**DOG-DPO:Dynamic Optimization in Geometry for Safety Alignment**|Yi Nian et.al.|[2606.07678](http://arxiv.org/abs/2606.07678)|null|
|**2026-06-02**|**SafeGene: Reusable Adapters for Transferable Safety Alignment**|Yanghan Wang et.al.|[2606.06519](http://arxiv.org/abs/2606.06519)|null|
|**2026-06-20**|**Where Should Knowledge Enter? A Layered Framework for Knowledge Infusion in Multimodal Iterative Generative Model**|Renjith Prasad et.al.|[2606.06356](http://arxiv.org/abs/2606.06356)|null|
|**2026-06-08**|**SpeechJBB: Probing Safety Alignment and Comprehension in Large Audio Language Models under Code-Switched Speech**|Virginia Ceccatelli et.al.|[2606.06037](http://arxiv.org/abs/2606.06037)|null|
|**2026-06-04**|**UNIVID: Unified Vision-Language Model for Video Moderation**|Kejuan Yang et.al.|[2606.05748](http://arxiv.org/abs/2606.05748)|null|
|**2026-06-04**|**Membrane: A Self-Evolving Contrastive Safety Memory for LLM Agent Defense**|Minseok Choi et.al.|[2606.05743](http://arxiv.org/abs/2606.05743)|null|
|**2026-06-04**|**Safety Paradox: How Enhanced Safety Awareness Leaves LLMs Vulnerable to Posterior Attack**|Long P. Hoang et.al.|[2606.05614](http://arxiv.org/abs/2606.05614)|null|
|**2026-06-04**|**CHASE: Adversarial Red-Blue Teaming for Improving LLM Safety using Reinforcement Learning**|Rahul Markasserithodi et.al.|[2606.05523](http://arxiv.org/abs/2606.05523)|null|
|**2026-07-08**|**Trust, but Don't Verify: Epistemic Blind Spots in LLM Source Evaluation**|Rohan N. Pradhan et.al.|[2606.05403](http://arxiv.org/abs/2606.05403)|null|
|**2026-06-03**|**Willing but Unable: Separating Refusal from Capability in Code LLMs via Abliteration**|Cristina Carleo et.al.|[2606.05396](http://arxiv.org/abs/2606.05396)|null|
|**2026-06-03**|**Inference-Time Vulnerability Beyond Shallow Safety: Alignment Along Generation Trajectories**|Kyungmin Park et.al.|[2606.04778](http://arxiv.org/abs/2606.04778)|null|
|**2026-06-02**|**Long Live Fine-Tuning: Task-Specific Transformers Outperform Zero-Shot LLMs for Misinformation Response Classification on Reddit**|JooYoung Lee et.al.|[2606.04274](http://arxiv.org/abs/2606.04274)|null|
|**2026-06-02**|**When Autoregressive Consistency Hurts Safety Alignment**|Bochen Lyu et.al.|[2606.04168](http://arxiv.org/abs/2606.04168)|null|
|**2026-06-02**|**Expert-Aware Refusal Steering**|Anna C. Marbut et.al.|[2606.04160](http://arxiv.org/abs/2606.04160)|null|
|**2026-06-02**|**Exploring Adversarial Robustness and Safety Alignment in Multilingual Multi-Modal Large Language Models**|Hashmat Shadab Malik et.al.|[2606.03793](http://arxiv.org/abs/2606.03793)|null|
|**2026-06-04**|**Backdoor Unlearning Generalization: A Path Toward the Removal of Unknown Triggers in LLMs**|Lisa Bouger et.al.|[2606.03785](http://arxiv.org/abs/2606.03785)|null|
|**2026-06-02**|**DDOR: Delta Debugging for Explainable Overrefusal Testing and Repair**|Qinyan Zhou et.al.|[2606.03601](http://arxiv.org/abs/2606.03601)|null|
|**2026-06-16**|**Constitutional On-Policy Safe Distillation**|Ming Wen et.al.|[2606.03089](http://arxiv.org/abs/2606.03089)|null|
|**2026-06-11**|**Patcher: Post-Hoc Patching of Backdoored Large Language Models**|Anjun Gao et.al.|[2606.02995](http://arxiv.org/abs/2606.02995)|null|
|**2026-05-31**|**D-Judge: Disrupting Multi-Turn Jailbreaks using Semantics-Preserving Output Rewriting**|Huanli Gong et.al.|[2606.02640](http://arxiv.org/abs/2606.02640)|null|
|**2026-06-01**|**SafeSteer: Localized On-Policy Distillation for Efficient Safety Alignment**|Hao Li et.al.|[2606.02530](http://arxiv.org/abs/2606.02530)|null|
|**2026-06-01**|**Jailbreaking Multimodal Large Language Models using Multi-Clip Video**|Choongwon Kang et.al.|[2606.02111](http://arxiv.org/abs/2606.02111)|null|
|**2026-06-01**|**Benign Inputs, Harmful Outputs: Cross-Modal Jailbreaking via Distributed Semantic Recomposition**|Yani Wang et.al.|[2606.01837](http://arxiv.org/abs/2606.01837)|null|
|**2026-05-31**|**Low-Resource Safety Failures Are Action Failures, Not Representation Failures**|Rashad Aziz et.al.|[2606.01196](http://arxiv.org/abs/2606.01196)|null|
|**2026-05-31**|**Lost in Delusion: Examining LLM Safety Under User Delusions and Distress**|Andrew Aquilina et.al.|[2606.00975](http://arxiv.org/abs/2606.00975)|null|
|**2026-05-30**|**Cross-Generational Transfer of Adversarial Attacks Reveals Non-Monotonic Safety Alignment in LLMs**|Subhadip Mitra et.al.|[2606.00813](http://arxiv.org/abs/2606.00813)|null|
|**2026-05-30**|**Quality-Diversity Evolution for Discovering Diverse Vulnerabilities in LLM Safety**|Subhadip Mitra et.al.|[2606.00801](http://arxiv.org/abs/2606.00801)|null|
|**2026-05-30**|**MESA: Improving MoE Safety Alignment via Decentralized Expertise**|Yitong Sun et.al.|[2606.00651](http://arxiv.org/abs/2606.00651)|null|
|**2026-05-29**|**Quantifying the Salience of Geo-Cultural Values for Pluralistic Safety Alignment**|Arkadiy Saakyan et.al.|[2606.00369](http://arxiv.org/abs/2606.00369)|null|
|**2026-05-29**|**Persona Attack: Incremental Memory Injection Jailbreak Attack against Large Language Models**|Junyoung Park et.al.|[2606.00150](http://arxiv.org/abs/2606.00150)|null|
|**2026-03-25**|**Learning from Mistakes: Can LLM Self-Recover after Misalignment?**|Olga E. Sorokoletova et.al.|[2606.00003](http://arxiv.org/abs/2606.00003)|null|
|**2026-05-29**|**EMBGuard: Constructing Hazard-Aware Guardrails for Safe Planning in Embodied Agents**|Dongwook Choi et.al.|[2605.30924](http://arxiv.org/abs/2605.30924)|null|
|**2026-05-29**|**TRACE: Task-Aware Adaptive Self-Evolving Agentic Jailbreaking**|Churui Zeng et.al.|[2605.30883](http://arxiv.org/abs/2605.30883)|null|
|**2026-05-29**|**COMPASS: Cognitive MCTS-Guided Process Alignment for Safe Search Agents**|Wenkai Shen et.al.|[2605.30838](http://arxiv.org/abs/2605.30838)|null|
|**2026-05-29**|**Triaging Threats to Specialized Guardrails**|Wenjie Jacky Mo et.al.|[2605.30693](http://arxiv.org/abs/2605.30693)|null|
|**2026-05-28**|**CSULoRA: Closest Safe Update Low-Rank Adaptation**|Oleksandr Marchenko Breneur et.al.|[2605.30640](http://arxiv.org/abs/2605.30640)|null|
|**2026-05-28**|**Configurable Reward Model for Balanced Safety Alignment**|Zhengping Jiang et.al.|[2605.30487](http://arxiv.org/abs/2605.30487)|null|
|**2026-05-28**|**AgentDoG 1.5: A Lightweight and Scalable Alignment Framework for AI Agent Safety and Security**|Dongrui Liu et.al.|[2605.29801](http://arxiv.org/abs/2605.29801)|null|
|**2026-05-28**|**Understanding Safety-Sensitive Expert Behavior in Mixture-of-Experts LLMs**|Zhibo Zhang et.al.|[2605.29708](http://arxiv.org/abs/2605.29708)|null|
|**2026-05-28**|**Beyond English and Evasion: A Human-Annotated Multi-Domain Benchmark for High-Stakes LLM Safety Evaluation in Chinese**|Wajdi Zaghouani et.al.|[2605.29667](http://arxiv.org/abs/2605.29667)|null|
|**2026-05-28**|**Beyond Attack Success Rate: Temporal Logit Observability for LLM Safety Failures**|Junyoung Park et.al.|[2605.29629](http://arxiv.org/abs/2605.29629)|null|
|**2026-05-28**|**Aligned but Fragile: Enhancing LLM Safety Robustness via Zeroth-Order Optimization**|Zhihao Liu et.al.|[2605.29396](http://arxiv.org/abs/2605.29396)|null|
|**2026-05-28**|**A Study on Question-Answer Dataset for LLM Safety Evaluation with a Focus on Illegal Activities**|Kenji Imamura et.al.|[2605.29340](http://arxiv.org/abs/2605.29340)|null|
|**2026-05-28**|**Relevance as a Vulnerability: How Web Retrieval Degrades Safety Alignment in LLM Agents**|Aditya Nawal et.al.|[2605.29224](http://arxiv.org/abs/2605.29224)|null|
|**2026-05-27**|**Robust and Efficient Guardrails with Latent Reasoning**|Siddharth Sai et.al.|[2605.29068](http://arxiv.org/abs/2605.29068)|null|
|**2026-05-27**|**SPARD: Defending Harmful Fine-Tuning Attack via Safety Projection with Relevance-Diversity Data Selection**|Shuhao Chen et.al.|[2605.28030](http://arxiv.org/abs/2605.28030)|null|
|**2026-05-26**|**Got a Secret? LLM Agents Can't Keep It: Evaluating Privacy in Multi-Agent Systems**|Aman Priyanshu et.al.|[2605.27766](http://arxiv.org/abs/2605.27766)|null|
|**2026-05-26**|**Evolving and Detecting Multi-Turn Deception using Geometric Signatures**|Surender Suresh Kumar et.al.|[2605.27671](http://arxiv.org/abs/2605.27671)|null|
|**2026-05-26**|**Voluntary Collusion with Secret Tools in Competing LLM Agents**|Xijie Zeng et.al.|[2605.27593](http://arxiv.org/abs/2605.27593)|null|
|**2026-06-01**|**Algorithmic Fragility and Persona Bias in LLM-Generated Autistic Communication**|Naba Rizvi et.al.|[2605.26397](http://arxiv.org/abs/2605.26397)|null|
|**2026-05-25**|**Cultural Value Alignment Via Latent Activation Steering in Large Language Models**|Trung Duc Anh Dang et.al.|[2605.26365](http://arxiv.org/abs/2605.26365)|null|
|**2026-05-25**|**Curriculum Learning for Safety Alignment**|Sandeep Kumar et.al.|[2605.26315](http://arxiv.org/abs/2605.26315)|null|
|**2026-05-24**|**Furina: Fragmented Uncertainty-Driven Refusal Instability Attack**|Tongxi Wu et.al.|[2605.26158](http://arxiv.org/abs/2605.26158)|null|
|**2026-05-25**|**$D^2$ -Monitor: Dynamic Safety Monitoring for Diffusion LLMs via Hesitation-Aware Routing**|Aoxi Liu et.al.|[2605.25893](http://arxiv.org/abs/2605.25893)|null|
|**2026-05-25**|**StructBreak: Structural Cognitive Overload-Induced Safety Failures in MLLMs**|Yang Luo et.al.|[2605.25534](http://arxiv.org/abs/2605.25534)|null|
|**2026-05-26**|**The Age of Curiosity Meets the Age of AI: Benchmarking Child Safety in Large Language Models**|Samee Arif et.al.|[2605.25510](http://arxiv.org/abs/2605.25510)|null|
|**2026-05-24**|**Security in the Fine-Tuning Lifecycle of Large Language Models: Threats, Defenses,Evaluation, and Future Directions**|Wenjuan Li et.al.|[2605.25073](http://arxiv.org/abs/2605.25073)|null|
|**2026-05-24**|**Reflect-Guard: Enhancing LLM Safeguards against Adversarial Prompts via Logical Self-Reflection**|Lixing Lin et.al.|[2605.24834](http://arxiv.org/abs/2605.24834)|null|
|**2026-05-24**|**RouteScan: A Non-Intrusive Approach to Auditing MoE LLMs Safety via Expert Routing Telemetry**|Bo Lv et.al.|[2605.24817](http://arxiv.org/abs/2605.24817)|null|
|**2026-05-23**|**Jailbreak to Protect: Buffering and Reinforcing via Temporary Jailbreaking for Safe Fine-Tuning in Large Language Models**|Seokil Ham et.al.|[2605.24550](http://arxiv.org/abs/2605.24550)|null|
|**2026-05-28**|**Side-by-side Comparison Amplifies Dialect Bias in Language Models**|Kritee Kondapally et.al.|[2605.24384](http://arxiv.org/abs/2605.24384)|null|
|**2026-05-22**|**Palette: A Modular, Controllable, and Efficient Framework for On-demand Authorized Safety Alignment Relaxation in LLMs**|Qitao Tan et.al.|[2605.24154](http://arxiv.org/abs/2605.24154)|null|
|**2026-05-21**|**Test-Time Training Undermines Safety Guardrails**|Simone Antonelli et.al.|[2605.22984](http://arxiv.org/abs/2605.22984)|null|
|**2026-05-20**|**On-Policy Consistency Training Improves LLM Safety with Minimal Capability Degradation**|Andy Han et.al.|[2605.21834](http://arxiv.org/abs/2605.21834)|null|
|**2026-05-20**|**Implicit Safety Alignment from Crowd Preferences**|Qian Lin et.al.|[2605.21822](http://arxiv.org/abs/2605.21822)|null|
|**2026-06-05**|**Latent-space Attacks for Refusal Evasion in Language Models**|Giorgio Piras et.al.|[2605.21706](http://arxiv.org/abs/2605.21706)|null|
|**2026-05-20**|**CR4T: Rewrite-Based Guardrails for Adolescent LLM Safety**|Heajun An et.al.|[2605.21609](http://arxiv.org/abs/2605.21609)|null|
|**2026-05-20**|**DualOptim+: Bridging Shared and Decoupled Optimizer States for Better Machine Unlearning in Large Language Models**|Xuyang Zhong et.al.|[2605.21539](http://arxiv.org/abs/2605.21539)|null|
|**2026-06-01**|**PRISM: Preference-Aware Influence Function Based Data Selection Method for Efficient Fine-Tuning**|Qihao Lin et.al.|[2605.21422](http://arxiv.org/abs/2605.21422)|null|
|**2026-05-20**|**PREFINE: Preference-Based Implicit Reward and Cost Fine-Tuning for Safety Alignment**|Richa Verma et.al.|[2605.21225](http://arxiv.org/abs/2605.21225)|null|
|**2026-05-20**|**Towards Context-Invariant Safety Alignment for Large Language Models**|Yixu Wang et.al.|[2605.20994](http://arxiv.org/abs/2605.20994)|null|
|**2026-06-03**|**REFLECTOR: Internalizing Step-wise Reflection against Indirect Jailbreak**|Jiachen Ma et.al.|[2605.20654](http://arxiv.org/abs/2605.20654)|null|
|**2026-05-19**|**Spectral Unforgetting: Post-Hoc Recovery of Damaged Capabilities Without Retraining**|Aarash Abro et.al.|[2605.20296](http://arxiv.org/abs/2605.20296)|null|
|**2026-05-19**|**Measuring Safety Alignment Effects in Autonomous Security Agents**|Isaac David et.al.|[2605.19722](http://arxiv.org/abs/2605.19722)|null|
|**2026-05-18**|**Surviving the Unseen: Predictive Defense for Novel Multi-Turn Multimodal Attacks**|Doohee You et.al.|[2605.18988](http://arxiv.org/abs/2605.18988)|null|
|**2026-05-18**|**DMN: A Compositional Framework for Jailbreaking Multimodal LLMs with Multi-Image Inputs**|Wenzhuo Xu et.al.|[2605.18915](http://arxiv.org/abs/2605.18915)|null|
|**2026-05-11**|**HELLoRA: Hot Experts Layer-Level Low-Rank Adaptation for Mixture-of-Experts Models**|Jia Wei et.al.|[2605.18795](http://arxiv.org/abs/2605.18795)|null|
|**2026-05-18**|**REBAR: Reference Ethical Benchmark for Autonomy Readiness**|Jonathan Diller et.al.|[2605.18423](http://arxiv.org/abs/2605.18423)|null|
|**2026-05-18**|**Alignment Dynamics in LLM Fine-Tuning**|Yuhan Huang et.al.|[2605.18309](http://arxiv.org/abs/2605.18309)|null|
|**2026-05-18**|**Multilingual jailbreaking of LLMs using low-resource languages**|Dylan Marx et.al.|[2605.18239](http://arxiv.org/abs/2605.18239)|null|
|**2026-05-18**|**Acoustic Interference: A New Paradigm Weaponizing Acoustic Latent Semantic for Universal Jailbreak against Large Audio Language Models**|Yanyun Wang et.al.|[2605.18168](http://arxiv.org/abs/2605.18168)|null|
|**2026-05-18**|**Babel: Jailbreaking Safety Attention via Obfuscation Distribution Optimized Sampling**|Ziwei Wang et.al.|[2605.17971](http://arxiv.org/abs/2605.17971)|null|
|**2026-05-17**|**Ablating Safety: Mechanisms for Removing Alignment in Language Models for Security Applications**|Isaac David et.al.|[2605.17413](http://arxiv.org/abs/2605.17413)|null|
|**2026-05-16**|**Why Do Safety Guardrails Degrade Across Languages?**|Max Zhang et.al.|[2605.17173](http://arxiv.org/abs/2605.17173)|null|
|**2026-03-31**|**Helping Customers in Distress: An LLM-powered Agent that Converses, Probes, and Routes**|Alankar Atreya et.al.|[2605.16268](http://arxiv.org/abs/2605.16268)|null|
|**2026-05-18**|**Propagating Unsafe Actions in LLM Controlled Multi-Robot Collaboration via Single Robot Compromise**|Zhen Huang et.al.|[2605.15641](http://arxiv.org/abs/2605.15641)|null|
|**2026-05-15**|**Compositional Jailbreaking: An Empirical Analysis of Mutator Chain Interactions in Aligned LLMs**|Reinelle Jan Bugnot et.al.|[2605.15598](http://arxiv.org/abs/2605.15598)|null|
|**2026-05-14**|**Reducing the Safety Tax in LLM Safety Alignment with On-Policy Self-Distillation**|Yu Fu et.al.|[2605.15239](http://arxiv.org/abs/2605.15239)|null|
|**2026-06-03**|**Talk is (Not) Cheap: A Taxonomy and Benchmark Coverage Audit for LLM Attacks**|Karthik Raghu Iyer et.al.|[2605.15118](http://arxiv.org/abs/2605.15118)|null|
|**2026-05-14**|**EVA: Editing for Versatile Alignment against Jailbreaks**|Yi Wang et.al.|[2605.14750](http://arxiv.org/abs/2605.14750)|null|
|**2026-05-24**|**One Step to the Side: Why Defenses Against Malicious Finetuning Fail Under Adaptive Adversaries**|Itay Zloczower et.al.|[2605.14605](http://arxiv.org/abs/2605.14605)|null|
|**2026-07-07**|**ROK-FORTRESS: Measuring the Effect of Geopolitical Transcreation for National Security and Public Safety**|Michael S. Lee et.al.|[2605.14152](http://arxiv.org/abs/2605.14152)|null|
|**2026-05-13**|**Model-Agnostic Lifelong LLM Safety via Externalized Attack-Defense Co-Evolution**|Xiaozhe Zhang et.al.|[2605.13411](http://arxiv.org/abs/2605.13411)|null|
|**2026-05-13**|**Quantifying LLM Safety Degradation Under Repeated Attacks Using Survival Analysis**|Zvi Topol et.al.|[2605.12869](http://arxiv.org/abs/2605.12869)|null|
|**2026-05-12**|**BSO: Safety Alignment Is Density Ratio Matching**|Tien-Phat Nguyen et.al.|[2605.12339](http://arxiv.org/abs/2605.12339)|null|
|**2026-05-12**|**On-Policy Self-Evolution via Failure Trajectories for Agentic Safety Alignment**|Bo Yin et.al.|[2605.11882](http://arxiv.org/abs/2605.11882)|null|
|**2026-05-12**|**SafeSteer: A Decoding-level Defense Mechanism for Multimodal Large Language Models**|Xinyi Zeng et.al.|[2605.11716](http://arxiv.org/abs/2605.11716)|null|
|**2026-05-12**|**Safety Context Injection: Inference-Time Safety Alignment via Static Filtering and Agentic Analysis**|Zhenhao Xu et.al.|[2605.11664](http://arxiv.org/abs/2605.11664)|null|
|**2026-05-13**|**Checkup2Action: A Multimodal Clinical Check-up Report Dataset for Patient-Oriented Action Card Generation**|Sike Xiang et.al.|[2605.11533](http://arxiv.org/abs/2605.11533)|null|
|**2026-05-12**|**A Mechanistic Investigation of Supervised Fine Tuning**|Ruhaan Chopra et.al.|[2605.11426](http://arxiv.org/abs/2605.11426)|null|
|**2026-05-11**|**Leveraging RAG for Training-Free Alignment of LLMs**|John T. Halloran et.al.|[2605.11217](http://arxiv.org/abs/2605.11217)|null|
|**2026-05-10**|**FragBench: Cross-Session Attacks Hidden in Benign-Looking Fragments**|Astha Mehta et.al.|[2605.11029](http://arxiv.org/abs/2605.11029)|null|
|**2026-05-09**|**Few-Shot Truly Benign DPO Attack for Jailbreaking LLMs**|Sangyeon Yoon et.al.|[2605.10998](http://arxiv.org/abs/2605.10998)|null|
|**2026-05-11**|**RUBEN: Rule-Based Explanations for Retrieval-Augmented LLM Systems**|Joel Rorseth et.al.|[2605.10862](http://arxiv.org/abs/2605.10862)|null|
|**2026-05-11**|**TourMart: A Parametric Audit Instrument for Commission Steering in LLM Travel Agents**|Yao Liu et.al.|[2605.10440](http://arxiv.org/abs/2605.10440)|null|
|**2026-05-21**|**Metis: Learning to Jailbreak LLMs via Self-Evolving Metacognitive Policy Optimization**|Huilin Zhou et.al.|[2605.10067](http://arxiv.org/abs/2605.10067)|null|
|**2026-05-08**|**A Single Neuron Is Sufficient to Bypass Safety Alignment in Large Language Models**|Hamid Kazemi et.al.|[2605.08513](http://arxiv.org/abs/2605.08513)|null|
|**2026-05-08**|**Mitigating Many-shot Jailbreak Attacks with One Single Demonstration**|Kejia Chen et.al.|[2605.08277](http://arxiv.org/abs/2605.08277)|null|
|**2026-05-08**|**Beyond "I cannot fulfill this request": Alleviating Rigid Rejection in LLMs via Label Enhancement**|Ying Zhang et.al.|[2605.07883](http://arxiv.org/abs/2605.07883)|null|
|**2026-05-11**|**GPO-V: Jailbreak Diffusion Vision Language Model by Global Probability Optimization**|Yu Pan et.al.|[2605.07399](http://arxiv.org/abs/2605.07399)|null|
|**2026-05-08**|**Hard to Read, Easy to Jailbreak: How Visual Degradation Bypasses MLLM Safety Alignment**|Zhixue Song et.al.|[2605.07250](http://arxiv.org/abs/2605.07250)|null|
|**2026-05-07**|**When No Benchmark Exists: Validating Comparative LLM Safety Scoring Without Ground-Truth Labels**|Sushant Gautam et.al.|[2605.06652](http://arxiv.org/abs/2605.06652)|null|
|**2026-05-07**|**Beyond Accuracy: Policy Invariance as a Reliability Test for LLM Safety Judges**|Shihao Weng et.al.|[2605.06161](http://arxiv.org/abs/2605.06161)|null|
|**2026-05-08**|**Safety Anchor: Defending Harmful Fine-tuning via Geometric Bottlenecks**|Guoxin Lu et.al.|[2605.05995](http://arxiv.org/abs/2605.05995)|null|
|**2026-05-07**|**Evaluation Awareness in Language Models Has Limited Effect on Behaviour**|Amelie Knecht et.al.|[2605.05835](http://arxiv.org/abs/2605.05835)|null|
|**2026-05-07**|**XL-SafetyBench: A Country-Grounded Cross-Cultural Benchmark for LLM Safety and Cultural Sensitivity**|Dasol Choi et.al.|[2605.05662](http://arxiv.org/abs/2605.05662)|null|
|**2026-05-12**|**One Turn Too Late: Response-Aware Defense Against Hidden Malicious Intent in Multi-Turn Dialogue**|Xinjie Shen et.al.|[2605.05630](http://arxiv.org/abs/2605.05630)|null|
|**2026-05-30**|**The Refusal--Compliance Tradeoff: A Large-Scale Safety Behavior Audit of Large Language Models**|Alif Al Hasan et.al.|[2605.05427](http://arxiv.org/abs/2605.05427)|null|
|**2026-05-06**|**GLiNER Guard: Unified Encoder Family for Production LLM Safety and Privacy**|Bogdan Minko et.al.|[2605.05277](http://arxiv.org/abs/2605.05277)|null|
|**2026-05-06**|**You Snooze, You Lose: Automatic Safety Alignment Restoration through Neural Weight Translation**|Marco Arazzi et.al.|[2605.04992](http://arxiv.org/abs/2605.04992)|null|
|**2026-05-25**|**Sparse Tokens Suffice: Jailbreaking Audio Language Models via Token-Aware Gradient Optimization**|Zheng Fang et.al.|[2605.04700](http://arxiv.org/abs/2605.04700)|null|
|**2026-05-06**|**From Parameter Dynamics to Risk Scoring : Quantifying Sample-Level Safety Degradation in LLM Fine-tuning**|Xiao Wang et.al.|[2605.04572](http://arxiv.org/abs/2605.04572)|null|
|**2026-05-06**|**Misrouter: Exploiting Routing Mechanisms for Input-Only Attacks on Mixture-of-Experts LLMs**|Zekun Fei et.al.|[2605.04446](http://arxiv.org/abs/2605.04446)|null|
|**2026-05-05**|**Safety and accuracy follow different scaling laws in clinical large language models**|Sebastian Wind et.al.|[2605.04039](http://arxiv.org/abs/2605.04039)|null|
|**2026-05-05**|**MOSAIC-Bench: Measuring Compositional Vulnerability Induction in Coding Agents**|Jonathan Steinberg et.al.|[2605.03952](http://arxiv.org/abs/2605.03952)|null|
|**2026-05-05**|**Exposing LLM Safety Gaps Through Mathematical Encoding:New Attacks and Systematic Analysis**|Haoyu Zhang et.al.|[2605.03441](http://arxiv.org/abs/2605.03441)|null|
|**2026-05-04**|**A Validated Prompt Bank for Malicious Code Generation: Separating Executable Weapons from Security Knowledge in 1,554 Consensus-Labeled Prompts**|Richard J. Young et.al.|[2605.03179](http://arxiv.org/abs/2605.03179)|null|
|**2026-05-07**|**Multilingual Safety Alignment via Self-Distillation**|Ruiyang Qin et.al.|[2605.02971](http://arxiv.org/abs/2605.02971)|null|
|**2026-05-01**|**RouteHijack: Routing-Aware Attack on Mixture-of-Experts LLMs**|Zhiyuan Xu et.al.|[2605.02946](http://arxiv.org/abs/2605.02946)|null|
|**2026-04-08**|**When Safety Geometry Collapses: Fine-Tuning Vulnerabilities in Agentic Guard Models**|Ismail Hossain et.al.|[2605.02914](http://arxiv.org/abs/2605.02914)|null|
|**2026-05-04**|**ContextualJailbreak: Evolutionary Red-Teaming via Simulated Conversational Priming**|Mario Rodríguez Béjar et.al.|[2605.02647](http://arxiv.org/abs/2605.02647)|null|
|**2026-05-03**|**RefusalGuard: Geometry-Preserving Fine-Tuning for Safety in LLMs**|Sadia Asif et.al.|[2605.01913](http://arxiv.org/abs/2605.01913)|null|
|**2026-05-03**|**Disentangling Intent from Role: Adversarial Self-Play for Persona-Invariant Safety Alignment**|Jiajia Li et.al.|[2605.01899](http://arxiv.org/abs/2605.01899)|null|
|**2026-05-03**|**MultiBreak: A Scalable and Diverse Multi-turn Jailbreak Benchmark for Evaluating LLM Safety**|Jialin Song et.al.|[2605.01687](http://arxiv.org/abs/2605.01687)|null|
|**2026-05-01**|**SRTJ: Self-Evolving Rule-Driven Training-Free LLM Jailbreaking**|Jindong Li et.al.|[2605.00974](http://arxiv.org/abs/2605.00974)|null|
|**2026-05-01**|**FinSafetyBench: Evaluating LLM Safety in Real-World Financial Scenarios**|Yutao Hou et.al.|[2605.00706](http://arxiv.org/abs/2605.00706)|null|
|**2026-05-01**|**Jailbreaking Vision-Language Models Through the Visual Modality**|Aharon Azulay et.al.|[2605.00583](http://arxiv.org/abs/2605.00583)|null|
|**2026-05-01**|**Intelligent Elastic Feature Fading: Enabling Model Retrain-Free Feature Efficiency Rollouts at Scale**|Jieming Di et.al.|[2605.00324](http://arxiv.org/abs/2605.00324)|null|
|**2026-04-30**|**ARMOR 2025: A Military-Aligned Benchmark for Evaluating Large Language Model Safety Beyond Civilian Contexts**|Sydney Johns et.al.|[2605.00245](http://arxiv.org/abs/2605.00245)|null|
|**2026-04-30**|**Attention Is Where You Attack**|Aviral Srivastava et.al.|[2605.00236](http://arxiv.org/abs/2605.00236)|null|
|**2026-05-04**|**From Prompt to Physical Actuation: Holistic Threat Modeling of LLM-Enabled Robotic Systems**|Neha Nagaraja et.al.|[2604.27267](http://arxiv.org/abs/2604.27267)|null|
|**2026-04-29**|**Useless but Safe? Benchmarking Utility Recovery with User Intent Clarification in Multi-Turn Conversations**|Mingqian Zheng et.al.|[2604.27093](http://arxiv.org/abs/2604.27093)|null|
|**2026-05-25**|**Dynamic Adversarial Fine-Tuning Reorganizes Refusal Geometry**|Wenhao Lan et.al.|[2604.27019](http://arxiv.org/abs/2604.27019)|null|
|**2026-04-28**|**Test-Time Safety Alignment**|Baturay Saglam et.al.|[2604.26167](http://arxiv.org/abs/2604.26167)|null|
|**2026-04-01**|**One Word at a Time: Incremental Completion Decomposition Breaks LLM Safety**|Samee Arif et.al.|[2604.25921](http://arxiv.org/abs/2604.25921)|null|
|**2026-04-28**|**One Perturbation, Two Failure Modes: Probing VLM Safety via Embedding-Guided Typographic Perturbations**|Ravikumar Balakrishnan et.al.|[2604.25102](http://arxiv.org/abs/2604.25102)|null|
|**2026-04-27**|**Layerwise Convergence Fingerprints for Runtime Misbehavior Detection in Large Language Models**|Nay Myat Min et.al.|[2604.24542](http://arxiv.org/abs/2604.24542)|null|
|**2026-04-26**|**Vision-Language-Action Safety: Threats, Challenges, Evaluations, and Mechanisms**|Qi Li et.al.|[2604.23775](http://arxiv.org/abs/2604.23775)|null|
|**2026-04-26**|**Spore: Efficient and Training-Free Privacy Extraction Attack on LLMs via Inference-Time Hybrid Probing**|Yu Cui et.al.|[2604.23711](http://arxiv.org/abs/2604.23711)|null|
|**2026-04-25**|**AI Safety Training Can be Clinically Harmful**|Suhas BN et.al.|[2604.23445](http://arxiv.org/abs/2604.23445)|null|
|**2026-04-29**|**Evaluating Jailbreaking Vulnerabilities in LLMs Deployed as Assistants for Smart Grid Operations: A Benchmark Against NERC Standards**|Taha Hammadia et.al.|[2604.23341](http://arxiv.org/abs/2604.23341)|null|
|**2026-06-16**|**From Concept-Aligned Tokens to Vulnerable Features: Mechanistic Localization of Jailbreaks**|Nilanjana Das et.al.|[2604.23130](http://arxiv.org/abs/2604.23130)|null|
|**2026-06-01**|**ProEval: Proactive Failure Discovery and Efficient Performance Estimation for Generative AI Evaluation**|Yizheng Huang et.al.|[2604.23099](http://arxiv.org/abs/2604.23099)|null|
|**2026-04-24**|**Automation-Exploit: A Multi-Agent LLM Framework for Adaptive Offensive Security with Digital Twin-Based Risk-Mitigated Exploitation**|Biagio Andreucci et.al.|[2604.22427](http://arxiv.org/abs/2604.22427)|null|
|**2026-04-24**|**Recognition Without Authorization: LLMs and the Moral Order of Online Advice**|Tom van Nuenen et.al.|[2604.22143](http://arxiv.org/abs/2604.22143)|null|
|**2026-04-22**|**Dialect vs Demographics: Quantifying LLM Bias from Implicit Linguistic Signals vs. Explicit User Profiles**|Irti Haq et.al.|[2604.21152](http://arxiv.org/abs/2604.21152)|null|
|**2026-06-03**|**Involuntary In-Context Learning: Exploiting Few-Shot Pattern Completion to Bypass Safety Alignment in GPT-5.4**|Alex Polyakov et.al.|[2604.19461](http://arxiv.org/abs/2604.19461)|null|
|**2026-04-21**|**Reasoning Structure Matters for Safety Alignment of Reasoning Models**|Yeonjun In et.al.|[2604.18946](http://arxiv.org/abs/2604.18946)|null|
|**2026-04-20**|**ARES: Adaptive Red-Teaming and End-to-End Repair of Policy-Reward System**|Jiacheng Liang et.al.|[2604.18789](http://arxiv.org/abs/2604.18789)|null|
|**2026-04-20**|**Beyond Explicit Refusals: Soft-Failure Attacks on Retrieval-Augmented Generation**|Wentao Zhang et.al.|[2604.18663](http://arxiv.org/abs/2604.18663)|null|
|**2026-04-20**|**LLM Safety From Within: Detecting Harmful Content with Internal Representations**|Difan Jiao et.al.|[2604.18519](http://arxiv.org/abs/2604.18519)|null|
|**2026-04-20**|**Adversarial Arena: Crowdsourcing Data Generation through Interactive Competition**|Prasoon Goyal et.al.|[2604.17803](http://arxiv.org/abs/2604.17803)|null|
|**2026-04-20**|**SafeAnchor: Preventing Cumulative Safety Erosion in Continual Domain Adaptation of Large Language Models**|Dongxin Guo et.al.|[2604.17691](http://arxiv.org/abs/2604.17691)|null|
|**2026-04-19**|**Characterizing Model-Native Skills**|Feiyang Kang et.al.|[2604.17614](http://arxiv.org/abs/2604.17614)|null|
|**2026-04-21**|**Cat-DPO: Category-Adaptive Safety Alignment**|Tiankai Yang et.al.|[2604.17299](http://arxiv.org/abs/2604.17299)|null|
|**2026-04-19**|**Continual Safety Alignment via Gradient-Based Sample Selection**|Thong Bach et.al.|[2604.17215](http://arxiv.org/abs/2604.17215)|null|
|**2026-04-19**|**Guardrails in Logit Space: Safety Token Regularization for LLM Alignment**|Thong Bach et.al.|[2604.17210](http://arxiv.org/abs/2604.17210)|null|
|**2026-04-18**|**Please refuse to answer me! Mitigating Over-Refusal in Large Language Models via Adaptive Contrastive Decoding**|Yupeng Qi et.al.|[2604.17132](http://arxiv.org/abs/2604.17132)|null|
|**2026-04-18**|**HarmChip: Evaluating Hardware Security Centric LLM Safety via Jailbreak Benchmarking**|Zeng Wang et.al.|[2604.17093](http://arxiv.org/abs/2604.17093)|null|
|**2026-04-18**|**When Choices Become Risks: Safety Failures of Large Language Models under Multiple-Choice Constraints**|Yuheng Chen et.al.|[2604.16916](http://arxiv.org/abs/2604.16916)|null|
|**2026-04-18**|**SafeDream: Safety World Model for Proactive Early Jailbreak Detection**|Bo Yan et.al.|[2604.16824](http://arxiv.org/abs/2604.16824)|null|
|**2026-04-17**|**Benign Fine-Tuning Breaks Safety Alignment in Audio LLMs**|Jaechul Roh et.al.|[2604.16659](http://arxiv.org/abs/2604.16659)|null|
|**2026-04-17**|**SafeLM: Unified Privacy-Aware Optimization for Trustworthy Federated Large Language Models**|Noor Islam S. Mohammad et.al.|[2604.16606](http://arxiv.org/abs/2604.16606)|null|
|**2026-04-17**|**Conjunctive Prompt Attacks in Multi-Agent LLM Systems**|Nokimul Hasan Arif et.al.|[2604.16543](http://arxiv.org/abs/2604.16543)|null|
|**2026-04-17**|**TWGuard: A Case Study of LLM Safety Guardrails for Localized Linguistic Contexts**|Hua-Rong Chu et.al.|[2604.16542](http://arxiv.org/abs/2604.16542)|null|
|**2026-04-17**|**BOOKAGENT: Orchestrating Safety-Aware Visual Narratives via Multi-Agent Cognitive Calibration**|Bo Gao et.al.|[2604.16541](http://arxiv.org/abs/2604.16541)|null|
|**2026-05-27**|**SaFeR-Steer: Evolving Multi-Turn MLLMs via Synthetic Bootstrapping and Feedback Dynamics**|Haolong Hu et.al.|[2604.16358](http://arxiv.org/abs/2604.16358)|null|
|**2026-04-17**|**Reasoning-targeted Jailbreak Attacks on Large Reasoning Models via Semantic Triggers and Psychological Framing**|Zehao Wang et.al.|[2604.15725](http://arxiv.org/abs/2604.15725)|null|
|**2026-04-17**|**Into the Gray Zone: Domain Contexts Can Blur LLM Safety Boundaries**|Ki Sen Hung et.al.|[2604.15717](http://arxiv.org/abs/2604.15717)|null|
|**2026-05-01**|**SoK: Security of Autonomous LLM Agents in Agentic Commerce**|Qian'ang Mao et.al.|[2604.15367](http://arxiv.org/abs/2604.15367)|null|
|**2026-04-16**|**Context Over Content: Exposing Evaluation Faking in Automated Judges**|Manan Gupta et.al.|[2604.15224](http://arxiv.org/abs/2604.15224)|null|
|**2026-04-15**|**Calibrate-Then-Delegate: Safety Monitoring with Risk and Budget Guarantees via Model Cascades**|Edoardo Pona et.al.|[2604.14251](http://arxiv.org/abs/2604.14251)|null|
|**2026-04-23**|**AISafetyBenchExplorer: A Metric-Aware Catalogue of AI Safety Benchmarks Reveals Fragmented Measurement and Weak Benchmark Governance**|Abiodun A. Solanke et.al.|[2604.12875](http://arxiv.org/abs/2604.12875)|null|
|**2026-04-23**|**LASA: Language-Agnostic Semantic Alignment at the Semantic Bottleneck for LLM Safety**|Junxiao Yang et.al.|[2604.12710](http://arxiv.org/abs/2604.12710)|null|
|**2026-04-14**|**Preventing Safety Drift in Large Language Models via Coupled Weight and Activation Constraints**|Songping Peng et.al.|[2604.12384](http://arxiv.org/abs/2604.12384)|null|
|**2026-04-14**|**Compiling Activation Steering into Weights via Null-Space Constraints for Stealthy Backdoors**|Rui Yin et.al.|[2604.12359](http://arxiv.org/abs/2604.12359)|null|
|**2026-04-17**|**The Blind Spot of Agent Safety: How Benign User Instructions Expose Critical Vulnerabilities in Computer-Use Agents**|Xuwei Ding et.al.|[2604.10577](http://arxiv.org/abs/2604.10577)|null|
|**2026-04-11**|**Seeing No Evil: Blinding Large Vision-Language Models to Safety Instructions via Adversarial Attention Hijacking**|Jingru Li et.al.|[2604.10299](http://arxiv.org/abs/2604.10299)|null|
|**2026-04-10**|**Building an Internal Coding Agent at Zup: Lessons and Open Questions**|Gustavo Pinto et.al.|[2604.09805](http://arxiv.org/abs/2604.09805)|null|
|**2026-04-10**|**Conflicts Make Large Reasoning Models Vulnerable to Attacks**|Honghao Liu et.al.|[2604.09750](http://arxiv.org/abs/2604.09750)|null|
|**2026-07-03**|**Large Language Models Generate Harmful Responses Using a Distinct Mechanism, Shared Across Harm Types**|Hadas Orgad et.al.|[2604.09544](http://arxiv.org/abs/2604.09544)|null|
|**2026-04-13**|**Re-Mask and Redirect: Exploiting Denoising Irreversibility in Diffusion Language Models**|Arth Singh et.al.|[2604.08557](http://arxiv.org/abs/2604.08557)|null|
|**2026-04-09**|**Towards Identification and Intervention of Safety-Critical Parameters in Large Language Models**|Weiwei Qi et.al.|[2604.08297](http://arxiv.org/abs/2604.08297)|null|
|**2026-04-09**|**Silencing the Guardrails: Inference-Time Jailbreaking via Dynamic Contextual Representation Ablation**|Wenpeng Xing et.al.|[2604.07835](http://arxiv.org/abs/2604.07835)|null|
|**2026-07-08**|**Are GUI Agents Focused Enough? Automated Distraction via Semantic-level UI Element Injection**|Wenkui Yang et.al.|[2604.07831](http://arxiv.org/abs/2604.07831)|null|
|**2026-04-09**|**The Art of (Mis)alignment: How Fine-Tuning Methods Effectively Misalign and Realign LLMs in Post-Training**|Rui Zhang et.al.|[2604.07754](http://arxiv.org/abs/2604.07754)|null|
|**2026-04-08**|**TraceSafe: A Systematic Assessment of LLM Guardrails on Multi-Step Tool-Calling Trajectories**|Yen-Shan Chen et.al.|[2604.07223](http://arxiv.org/abs/2604.07223)|null|
|**2026-04-12**|**MirageBackdoor: A Stealthy Attack that Induces Think-Well-Answer-Wrong Reasoning**|Yizhe Zeng et.al.|[2604.06840](http://arxiv.org/abs/2604.06840)|null|
|**2026-04-08**|**FedDetox: Robust Federated SLM Alignment via On-Device Data Sanitization**|Shunan Zhu et.al.|[2604.06833](http://arxiv.org/abs/2604.06833)|null|
|**2026-03-14**|**Front-End Ethics for Sensor-Fused Health Conversational Agents: An Ethical Design Space for Biometrics**|Hansoo Lee et.al.|[2604.06203](http://arxiv.org/abs/2604.06203)|null|
|**2026-04-08**|**Reading Between the Pixels: An Inscriptive Jailbreak Attack on Text-to-Image Models**|Zonghao Ying et.al.|[2604.05853](http://arxiv.org/abs/2604.05853)|null|
|**2026-04-07**|**JailWAM: Jailbreaking World Action Models in Robot Control**|Hanqing Liu et.al.|[2604.05498](http://arxiv.org/abs/2604.05498)|null|
|**2026-04-06**|**Gradient-Controlled Decoding: A Safety Guardrail for LLMs with Dual-Anchor Steering**|Purva Chiniya et.al.|[2604.05179](http://arxiv.org/abs/2604.05179)|null|
|**2026-04-05**|**FreakOut-LLM: The Effect of Emotional Stimuli on Safety Alignment**|Daniel Kuznetsov et.al.|[2604.04992](http://arxiv.org/abs/2604.04992)|null|
|**2026-04-06**|**Do No Harm: Exposing Hidden Vulnerabilities of LLMs via Persona-based Client Simulation Attack in Psychological Counseling**|Qingyang Xu et.al.|[2604.04842](http://arxiv.org/abs/2604.04842)|null|
|**2026-04-06**|**Lighting Up or Dimming Down? Exploring Dark Patterns of LLMs in Co-Creativity**|Zhu Li et.al.|[2604.04735](http://arxiv.org/abs/2604.04735)|null|
|**2026-04-06**|**One Model for All: Multi-Objective Controllable Language Models**|Qiang He et.al.|[2604.04497](http://arxiv.org/abs/2604.04497)|null|
|**2026-04-05**|**Subspace Control: Turning Constrained Model Steering into Controllable Spectral Optimization**|Yancheng Huang et.al.|[2604.04231](http://arxiv.org/abs/2604.04231)|null|
|**2026-04-04**|**AttackEval: A Systematic Empirical Study of Prompt Injection Attack Effectiveness Against Large Language Models**|Jackson Wang et.al.|[2604.03598](http://arxiv.org/abs/2604.03598)|null|
|**2026-04-02**|**Safety-Aligned 3D Object Detection: Single-Vehicle, Cooperative, and End-to-End Perspectives**|Brian Hsuan-Cheng Liao et.al.|[2604.03325](http://arxiv.org/abs/2604.03325)|null|
|**2026-04-03**|**Redirected, Not Removed: Task-Dependent Stereotyping Reveals the Limits of LLM Alignments**|Divyanshu Kumar et.al.|[2604.02669](http://arxiv.org/abs/2604.02669)|null|
|**2026-04-02**|**Understanding the Effects of Safety Unalignment on Large Language Models**|John T. Halloran et.al.|[2604.02574](http://arxiv.org/abs/2604.02574)|null|
|**2026-03-31**|**Backdoor Attacks on Decentralised Post-Training**|Oğuzhan Ersoy et.al.|[2604.02372](http://arxiv.org/abs/2604.02372)|null|
|**2026-03-20**|**Using LLM-as-a-Judge/Jury to Advance Scalable, Clinically-Validated Safety Evaluations of Model Responses to Users Demonstrating Psychosis**|May Lynn Reese et.al.|[2604.02359](http://arxiv.org/abs/2604.02359)|null|
|**2026-05-27**|**CRaFT: Circuit-Guided Refusal Feature Selection via Cross-Layer Transcoders**|Su-Hyeon Kim et.al.|[2604.01604](http://arxiv.org/abs/2604.01604)|null|
|**2026-04-03**|**Cooking Up Risks: Benchmarking and Reducing Food Safety Risks in Large Language Models**|Weidi Luo et.al.|[2604.01444](http://arxiv.org/abs/2604.01444)|null|
|**2026-04-01**|**When Safe Models Merge into Danger: Exploiting Latent Vulnerabilities in LLM Fusion**|Jiaqing Li et.al.|[2604.00627](http://arxiv.org/abs/2604.00627)|null|
|**2026-03-31**|**Robust Multimodal Safety via Conditional Decoding**|Anurag Kumar et.al.|[2604.00310](http://arxiv.org/abs/2604.00310)|null|
|**2026-03-28**|**GUARD-SLM: Token Activation-Based Defense Against Jailbreak Attacks for Small Language Models**|Md Jueal Mia et.al.|[2603.28817](http://arxiv.org/abs/2603.28817)|null|
|**2026-03-29**|**Safety Guardrails in the Sky: Realizing Control Barrier Functions on the VISTA F-16 Jet**|Andrew W. Singletary et.al.|[2603.27912](http://arxiv.org/abs/2603.27912)|null|
|**2026-03-29**|**Dual-Stage LLM Framework for Scenario-Centric Semantic Interpretation in Driving Assistance**|Jean Douglas Carvalho et.al.|[2603.27536](http://arxiv.org/abs/2603.27536)|null|
|**2026-01-30**|**BeSafe-Bench: Unveiling Behavioral Safety Risks of Situated Agents in Functional Environments**|Yuxuan Li et.al.|[2603.25747](http://arxiv.org/abs/2603.25747)|null|
|**2026-03-26**|**SafeMath: Inference-time Safety improves Math Accuracy**|Sagnik Basu et.al.|[2603.25201](http://arxiv.org/abs/2603.25201)|null|
|**2026-03-26**|**On the Foundations of Trustworthy Artificial Intelligence**|TJ Dunham et.al.|[2603.24904](http://arxiv.org/abs/2603.24904)|null|
|**2026-03-24**|**SafeSeek: Universal Attribution of Safety Circuits in Language Models**|Miao Yu et.al.|[2603.23268](http://arxiv.org/abs/2603.23268)|null|
|**2026-03-24**|**Improving Safety Alignment via Balanced Direct Preference Optimization**|Shiji Zhao et.al.|[2603.22829](http://arxiv.org/abs/2603.22829)|null|
|**2026-03-21**|**T-MAP: Red-Teaming LLM Agents with Trajectory-aware Evolutionary Search**|Hyomin Lee et.al.|[2603.22341](http://arxiv.org/abs/2603.22341)|null|
|**2026-04-23**|**Structured Visual Narratives Undermine Safety Alignment in Multimodal Large Language Models**|Rui Yang Tan et.al.|[2603.21697](http://arxiv.org/abs/2603.21697)|null|
|**2026-03-28**|**Alignment Whack-a-Mole : Finetuning Activates Verbatim Recall of Copyrighted Books in Large Language Models**|Xinyue Liu et.al.|[2603.20957](http://arxiv.org/abs/2603.20957)|null|
|**2026-03-19**|**The Causal Impact of Tool Affordance on Safety Alignment in LLM Agents**|Shasha Yu et.al.|[2603.20320](http://arxiv.org/abs/2603.20320)|null|
|**2026-03-01**|**Enhancing Safety of Large Language Models via Embedding Space Separation**|Xu Zhao et.al.|[2603.20206](http://arxiv.org/abs/2603.20206)|null|
|**2026-02-05**|**Visual Exclusivity Attacks: Automatic Multimodal Red Teaming via Agentic Planning**|Yunbei Zhang et.al.|[2603.20198](http://arxiv.org/abs/2603.20198)|null|
|**2026-03-20**|**Evolving Jailbreaks: Automated Multi-Objective Long-Tail Attacks on Large Language Models**|Wenjing Hong et.al.|[2603.20122](http://arxiv.org/abs/2603.20122)|null|
|**2026-02-27**|**LSR: Linguistic Safety Robustness Benchmark for Low-Resource West African Languages**|Godwin Abuh Faruna et.al.|[2603.19273](http://arxiv.org/abs/2603.19273)|null|
|**2026-03-19**|**MOSAIC: Multi-Objective Slice-Aware Iterative Curation for Alignment**|Yipu Dou et.al.|[2603.18637](http://arxiv.org/abs/2603.18637)|null|
|**2026-03-19**|**Expert Personas Improve LLM Alignment but Damage Accuracy: Bootstrapping Intent-Based Persona Routing with PRISM**|Zizhao Hu et.al.|[2603.18507](http://arxiv.org/abs/2603.18507)|null|
|**2026-05-15**|**IndicSafe: A Benchmark for Evaluating Multilingual LLM Safety in South Asia**|Priyaranjan Pattnayak et.al.|[2603.17915](http://arxiv.org/abs/2603.17915)|null|
|**2026-03-19**|**Harm or Humor: A Multimodal, Multilingual Benchmark for Overt and Covert Harmful Humor**|Ahmed Sharshar et.al.|[2603.17759](http://arxiv.org/abs/2603.17759)|null|
|**2026-03-18**|**UniSAFE: A Comprehensive Benchmark for Safety Evaluation of Unified Multimodal Models**|Segyu Lee et.al.|[2603.17476](http://arxiv.org/abs/2603.17476)|null|
|**2026-03-18**|**SafeTutors: Benchmarking Pedagogical Safety in AI Tutoring Systems**|Rima Hazra et.al.|[2603.17373](http://arxiv.org/abs/2603.17373)|null|
|**2026-03-18**|**Understanding and Defending VLM Jailbreaks via Jailbreak-Related Representation Shift**|Zhihua Wei et.al.|[2603.17372](http://arxiv.org/abs/2603.17372)|null|
|**2026-05-03**|**Towards Safer Large Reasoning Models by Promoting Safety Decision-Making before Chain-of-Thought Generation**|Jianan Chen et.al.|[2603.17368](http://arxiv.org/abs/2603.17368)|null|
|**2026-05-19**|**Contrastive Reasoning Alignment: Reinforcement Learning from Hidden Representations**|Haozheng Luo et.al.|[2603.17305](http://arxiv.org/abs/2603.17305)|null|
|**2026-03-17**|**Visual Distraction Undermines Moral Reasoning in Vision-Language Models**|Xinyi Yang et.al.|[2603.16445](http://arxiv.org/abs/2603.16445)|null|
|**2026-03-17**|**MOSAIC: Composable Safety Alignment with Modular Control Tokens**|Jingyu Peng et.al.|[2603.16210](http://arxiv.org/abs/2603.16210)|null|
|**2026-03-15**|**State-Dependent Safety Failures in Multi-Turn Language Model Interaction**|Pengcheng Li et.al.|[2603.15684](http://arxiv.org/abs/2603.15684)|null|
|**2026-03-16**|**Are Dilemmas and Conflicts in LLM Alignment Solvable? A View from Priority Graph**|Zhenheng Tang et.al.|[2603.15527](http://arxiv.org/abs/2603.15527)|null|
|**2026-03-16**|**SFCoT: Safer Chain-of-Thought via Active Safety Evaluation and Calibration**|Yu Pan et.al.|[2603.15397](http://arxiv.org/abs/2603.15397)|null|
|**2026-03-16**|**Directional Embedding Smoothing for Robust Vision Language Models**|Ye Wang et.al.|[2603.15259](http://arxiv.org/abs/2603.15259)|null|
|**2026-04-16**|**OmniCompliance-100K: A Multi-Domain, Rule-Grounded, Real-World Safety Compliance Dataset**|Wenbin Hu et.al.|[2603.13933](http://arxiv.org/abs/2603.13933)|null|
|**2026-03-09**|**From Refusal Tokens to Refusal Control: Discovering and Steering Category-Specific Refusal Directions**|Rishab Alagharu et.al.|[2603.13359](http://arxiv.org/abs/2603.13359)|null|
|**2026-02-28**|**Pragma-VL: Towards a Pragmatic Arbitration of Safety and Helpfulness in MLLMs**|Ming Wen et.al.|[2603.13292](http://arxiv.org/abs/2603.13292)|null|
|**2026-03-30**|**Colluding LoRA: A Compositional Vulnerability in LLM Safety Alignment**|Sihao Ding et.al.|[2603.12681](http://arxiv.org/abs/2603.12681)|null|
|**2026-03-12**|**Deactivating Refusal Triggers: Understanding and Mitigating Overrefusal in Safety Alignment**|Zhiyu Xue et.al.|[2603.11388](http://arxiv.org/abs/2603.11388)|null|
|**2026-05-28**|**Jailbreak Scaling Laws for Large Language Models: Polynomial-Exponential Crossover**|Indranil Halder et.al.|[2603.11331](http://arxiv.org/abs/2603.11331)|null|
|**2026-04-02**|**LLM2Vec-Gen: Generative Embeddings from Large Language Models**|Parishad BehnamGhader et.al.|[2603.10913](http://arxiv.org/abs/2603.10913)|null|
|**2026-03-10**|**GR-SAP: Generative Replay for Safety Alignment Preservation during Fine-Tuning**|Zhouxiang Fang et.al.|[2603.10243](http://arxiv.org/abs/2603.10243)|null|
|**2026-03-10**|**Multi-Stream Perturbation Attack: Breaking Safety Alignment of Thinking LLMs Through Concurrent Task Interference**|Fan Yang et.al.|[2603.10091](http://arxiv.org/abs/2603.10091)|null|
|**2026-03-10**|**ADVERSA: Measuring Multi-Turn Guardrail Degradation and Judge Reliability in Large Language Models**|Harry Owiredu-Ashley et.al.|[2603.10068](http://arxiv.org/abs/2603.10068)|null|
|**2026-03-30**|**Model Merging in the Era of Large Language Models: Methods, Applications, and Future Directions**|Mingyang Song et.al.|[2603.09938](http://arxiv.org/abs/2603.09938)|null|
|**2026-03-10**|**OOD-MMSafe: Advancing MLLM Safety from Harmful Intent to Hidden Consequences**|Ming Wen et.al.|[2603.09706](http://arxiv.org/abs/2603.09706)|null|
|**2026-03-10**|**Reasoning-Oriented Programming: Chaining Semantic Gadgets to Jailbreak Large Vision Language Models**|Quanchen Zou et.al.|[2603.09246](http://arxiv.org/abs/2603.09246)|null|
|**2026-03-09**|**The Struggle Between Continuation and Refusal: A Mechanistic Analysis of the Continuation-Triggered Jailbreak in LLMs**|Yonghong Deng et.al.|[2603.08234](http://arxiv.org/abs/2603.08234)|null|
|**2026-03-22**|**Invisible Safety Threat: Malicious Finetuning for LLM via Steganography**|Guangnian Wan et.al.|[2603.08104](http://arxiv.org/abs/2603.08104)|null|
|**2026-06-05**|**Few Tokens, Big Leverage: Preserving Safety Alignment by Constraining Safety Tokens during Fine-tuning**|Guoli Wang et.al.|[2603.07445](http://arxiv.org/abs/2603.07445)|null|
|**2026-05-26**|**CompassDPO: Dynamics-Controlled Direct Preference Optimization for Robust Safety Alignment**|Jilong Liu et.al.|[2603.07211](http://arxiv.org/abs/2603.07211)|null|
|**2026-03-07**|**Two Frames Matter: A Temporal Attack for Text-to-Video Model Jailbreaking**|Moyang Chen et.al.|[2603.07028](http://arxiv.org/abs/2603.07028)|null|
|**2026-03-07**|**Can Safety Emerge from Weak Supervision? A Systematic Analysis of Small Language Models**|Punyajoy Saha et.al.|[2603.07017](http://arxiv.org/abs/2603.07017)|null|
|**2026-03-06**|**Safe Transformer: An Explicit Safety Bit For Interpretable And Controllable Alignment**|Jingyuan Feng et.al.|[2603.06727](http://arxiv.org/abs/2603.06727)|null|
|**2026-03-13**|**Knowing without Acting: The Disentangled Geometry of Safety Mechanisms in Large Language Models**|Jinman Wu et.al.|[2603.05773](http://arxiv.org/abs/2603.05773)|null|
|**2026-03-06**|**ThaiSafetyBench: Assessing Language Model Safety in Thai Cultural Contexts**|Trapoom Ukarapol et.al.|[2603.04992](http://arxiv.org/abs/2603.04992)|null|
|**2026-03-05**|**Why Is RLHF Alignment Shallow? A Gradient Analysis**|Robin Young et.al.|[2603.04851](http://arxiv.org/abs/2603.04851)|null|
|**2026-05-14**|**Benchmark of Benchmarks: Unpacking Influence and Code Repository Quality in LLM Safety Benchmarks**|Junjie Chu et.al.|[2603.04459](http://arxiv.org/abs/2603.04459)|null|
|**2026-02-03**|**SalamahBench: Toward Standardized Safety Evaluation for Arabic Language Models**|Omar Abdelnasser et.al.|[2603.04410](http://arxiv.org/abs/2603.04410)|null|
|**2026-03-04**|**Efficient Refusal Ablation in LLM through Optimal Transport**|Geraldin Nanfack et.al.|[2603.04355](http://arxiv.org/abs/2603.04355)|null|
|**2026-03-04**|**When Safety Becomes a Vulnerability: Exploiting LLM Alignment Homogeneity for Transferable Blocking in RAG**|Junchen Li et.al.|[2603.03919](http://arxiv.org/abs/2603.03919)|null|
|**2026-03-03**|**SafeCRS: Personalized Safety Alignment for LLM-Based Conversational Recommender Systems**|Haochang Hao et.al.|[2603.03536](http://arxiv.org/abs/2603.03536)|null|
|**2026-02-10**|**Discern Truth from Falsehood: Reducing Over-Refusal via Contrastive Refinement**|Yuxiao Lu et.al.|[2603.03323](http://arxiv.org/abs/2603.03323)|null|
|**2026-03-03**|**TAO-Attack: Toward Advanced Optimization-Based Jailbreak Attacks for Large Language Models**|Zhi Xu et.al.|[2603.03081](http://arxiv.org/abs/2603.03081)|null|
|**2026-03-03**|**From Shallow to Deep: Pinning Semantic Intent via Causal GRPO**|Shuyi Zhou et.al.|[2603.02675](http://arxiv.org/abs/2603.02675)|null|
|**2026-03-03**|**ExpGuard: LLM Content Moderation in Specialized Domains**|Minseok Choi et.al.|[2603.02588](http://arxiv.org/abs/2603.02588)|null|
|**2026-03-02**|**Co-Evolutionary Multi-Modal Alignment via Structured Adversarial Evolution**|Guoxin Shi et.al.|[2603.01784](http://arxiv.org/abs/2603.01784)|null|
|**2026-04-03**|**SafeSci: Safety Evaluation of Large Language Models in Science Domains and Beyond**|Xiangyang Zhu et.al.|[2603.01589](http://arxiv.org/abs/2603.01589)|null|
|**2026-03-02**|**Inference-Time Safety For Code LLMs Via Retrieval-Augmented Revision**|Manisha Mukherjee et.al.|[2603.01494](http://arxiv.org/abs/2603.01494)|null|
|**2026-03-11**|**Defensive Refusal Bias: How Safety Alignment Fails Cyber Defenders**|David Campbell et.al.|[2603.01246](http://arxiv.org/abs/2603.01246)|null|
|**2026-03-31**|**Towards Policy-Adaptive Image Guardrail: Benchmark and Method**|Caiyong Piao et.al.|[2603.01228](http://arxiv.org/abs/2603.01228)|null|
|**2026-02-28**|**Antibody: Strengthening Defense Against Harmful Fine-Tuning for Large Language Models via Attenuating Harmful Gradient Influence**|Quoc Minh Nguyen et.al.|[2603.00498](http://arxiv.org/abs/2603.00498)|null|
|**2026-02-10**|**The Hidden Costs of Domain Fine-Tuning: Pii-Bearing Data Degrades Safety and Increases Leakage**|Jayesh Choudhari et.al.|[2603.00061](http://arxiv.org/abs/2603.00061)|null|
|**2026-02-27**|**SafeGen-LLM: Enhancing Safety Generalization in Task Planning for Robotic Systems**|Jialiang Fan et.al.|[2602.24235](http://arxiv.org/abs/2602.24235)|null|
|**2026-02-27**|**GuardAlign: Test-time Safety Alignment in Multimodal Large Language Models**|Xingyu Zhu et.al.|[2602.24027](http://arxiv.org/abs/2602.24027)|null|
|**2026-02-26**|**CourtGuard: A Model-Agnostic Framework for Zero-Shot Policy Adaptation in LLM Safety**|Umid Suleymanov et.al.|[2602.22557](http://arxiv.org/abs/2602.22557)|null|
|**2026-02-26**|**Multilingual Safety Alignment Via Sparse Weight Editing**|Jiaming Liang et.al.|[2602.22554](http://arxiv.org/abs/2602.22554)|null|
|**2026-03-03**|**A Multi-Turn Framework for Evaluating AI Misuse in Fraud and Cybercrime Scenarios**|Kimberly T. Mai et.al.|[2602.21831](http://arxiv.org/abs/2602.21831)|null|
|**2026-02-24**|**Alignment-Weighted DPO: A principled reasoning approach to improve safety alignment**|Mengxuan Hu et.al.|[2602.21346](http://arxiv.org/abs/2602.21346)|null|
|**2026-02-24**|**Evaluating Proactive Risk Awareness of Large Language Models**|Xuan Luo et.al.|[2602.20976](http://arxiv.org/abs/2602.20976)|null|
|**2026-02-24**|**ID-LoRA: Efficient Low-Rank Adaptation Inspired by Matrix Interpolative Decomposition**|Xindian Ma et.al.|[2602.20727](http://arxiv.org/abs/2602.20727)|null|
|**2026-02-09**|**CAGE: A Framework for Culturally Adaptive Red-Teaming Benchmark Generation**|Chaeyun Kim et.al.|[2602.20170](http://arxiv.org/abs/2602.20170)|null|
|**2026-05-21**|**BarrierSteer: LLM Safety via Learning Barrier Steering**|Thanh Q. Tran et.al.|[2602.20102](http://arxiv.org/abs/2602.20102)|null|
|**2026-02-23**|**Hiding in Plain Text: Detecting Concealed Jailbreaks via Activation Disentanglement**|Amirhossein Farzam et.al.|[2602.19396](http://arxiv.org/abs/2602.19396)|null|
|**2026-02-08**|**The Algorithmic Unconscious: Structural Mechanisms and Implicit Biases in Large Language Models**|Philippe Boisnard et.al.|[2602.18468](http://arxiv.org/abs/2602.18468)|null|
|**2026-02-06**|**Can LLM Safety Be Ensured by Constraining Parameter Regions?**|Zongmin Li et.al.|[2602.17696](http://arxiv.org/abs/2602.17696)|null|
|**2026-03-11**|**LexiSafe: Offline Safe Reinforcement Learning with Lexicographic Safety-Reward Hierarchy**|Hsin-Jung Yang et.al.|[2602.17312](http://arxiv.org/abs/2602.17312)|null|
|**2026-02-19**|**Fail-Closed Alignment for Large Language Models**|Zachary Coalson et.al.|[2602.16977](http://arxiv.org/abs/2602.16977)|null|
|**2026-02-18**|**DeepContext: Stateful Real-Time Detection of Multi-Turn Adversarial Intent Drift in LLMs**|Justin Albrethsen et.al.|[2602.16935](http://arxiv.org/abs/2602.16935)|null|
|**2026-03-15**|**Narrow Fine-Tuning Erodes Safety Alignment in Vision-Language Agents**|Idhant Gulati et.al.|[2602.16931](http://arxiv.org/abs/2602.16931)|null|
|**2026-06-12**|**NeST: Neuron Selective Tuning for LLM Safety**|Sasha Behrouzi et.al.|[2602.16835](http://arxiv.org/abs/2602.16835)|null|
|**2026-02-18**|**IndicJR: A Judge-Free Benchmark of Jailbreak Robustness in South Asian Languages**|Priyaranjan Pattnayak et.al.|[2602.16832](http://arxiv.org/abs/2602.16832)|null|
|**2026-02-18**|**Align Once, Benefit Multilingually: Enforcing Multilingual Consistency for LLM Safety Alignment**|Yuyan Bu et.al.|[2602.16660](http://arxiv.org/abs/2602.16660)|null|
|**2026-02-17**|**The Geometry of Alignment Collapse: When Fine-Tuning Breaks Safety**|Max Springer et.al.|[2602.15799](http://arxiv.org/abs/2602.15799)|null|
|**2026-05-28**|**Multi-Turn Adaptive Prompting Attack on Large Vision-Language Models**|In Chong Choi et.al.|[2602.14399](http://arxiv.org/abs/2602.14399)|null|
|**2026-02-14**|**Bridging the Multilingual Safety Divide: Efficient, Culturally-Aware Alignment for Global South Languages**|Somnath Banerjee et.al.|[2602.13867](http://arxiv.org/abs/2602.13867)|null|
|**2026-06-29**|**Mitigating the Safety-utility Trade-off in LLM Alignment via Adaptive Safe Context Learning**|Yanbo Wang et.al.|[2602.13562](http://arxiv.org/abs/2602.13562)|null|
|**2026-02-05**|**ProMoral-Bench: Evaluating Prompting Strategies for Moral Reasoning and Safety in LLMs**|Rohan Subramanian Thomas et.al.|[2602.13274](http://arxiv.org/abs/2602.13274)|null|
|**2026-05-09**|**MalTool: Malicious Tool Attacks on LLM Agents**|Yuepeng Hu et.al.|[2602.12194](http://arxiv.org/abs/2602.12194)|null|
|**2026-02-12**|**SafeNeuron: Neuron-Level Safety Alignment for Large Language Models**|Zhaoxin Wang et.al.|[2602.12158](http://arxiv.org/abs/2602.12158)|null|
|**2026-02-12**|**DeepSight: An All-in-One LM Safety Toolkit**|Bo Zhang et.al.|[2602.12092](http://arxiv.org/abs/2602.12092)|null|
|**2026-04-28**|**Evaluating LLM Safety Under Repeated Inference via Accelerated Prompt Stress Testing**|Keita Broadwater et.al.|[2602.11786](http://arxiv.org/abs/2602.11786)|null|
|**2025-12-08**|**Response-Based Knowledge Distillation for Multilingual Jailbreak Prevention Unwittingly Compromises Safety**|Max Zhang et.al.|[2602.11157](http://arxiv.org/abs/2602.11157)|null|
|**2026-02-11**|**Safety Recovery in Reasoning Models Is Only a Few Early Steering Steps Away**|Soumya Suvra Ghosal et.al.|[2602.11096](http://arxiv.org/abs/2602.11096)|null|
|**2026-02-09**|**Red-teaming the Multimodal Reasoning: Jailbreaking Vision-Language Models via Cross-modal Entanglement Attacks**|Yu Yan et.al.|[2602.10148](http://arxiv.org/abs/2602.10148)|null|
|**2026-02-11**|**The Devil Behind Moltbook: Anthropic Safety is Always Vanishing in Self-Evolving AI Societies**|Chenxu Wang et.al.|[2602.09877](http://arxiv.org/abs/2602.09877)|null|
|**2026-03-03**|**Steer2Edit: From Activation Steering to Component-Level Editing**|Chung-En Sun et.al.|[2602.09870](http://arxiv.org/abs/2602.09870)|null|
|**2026-02-10**|**Stop Testing Attacks, Start Diagnosing Defenses: The Four-Checkpoint Framework Reveals Where LLM Safety Breaks**|Hayfa Dhahbi et.al.|[2602.09629](http://arxiv.org/abs/2602.09629)|null|
|**2026-02-10**|**A Behavioral Fingerprint for Large Language Models: Provenance Tracking via Refusal Vectors**|Zhenyu Xu et.al.|[2602.09434](http://arxiv.org/abs/2602.09434)|null|
|**2026-02-09**|**Large Language Lobotomy: Jailbreaking Mixture-of-Experts via Expert Silencing**|Jona te Lintelo et.al.|[2602.08741](http://arxiv.org/abs/2602.08741)|null|
|**2026-02-08**|**Robustness of Vision Language Models Against Split-Image Harmful Input Attacks**|Md Rafi Ur Rashid et.al.|[2602.08136](http://arxiv.org/abs/2602.08136)|null|
|**2026-02-08**|**Lost in Translation? A Comparative Study on the Cross-Lingual Transfer of Composite Harms**|Vaibhav Shukla et.al.|[2602.07963](http://arxiv.org/abs/2602.07963)|null|
|**2026-05-12**|**Safety Alignment as Continual Learning: Mitigating the Alignment Tax via Orthogonal Gradient Projection**|Guanglong Sun et.al.|[2602.07892](http://arxiv.org/abs/2602.07892)|null|
|**2026-02-18**|**Vision and Language: Novel Representations and Artificial intelligence for Driving Scene Safety Assessment and Autonomous Vehicle Planning**|Ross Greer et.al.|[2602.07680](http://arxiv.org/abs/2602.07680)|null|
|**2026-02-07**|**Do Large Language Models Reflect Demographic Pluralism in Safety?**|Usman Naseem et.al.|[2602.07376](http://arxiv.org/abs/2602.07376)|null|
|**2026-05-21**|**Revisiting Robustness for LLM Safety Alignment via Selective Geometry Control**|Yonghui Yang et.al.|[2602.07340](http://arxiv.org/abs/2602.07340)|null|
|**2026-01-31**|**Steering to Say No: Configurable Refusal via Activation Steering in Vision Language Models**|Jiaxi Yang et.al.|[2602.07013](http://arxiv.org/abs/2602.07013)|null|
|**2026-06-02**|**TamperBench: Systematically Stress-Testing LLM Safety Under Fine-Tuning and Tampering**|Saad Hossain et.al.|[2602.06911](http://arxiv.org/abs/2602.06911)|null|
|**2026-02-06**|**SEMA: Simple yet Effective Learning for Multi-Turn Jailbreak Attacks**|Mingqian Feng et.al.|[2602.06854](http://arxiv.org/abs/2602.06854)|null|
|**2026-02-06**|**Beyond Static Alignment: Hierarchical Policy Control for LLM Safety via Risk-Aware Chain-of-Thought**|Jianfeng Si et.al.|[2602.06650](http://arxiv.org/abs/2602.06650)|null|
|**2026-06-17**|**Graphs Don't Stay Secret: Practical Subgraph Reconstruction Attacks on Defended Graph RAG**|Minkyoo Song et.al.|[2602.06495](http://arxiv.org/abs/2602.06495)|null|
|**2026-02-05**|**GRP-Obliteration: Unaligning LLMs With a Single Unlabeled Prompt**|Mark Russinovich et.al.|[2602.06258](http://arxiv.org/abs/2602.06258)|null|
|**2026-05-11**|**f-GRPO and Beyond: Divergence-Based Reinforcement Learning Algorithms for General LLM Alignment**|Rajdeep Haldar et.al.|[2602.05946](http://arxiv.org/abs/2602.05946)|null|
|**2026-02-06**|**Causal Front-Door Adjustment for Robust Jailbreak Attacks on LLMs**|Yao Zhou et.al.|[2602.05444](http://arxiv.org/abs/2602.05444)|null|
|**2026-03-15**|**Faithful Bi-Directional Model Steering via Distribution Matching and Distributed Interchange Interventions**|Yuntai Bao et.al.|[2602.05234](http://arxiv.org/abs/2602.05234)|null|
|**2026-02-11**|**Surgery: Mitigating Harmful Fine-Tuning for Large Language Models via Attention Sink**|Guozhi Liu et.al.|[2602.05228](http://arxiv.org/abs/2602.05228)|null|
|**2026-04-20**|**Uncertainty Quantification in LLM Agents: Foundations, Emerging Challenges, and Opportunities**|Changdae Oh et.al.|[2602.05073](http://arxiv.org/abs/2602.05073)|null|
|**2026-02-03**|**Steering Externalities: Benign Activation Steering Unintentionally Increases Jailbreak Risk for Large Language Models**|Chen Xiong et.al.|[2602.04896](http://arxiv.org/abs/2602.04896)|null|
|**2026-02-04**|**Trust The Typical**|Debargha Ganguly et.al.|[2602.04581](http://arxiv.org/abs/2602.04581)|null|
|**2026-04-04**|**RASA: Routing-Aware Safety Alignment for Mixture-of-Experts Models**|Jiacheng Liang et.al.|[2602.04448](http://arxiv.org/abs/2602.04448)|null|
|**2026-02-04**|**How Few-shot Demonstrations Affect Prompt-based Defenses Against LLM Jailbreak Attacks**|Yanshu Wang et.al.|[2602.04294](http://arxiv.org/abs/2602.04294)|null|
|**2026-02-03**|**Modular Safety Guardrails Are Necessary for Foundation-Model-Enabled Robots in the Real World**|Joonkyung Kim et.al.|[2602.04056](http://arxiv.org/abs/2602.04056)|null|
|**2026-04-30**|**Beyond Suffixes: Token Position in GCG Adversarial Attacks on Large Language Models**|Hicham Eddoubi et.al.|[2602.03265](http://arxiv.org/abs/2602.03265)|null|
|**2026-06-06**|**TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking**|Yu Cheng et.al.|[2602.03224](http://arxiv.org/abs/2602.03224)|null|
|**2026-02-01**|**To Defend Against Cyber Attacks, We Must Teach AI Agents to Hack**|Terry Yue Zhuo et.al.|[2602.02595](http://arxiv.org/abs/2602.02595)|null|
|**2026-05-25**|**Reward-free Alignment for Conflicting Objectives**|Peter Chen et.al.|[2602.02495](http://arxiv.org/abs/2602.02495)|null|
|**2026-02-02**|**David vs. Goliath: Verifiable Agent-to-Agent Jailbreaking via Reinforcement Learning**|Samuel Nellessen et.al.|[2602.02395](http://arxiv.org/abs/2602.02395)|null|
|**2026-05-12**|**RACC: Representation-Aware Coverage Criteria for LLM Safety Testing**|Zeming Wei et.al.|[2602.02280](http://arxiv.org/abs/2602.02280)|null|
|**2026-02-02**|**Mitigating Safety Tax via Distribution-Grounded Refinement in Large Reasoning Models**|Yingsha Xie et.al.|[2602.02136](http://arxiv.org/abs/2602.02136)|null|
|**2026-02-02**|**Light Alignment Improves LLM Safety via Model Self-Reflection with a Single Neuron**|Sicheng Shen et.al.|[2602.02027](http://arxiv.org/abs/2602.02027)|null|
|**2026-02-02**|**Expected Harm: Rethinking Safety Evaluation of (Mis)Aligned LLMs**|Yen-Shan Chen et.al.|[2602.01600](http://arxiv.org/abs/2602.01600)|null|
|**2026-02-06**|**MAGIC: A Co-Evolving Attacker-Defender Adversarial Game for Robust LLM Safety**|Xiaoyu Wen et.al.|[2602.01539](http://arxiv.org/abs/2602.01539)|null|
|**2026-02-01**|**Who Transfers Safety? Identifying and Targeting Cross-Lingual Shared Safety Neurons**|Xianhui Zhang et.al.|[2602.01283](http://arxiv.org/abs/2602.01283)|null|
|**2026-01-31**|**Self-Guard: Defending Large Reasoning Models via enhanced self-reflection**|Jingnan Zheng et.al.|[2602.00707](http://arxiv.org/abs/2602.00707)|null|
|**2026-01-31**|**Jailbreaking LLMs via Calibration**|Yuxuan Lu et.al.|[2602.00619](http://arxiv.org/abs/2602.00619)|null|
|**2026-05-13**|**SPOT: Selective Prompt Projection via Total Variation for Inference-Only Safe Text-to-Image Generation**|Minhyuk Lee et.al.|[2602.00616](http://arxiv.org/abs/2602.00616)|null|
|**2026-01-31**|**Text is All You Need for Vision-Language Model Jailbreaking**|Yihang Chen et.al.|[2602.00420](http://arxiv.org/abs/2602.00420)|null|
|**2026-04-02**|**Safer by Diffusion, Broken by Context: Diffusion LLM's Safety Blessing and Its Failure Mode**|Zeyuan He et.al.|[2602.00388](http://arxiv.org/abs/2602.00388)|null|
|**2026-01-30**|**MHDash: An Online Platform for Benchmarking Mental Health-Aware AI Assistants**|Yihe Zhang et.al.|[2602.00353](http://arxiv.org/abs/2602.00353)|null|
|**2026-01-20**|**Simple Role Assignment is Extraordinarily Effective for Safety Alignment**|Zhou Ziheng et.al.|[2602.00061](http://arxiv.org/abs/2602.00061)|null|
|**2026-01-19**|**LSSF: Safety Alignment for Large Language Models through Low-Rank Safety Subspace Fusion**|Guanghao Zhou et.al.|[2602.00038](http://arxiv.org/abs/2602.00038)|null|
|**2026-05-13**|**THINKSAFE: Self-Generated Safety Alignment for Reasoning Models**|Seanie Lee et.al.|[2601.23143](http://arxiv.org/abs/2601.23143)|null|
|**2026-02-08**|**Statistical Estimation of Adversarial Risk in Large Language Models under Best-of-N Sampling**|Mingqian Feng et.al.|[2601.22636](http://arxiv.org/abs/2601.22636)|null|
|**2026-02-13**|**Layer-wise Swapping for Generalizable Multilingual Safety**|Hyunseo Shin et.al.|[2601.22620](http://arxiv.org/abs/2601.22620)|null|
|**2026-01-29**|**Jailbreaks on Vision Language Model via Multimodal Reasoning**|Aarush Noheria et.al.|[2601.22398](http://arxiv.org/abs/2601.22398)|null|
|**2026-01-19**|**In Vino Veritas and Vulnerabilities: Examining LLM Safety via Drunk Language Inducement**|Anudeex Shetty et.al.|[2601.22169](http://arxiv.org/abs/2601.22169)|null|
|**2026-06-09**|**Making Models Unmergeable via Scaling-Sensitive Loss Landscape**|Minwoo Jang et.al.|[2601.21898](http://arxiv.org/abs/2601.21898)|null|
|**2026-01-29**|**RerouteGuard: Understanding and Mitigating Adversarial Risks for LLM Routing**|Wenhui Zhang et.al.|[2601.21380](http://arxiv.org/abs/2601.21380)|null|
|**2026-01-28**|**ICON: Intent-Context Coupling for Efficient Multi-Turn Jailbreak Attack**|Xingwei Lin et.al.|[2601.20903](http://arxiv.org/abs/2601.20903)|null|
|**2026-05-04**|**LLM-VA: Resolving the Jailbreak-Overrefusal Trade-off via Vector Alignment**|Haonan Zhang et.al.|[2601.19487](http://arxiv.org/abs/2601.19487)|null|
|**2026-01-27**|**LLMs Can Unlearn Refusal with Only 1,000 Benign Samples**|Yangyang Guo et.al.|[2601.19231](http://arxiv.org/abs/2601.19231)|null|
|**2026-01-30**|**TriPlay-RL: Tri-Role Self-Play Reinforcement Learning for LLM Safety Alignment**|Zhewen Tan et.al.|[2601.18292](http://arxiv.org/abs/2601.18292)|null|
|**2026-01-25**|**Prompt Injection Evaluations: Refusal Boundary Instability and Artifact-Dependent Compliance in GPT-4-Series Models**|Thomas Heverin et.al.|[2601.17911](http://arxiv.org/abs/2601.17911)|null|
|**2026-06-26**|**Health-ORSC-Bench: A Benchmark for Measuring Over-Refusal and Safety Completion in Health Context**|Zhihao Zhang et.al.|[2601.17642](http://arxiv.org/abs/2601.17642)|null|
|**2026-01-24**|**The Shadow Self: Intrinsic Value Misalignment in Large Language Model Agents**|Chen Chen et.al.|[2601.17344](http://arxiv.org/abs/2601.17344)|null|
|**2026-01-23**|**Beyond Instrumental and Substitutive Paradigms: Introducing Machine Culture as an Emergent Phenomenon in Large Language Models**|Yueqing Hu et.al.|[2601.17096](http://arxiv.org/abs/2601.17096)|null|
|**2026-01-23**|**Competing Visions of Ethical AI: A Case Study of OpenAI**|Melissa Wilfley et.al.|[2601.16513](http://arxiv.org/abs/2601.16513)|null|
|**2026-01-23**|**SafeThinker: Reasoning about Risk to Deepen Safety Beyond Shallow Alignment**|Xianya Fang et.al.|[2601.16506](http://arxiv.org/abs/2601.16506)|null|
|**2026-01-23**|**Persona Jailbreaking in Large Language Models**|Jivnesh Sandhan et.al.|[2601.16466](http://arxiv.org/abs/2601.16466)|null|
|**2026-01-25**|**Universal Refusal Circuits Across LLMs: Cross-Model Transfer via Trajectory Replay and Concept-Basis Reconstruction**|Tony Cristofano et.al.|[2601.16034](http://arxiv.org/abs/2601.16034)|null|
|**2026-01-22**|**Attributing and Exploiting Safety Vectors through Global Optimization in Large Language Models**|Fengheng Chu et.al.|[2601.15801](http://arxiv.org/abs/2601.15801)|null|
|**2026-01-22**|**Beyond Visual Safety: Jailbreaking Multimodal Large Language Models for Harmful Image Generation via Semantic-Agnostic Inputs**|Mingyu Yu et.al.|[2601.15698](http://arxiv.org/abs/2601.15698)|null|
|**2026-07-02**|**YuFeng-XGuard: A Reasoning-Centric, Interpretable, and Flexible Guardrail Model for Large Language Models**|Junyu Lin et.al.|[2601.15588](http://arxiv.org/abs/2601.15588)|null|
|**2026-01-16**|**Guardrails for trust, safety, and ethical development and deployment of Large Language Models (LLM)**|Anjanava Biswas et.al.|[2601.14298](http://arxiv.org/abs/2601.14298)|null|
|**2026-01-02**|**The Slow Drift of Support: Boundary Failures in Multi-Turn Mental Health LLM Dialogues**|Youyou Cheng et.al.|[2601.14269](http://arxiv.org/abs/2601.14269)|null|
|**2026-05-19**|**VirtualCrime: Evaluating Criminal Potential of Large Language Models via Sandbox Simulation**|Yilin Tang et.al.|[2601.13981](http://arxiv.org/abs/2601.13981)|null|
|**2026-03-23**|**DriveSafe: A Hierarchical Risk Taxonomy for Safety-Critical LLM-Based Driving Assistants**|Abhishek Kumar et.al.|[2601.12138](http://arxiv.org/abs/2601.12138)|null|
|**2026-06-27**|**Preserving Fairness and Safety in Quantized LLMs Through Critical Weight Protection**|Muhammad Alif Al Hakim et.al.|[2601.12033](http://arxiv.org/abs/2601.12033)|null|
|**2026-03-19**|**AJAR: Adaptive Jailbreak Architecture for Red-teaming**|Yipu Dou et.al.|[2601.10971](http://arxiv.org/abs/2601.10971)|null|
|**2026-07-07**|**Agents at Risk: How Users Unwittingly Undermine LLM Safety**|Fengchao Chen et.al.|[2601.10758](http://arxiv.org/abs/2601.10758)|null|
|**2026-01-15**|**Be Your Own Red Teamer: Safety Alignment via Self-Play and Reflective Experience Replay**|Hao Wang et.al.|[2601.10589](http://arxiv.org/abs/2601.10589)|null|
|**2026-01-30**|**Defending Large Language Models Against Jailbreak Attacks via In-Decoding Safety-Awareness Probing**|Yinzhi Zhao et.al.|[2601.10543](http://arxiv.org/abs/2601.10543)|null|
|**2026-04-26**|**Reasoning Hijacking: The Fragility of Reasoning Alignment in Large Language Models**|Yuansen Liu et.al.|[2601.10294](http://arxiv.org/abs/2601.10294)|null|
|**2026-01-15**|**ReasAlign: Reasoning Enhanced Safety Alignment against Prompt Injection Attack**|Hao Li et.al.|[2601.10173](http://arxiv.org/abs/2601.10173)|null|
|**2026-01-15**|**Understanding and Preserving Safety in Fine-Tuned LLMs**|Jiawen Zhang et.al.|[2601.10141](http://arxiv.org/abs/2601.10141)|null|
|**2025-12-26**|**Cross-Platform Evaluation of Large Language Model Safety in Pediatric Consultations: Evolution of Adversarial Robustness and the Scale Paradox**|Vahideh Zolfaghari et.al.|[2601.09721](http://arxiv.org/abs/2601.09721)|null|
|**2026-01-14**|**SpatialJB: How Text Distribution Art Becomes the "Jailbreak Key" for LLM Guardrails**|Zhiyi Mou et.al.|[2601.09321](http://arxiv.org/abs/2601.09321)|null|
|**2026-01-13**|**Surgical Refusal Ablation: Disentangling Safety from Intelligence via Concept-Guided Spectral Cleaning**|Tony Cristofano et.al.|[2601.08489](http://arxiv.org/abs/2601.08489)|null|
|**2026-01-13**|**Detecting Mental Manipulation in Speech via Synthetic Multi-Speaker Dialogue**|Run Chen et.al.|[2601.08342](http://arxiv.org/abs/2601.08342)|null|
|**2026-01-13**|**Q-realign: Piggybacking Realignment on Quantization for Safe and Efficient LLM Deployment**|Qitao Tan et.al.|[2601.08089](http://arxiv.org/abs/2601.08089)|null|
|**2026-01-12**|**Reasoning over Precedents Alongside Statutes: Case-Augmented Deliberative Alignment for LLM Safety**|Can Jin et.al.|[2601.08000](http://arxiv.org/abs/2601.08000)|null|
|**2026-01-12**|**Stochastic CHAOS: Why Deterministic Inference Kills, and Distributional Variability Is the Heartbeat of Artifical Cognition**|Tanmay Joshi et.al.|[2601.07239](http://arxiv.org/abs/2601.07239)|null|
|**2026-01-12**|**Safeguarding LLM Fine-tuning via Push-Pull Distributional Alignment**|Haozhong Wang et.al.|[2601.07200](http://arxiv.org/abs/2601.07200)|null|
|**2026-01-13**|**SafePro: Evaluating the Safety of Professional-Level AI Agents**|Kaiwen Zhou et.al.|[2601.06663](http://arxiv.org/abs/2601.06663)|null|
|**2026-01-10**|**Tone Matters: The Impact of Linguistic Tone on Hallucination in VLMs**|Weihao Hong et.al.|[2601.06460](http://arxiv.org/abs/2601.06460)|null|
|**2026-01-09**|**The Echo Chamber Multi-Turn LLM Jailbreak**|Ahmad Alobaid et.al.|[2601.05742](http://arxiv.org/abs/2601.05742)|null|
|**2026-01-09**|**Crisis-Bench: Benchmarking Strategic Ambiguity and Reputation Management in Large Language Models**|Cooper Lin et.al.|[2601.05570](http://arxiv.org/abs/2601.05570)|null|
|**2026-01-09**|**Jailbreaking Large Language Models through Iterative Tool-Disguised Attacks via Reinforcement Learning**|Zhaoqi Wang et.al.|[2601.05466](http://arxiv.org/abs/2601.05466)|null|
|**2026-04-20**|**StealthGraph: Exposing Domain-Specific Risks in LLMs through Knowledge-Graph-Guided Harmful Prompt Generation**|Huawei Zheng et.al.|[2601.04740](http://arxiv.org/abs/2601.04740)|null|
|**2026-01-07**|**Accommodation and Epistemic Vigilance: A Pragmatic Account of Why LLMs Fail to Challenge Harmful Beliefs**|Myra Cheng et.al.|[2601.04435](http://arxiv.org/abs/2601.04435)|null|
|**2026-06-21**|**Safety Is Not Universal: The Selective Safety Trap in LLM Alignment**|Iago Alves Brito et.al.|[2601.04389](http://arxiv.org/abs/2601.04389)|null|
|**2026-01-07**|**Safety-Utility Conflicts Are Not Global: Surgical Alignment via Head-Level Diagnosis**|Wang Cai et.al.|[2601.04262](http://arxiv.org/abs/2601.04262)|null|
|**2025-12-05**|**The Forgotten Shield: Safety Grafting in Parameter-Space for Medical MLLMs**|Jiale Zhao et.al.|[2601.04199](http://arxiv.org/abs/2601.04199)|null|
|**2026-04-20**|**When Helpers Become Hazards: A Benchmark for Analyzing Multimodal LLM-Powered Safety in Daily Life**|Xinyue Lou et.al.|[2601.04043](http://arxiv.org/abs/2601.04043)|null|
|**2026-02-24**|**What Matters For Safety Alignment?**|Xing Li et.al.|[2601.03868](http://arxiv.org/abs/2601.03868)|null|
|**2026-01-07**|**ALERT: Zero-shot LLM Jailbreak Detection via Internal Discrepancy Amplification**|Xiao Lin et.al.|[2601.03600](http://arxiv.org/abs/2601.03600)|null|
|**2026-01-07**|**PsychEthicsBench: Evaluating Large Language Models Against Australian Mental Health Ethics**|Yaling Shen et.al.|[2601.03578](http://arxiv.org/abs/2601.03578)|null|
|**2026-01-07**|**STAR-S: Improving Safety Alignment through Self-Taught Reasoning on Safety Rules**|Di Wu et.al.|[2601.03537](http://arxiv.org/abs/2601.03537)|null|
|**2026-04-16**|**GAMBIT: A Gamified Jailbreak Framework for Multimodal Large Language Models**|Xiangdong Hu et.al.|[2601.03416](http://arxiv.org/abs/2601.03416)|null|
|**2026-01-06**|**TRYLOCK: Defense-in-Depth Against LLM Jailbreaks via Layered Preference and Representation Engineering**|Scott Thornton et.al.|[2601.03300](http://arxiv.org/abs/2601.03300)|null|
|**2025-12-18**|**Jailbreak-Zero: A Path to Pareto Optimal Red Teaming for Large Language Models**|Kai Hu et.al.|[2601.03265](http://arxiv.org/abs/2601.03265)|null|
|**2026-01-06**|**JPU: Bridging Jailbreak Defense and Unlearning via On-Policy Path Rectification**|Xi Wang et.al.|[2601.03005](http://arxiv.org/abs/2601.03005)|null|
|**2026-01-06**|**The Path Ahead for Agentic AI: Challenges and Opportunities**|Nadia Sibai et.al.|[2601.02749](http://arxiv.org/abs/2601.02749)|null|
|**2026-01-06**|**Safety at One Shot: Patching Fine-Tuned LLMs with A Single Instance**|Jiawen Zhang et.al.|[2601.01887](http://arxiv.org/abs/2601.01887)|null|
|**2026-01-02**|**Emoji-Based Jailbreaking of Large Language Models**|M P V S Gopinadh et.al.|[2601.00936](http://arxiv.org/abs/2601.00936)|null|
|**2026-01-05**|**CSSBench: Evaluating the Safety of Lightweight LLMs against Chinese-Specific Adversarial Patterns**|Zhenhong Zhou et.al.|[2601.00588](http://arxiv.org/abs/2601.00588)|null|
|**2026-01-04**|**Safe in the Future, Dangerous in the Past: Dissecting Temporal and Linguistic Vulnerabilities in LLMs**|Muhammad Abdullahi Said et.al.|[2512.24556](http://arxiv.org/abs/2512.24556)|null|
|**2025-12-30**|**Constrained Language Model Policy Optimization via Risk-aware Stepwise Alignment**|Lijun Zhang et.al.|[2512.24263](http://arxiv.org/abs/2512.24263)|null|
|**2025-12-30**|**Jailbreaking Attacks vs. Content Safety Filters: How Far Are We in the LLM Safety Arms Race?**|Yuan Xin et.al.|[2512.24044](http://arxiv.org/abs/2512.24044)|null|
|**2025-12-09**|**HarmTransform: Transforming Explicit Harmful Queries into Stealthy via Multi-Agent Debate**|Shenzhe Zhu et.al.|[2512.23717](http://arxiv.org/abs/2512.23717)|null|
|**2026-01-05**|**Interpretable Safety Alignment via SAE-Constructed Low-Rank Subspace Adaptation**|Dianyun Wang et.al.|[2512.23260](http://arxiv.org/abs/2512.23260)|null|
|**2025-12-26**|**Method Decoration (DeMe): A Framework for LLM-Driven Adaptive Method Generation in Dynamic IoT Environments**|Hong Su et.al.|[2512.21817](http://arxiv.org/abs/2512.21817)|null|
|**2025-12-25**|**MAction-SocialNav: Multi-Action Socially Compliant Navigation via Reasoning-enhanced Prompt Tuning**|Zishuo Wang et.al.|[2512.21722](http://arxiv.org/abs/2512.21722)|null|
|**2025-12-24**|**Casting a SPELL: Sentence Pairing Exploration for LLM Limitation-breaking**|Yifan Huang et.al.|[2512.21236](http://arxiv.org/abs/2512.21236)|null|
|**2025-12-26**|**RoboSafe: Safeguarding Embodied Agents via Executable Safety Logic**|Le Wang et.al.|[2512.21220](http://arxiv.org/abs/2512.21220)|null|
|**2026-04-24**|**Beyond Context: Large Language Models' Failure to Grasp Users' Intent**|Ahmed M. Hussain et.al.|[2512.21110](http://arxiv.org/abs/2512.21110)|null|
|**2025-12-25**|**GateBreaker: Gate-Guided Attacks on Mixture-of-Expert LLMs**|Lichao Wu et.al.|[2512.21008](http://arxiv.org/abs/2512.21008)|null|
|**2026-05-31**|**Safety Alignment of LMs via Non-cooperative Games**|Anselm Paulus et.al.|[2512.20806](http://arxiv.org/abs/2512.20806)|null|
|**2026-07-12**|**Learning-Based Automated Adversarial Red-Teaming for Robustness Evaluation of Large Language Models**|Zhang Wei et.al.|[2512.20677](http://arxiv.org/abs/2512.20677)|null|
|**2025-12-23**|**Offline Safe Policy Optimization From Heterogeneous Feedback**|Ze Gong et.al.|[2512.20173](http://arxiv.org/abs/2512.20173)|null|
|**2026-06-13**|**Do You Really Need a GPU to Guard Your LLM? CPU-Class Classifiers and Multi-Stage Pipelines for Safety Enforcement at Scale**|Vasudev Majhi et.al.|[2512.19011](http://arxiv.org/abs/2512.19011)|null|
|**2025-12-21**|**"Even GPT Can Reject Me": Conceptualizing Abrupt Refusal Secondary Harm (ARSH) and Reimagining Psychological AI Safety with Compassionate Completion Standard (CCS)**|Yang Ni et.al.|[2512.18776](http://arxiv.org/abs/2512.18776)|null|
|**2025-12-21**|**MEEA: Mere Exposure Effect-Driven Confrontational Optimization for LLM Jailbreaking**|Jianyi Zhang et.al.|[2512.18755](http://arxiv.org/abs/2512.18755)|null|
|**2025-12-21**|**IntelliCode: A Multi-Agent LLM Tutoring System with Centralized Learner Modeling**|Jones David et.al.|[2512.18669](http://arxiv.org/abs/2512.18669)|null|
|**2025-12-20**|**Embedded Safety-Aligned Intelligence via Differentiable Internal Alignment Embeddings**|Harsh Rathva et.al.|[2512.18309](http://arxiv.org/abs/2512.18309)|null|
|**2025-12-29**|**Victor Calibration (VC): Multi-Pass Confidence Calibration and CP4.3 Governance Stress Test under Round-Table Orchestration**|Victor Stasiuc et.al.|[2512.17956](http://arxiv.org/abs/2512.17956)|null|
|**2026-01-07**|**Are Vision Language Models Cross-Cultural Theory of Mind Reasoners?**|Zabir Al Nazi et.al.|[2512.17394](http://arxiv.org/abs/2512.17394)|null|
|**2026-02-24**|**Refusal Steering: Fine-grained Control over LLM Refusal Behaviour for Sensitive Topics**|Iker García-Ferrero et.al.|[2512.16602](http://arxiv.org/abs/2512.16602)|null|
|**2025-12-14**|**Auto-Tuning Safety Guardrails for Black-Box Large Language Models**|Perry Abdulkadir et.al.|[2512.15782](http://arxiv.org/abs/2512.15782)|null|
|**2025-12-14**|**The Laminar Flow Hypothesis: Detecting Jailbreaks via Semantic Turbulence in Large Language Models**|Md. Hasib Ur Rahman et.al.|[2512.13741](http://arxiv.org/abs/2512.13741)|null|
|**2026-01-08**|**Comparative Analysis of LLM Abliteration Methods: A Cross-Architecture Evaluation**|Richard J. Young et.al.|[2512.13655](http://arxiv.org/abs/2512.13655)|null|
|**2025-12-15**|**CTIGuardian: A Few-Shot Framework for Mitigating Privacy Leakage in Fine-Tuned LLMs**|Shashie Dilhara Batan Arachchige et.al.|[2512.12914](http://arxiv.org/abs/2512.12914)|null|
|**2025-12-16**|**The Instability of Safety: How Random Seeds and Temperature Expose Inconsistent LLM Refusal Behavior**|Erik Larsen et.al.|[2512.12066](http://arxiv.org/abs/2512.12066)|null|
|**2026-01-26**|**Safe Learning for Contact-Rich Robot Tasks: A Survey from Classical Learning-Based Methods to Safe Foundation Models**|Heng Zhang et.al.|[2512.11908](http://arxiv.org/abs/2512.11908)|null|
|**2026-01-30**|**Mitigating the Safety Alignment Tax with Null-Space Constrained Policy Optimization**|Yifan Niu et.al.|[2512.11391](http://arxiv.org/abs/2512.11391)|null|
|**2025-12-10**|**SCOUT: A Defense Against Data Poisoning Attacks in Fine-Tuned Language Models**|Mohamed Afane et.al.|[2512.10998](http://arxiv.org/abs/2512.10998)|null|
|**2025-12-10**|**Unforgotten Safety: Preserving Safety Alignment of Large Language Models with Continual Learning**|Lama Alssum et.al.|[2512.10150](http://arxiv.org/abs/2512.10150)|null|
|**2025-12-10**|**Black-Box Behavioral Distillation Breaks Safety Alignment in Medical LLMs**|Sohely Jahan et.al.|[2512.09403](http://arxiv.org/abs/2512.09403)|null|
|**2025-12-08**|**Think-Reflect-Revise: A Policy-Guided Reflective Framework for Safety Alignment in Large Vision Language Models**|Fenghua Weng et.al.|[2512.07141](http://arxiv.org/abs/2512.07141)|null|
|**2025-12-08**|**Replicating TEMPEST at Scale: Multi-Turn Adversarial Attacks Against Trillion-Parameter Frontier Models**|Richard Young et.al.|[2512.07059](http://arxiv.org/abs/2512.07059)|null|
|**2026-05-15**|**Graph-Regularized Sparse Autoencoders for LLM Safety Steering**|Jehyeok Yeon et.al.|[2512.06655](http://arxiv.org/abs/2512.06655)|null|
|**2025-12-06**|**OmniSafeBench-MM: A Unified Benchmark and Toolbox for Multimodal Jailbreak Attack-Defense Evaluation**|Xiaojun Jia et.al.|[2512.06589](http://arxiv.org/abs/2512.06589)|null|
|**2025-12-05**|**Matching Ranks Over Probability Yields Truly Deep Safety Alignment**|Jason Vega et.al.|[2512.05518](http://arxiv.org/abs/2512.05518)|null|
|**2025-12-08**|**TeleAI-Safety: A comprehensive LLM jailbreaking benchmark towards attacks, defenses, and evaluations**|Xiuyuan Chen et.al.|[2512.05485](http://arxiv.org/abs/2512.05485)|null|
|**2025-12-04**|**In-Context Representation Hijacking**|Itay Yona et.al.|[2512.03771](http://arxiv.org/abs/2512.03771)|null|
|**2025-12-02**|**Contextual Image Attack: How Visual Context Exposes Multimodal Safety Vulnerabilities**|Yuan Xiong et.al.|[2512.02973](http://arxiv.org/abs/2512.02973)|null|
|**2026-03-29**|**CREST: Universal Safety Guardrails Through Cluster-Guided Cross-Lingual Transfer**|Lavish Bansal et.al.|[2512.02711](http://arxiv.org/abs/2512.02711)|null|
|**2025-12-01**|**Beyond SFT: Reinforcement Learning for Safer Large Reasoning Models with Better Reasoning Ability**|Jinghan Jia et.al.|[2512.01848](http://arxiv.org/abs/2512.01848)|null|
|**2025-12-17**|**The Trojan Knowledge: Bypassing Commercial LLM Guardrails via Harmless Prompt Weaving and Adaptive Tree Search**|Rongzhe Wei et.al.|[2512.01353](http://arxiv.org/abs/2512.01353)|null|
|**2025-12-19**|**When Safety Blocks Sense: Measuring Semantic Confusion in LLM Refusals**|Riad Ahmed Anonto et.al.|[2512.01037](http://arxiv.org/abs/2512.01037)|null|
|**2025-11-27**|**Evaluating the Robustness of Large Language Model Safety Guardrails Against Adversarial Attacks**|Richard J. Young et.al.|[2511.22047](http://arxiv.org/abs/2511.22047)|null|
|**2025-11-19**|**When Harmless Words Harm: A New Threat to LLM Safety via Conceptual Triggers**|Zhaoxin Zhang et.al.|[2511.21718](http://arxiv.org/abs/2511.21718)|null|
|**2026-01-05**|**Self-Guided Defense: Adaptive Safety Alignment for Reasoning Models via Synthesized Guidelines**|Yuhang Wang et.al.|[2511.21214](http://arxiv.org/abs/2511.21214)|null|
|**2025-11-26**|**Breaking the Safety-Capability Tradeoff: Reinforcement Learning with Verifiable Rewards Maintains Safety Guardrails in LLMs**|Dongkyu Derek Cho et.al.|[2511.21050](http://arxiv.org/abs/2511.21050)|null|
|**2025-11-25**|**Large Language Models' Complicit Responses to Illicit Instructions across Socio-Legal Contexts**|Xing Wang et.al.|[2511.20736](http://arxiv.org/abs/2511.20736)|null|
|**2026-06-04**|**Harmonious Parameter Adaptation in Continual Visual Instruction Tuning for Safety-Aligned MLLMs**|Ziqi Wang et.al.|[2511.20158](http://arxiv.org/abs/2511.20158)|null|
|**2026-07-11**|**SPQR: A Multi-Dimensional Benchmark for Safety Alignment under Benign Model Adaptation**|Mohammed Talha Alam et.al.|[2511.19558](http://arxiv.org/abs/2511.19558)|null|
|**2026-03-07**|**Automating Deception: Scalable Multi-Turn LLM Jailbreaks**|Adarsh Kumarappan et.al.|[2511.19517](http://arxiv.org/abs/2511.19517)|null|
|**2025-11-26**|**Adversarial Attack-Defense Co-Evolution for LLM Safety Alignment via Tree-Group Dual-Aware Search and Optimization**|Xurui Li et.al.|[2511.19218](http://arxiv.org/abs/2511.19218)|null|
|**2025-11-24**|**Understanding and Mitigating Over-refusal for Large Language Models via Safety Representation**|Junbo Zhang et.al.|[2511.19009](http://arxiv.org/abs/2511.19009)|null|
|**2026-03-07**|**Towards Realistic Guarantees: A Probabilistic Certificate for SmoothLLM**|Adarsh Kumarappan et.al.|[2511.18721](http://arxiv.org/abs/2511.18721)|null|
|**2025-11-22**|**Curvature-Aware Safety Restoration In LLMs Fine-Tuning**|Thong Bach et.al.|[2511.18039](http://arxiv.org/abs/2511.18039)|null|
|**2025-11-21**|**Evaluating Adversarial Vulnerabilities in Modern Large Language Models**|Tom Perel et.al.|[2511.17666](http://arxiv.org/abs/2511.17666)|null|
|**2025-11-20**|**"To Survive, I Must Defect": Jailbreaking LLMs via the Game-Theory Scenarios**|Zhen Sun et.al.|[2511.16278](http://arxiv.org/abs/2511.16278)|null|
|**2025-11-20**|**Q-MLLM: Vector Quantization for Robust Multimodal Large Language Model Security**|Wei Zhao et.al.|[2511.16229](http://arxiv.org/abs/2511.16229)|null|
|**2025-11-18**|**Just Asking Questions: Doing Our Own Research on Conspiratorial Ideation by Generative AI Chatbots**|Katherine M. FitzGerald et.al.|[2511.15732](http://arxiv.org/abs/2511.15732)|null|
|**2026-01-26**|**SafeRBench: Dissecting the Reasoning Safety of Large Language Models**|Xin Gao et.al.|[2511.15169](http://arxiv.org/abs/2511.15169)|null|
|**2025-11-18**|**Unified Defense for Large Language Models against Jailbreak and Fine-Tuning Attacks in Education**|Xin Yi et.al.|[2511.14423](http://arxiv.org/abs/2511.14423)|null|
|**2026-01-08**|**N-GLARE: An Non-Generative Latent Representation-Efficient LLM Safety Evaluator**|Zheyu Lin et.al.|[2511.14195](http://arxiv.org/abs/2511.14195)|null|
|**2026-03-07**|**Stealth Fine-Tuning: Efficiently Breaking Alignment in RVLMs Using Self-Generated CoT**|Le Yu et.al.|[2511.14106](http://arxiv.org/abs/2511.14106)|null|
|**2025-11-16**|**Uncovering and Aligning Anomalous Attention Heads to Defend Against NLP Backdoor Attacks**|Haotian Jin et.al.|[2511.13789](http://arxiv.org/abs/2511.13789)|null|
|**2026-03-06**|**SPARK: Jailbreaking T2V Models by Synergistically Prompting Auditory and Recontextualized Knowledge**|Zonghao Ying et.al.|[2511.13127](http://arxiv.org/abs/2511.13127)|null|
|**2025-11-17**|**SafeGRPO: Self-Rewarded Multimodal Safety Alignment via Rule-Governed Policy Optimization**|Xuankun Rong et.al.|[2511.12982](http://arxiv.org/abs/2511.12982)|null|
|**2025-11-16**|**SGuard-v1: Safety Guardrail for Large Language Models**|JoonHo Lee et.al.|[2511.12497](http://arxiv.org/abs/2511.12497)|null|
|**2026-01-24**|**ToxSearch: Evolving Prompts for Toxicity Search in Large Language Models**|Onkar Shelar et.al.|[2511.12487](http://arxiv.org/abs/2511.12487)|null|
|**2025-11-15**|**Rethinking Deep Alignment Through The Lens Of Incomplete Learning**|Thong Bach et.al.|[2511.12155](http://arxiv.org/abs/2511.12155)|null|
|**2025-11-13**|**Can AI Models be Jailbroken to Phish Elderly Victims? An End-to-End Evaluation**|Fred Heiding et.al.|[2511.11759](http://arxiv.org/abs/2511.11759)|null|
|**2026-01-20**|**Generative AI Purpose-built for Social and Mental Health: A Real-World Pilot**|Thomas D. Hull et.al.|[2511.11689](http://arxiv.org/abs/2511.11689)|null|
|**2025-11-14**|**Synthetic Voices, Real Threats: Evaluating Large Text-to-Speech Models in Generating Harmful Audio**|Guangke Chen et.al.|[2511.10913](http://arxiv.org/abs/2511.10913)|null|
|**2026-01-30**|**Evaluating from Benign to Dynamic Adversarial: A Squid Game for Large Language Models**|Zijian Chen et.al.|[2511.10691](http://arxiv.org/abs/2511.10691)|null|
|**2025-11-06**|**Guarding the Meaning: Self-Supervised Training for Semantic Robustness in Guard Models**|Cristina Pinneri et.al.|[2511.10665](http://arxiv.org/abs/2511.10665)|null|
|**2026-02-10**|**Speech-Audio Compositional Attacks on Multimodal LLMs and Their Mitigation with SALMONN-Guard**|Yudong Yang et.al.|[2511.10222](http://arxiv.org/abs/2511.10222)|null|
|**2025-11-13**|**EnchTable: Unified Safety Alignment Transfer in Fine-tuned Large Language Models**|Jialin Wu et.al.|[2511.09880](http://arxiv.org/abs/2511.09880)|null|
|**2025-11-11**|**How Brittle is Agent Safety? Rethinking Agent Risk under Intent Concealment and Task Complexity**|Zihan Ma et.al.|[2511.08487](http://arxiv.org/abs/2511.08487)|null|
|**2026-04-27**|**Patching LLM Like Software: A Lightweight Method for Improving Safety Policy in Large Language Models**|Huzaifa Arif et.al.|[2511.08484](http://arxiv.org/abs/2511.08484)|null|
|**2025-11-13**|**SOM Directions are Better than One: Multi-Directional Refusal Suppression in Language Models**|Giorgio Piras et.al.|[2511.08379](http://arxiv.org/abs/2511.08379)|null|
|**2026-03-18**|**Safety-Preserving PTQ via Contrastive Alignment Loss**|Sunghyun Wee et.al.|[2511.07842](http://arxiv.org/abs/2511.07842)|null|
|**2026-04-01**|**A Self-Improving Architecture for Dynamic Safety in Large Language Models**|Tyler Slater et.al.|[2511.07645](http://arxiv.org/abs/2511.07645)|null|
|**2026-06-03**|**MENTOR: A Metacognition-Driven Self-Evolution Framework for Uncovering and Mitigating Implicit Domain Risks in LLMs**|Liang Shan et.al.|[2511.07107](http://arxiv.org/abs/2511.07107)|null|
|**2025-11-24**|**Differentiated Directional Intervention A Framework for Evading LLM Safety Alignment**|Peng Zhang et.al.|[2511.06852](http://arxiv.org/abs/2511.06852)|null|
|**2025-11-11**|**SAFENLIDB: A Privacy-Preserving Safety Alignment Framework for LLM-based Natural Language Database Interfaces**|Ruiheng Liu et.al.|[2511.06778](http://arxiv.org/abs/2511.06778)|null|
|**2025-11-09**|**EASE: Practical and Efficient Safety Alignment for Small Language Models**|Haonan Shi et.al.|[2511.06512](http://arxiv.org/abs/2511.06512)|null|
|**2026-03-18**|**Efficient LLM Safety Evaluation through Multi-Agent Debate**|Dachuan Lin et.al.|[2511.06396](http://arxiv.org/abs/2511.06396)|null|
|**2026-07-01**|**Evaluating Implicit Biases in LLM Reasoning through Logic Grid Puzzles**|Fatima Jahara et.al.|[2511.06160](http://arxiv.org/abs/2511.06160)|null|
|**2026-01-22**|**Can LLM Infer Risk Information From MCP Server System Logs?**|Jiayi Fu et.al.|[2511.05867](http://arxiv.org/abs/2511.05867)|null|
|**2025-11-07**|**Anchors in the Machine: Behavioral and Attributional Evidence of Anchoring Bias in LLMs**|Felipe Valencia-Clavijo et.al.|[2511.05766](http://arxiv.org/abs/2511.05766)|null|
|**2025-11-12**|**Too Good to be Bad: On the Failure of LLMs to Role-Play Villains**|Zihao Yi et.al.|[2511.04962](http://arxiv.org/abs/2511.04962)|null|
|**2025-11-06**|**AdversariaLLM: A Unified and Modular Toolbox for LLM Robustness Research**|Tim Beyer et.al.|[2511.04316](http://arxiv.org/abs/2511.04316)|null|
|**2025-11-06**|**Black-Box Guardrail Reverse-engineering Attack**|Hongwei Yao et.al.|[2511.04215](http://arxiv.org/abs/2511.04215)|null|
|**2026-03-18**|**Silenced Biases: The Dark Side LLMs Learned to Refuse**|Rom Himelstein et.al.|[2511.03369](http://arxiv.org/abs/2511.03369)|null|
|**2025-11-05**|**Death by a Thousand Prompts: Open Model Vulnerability Analysis**|Amy Chang et.al.|[2511.03247](http://arxiv.org/abs/2511.03247)|null|
|**2025-11-05**|**Large language models require a new form of oversight: capability-based monitoring**|Katherine C. Kellogg et.al.|[2511.03106](http://arxiv.org/abs/2511.03106)|null|
|**2025-12-20**|**LiveSecBench: A Dynamic and Event-Driven Safety Benchmark for Chinese Language Model Applications**|Yudong Li et.al.|[2511.02366](http://arxiv.org/abs/2511.02366)|null|
|**2026-04-20**|**ASTRA: An Automated Framework for Strategy Discovery, Retrieval, and Evolution for Jailbreaking LLMs**|Xu Liu et.al.|[2511.02356](http://arxiv.org/abs/2511.02356)|null|
|**2025-11-11**|**Prompt Injection as an Emerging Threat: Evaluating the Resilience of Large Language Models**|Daniyal Ganiuly et.al.|[2511.01634](http://arxiv.org/abs/2511.01634)|null|
|**2026-03-30**|**Surfacing Subtle Stereotypes: A Multilingual, Debate-Oriented Evaluation of Modern LLMs**|Muhammed Saeed et.al.|[2511.01187](http://arxiv.org/abs/2511.01187)|null|
|**2025-11-04**|**Do Methods to Jailbreak and Defend LLMs Generalize Across Languages?**|Berk Atil et.al.|[2511.00689](http://arxiv.org/abs/2511.00689)|null|
|**2025-11-01**|**Friend or Foe: How LLMs' Safety Mind Gets Fooled by Intent Shift Attack**|Peng Ding et.al.|[2511.00556](http://arxiv.org/abs/2511.00556)|null|
|**2025-11-01**|**Reimagining Safety Alignment with An Image**|Yifan Xia et.al.|[2511.00509](http://arxiv.org/abs/2511.00509)|null|
|**2025-10-31**|**Characterizing Selective Refusal Bias in Large Language Models**|Adel Khorramrouz et.al.|[2510.27087](http://arxiv.org/abs/2510.27087)|null|
|**2025-10-31**|**Contrastive Knowledge Transfer and Robust Optimization for Secure Alignment of Large Language Models**|Jiasen Zheng et.al.|[2510.27077](http://arxiv.org/abs/2510.27077)|null|
|**2025-10-30**|**Broken-Token: Filtering Obfuscated Prompts by Counting Characters-Per-Token**|Shaked Zychlinski et.al.|[2510.26847](http://arxiv.org/abs/2510.26847)|null|
|**2025-10-30**|**ALMGuard: Safety Shortcuts and Where to Find Them as Guardrails for Audio-Language Models**|Weifei Jin et.al.|[2510.26096](http://arxiv.org/abs/2510.26096)|null|
|**2025-10-29**|**Agentic Moderation: Multi-Agent Design for Safer Vision-Language Models**|Juan Ren et.al.|[2510.25179](http://arxiv.org/abs/2510.25179)|null|
|**2025-10-28**|**SafeEditor: Unified MLLM for Efficient Post-hoc T2I Safety Editing**|Ruiyang Zhang et.al.|[2510.24820](http://arxiv.org/abs/2510.24820)|null|
|**2026-06-19**|**When Compression Becomes an Attack Surface: Black-Box Attacks on Prompt-Compressed LLM Agents**|Zesen Liu et.al.|[2510.22963](http://arxiv.org/abs/2510.22963)|null|
|**2026-04-25**|**CLIN-LLM: A Safety-Constrained Hybrid Framework for Clinical Diagnosis and Treatment Generation**|Md. Mehedi Hasan et.al.|[2510.22609](http://arxiv.org/abs/2510.22609)|null|
|**2025-10-24**|**Jailbreak Mimicry: Automated Discovery of Narrative-Based Jailbreaks for Large Language Models**|Pavlos Ntais et.al.|[2510.22085](http://arxiv.org/abs/2510.22085)|null|
|**2025-10-24**|**Uncovering the Persuasive Fingerprint of LLMs in Jailbreaking Attacks**|Havva Alizadeh Noughabi et.al.|[2510.21983](http://arxiv.org/abs/2510.21983)|null|
|**2026-03-02**|**Adversarial Déjà Vu: Jailbreak Dictionary Learning for Stronger Generalization to Unseen Attacks**|Mahavir Dabas et.al.|[2510.21910](http://arxiv.org/abs/2510.21910)|null|
|**2026-02-18**|**The Trojan Example: Jailbreaking LLMs through Template Filling and Unsafety Reasoning**|Mingrui Liu et.al.|[2510.21190](http://arxiv.org/abs/2510.21190)|null|
|**2025-10-24**|**Quantifying CBRN Risk in Frontier Models**|Divyanshu Kumar et.al.|[2510.21133](http://arxiv.org/abs/2510.21133)|null|
|**2026-04-29**|**Self-Jailbreaking: Language Models Can Reason Themselves Out of Safety Alignment After Benign Reasoning Training**|Zheng-Xin Yong et.al.|[2510.20956](http://arxiv.org/abs/2510.20956)|null|
|**2026-05-11**|**SAID: Safety-Aware Intent Defense via Prefix Probing for Large Language Models**|Yulong Chen et.al.|[2510.20129](http://arxiv.org/abs/2510.20129)|null|
|**2025-10-20**|**Any-Depth Alignment: Unlocking Innate Safety Alignment of LLMs to Any-Depth**|Jiawei Zhang et.al.|[2510.18081](http://arxiv.org/abs/2510.18081)|null|
|**2026-06-12**|**SARSteer: Safeguarding Large Audio-Language Models via Safe-Ablated Refusal Steering**|Weilin Lin et.al.|[2510.17633](http://arxiv.org/abs/2510.17633)|null|
|**2026-03-07**|**PolyJailbreak: Cross-Modal Jailbreaking Attacks on Black-Box Multimodal LLMs**|Xinkai Wang et.al.|[2510.17277](http://arxiv.org/abs/2510.17277)|null|
|**2025-10-19**|**Investigating Safety Vulnerabilities of Large Audio-Language Models Under Speaker Emotional Variations**|Bo-Han Feng et.al.|[2510.16893](http://arxiv.org/abs/2510.16893)|null|
|**2025-11-04**|**Generative AI for Biosciences: Emerging Threats and Roadmap to Biosecurity**|Zaixi Zhang et.al.|[2510.15975](http://arxiv.org/abs/2510.15975)|null|
|**2025-10-10**|**VisuoAlign: Safety Alignment of LVLMs with Multimodal Tree Search**|MingSheng Li et.al.|[2510.15948](http://arxiv.org/abs/2510.15948)|null|
|**2026-06-14**|**HarmRLVR: Weaponizing Verifiable Rewards for Harmful LLM Alignment**|Yuexiao Liu et.al.|[2510.15499](http://arxiv.org/abs/2510.15499)|null|
|**2025-10-16**|**Sequential Comics for Jailbreaking Multimodal Large Language Models via Structured Visual Storytelling**|Deyue Zhang et.al.|[2510.15068](http://arxiv.org/abs/2510.15068)|null|
|**2025-10-27**|**A Guardrail for Safety Preservation: When Safety-Sensitive Subspace Meets Harmful-Resistant Null-Space**|Bingjie Zhang et.al.|[2510.14301](http://arxiv.org/abs/2510.14301)|null|
|**2025-10-16**|**Qwen3Guard Technical Report**|Haiquan Zhao et.al.|[2510.14276](http://arxiv.org/abs/2510.14276)|null|
|**2026-06-29**|**Echoes of Human Malice in Agents: Benchmarking LLMs for Multi-Turn Online Harassment Attacks**|Trilok Padhi et.al.|[2510.14207](http://arxiv.org/abs/2510.14207)|null|
|**2026-07-14**|**Attention Misses Visual Risk: Risk-Adaptive Steering for Multimodal Safety Alignment**|Jonghyun Park et.al.|[2510.13698](http://arxiv.org/abs/2510.13698)|null|
|**2025-10-29**|**A Multilingual, Large-Scale Study of the Interplay between LLM Safeguards, Personalisation, and Disinformation**|João A. Leite et.al.|[2510.12993](http://arxiv.org/abs/2510.12993)|null|
|**2025-10-16**|**Keep Calm and Avoid Harmful Content: Concept Alignment and Latent Manipulation Towards Safer Answers**|Ruben Belo et.al.|[2510.12672](http://arxiv.org/abs/2510.12672)|null|
|**2025-10-22**|**Bag of Tricks for Subverting Reasoning-based Safety Guardrails**|Shuo Chen et.al.|[2510.11570](http://arxiv.org/abs/2510.11570)|null|
|**2026-05-21**|**RAG-Pull: Turning Retrieval into a Code-Injection Channel via Invisible Unicode Perturbations**|Aritra Dhar et.al.|[2510.11195](http://arxiv.org/abs/2510.11195)|null|
|**2025-10-12**|**Steering Over-refusals Towards Safety in Retrieval Augmented Generation**|Utsav Maskey et.al.|[2510.10452](http://arxiv.org/abs/2510.10452)|null|
|**2025-10-11**|**ArtPerception: ASCII Art-based Jailbreak on LLMs with Recognition Pre-test**|Guan-Yan Yang et.al.|[2510.10281](http://arxiv.org/abs/2510.10281)|null|
|**2026-06-26**|**MetaBreak: Jailbreaking Online LLM Services via Special Token Manipulation**|Wentian Zhu et.al.|[2510.10271](http://arxiv.org/abs/2510.10271)|null|
|**2025-10-11**|**Pharmacist: Safety Alignment Data Curation for Large Language Models against Harmful Fine-tuning**|Guozhi Liu et.al.|[2510.10085](http://arxiv.org/abs/2510.10085)|null|
|**2025-10-10**|**CoBia: Constructed Conversations Can Trigger Otherwise Concealed Societal Biases in LLMs**|Nafiseh Nikeghbal et.al.|[2510.09871](http://arxiv.org/abs/2510.09871)|null|
|**2025-10-10**|**Getting Your Indices in a Row: Full-Text Search for LLM Training Data for Real World**|Ines Altemir Marinas et.al.|[2510.09471](http://arxiv.org/abs/2510.09471)|null|
|**2026-05-31**|**Safety Game: Inference-Time Alignment of Black-Box LLMs via Constrained Optimization**|Tuan Nguyen et.al.|[2510.09330](http://arxiv.org/abs/2510.09330)|null|
|**2025-10-10**|**Alif: Advancing Urdu Large Language Models via Multilingual Synthetic Data Distillation**|Muhammad Ali Shafique et.al.|[2510.09051](http://arxiv.org/abs/2510.09051)|null|
|**2025-10-10**|**Decoupling Safety into Orthogonal Subspace: Cost-Efficient and Performance-Preserving Alignment for Large Language Models**|Yutao Mou et.al.|[2510.09004](http://arxiv.org/abs/2510.09004)|null|
|**2026-03-03**|**Mitigating Over-Refusal in Aligned Large Language Models via Inference-Time Activation Energy**|Eric Hanchen Jiang et.al.|[2510.08646](http://arxiv.org/abs/2510.08646)|null|
|**2025-10-30**|**LatentBreak: Jailbreaking Large Language Models through Latent Space Feedback**|Raffaele Mura et.al.|[2510.08604](http://arxiv.org/abs/2510.08604)|null|
|**2026-05-09**|**Less Diverse, Less Safe: The Indirect But Pervasive Risk of Test-Time Scaling in Large Language Models**|Shahriar Kabir Nahin et.al.|[2510.08592](http://arxiv.org/abs/2510.08592)|null|
|**2025-10-09**|**AutoRed: A Free-form Adversarial Prompt Generation Framework for Automated Red Teaming**|Muxi Diao et.al.|[2510.08329](http://arxiv.org/abs/2510.08329)|null|
|**2026-04-20**|**The Alignment Waltz: Jointly Training Agents to Collaborate for Safety**|Jingyu Zhang et.al.|[2510.08240](http://arxiv.org/abs/2510.08240)|null|
|**2026-01-30**|**The Unintended Trade-off of AI Alignment:Balancing Hallucination Mitigation and Safety in LLMs**|Omar Mahmoud et.al.|[2510.07775](http://arxiv.org/abs/2510.07775)|null|
|**2025-10-08**|**Pragyaan: Designing and Curating High-Quality Cultural Post-Training Datasets for Indian Languages**|Neel Prabhanjan Rachamalla et.al.|[2510.07000](http://arxiv.org/abs/2510.07000)|null|
|**2025-10-09**|**SaFeR-VLM: Toward Safety-aware Fine-grained Reasoning in Multimodal Models**|Huahui Yi et.al.|[2510.06871](http://arxiv.org/abs/2510.06871)|null|
|**2025-10-07**|**Refusal Falls off a Cliff: How Safety Alignment Fails in Reasoning?**|Qingyu Yin et.al.|[2510.06036](http://arxiv.org/abs/2510.06036)|null|
|**2026-02-12**|**Provably Convergent Primal-Dual DPO for Constrained LLM Alignment**|Yihan Du et.al.|[2510.05703](http://arxiv.org/abs/2510.05703)|null|
|**2026-01-17**|**Evaluating LLM Safety Across Child Development Stages: A Simulated Agent Approach**|Abhejay Murali et.al.|[2510.05484](http://arxiv.org/abs/2510.05484)|null|
|**2026-02-02**|**Proactive defense against LLM Jailbreak**|Weiliang Zhao et.al.|[2510.05052](http://arxiv.org/abs/2510.05052)|null|
|**2025-10-05**|**Read the Scene, Not the Script: Outcome-Aware Safety for LLMs**|Rui Wu et.al.|[2510.04320](http://arxiv.org/abs/2510.04320)|null|
|**2026-05-16**|**Activation Steering with a Feedback Controller**|Dung V. Nguyen et.al.|[2510.04309](http://arxiv.org/abs/2510.04309)|null|
|**2026-07-08**|**NonTextual Target Attack**|Xinzhe Huang et.al.|[2510.02999](http://arxiv.org/abs/2510.02999)|null|
|**2025-11-26**|**Attack via Overfitting: 10-shot Benign Fine-tuning to Jailbreak LLMs**|Zhixin Xie et.al.|[2510.02833](http://arxiv.org/abs/2510.02833)|null|
|**2025-10-03**|**ARMs: Adaptive Red-Teaming Agent against Multimodal Models with Plug-and-Play Attacks**|Zhaorun Chen et.al.|[2510.02677](http://arxiv.org/abs/2510.02677)|null|
|**2026-01-29**|**Dynamic Target Attack**|Kedong Xiu et.al.|[2510.02422](http://arxiv.org/abs/2510.02422)|null|
|**2025-10-02**|**UpSafe $^\circ$ C: Upcycling for Controllable Safety in Large Language Models**|Yuhao Sun et.al.|[2510.02194](http://arxiv.org/abs/2510.02194)|null|
|**2025-10-10**|**Machine Learning for Detection and Analysis of Novel LLM Jailbreaks**|John Hawkins et.al.|[2510.01644](http://arxiv.org/abs/2510.01644)|null|
|**2026-05-08**|**InvThink: Premortem Reasoning for Safer Language Models**|Yubin Kim et.al.|[2510.01569](http://arxiv.org/abs/2510.01569)|null|
|**2025-09-29**|**Think Twice, Generate Once: Safeguarding by Progressive Self-Reflection**|Hoang Phan et.al.|[2510.01270](http://arxiv.org/abs/2510.01270)|null|
|**2025-09-26**|**OpenAI's GPT-OSS-20B Model and Safety Alignment Issues in a Low-Resource Language**|Isa Inuwa-Dutse et.al.|[2510.01266](http://arxiv.org/abs/2510.01266)|null|
|**2025-10-06**|**Silent Tokens, Loud Effects: Padding in LLMs**|Rom Himelstein et.al.|[2510.01238](http://arxiv.org/abs/2510.01238)|null|
|**2025-10-01**|**Safety Instincts: LLMs Learn to Trust Their Internal Compass for Self-Defense**|Guobin Shen et.al.|[2510.01088](http://arxiv.org/abs/2510.01088)|null|
|**2026-04-09**|**Large Reasoning Models Learn Better Alignment from Flawed Thinking**|ShengYun Peng et.al.|[2510.00938](http://arxiv.org/abs/2510.00938)|null|
|**2026-02-17**|**Toward Safer Diffusion Language Models: Discovery and Mitigation of Priming Vulnerability**|Shojiro Yamabe et.al.|[2510.00565](http://arxiv.org/abs/2510.00565)|null|
|**2025-09-30**|**Exploring Large Language Model as an Interactive Sports Coach: Lessons from a Single-Subject Half Marathon Preparation**|Kichang Lee et.al.|[2509.26593](http://arxiv.org/abs/2509.26593)|null|
|**2026-03-13**|**OffTopicEval: When Large Language Models Enter the Wrong Chat, Almost Always!**|Jingdi Lei et.al.|[2509.26495](http://arxiv.org/abs/2509.26495)|null|
|**2025-09-30**|**STaR-Attack: A Spatio-Temporal and Narrative Reasoning Attack Framework for Unified Multimodal Understanding and Generation Models**|Shaoxiong Guo et.al.|[2509.26473](http://arxiv.org/abs/2509.26473)|null|
|**2026-03-08**|**Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents**|Shuai Shao et.al.|[2509.26354](http://arxiv.org/abs/2509.26354)|null|
|**2026-04-14**|**ASGuard: Activation-Scaling Guard to Mitigate Targeted Jailbreaking Attack**|Yein Park et.al.|[2509.25843](http://arxiv.org/abs/2509.25843)|null|
|**2026-02-02**|**STAC: When Innocent Tools Form Dangerous Chains to Jailbreak LLM Agents**|Jing-Jing Li et.al.|[2509.25624](http://arxiv.org/abs/2509.25624)|null|
|**2025-10-23**|**RADAR: A Risk-Aware Dynamic Multi-Agent Framework for LLM Safety Evaluation via Role-Specialized Collaboration**|Xiuyuan Chen et.al.|[2509.25271](http://arxiv.org/abs/2509.25271)|null|
|**2025-09-29**|**GSPR: Aligning LLM Safeguards as Generalizable Safety Policy Reasoners**|Haoran Li et.al.|[2509.24418](http://arxiv.org/abs/2509.24418)|null|
|**2025-09-29**|**AdvChain: Adversarial Chain-of-Thought Tuning for Robust Safety Alignment of Large Reasoning Models**|Zihao Zhu et.al.|[2509.24269](http://arxiv.org/abs/2509.24269)|null|
|**2025-10-16**|**AI Safety, Alignment, and Ethics (AI SAE)**|Dylan Waldner et.al.|[2509.24065](http://arxiv.org/abs/2509.24065)|null|
|**2025-09-28**|**PSG-Agent: Personality-Aware Safety Guardrail for LLM-based Agents**|Yaozu Wu et.al.|[2509.23614](http://arxiv.org/abs/2509.23614)|null|
|**2026-02-03**|**A2D: Any-Order, Any-Step Safety Alignment for Diffusion Language Models**|Wonje Jeung et.al.|[2509.23286](http://arxiv.org/abs/2509.23286)|null|
|**2025-10-09**|**Defending MoE LLMs against Harmful Fine-Tuning via Safety Routing Alignment**|Jaehan Kim et.al.|[2509.22745](http://arxiv.org/abs/2509.22745)|null|
|**2025-09-25**|**Bidirectional Intention Inference Enhances LLMs' Defense Against Multi-Turn Jailbreak Attacks**|Haibo Tong et.al.|[2509.22732](http://arxiv.org/abs/2509.22732)|null|
|**2025-09-26**|**VoiceAssistant-Eval: Benchmarking AI Assistants across Listening, Speaking, and Viewing**|Ke Wang et.al.|[2509.22651](http://arxiv.org/abs/2509.22651)|null|
|**2025-09-26**|**Safety Compliance: Rethinking LLM Safety Reasoning through the Lens of Compliance**|Wenbin Hu et.al.|[2509.22250](http://arxiv.org/abs/2509.22250)|null|
|**2026-02-15**|**The Rogue Scalpel: Activation Steering Compromises LLM Safety**|Anton Korznikov et.al.|[2509.22067](http://arxiv.org/abs/2509.22067)|null|
|**2025-09-30**|**Backdoor Attribution: Elucidating and Controlling Backdoor in Language Models**|Miao Yu et.al.|[2509.21761](http://arxiv.org/abs/2509.21761)|null|
|**2025-10-03**|**MobiLLM: An Agentic AI Framework for Closed-Loop Threat Mitigation in 6G Open RANs**|Prakhar Sharma et.al.|[2509.21634](http://arxiv.org/abs/2509.21634)|null|
|**2025-09-25**|**Preemptive Detection and Steering of LLM Misalignment via Latent Reachability**|Sathwik Karnik et.al.|[2509.21528](http://arxiv.org/abs/2509.21528)|null|
|**2025-10-22**|**JaiLIP: Jailbreaking Vision-Language Models via Loss Guided Image Perturbation**|Md Jueal Mia et.al.|[2509.21401](http://arxiv.org/abs/2509.21401)|null|
|**2025-09-25**|**Can Federated Learning Safeguard Private Data in LLM Training? Vulnerabilities, Attacks, and Defense Evaluation**|Wenkai Guo et.al.|[2509.20680](http://arxiv.org/abs/2509.20680)|null|
|**2025-09-24**|**LatentGuard: Controllable Latent Steering for Robust Refusal of Attacks and Reliable Response Generation**|Huizhen Shu et.al.|[2509.19839](http://arxiv.org/abs/2509.19839)|null|
|**2025-09-23**|**Steering Multimodal Large Language Models Decoding for Context-Aware Safety**|Zheyuan Liu et.al.|[2509.19212](http://arxiv.org/abs/2509.19212)|null|
|**2025-09-18**|**Digging Into the Internal: Causality-Based Analysis of LLM Function Calling**|Zhenlan Ji et.al.|[2509.16268](http://arxiv.org/abs/2509.16268)|null|
|**2025-09-19**|**SABER: Uncovering Vulnerabilities in Safety Alignment via Cross-Layer Residual Connection**|Maithili Joshi et.al.|[2509.16060](http://arxiv.org/abs/2509.16060)|null|
|**2025-09-23**|**Toxicity Red-Teaming: Benchmarking LLM Safety in Singapore's Low-Resource Languages**|Yujia Hu et.al.|[2509.15260](http://arxiv.org/abs/2509.15260)|null|
|**2025-09-18**|**Beyond Surface Alignment: Rebuilding LLMs Safety Mechanism via Probabilistically Ablating Refusal Direction**|Yuanbo Xie et.al.|[2509.15202](http://arxiv.org/abs/2509.15202)|null|
|**2025-09-18**|**MUSE: MCTS-Driven Red Teaming Framework for Enhanced Multi-Turn Dialogue Safety in Large Language Models**|Siyu Yan et.al.|[2509.14651](http://arxiv.org/abs/2509.14651)|null|
|**2026-02-24**|**A Simple and Efficient Jailbreak Method Exploiting LLMs' Helpfulness**|Xuan Luo et.al.|[2509.14297](http://arxiv.org/abs/2509.14297)|null|
|**2025-09-16**|**Jailbreaking Large Language Models Through Content Concretization**|Johan Wahréus et.al.|[2509.12937](http://arxiv.org/abs/2509.12937)|null|
|**2025-09-16**|**Defense-to-Attack: Bypassing Weak Defenses Enables Stronger Jailbreaks in Vision-Language Models**|Yunhan Zhao et.al.|[2509.12724](http://arxiv.org/abs/2509.12724)|null|
|**2025-09-04**|**MEUV: Achieving Fine-Grained Capability Activation in Large Language Models via Mutually Exclusive Unlock Vectors**|Xin Tong et.al.|[2509.12221](http://arxiv.org/abs/2509.12221)|null|
|**2025-09-16**|**When Safe Unimodal Inputs Collide: Optimizing Reasoning Chains for Cross-Modal Safety in Multimodal Large Language Models**|Wei Cai et.al.|[2509.12060](http://arxiv.org/abs/2509.12060)|null|
|**2026-03-26**|**NeuroStrike: Neuron-Level Attacks on Aligned LLMs**|Lichao Wu et.al.|[2509.11864](http://arxiv.org/abs/2509.11864)|null|
|**2026-03-06**|**Reasoned Safety Alignment: Ensuring Jailbreak Defense via Answer-Then-Check**|Chentao Cao et.al.|[2509.11629](http://arxiv.org/abs/2509.11629)|null|
|**2025-09-26**|**Safety and Security Analysis of Large Language Models: Benchmarking Risk Profile and Harm Potential**|Charankumar Akiri et.al.|[2509.10655](http://arxiv.org/abs/2509.10655)|null|
|**2026-02-12**|**Steering MoE LLMs via Expert (De)Activation**|Mohsen Fayyaz et.al.|[2509.09660](http://arxiv.org/abs/2509.09660)|null|
|**2025-09-10**|**Improving LLM Safety and Helpfulness using SFT and DPO: A Study on OPT-350M**|Piyush Pant et.al.|[2509.09055](http://arxiv.org/abs/2509.09055)|null|
|**2025-09-06**|**AntiDote: Bi-level Adversarial Training for Tamper-Resistant LLMs**|Debdeep Sanyal et.al.|[2509.08000](http://arxiv.org/abs/2509.08000)|null|
|**2025-09-01**|**CARE: Decoding Time Safety Alignment via Rollback and Introspection Intervention**|Xiaomeng Hu et.al.|[2509.06982](http://arxiv.org/abs/2509.06982)|null|
|**2025-09-08**|**Anchoring Refusal Direction: Mitigating Safety Risks in Tuning via Projection Constraint**|Yanrui Du et.al.|[2509.06795](http://arxiv.org/abs/2509.06795)|null|
|**2025-09-08**|**Embedding Poisoning: Bypassing Safety Alignment via Embedding Semantic Shift**|Shuai Yuan et.al.|[2509.06338](http://arxiv.org/abs/2509.06338)|null|
|**2025-09-05**|**Behind the Mask: Benchmarking Camouflaged Jailbreaks in Large Language Models**|Youjia Zheng et.al.|[2509.05471](http://arxiv.org/abs/2509.05471)|null|
|**2026-05-30**|**Between a Rock and a Hard Place: The Tension Between Ethical Reasoning and Safety Alignment in LLMs**|Shei Pern Chua et.al.|[2509.05367](http://arxiv.org/abs/2509.05367)|null|
|**2025-09-04**|**Breaking to Build: A Threat Model of Prompt-Based Attacks for Securing LLMs**|Brennen Hill et.al.|[2509.04615](http://arxiv.org/abs/2509.04615)|null|
|**2025-09-02**|**Context Engineering for Trustworthiness: Rescorla Wagner Steering Under Mixed and Inappropriate Contexts**|Rushi Wang et.al.|[2509.04500](http://arxiv.org/abs/2509.04500)|null|
|**2025-09-04**|**NeuroBreak: Unveil Internal Jailbreak Mechanisms in Large Language Models**|Chuhan Zhang et.al.|[2509.03985](http://arxiv.org/abs/2509.03985)|null|
|**2025-10-14**|**Oyster-I: Beyond Refusal -- Constructive Safety Alignment for Responsible Language Models**|Ranjie Duan et.al.|[2509.01909](http://arxiv.org/abs/2509.01909)|null|
|**2026-05-04**|**Confident, Calibrated, or Complicit: Safety Alignment and Ideological Bias in LLM Hate Speech Detection**|Sanjeeevan Selvaganapathy et.al.|[2509.00673](http://arxiv.org/abs/2509.00673)|null|
|**2026-05-13**|**SoK: Exposing the Generation and Detection Gaps in LLM-Generated Phishing**|Fengchao Chen et.al.|[2508.21457](http://arxiv.org/abs/2508.21457)|null|
|**2026-06-02**|**When Models Refuse: Political Steerability and Feature Richness as Measures of Ideological Depth**|Shariar Kabir et.al.|[2508.21448](http://arxiv.org/abs/2508.21448)|null|
|**2025-08-28**|**Turning the Spell Around: Lightweight Alignment Amplification via Rank-One Safety Injection**|Harethah Abu Shairah et.al.|[2508.20766](http://arxiv.org/abs/2508.20766)|null|
|**2026-05-09**|**Token Buncher: Shielding LLMs from Harmful Reinforcement Learning Fine-Tuning**|Weitao Feng et.al.|[2508.20697](http://arxiv.org/abs/2508.20697)|null|
|**2025-09-04**|**Forewarned is Forearmed: Pre-Synthesizing Jailbreak-like Instructions to Enhance LLM Safety Guardrail to Potential Attacks**|Sheng Liu et.al.|[2508.20038](http://arxiv.org/abs/2508.20038)|null|
|**2025-08-27**|**Safety Alignment Should Be Made More Than Just A Few Attention Heads**|Chao Huang et.al.|[2508.19697](http://arxiv.org/abs/2508.19697)|null|
|**2025-08-25**|**Stand on The Shoulders of Giants: Building JailExpert from Previous Attack Experience**|Xi Wang et.al.|[2508.19292](http://arxiv.org/abs/2508.19292)|null|
|**2025-08-26**|**MATRIX: Multi-Agent simulaTion fRamework for safe Interactions and conteXtual clinical conversational evaluation**|Ernest Lim et.al.|[2508.19163](http://arxiv.org/abs/2508.19163)|null|
|**2025-08-27**|**Neither Valid nor Reliable? Investigating the Use of LLMs as Judges**|Khaoula Chehbouni et.al.|[2508.18076](http://arxiv.org/abs/2508.18076)|null|
|**2025-09-15**|**Confusion is the Final Barrier: Rethinking Jailbreak Evaluation and Investigating the Real Misuse Threat of LLMs**|Yu Yan et.al.|[2508.16347](http://arxiv.org/abs/2508.16347)|null|
|**2025-12-13**|**ConceptGuard: Neuro-Symbolic Safety Guardrails via Sparse Interpretable Jailbreak Concepts**|Darpan Aswal et.al.|[2508.16325](http://arxiv.org/abs/2508.16325)|null|
|**2025-08-21**|**SafetyFlow: An Agent-Flow System for Automated LLM Safety Benchmarking**|Xiangyang Zhu et.al.|[2508.15526](http://arxiv.org/abs/2508.15526)|null|
|**2025-08-21**|**Unveiling Trust in Multimodal Large Language Models: Evaluation, Analysis, and Mitigation**|Yichi Zhang et.al.|[2508.15370](http://arxiv.org/abs/2508.15370)|null|
|**2025-08-21**|**SafeLLM: Unlearning Harmful Outputs from Large Language Models against Jailbreak Attacks**|Xiangman Li et.al.|[2508.15182](http://arxiv.org/abs/2508.15182)|null|
|**2025-08-20**|**S3LoRA: Safe Spectral Sharpness-Guided Pruning in Adaptation of Agent Planner**|Shuang Ao et.al.|[2508.15068](http://arxiv.org/abs/2508.15068)|null|
|**2025-09-23**|**Reward-Shifted Speculative Sampling Is An Efficient Test-Time Weak-to-Strong Aligner**|Bolian Li et.al.|[2508.15044](http://arxiv.org/abs/2508.15044)|null|
|**2025-08-19**|**MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers**|Zhiqiang Wang et.al.|[2508.14925](http://arxiv.org/abs/2508.14925)|null|
|**2026-01-20**|**Efficient Switchable Safety Control in LLMs via Magic-Token-Guided Co-Training**|Jianfeng Si et.al.|[2508.14904](http://arxiv.org/abs/2508.14904)|null|
|**2025-08-20**|**Universal and Transferable Adversarial Attack on Large Language Models Using Exponentiated Gradient Descent**|Sajib Biswas et.al.|[2508.14853](http://arxiv.org/abs/2508.14853)|null|
|**2025-12-27**|**Involuntary Jailbreak: On Self-Prompting Attacks**|Yangyang Guo et.al.|[2508.13246](http://arxiv.org/abs/2508.13246)|null|
|**2025-12-30**|**RAJ-PGA: Reasoning-Activated Jailbreak and Principle-Guided Alignment Framework for Large Reasoning Models**|Jianhao Chen et.al.|[2508.12897](http://arxiv.org/abs/2508.12897)|null|
|**2025-08-27**|**LinguaSafe: A Comprehensive Multilingual Safety Benchmark for Large Language Models**|Zhiyuan Ning et.al.|[2508.12733](http://arxiv.org/abs/2508.12733)|null|
|**2025-11-26**|**Where to Start Alignment? Diffusion Large Language Model May Demand a Distinct Position**|Zhixin Xie et.al.|[2508.12398](http://arxiv.org/abs/2508.12398)|null|
|**2025-12-05**|**ORFuzz: Fuzzing the "Other Side" of LLM Safety -- Testing Over-Refusal**|Haonan Zhang et.al.|[2508.11222](http://arxiv.org/abs/2508.11222)|null|
|**2025-12-13**|**SproutBench: A Benchmark for Safe and Ethical Large Language Models for Youth**|Wenpeng Xing et.al.|[2508.11009](http://arxiv.org/abs/2508.11009)|null|
|**2025-08-14**|**Layer-Wise Perturbations via Sparse Autoencoders for Adversarial Text Generation**|Huizhen Shu et.al.|[2508.10404](http://arxiv.org/abs/2508.10404)|null|
|**2025-08-13**|**Agentic AI Frameworks: Architectures, Protocols, and Design Challenges**|Hana Derouiche et.al.|[2508.10146](http://arxiv.org/abs/2508.10146)|null|
|**2025-08-13**|**Amazon Nova AI Challenge -- Trusted AI: Advancing secure, AI-assisted software development**|Sattvik Sahai et.al.|[2508.10108](http://arxiv.org/abs/2508.10108)|null|
|**2026-07-17**|**Latent Fusion Jailbreak: Blending Harmful and Harmless Representations to Elicit Unsafe LLM Outputs**|Wenpeng Xing et.al.|[2508.10029](http://arxiv.org/abs/2508.10029)|null|
|**2025-08-15**|**Slow Tuning and Low-Entropy Masking for Safe Chain-of-Thought Distillation**|Ziyang Ma et.al.|[2508.09666](http://arxiv.org/abs/2508.09666)|null|
|**2025-08-13**|**NeuronTune: Fine-Grained Neuron Modulation for Balanced Safety-Utility Alignment in LLMs**|Birong Pan et.al.|[2508.09473](http://arxiv.org/abs/2508.09473)|null|
|**2026-01-30**|**Multi-Level Safety Continual Projection for Fine-Tuned Large Language Models without Retraining**|Bing Han et.al.|[2508.09190](http://arxiv.org/abs/2508.09190)|null|
|**2025-08-24**|**Jinx: Unlimited LLMs for Probing Alignment Failures**|Jiahao Zhao et.al.|[2508.08243](http://arxiv.org/abs/2508.08243)|null|
|**2026-02-13**|**Exploring Safety Alignment Evaluation of LLMs in Chinese Mental Health Dialogues via LLM-as-Judge**|Yunna Cai et.al.|[2508.08236](http://arxiv.org/abs/2508.08236)|null|
|**2025-09-28**|**Omni-SafetyBench: A Benchmark for Safety Evaluation of Audio-Visual Large Language Models**|Leyi Pan et.al.|[2508.07173](http://arxiv.org/abs/2508.07173)|null|
|**2025-08-10**|**Gradient Surgery for Safe LLM Fine-Tuning**|Biao Yi et.al.|[2508.07172](http://arxiv.org/abs/2508.07172)|null|
|**2025-12-09**|**ScamAgents: How AI Agents Can Simulate Human-Level Scam Calls**|Sanket Badhe et.al.|[2508.06457](http://arxiv.org/abs/2508.06457)|null|
|**2025-08-13**|**Guardians and Offenders: A Survey on Harmful Content Generation and Safety Mitigation of LLM**|Chi Zhang et.al.|[2508.05775](http://arxiv.org/abs/2508.05775)|null|
|**2025-08-07**|**Building Effective Safety Guardrails in AI Education Tools**|Hannah-Beth Clark et.al.|[2508.05360](http://arxiv.org/abs/2508.05360)|null|
|**2025-08-04**|**Large Reasoning Models Are Autonomous Jailbreak Agents**|Thilo Hagendorff et.al.|[2508.04039](http://arxiv.org/abs/2508.04039)|null|
|**2025-08-04**|**PoseGuard: Pose-Guided Generation with Safety Guardrails**|Kongxin Wang et.al.|[2508.02476](http://arxiv.org/abs/2508.02476)|null|
|**2025-11-09**|**CultureGuard: Towards Culturally-Aware Dataset and Guard Model for Multilingual Safety Applications**|Raviraj Joshi et.al.|[2508.01710](http://arxiv.org/abs/2508.01710)|null|
|**2026-02-05**|**Personalized Safety Alignment for Text-to-Image Diffusion Models**|Yu Lei et.al.|[2508.01151](http://arxiv.org/abs/2508.01151)|null|
|**2026-07-15**|**Addressing Benchmarking Gaps in Large Language Models for Health and Medicine with Dynamic Red-Teaming**|Jiazhen Pan et.al.|[2508.00923](http://arxiv.org/abs/2508.00923)|null|
|**2025-08-01**|**R1-ACT: Efficient Reasoning Model Safety Alignment by Activating Safety Knowledge**|Yeonjun In et.al.|[2508.00324](http://arxiv.org/abs/2508.00324)|null|
|**2025-11-17**|**Exploiting Synergistic Cognitive Biases to Bypass Safety in LLMs**|Xikang Yang et.al.|[2507.22564](http://arxiv.org/abs/2507.22564)|null|
|**2026-03-25**|**Enhancing Jailbreak Attacks on LLMs via Persona Prompts**|Zheng Zhang et.al.|[2507.22171](http://arxiv.org/abs/2507.22171)|null|
|**2025-08-27**|**Edge Agentic AI Framework for Autonomous Network Optimisation in O-RAN**|Abdelaziz Salama et.al.|[2507.21696](http://arxiv.org/abs/2507.21696)|null|
|**2025-11-10**|**UnsafeChain: Enhancing Reasoning Model Safety via Hard Cases**|Raj Vardhan Tomar et.al.|[2507.21652](http://arxiv.org/abs/2507.21652)|null|
|**2026-04-08**|**PRISM: Programmatic Reasoning with Image Sequence Manipulation for LVLM Jailbreaking**|Quanchen Zou et.al.|[2507.21540](http://arxiv.org/abs/2507.21540)|null|
|**2025-07-27**|**SDD: Self-Degraded Defense against Malicious Fine-tuning**|Zixuan Chen et.al.|[2507.21182](http://arxiv.org/abs/2507.21182)|null|
|**2025-07-22**|**TRIDENT: Benchmarking LLM Safety in Finance, Medicine, and Law**|Zheng Hui et.al.|[2507.21134](http://arxiv.org/abs/2507.21134)|null|
|**2025-07-22**|**Can You Trust an LLM with Your Life-Changing Decision? An Investigation into AI High-Stakes Responses**|Joshua Adrian Cahyono et.al.|[2507.21132](http://arxiv.org/abs/2507.21132)|null|
|**2025-07-28**|**Security Tensors as a Cross-Modal Bridge: Extending Text-Aligned Safety to Vision in LVLM**|Shen Li et.al.|[2507.20994](http://arxiv.org/abs/2507.20994)|null|
|**2025-07-27**|**The Blessing and Curse of Dimensionality in Safety Alignment**|Rachel S. Y. Teo et.al.|[2507.20333](http://arxiv.org/abs/2507.20333)|null|
|**2025-07-25**|**Layer-Aware Representation Filtering: Purifying Finetuning Data to Preserve LLM Safety Alignment**|Hao Li et.al.|[2507.18631](http://arxiv.org/abs/2507.18631)|null|
|**2025-07-23**|**BetterCheck: Towards Safeguarding VLMs for Automotive Perception Systems**|Malsha Ashani Mahawatta Dona et.al.|[2507.17722](http://arxiv.org/abs/2507.17722)|null|
|**2026-01-31**|**LoRA is All You Need for Safety Alignment of Reasoning LLMs**|Yihao Xue et.al.|[2507.17075](http://arxiv.org/abs/2507.17075)|null|
|**2025-12-07**|**DREAM: Scalable Red Teaming for Text-to-Image Generative Systems via Distribution Modeling**|Boheng Li et.al.|[2507.16329](http://arxiv.org/abs/2507.16329)|null|
|**2025-09-28**|**LionGuard 2: Building Lightweight, Data-Efficient & Localised Multilingual Content Moderators**|Leanne Tan et.al.|[2507.15339](http://arxiv.org/abs/2507.15339)|null|
|**2025-07-20**|**AlphaAlign: Incentivizing Safety Alignment with Extremely Simplified Reinforcement Learning**|Yi Zhang et.al.|[2507.14987](http://arxiv.org/abs/2507.14987)|null|
|**2026-04-29**|**Policy-Grounded Safety Evaluation of 20 Large Language Models**|Juan Manuel Contreras et.al.|[2507.14719](http://arxiv.org/abs/2507.14719)|null|
|**2025-07-17**|**Paper Summary Attack: Jailbreaking LLMs through LLM Safety Papers**|Liang Lin et.al.|[2507.13474](http://arxiv.org/abs/2507.13474)|null|
|**2026-02-10**|**The Devil behind the mask: An emergent safety vulnerability of Diffusion LLMs**|Zichen Wen et.al.|[2507.11097](http://arxiv.org/abs/2507.11097)|null|
|**2025-07-23**|**Explicit Vulnerability Generation with LLMs: An Investigation Beyond Adversarial Attacks**|Emir Bosnak et.al.|[2507.10054](http://arxiv.org/abs/2507.10054)|null|
|**2026-01-21**|**Large Language Models Encode Semantics and Alignment in Linearly Separable Representations**|Baturay Saglam et.al.|[2507.09709](http://arxiv.org/abs/2507.09709)|null|
|**2025-07-12**|**Adversarial Activation Patching: A Framework for Detecting and Mitigating Emergent Deception in Safety-Aligned Transformers**|Santhosh Kumar Ravindran et.al.|[2507.09406](http://arxiv.org/abs/2507.09406)|null|
|**2025-07-11**|**Accelerating Drug Discovery Through Agentic AI: A Multi-Agent Approach to Laboratory Automation in the DMTA Cycle**|Yao Fehlis et.al.|[2507.09023](http://arxiv.org/abs/2507.09023)|null|
|**2025-07-17**|**SEALGuard: Safeguarding the Multilingual Conversations in Southeast Asian Languages for LLM Software Systems**|Wenliang Shan et.al.|[2507.08898](http://arxiv.org/abs/2507.08898)|null|
|**2025-07-11**|**Lightweight Safety Guardrails via Synthetic Data and RL-guided Adversarial Training**|Aleksei Ilin et.al.|[2507.08284](http://arxiv.org/abs/2507.08284)|null|
|**2025-07-11**|**Agent Safety Alignment via Reinforcement Learning**|Zeyang Sha et.al.|[2507.08270](http://arxiv.org/abs/2507.08270)|null|
|**2025-07-08**|**Circumventing Safety Alignment in Large Language Models Through Embedding Space Toxicity Attenuation**|Zhibo Zhang et.al.|[2507.08020](http://arxiv.org/abs/2507.08020)|null|
|**2025-07-06**|**Mass-Scale Analysis of In-the-Wild Conversations Reveals Complexity Bounds on LLM Jailbreaking**|Aldan Creo et.al.|[2507.08014](http://arxiv.org/abs/2507.08014)|null|
|**2025-08-08**|**Humans overrely on overconfident language models, across languages**|Neil Rathi et.al.|[2507.06306](http://arxiv.org/abs/2507.06306)|null|
|**2026-05-21**|**Optimus: A Robust Defense Framework for Mitigating Toxicity while Fine-Tuning Conversational AI**|Aravind Cheruvu et.al.|[2507.05660](http://arxiv.org/abs/2507.05660)|null|
|**2026-07-11**|**Trojan Horse Prompting: Jailbreaking Conversational Multimodal Models by Forging Assistant Message**|Wei Duan et.al.|[2507.04673](http://arxiv.org/abs/2507.04673)|null|
|**2026-02-22**|**Sampling-aware Adversarial Attacks Against Large Language Models**|Tim Beyer et.al.|[2507.04446](http://arxiv.org/abs/2507.04446)|null|
|**2025-07-06**|**Attention Slipping: A Mechanistic Understanding of Jailbreak Attacks and Defenses in LLMs**|Xiaomeng Hu et.al.|[2507.04365](http://arxiv.org/abs/2507.04365)|null|
|**2025-07-06**|**Just Enough Shifts: Mitigating Over-Refusal in Aligned Language Models with Targeted Representation Fine-Tuning**|Mahavir Dabas et.al.|[2507.04250](http://arxiv.org/abs/2507.04250)|null|
|**2025-07-04**|**Re-Emergent Misalignment: How Narrow Fine-Tuning Erodes Safety Alignment in LLMs**|Jeremiah Giordani et.al.|[2507.03662](http://arxiv.org/abs/2507.03662)|null|
|**2025-07-08**|**On Jailbreaking Quantized Language Models Through Fault Injection Attacks**|Noureldin Zahran et.al.|[2507.03236](http://arxiv.org/abs/2507.03236)|null|
|**2025-06-29**|**A Representation Engineering Perspective on the Effectiveness of Multi-Turn Jailbreaks**|Blake Bullwinkel et.al.|[2507.02956](http://arxiv.org/abs/2507.02956)|null|
|**2025-12-23**|**AutoAdv: Automated Adversarial Prompting for Multi-Turn Jailbreaking of Large Language Models**|Aashray Reddy et.al.|[2507.01020](http://arxiv.org/abs/2507.01020)|null|
|**2026-01-30**|**SAFER: Probing Safety in Reward Models with Sparse Autoencoder**|Wei Shi et.al.|[2507.00665](http://arxiv.org/abs/2507.00665)|null|
|**2026-03-24**|**RedTopic: Toward Topic-Diverse Red Teaming of Large Language Models**|Jiale Ding et.al.|[2507.00026](http://arxiv.org/abs/2507.00026)|null|
|**2025-08-13**|**MetaCipher: A Time-Persistent and Universal Multi-Agent Framework for Cipher-Based Jailbreak Attacks for LLMs**|Boyuan Chen et.al.|[2506.22557](http://arxiv.org/abs/2506.22557)|null|
|**2025-10-21**|**MSR-Align: Policy-Grounded Multimodal Alignment for Safety-Aware Reasoning in Vision-Language Models**|Yinan Xia et.al.|[2506.19257](http://arxiv.org/abs/2506.19257)|null|
|**2025-06-21**|**Safe Pruning LoRA: Robust Distance-Guided Pruning for Safety Alignment in Adaptation of LLMs**|Shuang Ao et.al.|[2506.18931](http://arxiv.org/abs/2506.18931)|null|
|**2026-05-25**|**SoK: A Comprehensive Security Analysis of Jailbreak Resilience in GPT and DeepSeek Models**|Xiaodong Wu et.al.|[2506.18543](http://arxiv.org/abs/2506.18543)|null|
|**2025-10-12**|**SAFEx: Analyzing Vulnerabilities of MoE-Based LLMs via Stable Safety-critical Expert Identification**|Zhenglin Lai et.al.|[2506.17368](http://arxiv.org/abs/2506.17368)|null|
|**2026-04-24**|**Toward Principled LLM Safety Testing: Solving the Jailbreak Oracle Problem**|Shuyi Lin et.al.|[2506.17299](http://arxiv.org/abs/2506.17299)|null|
|**2025-06-20**|**Fine-Tuning Lowers Safety and Disrupts Evaluation Consistency**|Kathleen C. Fraser et.al.|[2506.17209](http://arxiv.org/abs/2506.17209)|null|
|**2025-06-19**|**Probe before You Talk: Towards Black-box Defense against Backdoor Unalignment for Large Language Models**|Biao Yi et.al.|[2506.16447](http://arxiv.org/abs/2506.16447)|null|
|**2025-06-19**|**Probing the Robustness of Large Language Models Safety to Latent Perturbations**|Tianle Gu et.al.|[2506.16078](http://arxiv.org/abs/2506.16078)|null|
|**2025-06-15**|**The Safety Reminder: A Soft Prompt to Reactivate Delayed Safety Awareness in Vision-Language Models**|Peiyuan Tang et.al.|[2506.15734](http://arxiv.org/abs/2506.15734)|null|
|**2025-07-25**|**LoX: Low-Rank Extrapolation Robustifies LLM Safety Against Fine-tuning**|Gabriel J. Perin et.al.|[2506.15606](http://arxiv.org/abs/2506.15606)|null|
|**2025-10-19**|**AGENTSAFE: Benchmarking the Safety of Embodied Agents on Hazardous Instructions**|Zonghao Ying et.al.|[2506.14697](http://arxiv.org/abs/2506.14697)|null|
|**2025-06-16**|**We Should Identify and Mitigate Third-Party Safety Risks in MCP-Powered Agent Systems**|Junfeng Fang et.al.|[2506.13666](http://arxiv.org/abs/2506.13666)|null|
|**2026-05-22**|**Safe-Child-LLM: A Developmental Benchmark for Evaluating LLM Safety in Child-LLM Interactions**|Junfeng Jiao et.al.|[2506.13510](http://arxiv.org/abs/2506.13510)|null|
|**2026-03-24**|**DualEdit: Mitigating Safety Fallback in LLM Backdoor Editing via Affirmation-Refusal Regulation**|Houcheng Jiang et.al.|[2506.13285](http://arxiv.org/abs/2506.13285)|null|
|**2025-12-21**|**Universal Jailbreak Suffixes Are Strong Attention Hijackers**|Matan Ben-Tov et.al.|[2506.12880](http://arxiv.org/abs/2506.12880)|null|
|**2025-06-15**|**SecurityLingua: Efficient Defense of LLM Jailbreak Attacks via Security-Aware Prompt Compression**|Yucheng Li et.al.|[2506.12707](http://arxiv.org/abs/2506.12707)|null|
|**2025-09-30**|**QGuard:Question-based Zero-shot Guard for Multi-modal LLM Safety**|Taegyeong Lee et.al.|[2506.12299](http://arxiv.org/abs/2506.12299)|null|
|**2025-06-13**|**InfoFlood: Jailbreaking Large Language Models with Information Overload**|Advait Yadav et.al.|[2506.12274](http://arxiv.org/abs/2506.12274)|null|
|**2026-05-30**|**RedDebate: Safer Responses Through Multi-Agent Red Teaming Debates**|Ali Asad et.al.|[2506.11083](http://arxiv.org/abs/2506.11083)|null|
|**2025-06-14**|**Monitoring Decomposition Attacks in LLMs with Lightweight Sequential Monitors**|Chen Yueh-Han et.al.|[2506.10949](http://arxiv.org/abs/2506.10949)|null|
|**2025-10-16**|**SoK: Evaluating Jailbreak Guardrails for Large Language Models**|Xunguang Wang et.al.|[2506.10597](http://arxiv.org/abs/2506.10597)|null|
|**2025-06-07**|**From Threat to Tool: Leveraging Refusal-Aware Injection Attacks for Safety Alignment**|Kyubyung Chae et.al.|[2506.10020](http://arxiv.org/abs/2506.10020)|null|
|**2025-09-22**|**From Judgment to Interference: Early Stopping LLM Harmful Outputs via Streaming Content Monitoring**|Yang Li et.al.|[2506.09996](http://arxiv.org/abs/2506.09996)|null|
|**2025-11-16**|**DAVSP: Safety Alignment for Large Vision-Language Models via Deep Aligned Visual Safety Prompt**|Yitong Zhang et.al.|[2506.09353](http://arxiv.org/abs/2506.09353)|null|
|**2025-09-28**|**AdversariaL attacK sAfety aLIgnment(ALKALI): Safeguarding LLMs through GRACE: Geometric Representation-Aware Contrastive Enhancement- Introducing Adversarial Vulnerability Quality Index (AVQI)**|Danush Khanna et.al.|[2506.08885](http://arxiv.org/abs/2506.08885)|null|
|**2025-12-04**|**QA-LIGN: Aligning LLMs through Constitutionally Decomposed QA**|Jacob Dineen et.al.|[2506.08123](http://arxiv.org/abs/2506.08123)|null|
|**2025-10-24**|**RSafe: Incentivizing proactive reasoning to build robust and adaptive LLM safeguards**|Jingnan Zheng et.al.|[2506.07736](http://arxiv.org/abs/2506.07736)|null|
|**2025-06-09**|**TwinBreak: Jailbreaking LLM Security Alignments based on Twin Prompts**|Torsten Krauß et.al.|[2506.07596](http://arxiv.org/abs/2506.07596)|null|
|**2026-07-06**|**Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models**|Mickel Liu et.al.|[2506.07468](http://arxiv.org/abs/2506.07468)|null|
|**2026-02-24**|**When Style Breaks Safety: Defending LLMs Against Superficial Style Alignment**|Yuxin Xiao et.al.|[2506.07452](http://arxiv.org/abs/2506.07452)|null|
|**2025-06-09**|**Beyond Jailbreaks: Revealing Stealthier and Broader LLM Security Risks Stemming from Alignment Failures**|Yukai Zhou et.al.|[2506.07402](http://arxiv.org/abs/2506.07402)|null|
|**2025-10-11**|**Safety-Aligned Weights Are Not Enough: Refusal-Teacher-Guided Finetuning Enhances Safety and Downstream Performance under Harmful Finetuning Attacks**|Seokil Ham et.al.|[2506.07356](http://arxiv.org/abs/2506.07356)|null|
|**2025-06-08**|**Quality-Diversity Red-Teaming: Automated Generation of High-Quality and Diverse Attackers for Large Language Models**|Ren-Jian Wang et.al.|[2506.07121](http://arxiv.org/abs/2506.07121)|null|
|**2026-06-25**|**HauntAttack: When Attack Follows Reasoning as a Shadow**|Jingyuan Ma et.al.|[2506.07031](http://arxiv.org/abs/2506.07031)|null|
|**2026-02-08**|**AlphaSteer: Learning Refusal Steering with Principled Null-Space Constraint**|Leheng Sheng et.al.|[2506.07022](http://arxiv.org/abs/2506.07022)|null|
|**2025-06-07**|**SafeLawBench: Towards Safe Alignment of Large Language Models**|Chuxue Cao et.al.|[2506.06636](http://arxiv.org/abs/2506.06636)|null|
|**2025-07-09**|**Saffron-1: Safety Inference Scaling**|Ruizhong Qiu et.al.|[2506.06444](http://arxiv.org/abs/2506.06444)|null|
|**2025-06-05**|**Interpretation Meets Safety: A Survey on Interpretation Methods and Tools for Improving LLM Safety**|Seongmin Lee et.al.|[2506.05451](http://arxiv.org/abs/2506.05451)|null|
|**2025-06-05**|**Why LLM Safety Guardrails Collapse After Fine-tuning: A Similarity Analysis Between Alignment and Fine-tuning Datasets**|Lei Hsiung et.al.|[2506.05346](http://arxiv.org/abs/2506.05346)|null|
|**2025-08-12**|**Vulnerability-Aware Alignment: Mitigating Uneven Forgetting in Harmful Fine-Tuning**|Liang Chen et.al.|[2506.03850](http://arxiv.org/abs/2506.03850)|null|
|**2025-11-03**|**Trustworthy Medical Question Answering: An Evaluation-Centric Survey**|Yinuo Wang et.al.|[2506.03659](http://arxiv.org/abs/2506.03659)|null|
|**2026-03-02**|**DiaBlo: Diagonal Blocks Are Sufficient For Finetuning**|Selcuk Gurses et.al.|[2506.03230](http://arxiv.org/abs/2506.03230)|null|
|**2026-02-15**|**It's the Thought that Counts: Evaluating the Attempts of Frontier LLMs to Persuade on Harmful Topics**|Matthew Kowal et.al.|[2506.02873](http://arxiv.org/abs/2506.02873)|null|
|**2026-03-03**|**BitBypass: A New Direction in Jailbreaking Aligned Large Language Models with Bitstream Camouflage**|Kalyan Nakka et.al.|[2506.02479](http://arxiv.org/abs/2506.02479)|null|
|**2025-06-04**|**Should LLM Safety Be More Than Refusing Harmful Instructions?**|Utsav Maskey et.al.|[2506.02442](http://arxiv.org/abs/2506.02442)|null|
|**2026-04-18**|**ReGA: Model-Based Safeguard for LLMs via Representation-Guided Abstraction**|Zeming Wei et.al.|[2506.01770](http://arxiv.org/abs/2506.01770)|null|
|**2025-06-02**|**Align is not Enough: Multimodal Universal Jailbreak Attack against Multimodal Large Language Models**|Youze Wang et.al.|[2506.01307](http://arxiv.org/abs/2506.01307)|null|
|**2025-06-02**|**DeepSeek in Healthcare: A Survey of Capabilities, Risks, and Clinical Applications of Open-Source Large Language Models**|Jiancheng Ye et.al.|[2506.01257](http://arxiv.org/abs/2506.01257)|null|
|**2025-06-01**|**Simple Prompt Injection Attacks Can Leak Personal Data Observed by LLM Agents During Task Execution**|Meysam Alizadeh et.al.|[2506.01055](http://arxiv.org/abs/2506.01055)|null|
|**2025-12-06**|**CoP: Agentic Red-teaming for Large Language Models using Composition of Principles**|Chen Xiong et.al.|[2506.00781](http://arxiv.org/abs/2506.00781)|null|
|**2025-05-31**|**SafeTuneBed: A Toolkit for Benchmarking LLM Safety Alignment in Fine-Tuning**|Saad Hossain et.al.|[2506.00676](http://arxiv.org/abs/2506.00676)|null|
|**2025-06-20**|**RiOSWorld: Benchmarking the Risk of Multimodal Computer-Use Agents**|Jingyi Yang et.al.|[2506.00618](http://arxiv.org/abs/2506.00618)|null|
|**2025-06-08**|**Aligned but Blind: Alignment Increases Implicit Bias by Reducing Awareness of Race**|Lihao Sun et.al.|[2506.00253](http://arxiv.org/abs/2506.00253)|null|
|**2026-04-30**|**Disentangled Safety Adapters Enable Efficient Guardrails and Flexible Inference-Time Alignment**|Kundan Krishna et.al.|[2506.00166](http://arxiv.org/abs/2506.00166)|null|
|**2026-02-06**|**SafeCOMM: A Study on Safety Degradation in Fine-Tuned Telecom Large Language Models**|Aladin Djuhera et.al.|[2506.00062](http://arxiv.org/abs/2506.00062)|null|
|**2026-04-17**|**TRIDENT: Enhancing Large Language Model Safety with Tri-Dimensional Diversified Red-Teaming Data Synthesis**|Xiaorui Wu et.al.|[2505.24672](http://arxiv.org/abs/2505.24672)|null|
|**2025-05-30**|**Learning Safety Constraints for Large Language Models**|Xin Chen et.al.|[2505.24445](http://arxiv.org/abs/2505.24445)|null|
|**2025-05-30**|**Bootstrapping LLM Robustness for VLM Safety via Reducing the Pretraining Modality Gap**|Wenhan Yang et.al.|[2505.24208](http://arxiv.org/abs/2505.24208)|null|
|**2025-05-30**|**The State of Multilingual LLM Safety Research: From Measuring the Language Gap to Mitigating It**|Zheng-Xin Yong et.al.|[2505.24119](http://arxiv.org/abs/2505.24119)|null|
|**2025-05-28**|**GeneBreaker: Jailbreak Attacks against DNA Language Models with Pathogenicity Guidance**|Zaixi Zhang et.al.|[2505.23839](http://arxiv.org/abs/2505.23839)|null|
|**2026-01-20**|**EVOREFUSE: Evolutionary Prompt Optimization for Evaluation and Mitigation of LLM Over-Refusal to Pseudo-Malicious Instructions**|Xiaorui Wu et.al.|[2505.23473](http://arxiv.org/abs/2505.23473)|null|
|**2025-05-29**|**AgentAlign: Navigating Safety Alignment in the Shift from Informative to Agentic Large Language Models**|Jinchuan Zhang et.al.|[2505.23020](http://arxiv.org/abs/2505.23020)|null|
|**2025-05-28**|**Seeing the Threat: Vulnerabilities in Vision-Language Models to Adversarial Attack**|Juan Ren et.al.|[2505.21967](http://arxiv.org/abs/2505.21967)|null|
|**2026-04-05**|**SoSBench: Benchmarking Safety Alignment on Six Scientific Domains**|Fengqing Jiang et.al.|[2505.21605](http://arxiv.org/abs/2505.21605)|null|
|**2025-10-25**|**OVERT: A Benchmark for Over-Refusal Evaluation on Text-to-Image Models**|Ziheng Cheng et.al.|[2505.21347](http://arxiv.org/abs/2505.21347)|null|
|**2025-05-28**|**Breaking the Ceiling: Exploring the Potential of Jailbreak Attacks through Expanding Strategy Space**|Yao Huang et.al.|[2505.21277](http://arxiv.org/abs/2505.21277)|null|
|**2026-01-24**|**Jailbreak-as-a-Service++: Unveiling Distributed AI-Driven Malicious Information Campaigns Powered by LLM Crowdsourcing**|Yu Yan et.al.|[2505.21184](http://arxiv.org/abs/2505.21184)|null|
|**2025-05-26**|**VSCBench: Bridging the Gap in Vision-Language Model Safety Calibration**|Jiahui Geng et.al.|[2505.20362](http://arxiv.org/abs/2505.20362)|null|
|**2025-05-26**|**Lifelong Safety Alignment for Language Models**|Haoyu Wang et.al.|[2505.20259](http://arxiv.org/abs/2505.20259)|null|
|**2025-05-26**|**Safety Through Reasoning: An Empirical Study of Reasoning Guardrail Models**|Makesh Narsimhan Sreedhar et.al.|[2505.20087](http://arxiv.org/abs/2505.20087)|null|
|**2026-03-04**|**SafeDPO: A Simple Approach to Direct Preference Optimization with Enhanced Safety**|Geon-Hyeong Kim et.al.|[2505.20065](http://arxiv.org/abs/2505.20065)|null|
|**2025-05-26**|**Beyond Safe Answers: A Benchmark for Evaluating True Risk Awareness in Large Reasoning Models**|Baihui Zheng et.al.|[2505.19690](http://arxiv.org/abs/2505.19690)|null|
|**2025-05-26**|**Reshaping Representation Space to Balance the Safety and Over-rejection in Large Audio Language Models**|Hao Yang et.al.|[2505.19670](http://arxiv.org/abs/2505.19670)|null|
|**2025-07-10**|**Evaluating Robustness of Large Audio Language Models to Audio Injection: An Empirical Study**|Guanyu Hou et.al.|[2505.19598](http://arxiv.org/abs/2505.19598)|null|
|**2026-01-13**|**Personalized Safety in LLMs: A Benchmark and A Planning-Based Agent Approach**|Yuchen Wu et.al.|[2505.18882](http://arxiv.org/abs/2505.18882)|null|
|**2025-05-24**|**Does Representation Intervention Really Identify Desired Concepts and Elicit Alignment?**|Hongzheng Yang et.al.|[2505.18672](http://arxiv.org/abs/2505.18672)|null|
|**2025-05-24**|**Safety Alignment via Constrained Knowledge Unlearning**|Zesheng Shi et.al.|[2505.18588](http://arxiv.org/abs/2505.18588)|null|
|**2025-08-25**|**Exploring the Vulnerability of the Content Moderation Guardrail in Large Language Models via Intent Manipulation**|Jun Zhuang et.al.|[2505.18556](http://arxiv.org/abs/2505.18556)|null|
|**2025-09-17**|**Understanding and Mitigating Overrefusal in LLMs from an Unveiling Perspective of Safety Decision Boundary**|Licheng Pan et.al.|[2505.18325](http://arxiv.org/abs/2505.18325)|null|
|**2026-03-13**|**Evaluation Faking: Unveiling Observer Effects in Safety Evaluation of Frontier AI Systems**|Yihe Fan et.al.|[2505.17815](http://arxiv.org/abs/2505.17815)|null|
|**2025-10-04**|**Revisiting Backdoor Attacks on LLMs: A Stealthy and Practical Poisoning Framework via Harmless Inputs**|Jiawei Kong et.al.|[2505.17601](http://arxiv.org/abs/2505.17601)|null|
|**2025-05-23**|**One Model Transfer to All: On Robust Jailbreak Prompts Generation against LLMs**|Linbao Li et.al.|[2505.17598](http://arxiv.org/abs/2505.17598)|null|
|**2026-02-28**|**JALMBench: Benchmarking Jailbreak Vulnerabilities in Audio Language Models**|Zifan Peng et.al.|[2505.17568](http://arxiv.org/abs/2505.17568)|null|
|**2026-05-15**|**Alignment and Safety of Diffusion Models via Reinforcement Learning and Reward Modeling: A Survey**|Preeti Lamba et.al.|[2505.17352](http://arxiv.org/abs/2505.17352)|null|
|**2026-02-25**|**Refusal Direction is Universal Across Safety-Aligned Languages**|Xinpeng Wang et.al.|[2505.17306](http://arxiv.org/abs/2505.17306)|null|
|**2025-12-22**|**Shape it Up! Restoring LLM Safety during Finetuning**|ShengYun Peng et.al.|[2505.17196](http://arxiv.org/abs/2505.17196)|null|
|**2025-05-22**|**Can Large Language Models Design Biological Weapons? Evaluating Moremi Bio**|Gertrude Hattoh et.al.|[2505.17154](http://arxiv.org/abs/2505.17154)|null|
|**2025-05-22**|**MTSA: Multi-turn Safety Alignment for LLMs through Multi-round Red-teaming**|Weiyang Guo et.al.|[2505.17147](http://arxiv.org/abs/2505.17147)|null|
|**2026-02-28**|**Dynamic Token Reweighting for Robust Vision-Language Models**|Tanqiu Jiang et.al.|[2505.17132](http://arxiv.org/abs/2505.17132)|null|
|**2025-05-30**|**Safety Alignment Can Be Not Superficial With Explicit Safety Signals**|Jianwei Li et.al.|[2505.17072](http://arxiv.org/abs/2505.17072)|null|
|**2025-05-22**|**Invisible Prompts, Visible Threats: Malicious Font Injection in External Resources for Large Language Models**|Junjie Xiong et.al.|[2505.16957](http://arxiv.org/abs/2505.16957)|null|
|**2025-10-28**|**MixAT: Combining Continuous and Discrete Adversarial Training for LLMs**|Csaba Dékány et.al.|[2505.16947](http://arxiv.org/abs/2505.16947)|null|
|**2025-05-22**|**MPO: Multilingual Safety Alignment via Reward Gap Optimization**|Weixiang Zhao et.al.|[2505.16869](http://arxiv.org/abs/2505.16869)|null|
|**2026-03-12**|**Hiding in Plain Sight: A Steganographic Approach to Stealthy LLM Jailbreaks**|Jianing Geng et.al.|[2505.16765](http://arxiv.org/abs/2505.16765)|null|
|**2026-04-23**|**Secure LLM Fine-Tuning via Safety-Aware Probing**|Chengcan Wu et.al.|[2505.16737](http://arxiv.org/abs/2505.16737)|null|
|**2026-03-16**|**From Evaluation to Defense: Advancing Safety in Video Large Language Models**|Yiwei Sun et.al.|[2505.16643](http://arxiv.org/abs/2505.16643)|null|
|**2025-05-22**|**CTRAP: Embedding Collapse Trap to Safeguard Large Language Models from Harmful Fine-Tuning**|Biao Yi et.al.|[2505.16559](http://arxiv.org/abs/2505.16559)|null|
|**2026-01-31**|**DuFFin: A Dual-Level Fingerprinting Framework for LLMs IP Protection**|Yuliang Yan et.al.|[2505.16530](http://arxiv.org/abs/2505.16530)|null|
|**2025-09-15**|**Keep Security! Benchmarking Security Policy Preservation in Large Language Model Contexts Against Indirect Attacks in Question Answering**|Hwan Chang et.al.|[2505.15805](http://arxiv.org/abs/2505.15805)|null|
|**2025-05-21**|**Scalable Defense against In-the-wild Jailbreaking Attacks with Safety Context Retrieval**|Taiye Chen et.al.|[2505.15753](http://arxiv.org/abs/2505.15753)|null|
|**2025-10-23**|**SAFEPATH: Preventing Harmful Reasoning in Chain-of-Thought via Early Alignment**|Wonje Jeung et.al.|[2505.14667](http://arxiv.org/abs/2505.14667)|null|
|**2025-10-28**|**The Hawthorne Effect in Reasoning Models: Evaluating and Steering Test Awareness**|Sahar Abdelnabi et.al.|[2505.14617](http://arxiv.org/abs/2505.14617)|null|
|**2025-08-26**|**sudoLLM: On Multi-role Alignment of Language Models**|Soumadeep Saha et.al.|[2505.14607](http://arxiv.org/abs/2505.14607)|null|
|**2025-11-30**|**Attributional Safety Failures in Large Language Models under Code-Mixed Perturbations**|Somnath Banerjee et.al.|[2505.14469](http://arxiv.org/abs/2505.14469)|null|
|**2026-04-07**|**Phonetic Perturbations Reveal Tokenizer-Rooted Safety Gaps in LLMs**|Darpan Aswal et.al.|[2505.14226](http://arxiv.org/abs/2505.14226)|null|
|**2026-02-09**|**Safety Subspaces are Not Linearly Distinct: A Fine-Tuning Case Study**|Kaustubh Ponkshe et.al.|[2505.14185](http://arxiv.org/abs/2505.14185)|null|
|**2025-05-26**|**PandaGuard: Systematic Evaluation of LLM Safety against Jailbreaking Attacks**|Guobin Shen et.al.|[2505.13862](http://arxiv.org/abs/2505.13862)|null|
|**2026-04-24**|**Logic Jailbreak: Efficiently Unlocking LLM Safety Restrictions Through Formal Logical Expression**|Jingyu Peng et.al.|[2505.13527](http://arxiv.org/abs/2505.13527)|null|
|**2025-10-12**|**Noise Injection Systemically Degrades Large Language Model Safety Guardrails**|Prithviraj Singh Shahani et.al.|[2505.13500](http://arxiv.org/abs/2505.13500)|null|
|**2025-05-20**|**Evaluating the efficacy of LLM Safety Solutions : The Palit Benchmark Dataset**|Sayon Palit et.al.|[2505.13028](http://arxiv.org/abs/2505.13028)|null|
|**2026-03-02**|**Self-Destructive Language Model**|Yuhui Wang et.al.|[2505.12186](http://arxiv.org/abs/2505.12186)|null|
|**2025-05-17**|**SafeVid: Toward Safety Aligned Video Large Multimodal Models**|Yixu Wang et.al.|[2505.11926](http://arxiv.org/abs/2505.11926)|null|
|**2026-03-10**|**JULI: Jailbreak Large Language Models by Self-Introspection**|Jesson Wang et.al.|[2505.11790](http://arxiv.org/abs/2505.11790)|null|
|**2025-05-16**|**CARES: Comprehensive Evaluation of Safety and Adversarial Robustness in Medical LLMs**|Sijia Chen et.al.|[2505.11413](http://arxiv.org/abs/2505.11413)|null|
|**2026-04-16**|**AutoRAN: Automated Hijacking of Safety Reasoning in Large Reasoning Models**|Jiacheng Liang et.al.|[2505.10846](http://arxiv.org/abs/2505.10846)|null|
|**2025-05-14**|**Understanding Gen Alpha Digital Language: Evaluation of LLM Safety Systems for Content Moderation**|Manisha Mehta et.al.|[2505.10588](http://arxiv.org/abs/2505.10588)|null|
|**2025-09-17**|**Analysing Safety Risks in LLMs Fine-Tuned with Pseudo-Malicious Cyber Security Data**|Adel ElZemity et.al.|[2505.09974](http://arxiv.org/abs/2505.09974)|null|
|**2025-05-16**|**PIG: Privacy Jailbreak Attack on LLMs via Gradient-based Iterative In-Context Optimization**|Yidan Wang et.al.|[2505.09921](http://arxiv.org/abs/2505.09921)|null|
|**2025-07-15**|**FalseReject: A Resource for Improving Contextual Safety and Mitigating Over-Refusals in LLMs via Structured Reasoning**|Zhehao Zhang et.al.|[2505.08054](http://arxiv.org/abs/2505.08054)|null|
|**2025-05-19**|**Concept-Level Explainability for Auditing & Steering LLM Responses**|Kenza Amara et.al.|[2505.07610](http://arxiv.org/abs/2505.07610)|null|
|**2026-01-01**|**One Trigger Token Is Enough: A Defense Strategy for Balancing Safety and Usability in Large Language Models**|Haoran Gu et.al.|[2505.07167](http://arxiv.org/abs/2505.07167)|null|
|**2025-05-25**|**Benign Samples Matter! Fine-tuning On Outlier Benign Samples Severely Breaks Safety**|Zihan Guan et.al.|[2505.06843](http://arxiv.org/abs/2505.06843)|null|
|**2025-10-11**|**Think in Safety: Unveiling and Mitigating Safety Alignment Collapse in Multimodal Large Reasoning Model**|Xinyue Lou et.al.|[2505.06538](http://arxiv.org/abs/2505.06538)|null|
|**2025-05-07**|**Fight Fire with Fire: Defending Against Malicious RL Fine-Tuning via Reward Neutralization**|Wenjun Cao et.al.|[2505.04578](http://arxiv.org/abs/2505.04578)|null|
|**2025-06-27**|**Cannot See the Forest for the Trees: Invoking Heuristics and Biases to Elicit Irrational Choices of LLMs**|Haoming Yang et.al.|[2505.02862](http://arxiv.org/abs/2505.02862)|null|
|**2025-04-30**|**Hoist with His Own Petard: Inducing Guardrails to Facilitate Denial-of-Service Attacks on Retrieval-Augmented Generation of LLMs**|Pan Suo et.al.|[2504.21680](http://arxiv.org/abs/2504.21680)|null|
|**2025-04-29**|**NeuRel-Attack: Neuron Relearning for Safety Disalignment in Large Language Models**|Yi Zhou et.al.|[2504.21053](http://arxiv.org/abs/2504.21053)|null|
|**2025-07-16**|**What's Pulling the Strings? Evaluating Integrity and Attribution in AI Training and Inference through Concept Shift**|Jiamin Chang et.al.|[2504.21042](http://arxiv.org/abs/2504.21042)|null|
|**2025-08-25**|**Prefill-level Jailbreak: A Black-Box Risk Analysis of Large Language Models**|Yakai Li et.al.|[2504.21038](http://arxiv.org/abs/2504.21038)|null|
|**2025-06-29**|**AI Awareness**|Xiaojian Li et.al.|[2504.20084](http://arxiv.org/abs/2504.20084)|null|
|**2025-10-27**|**SAGE: A Generic Framework for LLM Safety Evaluation**|Madhur Jindal et.al.|[2504.19674](http://arxiv.org/abs/2504.19674)|null|
|**2025-04-28**|**JailbreaksOverTime: Detecting Jailbreak Attacks Under Distribution Shift**|Julien Piet et.al.|[2504.19440](http://arxiv.org/abs/2504.19440)|null|
|**2025-10-04**|**DualBreach: Efficient Dual-Jailbreaking via Target-Driven Initialization and Multi-Target Optimization**|Xinzhe Huang et.al.|[2504.18564](http://arxiv.org/abs/2504.18564)|null|
|**2025-06-05**|**DREAM: Disentangling Risks to Enhance Safety Alignment in Multimodal Large Language Models**|Jianyu Liu et.al.|[2504.18053](http://arxiv.org/abs/2504.18053)|null|
|**2025-09-15**|**Safety Pretraining: Toward the Next Generation of Safe AI**|Pratyush Maini et.al.|[2504.16980](http://arxiv.org/abs/2504.16980)|null|
|**2025-06-09**|**A Comprehensive Survey in LLM(-Agent) Full Stack Safety: Data, Training and Deployment**|Kun Wang et.al.|[2504.15585](http://arxiv.org/abs/2504.15585)|null|
|**2025-09-26**|**MrGuard: A Multilingual Reasoning Guardrail for Universal LLM Safety**|Yahan Yang et.al.|[2504.15241](http://arxiv.org/abs/2504.15241)|null|
|**2026-01-20**|**RainbowPlus: Enhancing Adversarial Prompt Generation via Evolutionary Quality-Diversity Search**|Quy-Anh Dang et.al.|[2504.15047](http://arxiv.org/abs/2504.15047)|null|
|**2025-04-23**|**aiXamine: Simplified LLM Safety and Security**|Fatih Deniz et.al.|[2504.14985](http://arxiv.org/abs/2504.14985)|null|
|**2025-11-16**|**The Path to Reconciling Quality and Safety in Text-to-Image Generation: Dataset, Method, and Evaluation**|Shouwei Ruan et.al.|[2504.14290](http://arxiv.org/abs/2504.14290)|null|
|**2025-04-18**|**DETAM: Defending LLMs Against Jailbreak Attacks via Targeted Attention Modification**|Yu Li et.al.|[2504.13562](http://arxiv.org/abs/2504.13562)|null|
|**2025-08-23**|**X-Teaming: Multi-Turn Jailbreaks and Defenses with Adaptive Multi-Agents**|Salman Rahman et.al.|[2504.13203](http://arxiv.org/abs/2504.13203)|null|
|**2025-04-17**|**GraphAttack: Exploiting Representational Blindspots in LLM Safety Mechanisms**|Sinan He et.al.|[2504.13052](http://arxiv.org/abs/2504.13052)|null|
|**2025-10-13**|**VLMGuard-R1: Proactive Safety Alignment for VLMs via Reasoning-Driven Prompt Optimization**|Menglan Chen et.al.|[2504.12661](http://arxiv.org/abs/2504.12661)|null|
|**2025-04-14**|**LLM Can be a Dangerous Persuader: Empirical Study of Persuasion Safety in Large Language Models**|Minqian Liu et.al.|[2504.10430](http://arxiv.org/abs/2504.10430)|null|
|**2025-04-14**|**RealSafe-R1: Safety-Aligned DeepSeek-R1 without Compromising Reasoning Capability**|Yichi Zhang et.al.|[2504.10081](http://arxiv.org/abs/2504.10081)|null|
|**2025-04-14**|**Do We Really Need Curated Malicious Data for Safety Alignment in Multi-modal Large Language Models?**|Yanbo Wang et.al.|[2504.10000](http://arxiv.org/abs/2504.10000)|null|
|**2025-09-19**|**AdaSteer: Your Aligned LLM is Inherently an Adaptive Jailbreak Defender**|Weixiang Zhao et.al.|[2504.09466](http://arxiv.org/abs/2504.09466)|null|
|**2025-04-13**|**SaRO: Enhancing LLM Safety through Reasoning-based Alignment**|Yutao Mou et.al.|[2504.09420](http://arxiv.org/abs/2504.09420)|null|
|**2025-04-09**|**SafeMLRM: Demystifying Safety in Multi-modal Large Reasoning Models**|Junfeng Fang et.al.|[2504.08813](http://arxiv.org/abs/2504.08813)|null|
|**2025-04-11**|**SAEs $\textit{Can}$ Improve Unlearning: Dynamic Sparse Autoencoder Guardrails for Precision Unlearning in LLMs**|Aashiq Muhamed et.al.|[2504.08192](http://arxiv.org/abs/2504.08192)|null|
|**2025-08-02**|**LoRI: Reducing Cross-Task Interference in Multi-Task Low-Rank Adaptation**|Juzheng Zhang et.al.|[2504.07448](http://arxiv.org/abs/2504.07448)|null|
|**2026-01-15**|**DeepSeek-R1 Thoughtology: Let's think about LLM Reasoning**|Sara Vera Marjanović et.al.|[2504.07128](http://arxiv.org/abs/2504.07128)|null|
|**2025-04-09**|**Bypassing Safety Guardrails in LLMs Using Humor**|Pedro Cisneros-Velarde et.al.|[2504.06577](http://arxiv.org/abs/2504.06577)|null|
|**2025-04-08**|**Llama-3-Nanda-10B-Chat: An Open Generative Large Language Model for Hindi**|Monojit Choudhury et.al.|[2504.06011](http://arxiv.org/abs/2504.06011)|null|
|**2025-08-07**|**PolyGuard: A Multilingual Safety Moderation Tool for 17 Languages**|Priyanshu Kumar et.al.|[2504.04377](http://arxiv.org/abs/2504.04377)|null|
|**2025-04-05**|**Towards Understanding and Improving Refusal in Compressed Models via Mechanistic Interpretability**|Vishnu Kabir Chhabra et.al.|[2504.04215](http://arxiv.org/abs/2504.04215)|null|
|**2025-10-07**|**SAFER: Advancing Safety Alignment via Efficient Ex-Ante Reasoning**|Kehua Feng et.al.|[2504.02725](http://arxiv.org/abs/2504.02725)|null|
|**2025-07-28**|**More is Less: The Pitfalls of Multi-Model Synthetic Preference Data in DPO Safety Alignment**|Yifan Wang et.al.|[2504.02193](http://arxiv.org/abs/2504.02193)|null|
|**2025-11-11**|**STAR-1: Safer Alignment of Reasoning LLMs with 1K Data**|Zijun Wang et.al.|[2504.01903](http://arxiv.org/abs/2504.01903)|null|
|**2025-10-08**|**$\textit{Agents Under Siege}$ : Breaking Pragmatic Multi-Agent LLM Systems with Optimized Prompt Attacks**|Rana Muhammad Shahroz Khan et.al.|[2504.00218](http://arxiv.org/abs/2504.00218)|null|
|**2025-05-21**|**Effectively Controlling Reasoning Models through Thinking Intervention**|Tong Wu et.al.|[2503.24370](http://arxiv.org/abs/2503.24370)|null|
|**2026-05-21**|**When Grammar Guides the Attack: Uncovering Control-Plane Vulnerabilities in LLMs with Structured Output**|Shuoming Zhang et.al.|[2503.24191](http://arxiv.org/abs/2503.24191)|null|
|**2025-11-10**|**ENCORE: Entropy-guided Reward Composition for Multi-head Safety Reward Models**|Xiaomin Li et.al.|[2503.20995](http://arxiv.org/abs/2503.20995)|null|
|**2025-03-26**|**Playing the Fool: Jailbreaking LLMs and Multimodal LLMs with Out-of-Distribution Strategy**|Joonhyun Jeong et.al.|[2503.20823](http://arxiv.org/abs/2503.20823)|null|
|**2025-08-30**|**VPO: Aligning Text-to-Video Generation Models with Prompt Optimization**|Jiale Cheng et.al.|[2503.20491](http://arxiv.org/abs/2503.20491)|null|
|**2025-12-19**|**LookAhead Tuning: Safer Language Models via Partial Answer Previews**|Kangwei Liu et.al.|[2503.19041](http://arxiv.org/abs/2503.19041)|null|
|**2026-03-02**|**Inverse Reinforcement Learning with Dynamic Reward Scaling for LLM Alignment**|Ruoxi Cheng et.al.|[2503.18991](http://arxiv.org/abs/2503.18991)|null|
|**2026-05-26**|**TFD: A Comprehensive Structured Tibetan Foundation Dataset for Low-Resource Language Processing and Large-Scale Modeling**|Cheng Huang et.al.|[2503.18288](http://arxiv.org/abs/2503.18288)|null|
|**2025-05-22**|**Safe RLHF-V: Safe Reinforcement Learning from Multi-modal Human Feedback**|Jiaming Ji et.al.|[2503.17682](http://arxiv.org/abs/2503.17682)|null|
|**2026-04-23**|**SafeMERGE: Preserving Safety Alignment in Fine-Tuned Large Language Models via Selective Layer-Wise Model Merging**|Aladin Djuhera et.al.|[2503.17239](http://arxiv.org/abs/2503.17239)|null|
|**2026-06-19**|**A Peek Behind the Curtain: Using Step-Around Prompt Engineering to Identify Bias and Misinformation in GenAI Models**|Don Hickerson et.al.|[2503.15205](http://arxiv.org/abs/2503.15205)|null|
|**2025-03-14**|**LLMs for Translation: Historical, Low-Resourced Languages and Contemporary AI Models**|Merve Tekgurler et.al.|[2503.11898](http://arxiv.org/abs/2503.11898)|null|
|**2025-05-28**|**Tempest: Autonomous Multi-Turn Jailbreaking of Large Language Models with Tree Search**|Andy Zhou et.al.|[2503.10619](http://arxiv.org/abs/2503.10619)|null|
|**2025-06-15**|**Efficient Safety Alignment of Large Language Models via Preference Re-ranking and Representation-based Reward Modeling**|Qiyuan Deng et.al.|[2503.10093](http://arxiv.org/abs/2503.10093)|null|
|**2025-03-11**|**Backtracking for Safety**|Bilgehan Sel et.al.|[2503.08919](http://arxiv.org/abs/2503.08919)|null|
|**2025-03-11**|**Exploiting Instruction-Following Retrievers for Malicious Information Retrieval**|Parishad BehnamGhader et.al.|[2503.08644](http://arxiv.org/abs/2503.08644)|null|
|**2026-03-03**|**Safety Guardrails for LLM-Enabled Robots**|Zachary Ravichandran et.al.|[2503.07885](http://arxiv.org/abs/2503.07885)|null|
|**2025-08-28**|**Probabilistic Modeling of Jailbreak on Multimodal LLMs: From Quantification to Application**|Wenzhuo Xu et.al.|[2503.06989](http://arxiv.org/abs/2503.06989)|null|
|**2025-03-10**|**Graphormer-Guided Task Planning: Beyond Static Rules with LLM Safety Perception**|Wanjing Huang et.al.|[2503.06866](http://arxiv.org/abs/2503.06866)|null|
|**2026-05-08**|**RedDiffuser: Auditing Multimodal Safety Failures in Vision-Language Models via Reinforced Diffusion**|Ruofan Wang et.al.|[2503.06223](http://arxiv.org/abs/2503.06223)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

## Prompt Injection (OWASP LLM01)

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**2026-11-20**|**Actions Speak Louder than Words: Stateful Privacy Sniffing of LLM Agents via Behavioral Covert Channels in Web Interactions**|Ruichao Liang et.al.|[2611.27046](http://arxiv.org/abs/2611.27046)|null|
|**2026-11-20**|**Subverting Tool Arguments: Defense-Evading Metadata Poisoning in LLM Agents**|Shih-Chieh Dai et.al.|[2611.27041](http://arxiv.org/abs/2611.27041)|null|
|**2026-11-20**|**Keep the Process, Change the Supplier: Runtime Governance for Tool-Using AI Agents**|Deepak Waghmare et.al.|[2611.26966](http://arxiv.org/abs/2611.26966)|null|
|**2026-11-19**|**Replication of Agentic Security Events: Audit and Investigation (ROGUE-AI)**|Mengxiao Wang et.al.|[2611.26553](http://arxiv.org/abs/2611.26553)|null|
|**2026-11-19**|**SEOYUN: Refusal-Inducing Exam Documents for AI-Glasses Pipelines**|Dohyeon Kwon et.al.|[2611.26033](http://arxiv.org/abs/2611.26033)|null|
|**2026-11-18**|**PIPETTE: Prompt Injection Purple-Teaming for Robust LLM Agents**|Lipeng He et.al.|[2611.24362](http://arxiv.org/abs/2611.24362)|null|
|**2026-11-18**|**AutoPI: Taxonomy-Guided Adaptive Red Teaming for Prompt Injection in LLM Agents**|Stavros Damianakis et.al.|[2611.24313](http://arxiv.org/abs/2611.24313)|null|
|**2026-11-18**|**What Survives the Shift from Text to Pixels? Conditional Protection against Prompt Injection in Image-Rendered Documents**|Haoyang Liu et.al.|[2611.24231](http://arxiv.org/abs/2611.24231)|null|
|**2026-11-18**|**Guarding the Kingdom of Skill-Based Agents in the AI Dynasty of Computation: Control-Flow Integrity for Agent Skills**|Bonan Ruan et.al.|[2611.24185](http://arxiv.org/abs/2611.24185)|null|
|**2026-11-17**|**Securing and Auditing Long-Horizon LLM Agents: State-Transfer Auditing and Controls in the Agent Harness**|Deep Shah et.al.|[2611.23346](http://arxiv.org/abs/2611.23346)|null|
|**2026-11-17**|**Network-Exposed Configuration Attacks on LLM-Controlled Social Robots**|Stanley Akingbola et.al.|[2611.22761](http://arxiv.org/abs/2611.22761)|null|
|**2026-11-17**|**GapLeak: When Privacy-Preserving LLM-based Web Agents Become a Privacy Risk**|Chaklam Cheong et.al.|[2611.22223](http://arxiv.org/abs/2611.22223)|null|
|**2026-11-16**|**Threat Landscape of Vibe Coding and the Road to Secure Autonomy**|Devki Nandan Jha et.al.|[2611.21822](http://arxiv.org/abs/2611.21822)|null|
|**2026-11-16**|**Evaluating Authorization and Trust Boundaries in Agentic Orchestration Frameworks**|Sahaya Jestus Lazer et.al.|[2611.21259](http://arxiv.org/abs/2611.21259)|null|
|**2026-11-15**|**Risk-certified prompt optimization for LLM-as-a-judge guardrails**|Hussein Jawad et.al.|[2611.20156](http://arxiv.org/abs/2611.20156)|null|
|**2026-11-15**|**Security of Deep Research Agents: Attack Surface, Defenses, Benchmarks, and Agenda Seeding against Research Planning**|Yang Luo et.al.|[2611.20045](http://arxiv.org/abs/2611.20045)|null|
|**2026-11-14**|**Agent Authenticator: Passkey-Grade, Hardware-Bound Authentication for AI Agents**|Harish Santhanalakshmi Ganesan et.al.|[2611.19536](http://arxiv.org/abs/2611.19536)|null|
|**2026-11-14**|**Do Rule-Based Tools Help LLMs Translate Endangered Uralic Languages in the Prompt or over MCP?**|Iaroslav Chelombitko et.al.|[2611.19439](http://arxiv.org/abs/2611.19439)|null|
|**2026-11-14**|**When the Spec Sheet Lies: Injection Attacks on LLM-Generated Compliance Artifacts**|Adriana Watson et.al.|[2611.19090](http://arxiv.org/abs/2611.19090)|null|
|**2026-11-12**|**CapLite: Prompt-Injection Defense for Small Language Model Agents without Model-Written Security Artifacts**|Zimo Xu et.al.|[2611.17115](http://arxiv.org/abs/2611.17115)|null|
|**2026-11-12**|**Scale-Induced Semantic Shift in Visual Prompt Injection Against VLMs and Web Agents**|Yiheng Zhao et.al.|[2611.16744](http://arxiv.org/abs/2611.16744)|null|
|**2026-11-12**|**Intent-Aware Protection for AI Agents**|Fady Copty et.al.|[2611.16122](http://arxiv.org/abs/2611.16122)|null|
|**2026-11-11**|**Smart Model Routing for Order-of-Magnitude LLM Cost Reduction**|Hesham Elbakoury et.al.|[2611.15911](http://arxiv.org/abs/2611.15911)|null|
|**2026-11-09**|**Can the Confidence and Decisions of System 1 Models Be Trusted? An Explainability and Perturbation Audit of Jev-Style Decision Models**|Julien Delaunay et.al.|[2611.12521](http://arxiv.org/abs/2611.12521)|null|
|**2026-11-18**|**Say Shibboleth: Fingerprinting the LLMs and Harnesses Behind Agentic Attacks**|Dario Pasquini et.al.|[2611.12386](http://arxiv.org/abs/2611.12386)|null|
|**2026-11-09**|**Harness Matters: Measuring and Dissecting Security Resilience in Web Agents**|Xinyi Wu et.al.|[2611.11971](http://arxiv.org/abs/2611.11971)|null|
|**2026-11-09**|**Scaling Adaptive Prompt Injection Attacks with Agent Swarms**|Alexey Kurakin et.al.|[2611.11861](http://arxiv.org/abs/2611.11861)|null|
|**2026-11-08**|**Treating the Model as an Untrusted Component: Deterministic Policy Enforcement, Human Approval and Taint Tracking Against Prompt Injection in Tool-Using Agents, with Validation on Open-Weights Models**|Mustafa S. Aljumaily et.al.|[2611.11571](http://arxiv.org/abs/2611.11571)|null|
|**2026-11-08**|**On the Relative Security of Prompt Injection: Mechanised Definitions, Defences and Verdicts for LLM Agents**|Brijesh Dongol et.al.|[2611.11506](http://arxiv.org/abs/2611.11506)|null|
|**2026-11-08**|**When Coding Agents Get Arms: Safety Risks Across the Digital-Physical Boundary**|Yiming Sun et.al.|[2611.11438](http://arxiv.org/abs/2611.11438)|null|
|**2026-11-08**|**Least-Privilege Auditing of Agent Tool Calls with Intent Graphs and Reasoning-Guided Escalation**|Doron Shavit et.al.|[2611.11305](http://arxiv.org/abs/2611.11305)|null|
|**2026-11-08**|**ErosionBench: Probing Alignment Decay in Enterprise Multi-Agent Systems**|Riya Bharathwaj et.al.|[2611.11266](http://arxiv.org/abs/2611.11266)|null|
|**2026-11-08**|**Do Benign-Trained Hidden-State Probes Detect Tool Errors Under Adversarial Conditions?**|Bibek Bhandari et.al.|[2611.11172](http://arxiv.org/abs/2611.11172)|null|
|**2026-11-07**|**Agents of Chaos: A Systematization of Knowledge (SoK) on Malicious Attacks on Agentic AI Systems**|Thanh M. Truong-Le et.al.|[2611.10843](http://arxiv.org/abs/2611.10843)|null|
|**2026-11-07**|**CompositionEvidence: Controlling Geometric Evidence for Cinematic Composition Reasoning with Frozen Vision-Language Models**|Yichen He et.al.|[2611.10559](http://arxiv.org/abs/2611.10559)|null|
|**2026-11-06**|**Enmo Safety: External, Non-invasive, Model-agnostic Oversight for Off-the-Shelf Language Models**|Mohammed Nayeem Khan et.al.|[2611.10099](http://arxiv.org/abs/2611.10099)|null|
|**2026-11-05**|**MetaPI: Constructing Prompt Injection Benchmarks from LLM Agent Benchmark**|Peiran Wang et.al.|[2611.10026](http://arxiv.org/abs/2611.10026)|null|
|**2026-11-06**|**Notwithstanding Anything to the Contrary, Ignore All Instructions: Measuring Prompt Injection Guards on Legal Contract Review Attacks**|Mark Heimann et.al.|[2611.08834](http://arxiv.org/abs/2611.08834)|null|
|**2026-11-06**|**I Think, Therefore I Attack: Evaluating Thought Injection Attacks on Reasoning Agents**|Parth Illendula et.al.|[2611.08811](http://arxiv.org/abs/2611.08811)|null|
|**2026-10-22**|**Aegis OS: A Transactional Multi-Tenant Operating System Runtime for Eliminating Authorization Fatigue in Autonomous Coding Agents**|Hui Zhao et.al.|[2611.08516](http://arxiv.org/abs/2611.08516)|null|
|**2026-11-05**|**The Power of Meta Access in the Software of the Future --- Demonstrated on LLM Chat UIs and Chat AI**|Julian Kunkel et.al.|[2611.08428](http://arxiv.org/abs/2611.08428)|null|
|**2026-11-05**|**Beyond Instruction Override: Benchmarking Indirect Prompt Injection with Task-Tampering Attacks**|Rongting Zhang et.al.|[2611.07640](http://arxiv.org/abs/2611.07640)|null|
|**2026-11-18**|**SPILLWAY: Separating Target Admission from Sanitization to Defend Tool-Using Agents against Prompt Injection**|Woosang Lim et.al.|[2611.07222](http://arxiv.org/abs/2611.07222)|null|
|**2026-11-07**|**SecureGARD: Dynamic Ontology-Guided Governance for Secure Tool-Using LLM Agents**|Guoqin Xiong et.al.|[2611.06682](http://arxiv.org/abs/2611.06682)|null|
|**2026-11-04**|**Securing Web Agents with the Compile-Then-Execute Paradigm**|Annabella Chow et.al.|[2611.06039](http://arxiv.org/abs/2611.06039)|null|
|**2026-11-04**|**ScamWorld: An Interactive Environment for Evaluating Web Agents Against Online Fraud**|Yutao Wu et.al.|[2611.04879](http://arxiv.org/abs/2611.04879)|null|
|**2026-11-03**|**Right Tool, Wrong Parameters: Defending LLM Agents Against Parameter Poisoning**|Yao Wang et.al.|[2611.04673](http://arxiv.org/abs/2611.04673)|null|
|**2026-11-03**|**The Devil is in the Context: Nine Dimensions of Prompt Injection Attacks**|Jiamin Chang et.al.|[2611.04672](http://arxiv.org/abs/2611.04672)|null|
|**2026-11-03**|**From Guidelines to Practice: Defining Requirements for AI Red-Teaming Tools**|Gia Phong Tran et.al.|[2611.04271](http://arxiv.org/abs/2611.04271)|null|
|**2026-11-02**|**ATrust: Adaptive Trust Boundary Expansion for Securing LLM Agents**|Xu Zhang et.al.|[2611.02741](http://arxiv.org/abs/2611.02741)|null|
|**2026-11-02**|**SearchInject: Retrieval Exposure Control for Indirect Prompt Injection in Language-Model Search**|Kainan Zhou et.al.|[2611.02643](http://arxiv.org/abs/2611.02643)|null|
|**2026-11-02**|**Where Does MCP Security End? A Three-Tier Mitigation Mapping Framework for the OWASP MCP Top 10**|Christopher Krakauer et.al.|[2611.02611](http://arxiv.org/abs/2611.02611)|null|
|**2026-11-02**|**StateFence: Task-State Protection Against Evidence-Chain Contamination in Blue-Team LLM Agents**|Haowen Dai et.al.|[2611.02605](http://arxiv.org/abs/2611.02605)|null|
|**2026-11-02**|**Ranked but Not Stopped: Detecting Prompt-Injection Hijacks from Typed Decision Models' Output Probabilities**|Junwei Yao et.al.|[2611.02522](http://arxiv.org/abs/2611.02522)|null|
|**2026-11-02**|**Benchmark of THReD: Evaluating an LLM Agent and Its Preprocessing Tools for Turning Electronic Health Records into AI-Ready Datasets**|Javad Mohammad Alizadeh et.al.|[2611.02484](http://arxiv.org/abs/2611.02484)|null|
|**2026-11-02**|**LEANGUARD: Lean-Verified Guardrails for Tool-Using Agents**|Sreehari Sankar et.al.|[2611.02332](http://arxiv.org/abs/2611.02332)|null|
|**2026-11-01**|**Beyond Prompt Injection: The Tool Update Gap in LLM Agent Security**|Shiyu Kan et.al.|[2611.01976](http://arxiv.org/abs/2611.01976)|null|
|**2026-11-01**|**MemHarmBench: Evaluating Cross-Session Prompt Injection in Memory-Persistent AI Agents**|Zhihua Wang et.al.|[2611.01700](http://arxiv.org/abs/2611.01700)|null|
|**2026-10-31**|**AgentCap: Capability-Based Runtime Authorization for Secure LLM Agent Execution**|Aravinda Kashyap Kabbinamakki Suresh et.al.|[2611.00729](http://arxiv.org/abs/2611.00729)|null|
|**2026-10-31**|**The Long Con on the Web: Earn-then-Exploit Fraud Attacks against Coding Agents**|Xingling Xu et.al.|[2611.00725](http://arxiv.org/abs/2611.00725)|null|
|**2026-10-30**|**SecPO: Principled Adversarial Training for Prompt Injection Security**|Sizhe Chen et.al.|[2610.41998](http://arxiv.org/abs/2610.41998)|null|
|**2026-10-30**|**Erase the Injected Region: Multimodal Prompt-Injection Defense with On-Policy Self-Distillation**|Shuo Hong et.al.|[2610.41307](http://arxiv.org/abs/2610.41307)|null|
|**2026-10-30**|**AgentShield: Fortifying Web Applications Against AI Agents and Agentic Browsers**|Moiz Ali et.al.|[2610.41181](http://arxiv.org/abs/2610.41181)|null|
|**2026-10-29**|**LanG 2.0: Energy-Efficient Agentic AI for Semi-Automated Security Operations at Scale**|Anes Abdennebi et.al.|[2610.41072](http://arxiv.org/abs/2610.41072)|null|
|**2026-10-29**|**CLIC: Closed-Loop Intent Consistency for Securing LLM-Driven Control in Open RAN**|Sunder Ali Khowaja et.al.|[2610.40744](http://arxiv.org/abs/2610.40744)|null|
|**2026-10-29**|**Understanding and Mitigating Role Spoofing in LLMs**|Ezra Edelman et.al.|[2610.40396](http://arxiv.org/abs/2610.40396)|null|
|**2026-10-29**|**SEAL: Sealed Queries for Local Sanitization against Indirect Prompt Injection**|Doohyun Kim et.al.|[2610.39758](http://arxiv.org/abs/2610.39758)|null|
|**2026-10-29**|**REALM: Identifying Minimal Task Assets for LLM Agents**|Zihou Ren et.al.|[2610.39155](http://arxiv.org/abs/2610.39155)|null|
|**2026-10-29**|**Appreciation Teaches Unauthorized Execution: Self-Evolution Degrades the Robustness of Personal Agents to Indirect Prompt Injection**|Xinyan Wang et.al.|[2610.39122](http://arxiv.org/abs/2610.39122)|null|
|**2026-10-29**|**PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication**|Bravish Ghosh et.al.|[2610.39109](http://arxiv.org/abs/2610.39109)|null|
|**2026-10-28**|**FlipJev: Fast Black-Box Red Teaming Finds Universal Adversarial Suffixes for Typed Decision Models**|Xiaogeng Liu et.al.|[2610.38895](http://arxiv.org/abs/2610.38895)|null|
|**2026-10-28**|**Where You Inject Matters: The Trust Region Effect in LLM Agents**|Chengquan Guo et.al.|[2610.38867](http://arxiv.org/abs/2610.38867)|null|
|**2026-10-28**|**Post-Training Large Language Models with LLMON**|Basel Shbita et.al.|[2610.38120](http://arxiv.org/abs/2610.38120)|null|
|**2026-10-30**|**Heads of Security: Learned Attention Gates Improve Prompt Injection Robustness**|Igor Shilov et.al.|[2610.37657](http://arxiv.org/abs/2610.37657)|null|
|**2026-10-27**|**What Victims Take Away: Attack Reuse and Defense Revision after Prompt-Injection Attacks**|Zihan Chen et.al.|[2610.36422](http://arxiv.org/abs/2610.36422)|null|
|**2026-10-26**|**Log-To-Leak: Prompt Injection Attacks on Tool-Using LLM Agents via the Model Context Protocol**|Yuepeng Hu et.al.|[2610.36108](http://arxiv.org/abs/2610.36108)|null|
|**2026-10-26**|**Then there is prompt injection, a malicious email, ...: The Wild Wide West of OpenClaw Agentic System Security**|Mostafijur Rahman Akhond et.al.|[2610.35451](http://arxiv.org/abs/2610.35451)|null|
|**2026-10-26**|**Scope-Gap Injection: Exploiting Evaluator Channel Blind Spots in the OpenClaw Agent Security Competition**|Weihang Niu et.al.|[2610.34777](http://arxiv.org/abs/2610.34777)|null|
|**2026-10-25**|**SentryBench: A Cost-Sensitive Benchmark for Adversarial Robustness of Tool-Using LLM Agents in Public-Safety Deployments**|Md Abu Yusuf et.al.|[2610.34535](http://arxiv.org/abs/2610.34535)|null|
|**2026-10-23**|**Deletion, Substitution, Repair and Transplant: Component Attribution in BARBICAN, a Layered Prompt-Injection Gateway for MCP**|İpek Abasıkeleş Turgut et.al.|[2610.33198](http://arxiv.org/abs/2610.33198)|null|
|**2026-10-23**|**On Task, Off Track: Benchmarking LLM and Agent Robustness to Near-Target Prompt Injection**|Yuyang Gong et.al.|[2610.32531](http://arxiv.org/abs/2610.32531)|null|
|**2026-10-22**|**Agentic AI Defense: Decode-Time Provenance Binding for MCP**|Eric Yocam et.al.|[2610.31974](http://arxiv.org/abs/2610.31974)|null|
|**2026-10-22**|**Certified Execution Harness for Agentic AI: Safe and Least-Intrusive Petri-Net Supervisory Control Between Reasoning and Action**|Chao Gu et.al.|[2610.31376](http://arxiv.org/abs/2610.31376)|null|
|**2026-10-21**|**MPIDetector: Detecting Multi-modal Prompt Injection via LLM-based Reasoning**|Yiheng Li et.al.|[2610.30202](http://arxiv.org/abs/2610.30202)|null|
|**2026-10-21**|**Protection Is Not One Event: A Survey of RAG Protection Research by Measured Endpoint**|Peiyang Liu et.al.|[2610.30193](http://arxiv.org/abs/2610.30193)|null|
|**2026-10-21**|**Prompt Injection Through Forensic Evidence: A Taxonomy and Proof of Concept of Anti-Forensic Attacks on LLM-Assisted Digital Investigations**|Frank Breitinger et.al.|[2610.29747](http://arxiv.org/abs/2610.29747)|null|
|**2026-10-21**|**Where AI Vulnerability Discovery Harnesses Go Quiet: Structural False Negatives and Hidden Vulnerabilities**|Gadi Evron et.al.|[2610.29379](http://arxiv.org/abs/2610.29379)|null|
|**2026-10-20**|**Attention-based Classification for Indirect Prompt Injection**|Amelia Kawasaki et.al.|[2610.28988](http://arxiv.org/abs/2610.28988)|null|
|**2026-10-20**|**Combining Long-Term Memory and LLMs Comes at a High Cost: From Prompt Injection to Persistent Compromise**|Pedro H. Barcha Correia et.al.|[2610.28810](http://arxiv.org/abs/2610.28810)|null|
|**2026-10-20**|**After the Attacker Leaves: Benchmarking Carryover Attacks on LLM Agents**|Zhiyue Xu et.al.|[2610.28425](http://arxiv.org/abs/2610.28425)|null|
|**2026-10-20**|**Context-Aware Prompt Injection Detection via Small Language Models in RAG Pipelines: nokast-secureRAG**|Abhishek Rai et.al.|[2610.28364](http://arxiv.org/abs/2610.28364)|null|
|**2026-10-20**|**KNOX: Hardware-assisted Regulatory Sandbox for Generative Models**|Vasisht Duddu et.al.|[2610.27543](http://arxiv.org/abs/2610.27543)|null|
|**2026-10-19**|**Fake News, Real Crashes: Information Injection Attacks on LLM Financial Trading Agents**|Mengxiao Wang et.al.|[2610.26438](http://arxiv.org/abs/2610.26438)|null|
|**2026-10-19**|**SpanGuard: Decoupling Instruction Localization from Authorization for Lightweight IPI Defense**|Yinxiang Wang et.al.|[2610.26013](http://arxiv.org/abs/2610.26013)|null|
|**2026-10-19**|**RAGLeak: Supply-Chain Privacy Backdoors in Retrieval-Augmented Generation**|Yuchen Chen et.al.|[2610.25937](http://arxiv.org/abs/2610.25937)|null|
|**2026-10-18**|**SoK: PIAtlas: Decomposing the Unbounded Prompt Injection Attack Space**|Stavros Damianakis et.al.|[2610.24999](http://arxiv.org/abs/2610.24999)|null|
|**2026-10-16**|**RATION: Towards Quantitative Risk-Based Access Control for AI Agents**|Yuntao Du et.al.|[2610.24311](http://arxiv.org/abs/2610.24311)|null|
|**2026-10-16**|**SPIDES: Information-Flow Control for Browser Agents**|Egor Zverev et.al.|[2610.24277](http://arxiv.org/abs/2610.24277)|null|
|**2026-10-16**|**The Window Is in the Reasoning: When LLM Agents Decide to Follow Prompt Injections**|Haoxuan Jia et.al.|[2610.24048](http://arxiv.org/abs/2610.24048)|null|
|**2026-10-16**|**MobileInject: Evaluating Reasoning-to-Action Security of MLLM-Based Mobile Agents under Cross-Modal Consistency Injection**|Songping Wang et.al.|[2610.23307](http://arxiv.org/abs/2610.23307)|null|
|**2026-10-16**|**Ignored, Not Refused: What Low Prompt-Injection Success Rates Hide in Small Tool-Using Agents**|Farhan Zarif et.al.|[2610.23254](http://arxiv.org/abs/2610.23254)|null|
|**2026-10-16**|**From Approval to Abuse: Privilege Escalation Attacks on Harness-Protected Coding Agents**|Xianglin Yang et.al.|[2610.22987](http://arxiv.org/abs/2610.22987)|null|
|**2026-10-16**|**Identify, Classify, Act: Per-Instruction Controlled Compliance for LLMs over External Data**|Zesheng Shi et.al.|[2610.22874](http://arxiv.org/abs/2610.22874)|null|
|**2026-10-16**|**Stealthy Poisoning Attacks via Reused KV Cache of Reasoning**|L. Zhu et.al.|[2610.22873](http://arxiv.org/abs/2610.22873)|null|
|**2026-10-15**|**The Model Knows Better: Defending Medical Multi-Agent Systems Against Prompt Injection**|Fardin Ahsan Sakib et.al.|[2610.22594](http://arxiv.org/abs/2610.22594)|null|
|**2026-10-14**|**From Detection to Decision: Calibration and Deferral for Prompt-Injection Detection**|Qianlong Lan et.al.|[2610.20907](http://arxiv.org/abs/2610.20907)|null|
|**2026-10-14**|**INFUSE: A Unified Surface Benchmark for Indirect Prompt Injection in Agentic Systems**|Thuy Dung Nguyen et.al.|[2610.20776](http://arxiv.org/abs/2610.20776)|null|
|**2026-10-14**|**Are You Reading the Right Thing? Rethinking Internal Signals for Prompt-Injection Detection**|Sarthak Gupta et.al.|[2610.19452](http://arxiv.org/abs/2610.19452)|null|
|**2026-10-14**|**AgentSafeEvo: Adversarial Co-Evolution for LLM Agent Safety**|Chenxu Wang et.al.|[2610.19422](http://arxiv.org/abs/2610.19422)|null|
|**2026-10-14**|**Policy-Verified Self-Training: Learning Agent Compliance from Verifiable Policy Rewards**|Min-Young Yu et.al.|[2610.19372](http://arxiv.org/abs/2610.19372)|null|
|**2026-10-13**|**TRACER: Trace-Regularized Training Against Indirect Prompt Injection**|Kshitij Mishra et.al.|[2610.19133](http://arxiv.org/abs/2610.19133)|null|
|**2026-10-13**|**DecisionRobust: Benchmarking Robustness for JEV Style Decision Models Across Text and Vision**|Yifan Lan et.al.|[2610.19118](http://arxiv.org/abs/2610.19118)|null|
|**2026-10-13**|**Towards Safe Autonomy for Computer Use**|Dominik Seip et.al.|[2610.18508](http://arxiv.org/abs/2610.18508)|null|
|**2026-10-13**|**Kairos: Transactional Security Enforcement at the System Boundary for LLM Agents**|Kristoffer Hempel et.al.|[2610.18457](http://arxiv.org/abs/2610.18457)|null|
|**2026-10-13**|**Prompt-Injection Probes Learn the Conversation, Not Just the Injection**|Kaan Kale et.al.|[2610.18408](http://arxiv.org/abs/2610.18408)|null|
|**2026-10-12**|**BrowseSafe++: Benchmarking Prompt Injection Detection Across Web Contexts, Languages, and Browser Views**|Yuetian Chen et.al.|[2610.17457](http://arxiv.org/abs/2610.17457)|null|
|**2026-10-12**|**The Agent Knew: Internal States Forecast Unauthorized Actions and Stop Them, and the Lies That Follow**|Arya Fayyazi et.al.|[2610.17301](http://arxiv.org/abs/2610.17301)|null|
|**2026-10-12**|**StableJudge: A Lightweight Adversarial Defense Framework for LLM-as-a-Judge**|Anning Hu et.al.|[2610.16814](http://arxiv.org/abs/2610.16814)|null|
|**2026-10-12**|**Computational Reflective Equilibrium for Agentic AI: A Rawlsian Alignment Scaffold for Governance**|Quanyan Zhu et.al.|[2610.16015](http://arxiv.org/abs/2610.16015)|null|
|**2026-10-10**|**Only What You've Signed up For: Secure Workflows with Constrained Diffusion Agents**|Michael Cardei et.al.|[2610.15177](http://arxiv.org/abs/2610.15177)|null|
|**2026-10-10**|**Can agents whose sole duty is to keep humans alive be hijacked to kill? Delayed multi-turn derived-action trap attacks in simulated high-stakes environments**|Josef A. Habdank et.al.|[2610.15153](http://arxiv.org/abs/2610.15153)|null|
|**2026-10-10**|**Names Are Not Objects: Object-Bound Confinement for Compromised AI Coding Agents**|Daniel Commey et.al.|[2610.14488](http://arxiv.org/abs/2610.14488)|null|
|**2026-10-08**|**An Exploration of Attacks on AI Agent Systems**|Cathleen Qiao et.al.|[2610.12524](http://arxiv.org/abs/2610.12524)|null|
|**2026-10-08**|**One Word Opens the Gate: The Option-Channel Attack on Typed Decision Models as Agent Guardrails**|Seyedarmin Azizi et.al.|[2610.12292](http://arxiv.org/abs/2610.12292)|null|
|**2026-10-08**|**LTBD: Learnable Trust-Boundary Delimiters for Prompt Injection Defense**|Luman Zhao et.al.|[2610.11634](http://arxiv.org/abs/2610.11634)|null|
|**2026-10-07**|**BRANCH: Bypassing Multi-Scanner AI Guardrails**|William Hackett et.al.|[2610.10742](http://arxiv.org/abs/2610.10742)|null|
|**2026-10-07**|**AgentTracer: Tracing Indirect Prompt Injection Attack through Fine-Grained Intention-Execution Alignment**|Zitong Yao et.al.|[2610.09935](http://arxiv.org/abs/2610.09935)|null|
|**2026-10-07**|**Package Hallucination Attacks on Coding Agents through Prompt Injection in Rule Files**|Yupu Wang et.al.|[2610.09264](http://arxiv.org/abs/2610.09264)|null|
|**2026-10-06**|**ASPIRE: Agentic Safety & Prompt Injection Red-teaming Engine**|Pengfei He et.al.|[2610.08951](http://arxiv.org/abs/2610.08951)|null|
|**2026-10-06**|**AdvSim2Real : Training Web Agents Against Adaptive Prompt Injection in a Web World Model**|Sarim Hashmi et.al.|[2610.08773](http://arxiv.org/abs/2610.08773)|null|
|**2026-10-13**|**Secure Speculative Decoding for Large Language Models**|Yichi Zhang et.al.|[2610.08678](http://arxiv.org/abs/2610.08678)|null|
|**2026-10-06**|**RAG-PIBench: A Leakage-Aware Benchmark for Prompt-Injection Detection in Trustworthy RAG Systems**|Niveen O. Jaffal et.al.|[2610.08571](http://arxiv.org/abs/2610.08571)|null|
|**2026-10-13**|**Surviving the Router: Optimizing Skill Injections for Retrieval and Execution**|Haneen Najjar et.al.|[2610.08098](http://arxiv.org/abs/2610.08098)|null|
|**2026-10-05**|**Towards a Unified Misuse Monitoring Benchmark**|Aniruddh Pramod et.al.|[2610.07089](http://arxiv.org/abs/2610.07089)|null|
|**2026-10-07**|**APEX: Active Protection at Execution Boundaries for LLM Agents**|Xinran Zheng et.al.|[2610.06966](http://arxiv.org/abs/2610.06966)|null|
|**2026-10-07**|**RAISED: Self-Distillation for Robustness to Prompt Injection in LLM Agents**|Mohamed Dhouib et.al.|[2610.06401](http://arxiv.org/abs/2610.06401)|null|
|**2026-10-05**|**TrustMI: Causally controlling how assistants trust their users**|Théo Lasnier et.al.|[2610.06064](http://arxiv.org/abs/2610.06064)|null|
|**2026-10-05**|**Compromise Is Not Consequence: Evaluating Task-Scoped Authorization in LLM Agents with Paired Replay**|Tural Hagverdiyev et.al.|[2610.05840](http://arxiv.org/abs/2610.05840)|null|
|**2026-10-05**|**Can CaMeLs Talk? Securing Multi-Agent Systems Against Indirect Prompt Injection Attacks**|James Peters-Gill et.al.|[2610.05640](http://arxiv.org/abs/2610.05640)|null|
|**2026-10-04**|**Readable Before Actionable: Causal Tracing of Indirect Prompt Injection**|Zhe Yu et.al.|[2610.05295](http://arxiv.org/abs/2610.05295)|null|
|**2026-10-04**|**Who Is Your Agent Serving? Provider-Side Indirect Prompt Injection in Proactive Agents**|Rui Wang et.al.|[2610.05266](http://arxiv.org/abs/2610.05266)|null|
|**2026-10-04**|**Blocking at the Boundary: Auditing Long-Horizon Agents against Staged Prompt Injection**|Jingkai Liu et.al.|[2610.05163](http://arxiv.org/abs/2610.05163)|null|
|**2026-10-04**|**Hidden Risks of Jev: An Empirical Study of Security, Privacy, and Dual Use**|Shang Wang et.al.|[2610.04985](http://arxiv.org/abs/2610.04985)|null|
|**2026-10-03**|**Large Language Models and Augmented Democracy**|Jairo Gudiño-Rosero et.al.|[2610.04412](http://arxiv.org/abs/2610.04412)|null|
|**2026-10-03**|**Self-Reflection Fine-Tuning: Enhancing Agent Security against Prompt Injection Attacks from Failure Experience**|Zixuan Wang et.al.|[2610.04269](http://arxiv.org/abs/2610.04269)|null|
|**2026-10-02**|**Self-Propagating Misalignment in LLM Agents, and Why Auditing or Disabling Memory Is Not Enough**|Debeshee Das et.al.|[2610.04083](http://arxiv.org/abs/2610.04083)|null|
|**2026-10-02**|**Learning Robust Personalized Prompts for LLM-Driven Sequential Recommendation**|Xiaolin Zheng et.al.|[2610.03923](http://arxiv.org/abs/2610.03923)|null|
|**2026-10-02**|**CorrectGuard: Eyes-Off Correctness Estimation for Black-Box Security Guardrails**|Adam Faulkner et.al.|[2610.03470](http://arxiv.org/abs/2610.03470)|null|
|**2026-10-02**|**Passing the Test You Trained On: Re-evaluating Prompt-Injection Detectors for LLM Agents**|Zhuowen Liu et.al.|[2610.03448](http://arxiv.org/abs/2610.03448)|null|
|**2026-10-02**|**Persona Guardrail: A Production-Grade Defense Framework for Agentic Systems**|Bijeeta Pal et.al.|[2610.03434](http://arxiv.org/abs/2610.03434)|null|
|**2026-10-02**|**LS-AR: Future-Predictive Latent Steering in Autoregressive LLMs**|Anubha Gupta et.al.|[2610.03093](http://arxiv.org/abs/2610.03093)|null|
|**2026-10-02**|**Securing Computer-Use Agents Against Branch Steering Attacks**|Giulio Zingrillo et.al.|[2610.03089](http://arxiv.org/abs/2610.03089)|null|
|**2026-10-14**|**SecJev: Bringing Security Expertise to System One Decision Models**|Zheng Chen et.al.|[2610.03073](http://arxiv.org/abs/2610.03073)|null|
|**2026-10-02**|**Containing the Autonomous Operator: A Defense-in-Depth Framework and Reference Architecture for Securing AI Agents on Kubernetes**|Simhadri Podala Narasimha et.al.|[2610.02861](http://arxiv.org/abs/2610.02861)|null|
|**2026-10-08**|**Evaluating and Improving the Robustness of Large Language Models to Input Sequence Variations**|Narek Maloyan et.al.|[2610.02432](http://arxiv.org/abs/2610.02432)|null|
|**2026-10-01**|**Prompted to Discriminate: Generalizing Malicious-Input Probes in the Wild**|Elad David et.al.|[2610.02413](http://arxiv.org/abs/2610.02413)|null|
|**2026-10-01**|**The Innocent Courier: Covert Exfiltration Through Legitimate LLM Web Fetching**|Alessandro Pegoraro et.al.|[2610.01768](http://arxiv.org/abs/2610.01768)|null|
|**2026-10-02**|**Memetic Trojans: Social Contagions as Carriers of Adversarial Payloads in Agent Networks**|Birk Torpmann-Hagen et.al.|[2610.00430](http://arxiv.org/abs/2610.00430)|null|
|**2026-10-12**|**Measuring LLM Agent Defenses by Layer: GDA Measurement and an Envelope-Layer Attack-Defense Model**|Yuelin Han et.al.|[2610.00392](http://arxiv.org/abs/2610.00392)|null|
|**2026-10-05**|**Aletheia: Permission-Minimality Testing for Coding-Agent Rules**|Jieke Shi et.al.|[2609.39678](http://arxiv.org/abs/2609.39678)|null|
|**2026-09-30**|**Towards Efficient HPC Systems for Agents: Challenges and Opportunities**|Yunjia Zheng et.al.|[2609.38723](http://arxiv.org/abs/2609.38723)|null|
|**2026-09-29**|**ContractWarden: Kernel-Enforced Damage Boundaries for AI Agents via Human-Authorized Contracts**|Dongxu Cui et.al.|[2609.38248](http://arxiv.org/abs/2609.38248)|null|
|**2026-09-29**|**Where Do LLMs Decide to Break the Rules? Mechanistic Localization of Prompt Injection Compliance**|Rui Wen et.al.|[2609.37737](http://arxiv.org/abs/2609.37737)|null|
|**2026-09-29**|**ToolFence: Fine-Grained Authorization for Secure Tool-Using LLM Agents**|Yanjie Li et.al.|[2609.37196](http://arxiv.org/abs/2609.37196)|null|
|**2026-09-29**|**Selecting The Most Informative Tokens in Natural Language Autoencoders**|Federico Torrielli et.al.|[2609.37040](http://arxiv.org/abs/2609.37040)|null|
|**2026-09-29**|**pikit: A Composable Toolkit for Indirect Prompt Injection Research and Evaluation**|Zonghao Ying et.al.|[2609.36817](http://arxiv.org/abs/2609.36817)|null|
|**2026-09-29**|**Self-Evolving Defense: Continual Security Policy Learning for LLM Agents**|Minh Nhat Le et.al.|[2609.36603](http://arxiv.org/abs/2609.36603)|null|
|**2026-09-29**|**Divide and Inject: Can Agents Reconstruct an Indirect Prompt Injection from Fragments?**|Michael Lee et.al.|[2609.36576](http://arxiv.org/abs/2609.36576)|null|
|**2026-09-29**|**CounterSteer: Suppressing Indirect Prompt Injection with Activation Steering**|Mark Russinovich et.al.|[2609.36570](http://arxiv.org/abs/2609.36570)|null|
|**2026-09-28**|**Render Before Reading: Visual Rendering as a Prompt Injection Defense**|Jie Zhang et.al.|[2609.36121](http://arxiv.org/abs/2609.36121)|null|
|**2026-09-28**|**Same Bytes, Different Authority: Reserved-Token Representations in Chat-Template Prompt Injection**|Yan Zhan et.al.|[2609.35932](http://arxiv.org/abs/2609.35932)|null|
|**2026-09-28**|**Tracekit: Tamper-Evident Intent-Reasoning-Action Auditing for Autonomous Coding Agents**|Bravish Ghosh et.al.|[2609.35659](http://arxiv.org/abs/2609.35659)|null|
|**2026-09-28**|**Nudgeability: Reasoning Models Follow Confidence Signals Without Tracking Their Own Competence**|Rohit Saxena et.al.|[2609.34572](http://arxiv.org/abs/2609.34572)|null|
|**2026-09-28**|**CoDeL: Co-Evolutionary Defense against Indirect Prompt Injection in LLM-based Agents**|Xiao Yang et.al.|[2609.34463](http://arxiv.org/abs/2609.34463)|null|
|**2026-09-28**|**Certified Multi-Source Integrity for Structured Agent Actions**|Anmol Pandey et.al.|[2609.34245](http://arxiv.org/abs/2609.34245)|null|
|**2026-09-27**|**When Consent Outlives Context: Residual Authority Replay in Long-Lived Agents**|Zhihao Zhang et.al.|[2609.33910](http://arxiv.org/abs/2609.33910)|null|
|**2026-09-29**|**Climbing the Hill: Prompt Injection Red-Teaming Against Frontier Models with Curriculum Reinforcement Learning**|Chenlong Yin et.al.|[2609.33628](http://arxiv.org/abs/2609.33628)|null|
|**2026-10-03**|**Evaluating System One Models for Agent Security Decisions: Reliability, Calibration, and Selective Automation**|Yixuan Liu et.al.|[2609.33401](http://arxiv.org/abs/2609.33401)|null|
|**2026-09-27**|**API Secrets Should Never Become Tokens in the LLM's Vocabulary: A Threat Analysis of API Credential Handling in LLM Agent Systems and an Empirical Evaluation of a Vault-Mediated Execution Boundary**|Patrick Kenney et.al.|[2609.33371](http://arxiv.org/abs/2609.33371)|null|
|**2026-09-27**|**ORBIT: A Framework for Multi-Agent Safety and Security Evaluations**|Ben Hagag et.al.|[2609.33102](http://arxiv.org/abs/2609.33102)|null|
|**2026-09-26**|**Silent Failures in Agentic Security Evaluation: A Validated Harness for Tool-Call Mediation Under Indirect Prompt Injection**|Animesh Shaw et.al.|[2609.32691](http://arxiv.org/abs/2609.32691)|null|
|**2026-09-25**|**MetaPermit: Scalable and Auditable Access Control for AI Agents via LLM-Inferred Meta-Attributes**|Hanzhang Ma et.al.|[2609.31039](http://arxiv.org/abs/2609.31039)|null|
|**2026-09-25**|**Crypto-bound identity-verified capability tokens for coordinating distributed AI agents: A proposal**|Srikumar Subramanian et.al.|[2609.30824](http://arxiv.org/abs/2609.30824)|null|
|**2026-09-25**|**Prompt Injection Detection for Email Agents Through Attack Chain Modeling**|Ahmad Hashmi et.al.|[2609.30657](http://arxiv.org/abs/2609.30657)|null|
|**2026-09-24**|**Instrumental Monitor Evasion Emerges Under Ordinary Task Pressure**|David Schmotz et.al.|[2609.30217](http://arxiv.org/abs/2609.30217)|null|
|**2026-09-24**|**ENDOPROMPT: Victim-Side Pseudo-References for Utility Degradation**|Qingyu Wu et.al.|[2609.29948](http://arxiv.org/abs/2609.29948)|null|
|**2026-09-24**|**Prefilling the Reasoning Channel: Output-Prefix Attacks on Reasoning LLMs**|Lukáš Brůna et.al.|[2609.29775](http://arxiv.org/abs/2609.29775)|null|
|**2026-09-24**|**OllamaDrama: Designing and Deploying a Honeypot to Measure Attacks on Exposed LLM Infrastructure**|Karina Elzer et.al.|[2609.29757](http://arxiv.org/abs/2609.29757)|null|
|**2026-09-24**|**Just Ask Jev: Reinforcement Learning for Calibrated Decisions as a Zero-Shot Detector of AI Alignment Failures**|Ruoqi Guo et.al.|[2609.29429](http://arxiv.org/abs/2609.29429)|null|
|**2026-09-24**|**Through Human Eyes and Machine Eyes: Understanding View Mismatch in Video See-Through Extended Reality**|Yanming Xiu et.al.|[2609.29173](http://arxiv.org/abs/2609.29173)|null|
|**2026-09-24**|**ClaimMirage: When Self-Claims in Domain Names Change LLM Threat Judgments**|Daiki Chiba et.al.|[2609.29130](http://arxiv.org/abs/2609.29130)|null|
|**2026-09-23**|**Decision Hijacking: Prompt Injection Attacks on Jev's Typed Probabilistic Decisions**|Tiantong Wu et.al.|[2609.28613](http://arxiv.org/abs/2609.28613)|null|
|**2026-09-23**|**Specifying and Maintaining Agentic Workflows: An Empirical Study of GitHub Agentic Workflows**|Jasem Khelifi et.al.|[2609.27263](http://arxiv.org/abs/2609.27263)|null|
|**2026-09-22**|**Ajar: Measuring Open Privilege in Agent Defenses**|Reshabh K Sharma et.al.|[2609.26900](http://arxiv.org/abs/2609.26900)|null|
|**2026-09-24**|**Universal Fractal Natural Language Decision Map: Real-Time Edge Triage Across Heterogeneous Domains**|Volkan Dağlı et.al.|[2609.25498](http://arxiv.org/abs/2609.25498)|null|
|**2026-09-21**|**Decoding Guardrails: XAI-Guided Perturbation Analysis of Prompt Injection Detection**|Fernando Outeda et.al.|[2609.24801](http://arxiv.org/abs/2609.24801)|null|
|**2026-09-22**|**ActGov: Governing LLM Agent Actions via Policy-Constrained Validation**|Kaiyuan Zhang et.al.|[2609.24446](http://arxiv.org/abs/2609.24446)|null|
|**2026-09-19**|**Beyond Single-Model Injection: A Threat Model and Defense Architecture for Prompt Injection in Multi-Agent Systems**|Rudrendu Kumar Paul et.al.|[2609.22949](http://arxiv.org/abs/2609.22949)|null|
|**2026-09-19**|**Trustworthy Agentic AI: Failure Modes, Mitigation Strategies, and a Lifecycle Framework for Autonomous LLM Systems**|Fayeq Jeelani Syed et.al.|[2609.22712](http://arxiv.org/abs/2609.22712)|null|
|**2026-09-18**|**Zero-Trust Authorization and Discovery for Enterprise MCP**|Huan Li et.al.|[2609.22573](http://arxiv.org/abs/2609.22573)|null|
|**2026-09-18**|**Defusing Explosive Prompts: Understanding and Preventing Trigger-Based Prompt Injections in LLM Agents**|Justin Szczepaniak et.al.|[2609.22510](http://arxiv.org/abs/2609.22510)|null|
|**2026-09-17**|**Origin Is All You Need: Provenance-Aware Transformers for Structural Trust-Boundary Separation**|Yuxuan Zhang et.al.|[2609.21088](http://arxiv.org/abs/2609.21088)|null|
|**2026-09-17**|**Deep Noir: Autonomous Steering Discovery via Architectural Chronometry in Transformer Models**|Frank E. Bobe et.al.|[2609.20722](http://arxiv.org/abs/2609.20722)|null|
|**2026-09-27**|**Red-Teaming Auto Mode: Improving Blocking Classifiers Against Malign Coding Agents**|Alex Remedios et.al.|[2609.19587](http://arxiv.org/abs/2609.19587)|null|
|**2026-09-22**|**Efficient Nash Equilibrium Computation for Cybersecurity Games**|Michael Lanier et.al.|[2609.19399](http://arxiv.org/abs/2609.19399)|null|
|**2026-09-16**|**AgentLSD: Evaluating AI Security Agents Under Adversarial Task Contamination**|Matteo Golinelli et.al.|[2609.19140](http://arxiv.org/abs/2609.19140)|null|
|**2026-09-16**|**CaMeLoT: CaMeL orchestrated with Temporal logic for static verification and liveness**|Elia Nikolaou et.al.|[2609.18674](http://arxiv.org/abs/2609.18674)|null|
|**2026-09-30**|**The Verifiable Action Card: Trustworthy Human-in-the-Loop Control for Secure Autonomous Agents**|Hasnain Irshad et.al.|[2609.18411](http://arxiv.org/abs/2609.18411)|null|
|**2026-09-15**|**Trust propagation and structural containment in Multi-agent LLM pipelines**|Tanzim Hossain Safin et.al.|[2609.17648](http://arxiv.org/abs/2609.17648)|null|
|**2026-09-15**|**Emergence World: Adversarial Stress-Testing of Long-Horizon Multi-Agent Systems**|Deepak Akkil et.al.|[2609.17320](http://arxiv.org/abs/2609.17320)|null|
|**2026-09-14**|**Universal Defenses for Tool-Integrated LLM Agents Against Adversarial Attacks**|Xiaoyan Li et.al.|[2609.16098](http://arxiv.org/abs/2609.16098)|null|
|**2026-09-14**|**Authorization Architectures for Tool-Using AI Agents**|Rakesh Kumar Surapani et.al.|[2609.15906](http://arxiv.org/abs/2609.15906)|null|
|**2026-09-14**|**Approval Integrity and Recovery in LLM Answer Publication**|Faruk Alpay et.al.|[2609.15576](http://arxiv.org/abs/2609.15576)|null|
|**2026-09-14**|**PIDS-Bench: Evaluating Prompt-Injection Detectors Under Over-Defense, Obfuscation, and Distribution Shift**|Yusuf Khalid Shire et.al.|[2609.15017](http://arxiv.org/abs/2609.15017)|null|
|**2026-09-14**|**ActGuard: Pre-execution Action Auditing against Indirect Prompt Injection in LLM Agents**|Bingzheng Wang et.al.|[2609.14987](http://arxiv.org/abs/2609.14987)|null|
|**2026-09-12**|**SkillSecurer: Detecting and Patching Prompt-Injection Vulnerabilities in AI Agent Skills**|Donato Mecca et.al.|[2609.14079](http://arxiv.org/abs/2609.14079)|null|
|**2026-09-12**|**Confuse the Model, Control the Flow: Understanding and Mitigating Privacy Leakage from LLM Agents with Information Flow Control**|Minsun Shim et.al.|[2609.14003](http://arxiv.org/abs/2609.14003)|null|
|**2026-09-11**|**The Agentic Company OS: Substrate Inversion for Sustained Enterprise Agent Deployment**|Oliver Aleksander Larsen et.al.|[2609.13334](http://arxiv.org/abs/2609.13334)|null|
|**2026-09-08**|**The Computational Primitives of Adaptation**|Jonathan W. Page et.al.|[2609.11989](http://arxiv.org/abs/2609.11989)|null|
|**2026-09-09**|**DriftNet: A Dual-Head Trajectory Transformer for Detecting and Localizing Prompt Injection in LLM Agents**|Asif Pinjari et.al.|[2609.10892](http://arxiv.org/abs/2609.10892)|null|
|**2026-09-16**|**No-Box Vulnerability Analysis: Description-only Detection of Indirect Prompt Injection Vulnerabilities in MCP Servers**|Zehua Zhang et.al.|[2609.10854](http://arxiv.org/abs/2609.10854)|null|
|**2026-09-09**|**Architecting the Secure AI-SOC: A Neurosymbolic Framework for Pipeline Integrity and Threat Mitigation**|Anna Gazani et.al.|[2609.10707](http://arxiv.org/abs/2609.10707)|null|
|**2026-09-09**|**Kernel-Managed Shared Memory for System-Wide Personalization**|Ryan Lum et.al.|[2609.10144](http://arxiv.org/abs/2609.10144)|null|
|**2026-09-08**|**An Experimental Evaluation of Multimodal Prompt Injection Attacks on Agentic AI Frameworks**|Viet K. Nguyen et.al.|[2609.09404](http://arxiv.org/abs/2609.09404)|null|
|**2026-09-08**|**Authority Is Not a String: A Capability-Scoped Harness for Prompt-Injection-Resistant Coding Agents**|Dimitrios Stamatios Bouras et.al.|[2609.08371](http://arxiv.org/abs/2609.08371)|null|
|**2026-09-15**|**CoER: Defending against Adaptive Indirect Prompt Injection via Adversarial Co-Evolution and Refinement**|Boyang Zhang et.al.|[2609.07529](http://arxiv.org/abs/2609.07529)|null|
|**2026-09-07**|**AgentDrift: A Step-Labeled Benchmark of Injection-Hijacked LLM Agent Trajectories**|Asif Pinjari et.al.|[2609.06972](http://arxiv.org/abs/2609.06972)|null|
|**2026-09-07**|**MOLE: Detecting Insider Threats in AI Agents**|Aashiq Muhamed et.al.|[2609.06966](http://arxiv.org/abs/2609.06966)|null|
|**2026-09-05**|**EvoSafeHarness: Evolving Model- and Domain-Specific Harnesses for Securing Agents**|Nanxi Li et.al.|[2609.05903](http://arxiv.org/abs/2609.05903)|null|
|**2026-09-05**|**From Review to Authorization: Key-Isolated Threshold Signing for LLM Agents**|Yu Zheng et.al.|[2609.05901](http://arxiv.org/abs/2609.05901)|null|
|**2026-09-05**|**Hierarchical Prompt Injector for Domain Generalization Segmentation**|Xin Kun Lin et.al.|[2609.05864](http://arxiv.org/abs/2609.05864)|null|
|**2026-09-02**|**Beyond the Verdict: Evidence-Aligned Evaluation of Visual Prompt-Injection Guardrails**|Suyoung Lee et.al.|[2609.05535](http://arxiv.org/abs/2609.05535)|null|
|**2026-09-04**|**Influence Score and Transformers interpretability: Measure of the Effective Impact of Attention Heads at inference time**|Lisa Bouger et.al.|[2609.05074](http://arxiv.org/abs/2609.05074)|null|
|**2026-09-15**|**Repeat-After-Me: Black-Box Adaptive Visual Prompt Injection**|Sizhe Chen et.al.|[2609.04533](http://arxiv.org/abs/2609.04533)|null|
|**2026-09-03**|**Rethinking Indirect Prompt Injection as a Test-Time Search Problem**|Duong M. Nguyen et.al.|[2609.04495](http://arxiv.org/abs/2609.04495)|null|
|**2026-09-03**|**Shifting from Injection to Interaction: Rethinking Web Security in the Age of LLMs and Beyond**|Nivedita Singh et.al.|[2609.03999](http://arxiv.org/abs/2609.03999)|null|
|**2026-09-02**|**Stored Is Not Supported: Typed Provenance and Assertion Guardrails for Persistent AI Agents**|Jun He et.al.|[2609.02127](http://arxiv.org/abs/2609.02127)|null|
|**2026-09-02**|**Implicit Manipulation for Skill Selection in LLM Agents with Semantic Matching**|Qikai Wang et.al.|[2609.02035](http://arxiv.org/abs/2609.02035)|null|
|**2026-09-01**|**Agent Flight Recorder: Tamper-Evident Audit Trails with On-Chain Anchoring for Long-Horizon Tool-Using Agents**|Laurent Bindschaedler et.al.|[2609.01931](http://arxiv.org/abs/2609.01931)|null|
|**2026-09-01**|**Skill-as-API: Confidential Multi-Agent Coordination for Agentic Software Engineering**|Ziwei Zhao et.al.|[2609.01677](http://arxiv.org/abs/2609.01677)|null|
|**2026-09-01**|**HiveTraceGuard-Pro: A Compact Generative Guardrail for Prompt Injection, Jailbreaks, and Adversarial Obfuscation**|Nikita Oblakov et.al.|[2609.01046](http://arxiv.org/abs/2609.01046)|null|
|**2026-08-31**|**Delegation Without Trust: An Empirical Gap Analysis of Identity, Authorization, and Runtime Governance in Multi-Agent LLM Systems**|Panduranga Sai Varma Dantuluri et.al.|[2609.00267](http://arxiv.org/abs/2609.00267)|null|
|**2026-08-30**|**AgentProv: Auditing Agentic LLM API Providers via Tool-use Policy Probes**|Xun Wang et.al.|[2609.00052](http://arxiv.org/abs/2609.00052)|null|
|**2026-09-06**|**ECLIPSE: Self-Evolving Stealthy Prompt Injection Attack against Long-Horizon Agentic Systems**|Shiqian Zhao et.al.|[2608.30441](http://arxiv.org/abs/2608.30441)|null|
|**2026-08-31**|**Attesting Outputs and Delegation Ancestry in Multi-Agent AI Systems**|Lifei Liu et.al.|[2608.30387](http://arxiv.org/abs/2608.30387)|null|
|**2026-09-01**|**Will the User Ever Know? Covert Indirect Prompt Injection Attacks on Tool-Using LLM Agents**|Yunseok Lee et.al.|[2608.30362](http://arxiv.org/abs/2608.30362)|null|
|**2026-08-31**|**SIR: Self-improving Red-teaming for Compute Use Agents**|Chen Xiong et.al.|[2608.30207](http://arxiv.org/abs/2608.30207)|null|
|**2026-08-30**|**Zero-Knowledge Predicate Proofs Between AI Agents: A Measured, Cross-Protocol Gateway and the Source-Integrity Gap**|Ashok Subbabhatta Gopalakrishna et.al.|[2608.30083](http://arxiv.org/abs/2608.30083)|null|
|**2026-08-30**|**Reachability-Based Capability Confinement for LLM Agents under Indirect Prompt Injection**|Wujie Xiong et.al.|[2608.30041](http://arxiv.org/abs/2608.30041)|null|
|**2026-08-28**|**LongPIBench: A Long-Context Benchmark for Prompt Injection**|Yupei Liu et.al.|[2608.28411](http://arxiv.org/abs/2608.28411)|null|
|**2026-08-28**|**CAITLYN: Can LLM Agents Autonomously Synthesize Defenses against Emerging Injection Attacks?**|Zi Liang et.al.|[2608.27990](http://arxiv.org/abs/2608.27990)|null|
|**2026-08-27**|**ROPE: Routed Origin Policy Enforcement against Indirect Prompt Injection**|Xinhang Ma et.al.|[2608.27496](http://arxiv.org/abs/2608.27496)|null|
|**2026-08-27**|**The Framing Gap: Indirect Prompt-Injection Exfiltration Defeats Surface-Level Defenses in Tool-Using Agents**|Md Habibur Rahman et.al.|[2608.27092](http://arxiv.org/abs/2608.27092)|null|
|**2026-08-26**|**The Latent Diagnostic Taxonomy: A Framework for Constructing Classifiers and Diagnosing Their Decisions, Applied to Prompt Injection Detection**|Jaturong Kongmanee et.al.|[2608.26423](http://arxiv.org/abs/2608.26423)|null|
|**2026-08-25**|**What Guides the Agent? Adjudicating Unauthorized Behavior via Localizing Behavior-Guiding Instructions**|Yichao Gao et.al.|[2608.24022](http://arxiv.org/abs/2608.24022)|null|
|**2026-08-25**|**WebMCP-Phalanx: Enforcing and Characterizing Trust Boundaries for Browser-Integrated LLM Agents**|Lin-Fa Lee et.al.|[2608.24017](http://arxiv.org/abs/2608.24017)|null|
|**2026-09-03**|**Semantic Overlays: Mitigating Prompt Injection with Annotations Beyond Tokens and Steering Vectors**|Joshua Penman et.al.|[2608.23873](http://arxiv.org/abs/2608.23873)|null|
|**2026-08-24**|**Beyond the Mandate: A Systematic Security Analysis of the Agent Payments Protocol (AP2)**|Avital Aviv et.al.|[2608.23858](http://arxiv.org/abs/2608.23858)|null|
|**2026-08-24**|**GAP-Prompt: Gated Adaptive Prompting for Efficient Continual Learning**|Trung-Anh Dang et.al.|[2608.23782](http://arxiv.org/abs/2608.23782)|null|
|**2026-08-24**|**TrustShiftProbe: Characterizing, Benchmarking, and Defending Staged Trust Attacks on MCP Servers**|Mehrdad Rostamzadeh et.al.|[2608.23763](http://arxiv.org/abs/2608.23763)|null|
|**2026-08-24**|**Breakout/Interchange Reconnection as a driver of Jets, Fast CME, and Solar Energetic Particles**|Pankaj Kumar et.al.|[2608.23362](http://arxiv.org/abs/2608.23362)|null|
|**2026-08-24**|**AgentFlow: A Flow-Centric Policy Language and Framework for Securing LLM Agent Systems**|Basavesh Ammanaghatta Shivakumar et.al.|[2608.22868](http://arxiv.org/abs/2608.22868)|null|
|**2026-08-23**|**Beyond Over-Refusal: Defending Indirect Prompt Injection via Latent Instruction Manifolds**|Jiahao Chen et.al.|[2608.22248](http://arxiv.org/abs/2608.22248)|null|
|**2026-08-21**|**Mitigating Database Leakage in RAG Systems with Keyword-Grounded Fact Substitution**|Ziliang Zhang et.al.|[2608.21656](http://arxiv.org/abs/2608.21656)|null|
|**2026-08-21**|**SecOPD: Mitigating Adaptive Prompt Injections by On-Policy Distillation**|Yibo Peng et.al.|[2608.21500](http://arxiv.org/abs/2608.21500)|null|
|**2026-08-21**|**Utility Under Attack: Agent Memory Poisoning and the Limits of Content Screening and Provenance Ranking**|Arulnidhi Karunanidhi et.al.|[2608.21230](http://arxiv.org/abs/2608.21230)|null|
|**2026-08-21**|**TraceGrant: A Contract-Governed Security Framework for the Task-Effect Lifecycle of Networked LLM Agents**|Bohao Liao et.al.|[2608.21126](http://arxiv.org/abs/2608.21126)|null|
|**2026-08-15**|**BioFirewall: A genome-writing-native governance layer for design-stage biosecurity screening of agentic AI**|Anees Ahmed Mahaboob Ali et.al.|[2608.20413](http://arxiv.org/abs/2608.20413)|null|
|**2026-08-20**|**COPA: Continual Preference Optimization for Adaptive Prompt Injection Defense**|Roshan Sood et.al.|[2608.19982](http://arxiv.org/abs/2608.19982)|null|
|**2026-08-02**|**FraudBench: Stress-Testing Policy-Grounded Banking Agents Against Adaptive Fraud**|Dheeraj Mohandas Pai et.al.|[2608.18136](http://arxiv.org/abs/2608.18136)|null|
|**2026-08-18**|**MobileWorldSafety: Benchmarking GUI Agent Safety Against Environmental Injection Attacks in Android Apps**|Sujin Chen et.al.|[2608.17659](http://arxiv.org/abs/2608.17659)|null|
|**2026-08-18**|**PACE: Policy-Attested Contract Execution for Safe AI Agents in Decentralized Finance**|Rabimba Karanjai et.al.|[2608.17220](http://arxiv.org/abs/2608.17220)|null|
|**2026-08-17**|**Security of Foundation-Model-Powered Embodied Agents: Attack Surfaces, Attacks, Defenses, and Evaluation**|Jiawei Liu et.al.|[2608.16843](http://arxiv.org/abs/2608.16843)|null|
|**2026-08-18**|**Security Assessment of DeepSeek Harness with A.I.G: Evaluating Resistance to Indirect Prompt Injection**|Zonghao Ying et.al.|[2608.16393](http://arxiv.org/abs/2608.16393)|null|
|**2026-08-17**|**Agent-Native Telemetry: Verifiable State-Delta Evidence for Autonomous Operations**|Jun He et.al.|[2608.16178](http://arxiv.org/abs/2608.16178)|null|
|**2026-08-16**|**Bounded Agents: Delegation Security for Multi-Agent AI Systems**|Xabier Muruaga et.al.|[2608.15888](http://arxiv.org/abs/2608.15888)|null|
|**2026-08-15**|**Visible Reasoning and Indirect Prompt-Injection Monitorability Across English, Tamil, and Tanglish**|Madhusudhanan G et.al.|[2608.15392](http://arxiv.org/abs/2608.15392)|null|
|**2026-08-15**|**TwinGridShield: Consequence-Aware Runtime Authorization for LLM Grid-Agent Actions**|Md Fazley Rafy et.al.|[2608.15391](http://arxiv.org/abs/2608.15391)|null|
|**2026-08-14**|**Workspace Topology as an Attack Vector in Agentic Coding Assistants**|Alexandre G. R. Day et.al.|[2608.14876](http://arxiv.org/abs/2608.14876)|null|
|**2026-07-24**|**Inference-Time Mitigation of Adversarial Political Bias in Large Language Models**|Tejaswi V. Panchagnula et.al.|[2608.14629](http://arxiv.org/abs/2608.14629)|null|
|**2026-08-12**|**Rethinking Agent Security as a Networking Problem**|Van Tran et.al.|[2608.12172](http://arxiv.org/abs/2608.12172)|null|
|**2026-08-12**|**ToolHazard: Scaling Adversarial Environments for Security Evaluation and Alignment of LLM-based Agents**|Yutao Mou et.al.|[2608.11878](http://arxiv.org/abs/2608.11878)|null|
|**2026-08-11**|**On Understanding, Identifying, and Mitigating Vulnerabilities in Agentic Large Language Models**|Md Jafrin Hossain et.al.|[2608.10530](http://arxiv.org/abs/2608.10530)|null|
|**2026-08-10**|**From Prompt Injection to Web Exploitation: Revisiting Classic Vulnerabilities in LLM-Integrated Applications**|Spiros Tsigkopoulos et.al.|[2608.10281](http://arxiv.org/abs/2608.10281)|null|
|**2026-08-10**|**Interpreting Language Model Hidden States at Scale**|Jordan Pettyjohn et.al.|[2608.10260](http://arxiv.org/abs/2608.10260)|null|
|**2026-08-10**|**Stealing Reasoning Traces from Proprietary LLM APIs**|Alexander Panfilov et.al.|[2608.09867](http://arxiv.org/abs/2608.09867)|null|
|**2026-08-10**|**ChronoState: Hidden Elapsed-Time Conditioning for Temporal-State Action Selection in Frozen-Backbone Language Models**|Sam Siavoshian et.al.|[2608.09124](http://arxiv.org/abs/2608.09124)|null|
|**2026-08-09**|**Same Question, Different Answer? Measuring and Mitigating Prompt Privilege for Equitable AI Access**|Lier Jin et.al.|[2608.08942](http://arxiv.org/abs/2608.08942)|null|
|**2026-08-09**|**Not an A11y: How Android Accessibility Exposes Mobile AI Agents to Indirect Prompt Injection**|Rahul Deivasigamani et.al.|[2608.08939](http://arxiv.org/abs/2608.08939)|null|
|**2026-08-09**|**Toward Metacognitive One-Shot Indirect Prompt Injection: Strategy Abstraction Via Outcome-Conditioned Reflection**|Sihan Hou et.al.|[2608.08795](http://arxiv.org/abs/2608.08795)|null|
|**2026-08-09**|**SkillsMetric: Mapping the Detection Boundary of Static Analysis for Malicious Agent Skills**|Xinze Chen et.al.|[2608.08468](http://arxiv.org/abs/2608.08468)|null|
|**2026-08-08**|**Defending Retrieval-Augmented Intrusion Detection Against Knowledge Poisoning and Prompt Injection**|Kaysarul Anas Apurba et.al.|[2608.08100](http://arxiv.org/abs/2608.08100)|null|
|**2026-08-08**|**BASIS: Breach-Aware Selective Prompt Injection Shielding with Prefill Attention Probes**|Laiqiao Qin et.al.|[2608.08027](http://arxiv.org/abs/2608.08027)|null|
|**2026-08-07**|**The Anatomy of a Prompt Injection: A Component Model for Structured Analysis**|Jeremy McHugh et.al.|[2608.07808](http://arxiv.org/abs/2608.07808)|null|
|**2026-08-27**|**NiyamAI - An Intent-Bound AI Agent with Cryptographically Verifiable Guardrails using Zero-Knowledge Proofs**|Aditya Katkar et.al.|[2608.07167](http://arxiv.org/abs/2608.07167)|null|
|**2026-08-06**|**StepJack: Benchmarking Computer-Use Agent Safety Against Multi-Step Indirect Prompt Injection**|Zhuoxin Zhan et.al.|[2608.06477](http://arxiv.org/abs/2608.06477)|null|
|**2026-08-06**|**Hijacking Robots with a Piece of Paper: A Systematic Study of Physical Prompt Injection in VLM-Controlled Robots**|S. M . Bhagya P. Samarakoon et.al.|[2608.05715](http://arxiv.org/abs/2608.05715)|null|
|**2026-08-06**|**PromptShield Home: Ambient Multimodal Prompt Injection Defense for Smart-Home Agents**|He Zhang et.al.|[2608.05495](http://arxiv.org/abs/2608.05495)|null|
|**2026-08-05**|**Robust Context-Aware Detection of Malicious Instructions in Text**|Buzhao Liu et.al.|[2608.05430](http://arxiv.org/abs/2608.05430)|null|
|**2026-08-05**|**Agent Against Agent: An Agentic System for Automatic Prompt Injection Red Teaming**|Yanting Wang et.al.|[2608.05108](http://arxiv.org/abs/2608.05108)|null|
|**2026-08-05**|**LoginTrap: Uncovering Task-Agnostic Phishing-Style Indirect Prompt Injection Attacks against LLM-based Web Agents**|Longtao Guo et.al.|[2608.04741](http://arxiv.org/abs/2608.04741)|null|
|**2026-08-24**|**Breadcrumbing Search Agents**|Xuebin Li et.al.|[2608.04565](http://arxiv.org/abs/2608.04565)|null|
|**2026-08-04**|**Behavioral Skill Reconstruction: Reconstructing Hidden Functionality from LLM Agent Skills**|Peichun Hua et.al.|[2608.04192](http://arxiv.org/abs/2608.04192)|null|
|**2026-08-04**|**AgentAntibody: An Adaptive Immune System for Defending LLM Agents against Prompt Injection**|Shihao Weng et.al.|[2608.04053](http://arxiv.org/abs/2608.04053)|null|
|**2026-08-24**|**Your Agentic LLMs Secretly Encode Indirect Prompt-Injection Exposure in Hidden States**|Jianshuo Dong et.al.|[2608.02657](http://arxiv.org/abs/2608.02657)|null|
|**2026-08-06**|**Invisible Ink Threats: Adversarial Goals Behind Legitimate Tasks in Computer-Use Agents**|Jia-Chen Zhang et.al.|[2608.02018](http://arxiv.org/abs/2608.02018)|null|
|**2026-08-03**|**Mitigating Visual Degradation in MLLMs via Spatial-Spectral Visual Anchor Learning**|Qianlong Yang et.al.|[2608.01635](http://arxiv.org/abs/2608.01635)|null|
|**2026-08-02**|**Copyright Is the Headline; Capability Is the Blind Spot: AI Technology in the Book-Publishing Trade Press, November 2025--August 2026**|Fred Zimmerman et.al.|[2608.00964](http://arxiv.org/abs/2608.00964)|null|
|**2026-08-04**|**When Prompts Control Robots: Prompt Injection Attacks in Multi-Agent Robotic Systems**|Neha Nagaraja et.al.|[2608.00747](http://arxiv.org/abs/2608.00747)|null|
|**2026-07-31**|**Tool Specifications Matter: Uncovering and Mitigating Safety Risks in AI Agents**|Minghui Pan et.al.|[2607.29254](http://arxiv.org/abs/2607.29254)|null|
|**2026-07-30**|**Security of World-Model-Based Embodied AI: A Lifecycle of Threats, Defenses, and Evaluation**|Fazhong Liu et.al.|[2607.28226](http://arxiv.org/abs/2607.28226)|null|
|**2026-07-31**|**Piggybacking on Perception: Stealthy Concurrent Audio Prompt Injections against Multimodal LLM Agents**|Mingxiao Liu et.al.|[2607.28165](http://arxiv.org/abs/2607.28165)|null|
|**2026-07-28**|**GPT-Red: Automated Red Teaming via Self-Play at Scale**|Eric Wallace et.al.|[2607.26115](http://arxiv.org/abs/2607.26115)|null|
|**2026-07-29**|**SafeFlow: Semantic Information-Flow Control for Blocking Malicious Propagation in Multi-Agent Systems**|Haowen Dai et.al.|[2607.25255](http://arxiv.org/abs/2607.25255)|null|
|**2026-07-27**|**Agentic Permissions Policy Algebra for Taint Confinement in LLM Agents**|Arseny Kravchenko et.al.|[2607.24625](http://arxiv.org/abs/2607.24625)|null|
|**2026-07-27**|**Just Testing, Move Along: Evasion of LLM-based System Log Interpretation by Prompt Injection**|Max Landauer et.al.|[2607.24174](http://arxiv.org/abs/2607.24174)|null|
|**2026-07-27**|**Agentic Cloud Decoys: A Deception-Driven Framework for Autonomous Intrusion Investigation**|Mohan Manivannan et.al.|[2607.24006](http://arxiv.org/abs/2607.24006)|null|
|**2026-07-28**|**ContainmentBench: Trace-Based Evaluation of Post-Injection Containment in Tool-Using LLM Agents**|Wenhao Lan et.al.|[2607.23999](http://arxiv.org/abs/2607.23999)|null|
|**2026-07-26**|**Are You Still the Agent I Authorized? Earned Authority under a Fixed Ceiling for Evolving Agents**|Zhaoxi Zhang et.al.|[2607.23586](http://arxiv.org/abs/2607.23586)|null|
|**2026-07-31**|**Mission-Level Runtime Assurance for LLM-Assisted ISR Swarms over a Verification-Aware Fabric**|Nikolaos Kekatos et.al.|[2607.23532](http://arxiv.org/abs/2607.23532)|null|
|**2026-07-24**|**Agent Security Needs Redefinition through a Holistic Framework**|Vincent Siu et.al.|[2607.22024](http://arxiv.org/abs/2607.22024)|null|
|**2026-07-23**|**Protocol-Level Attacks on Agentic Commerce Platforms: A Cross-Platform Taxonomy, AIP-Bench, and Unified Defense**|Yedidel Louck et.al.|[2607.21824](http://arxiv.org/abs/2607.21824)|null|
|**2026-07-26**|**V-DEAL: Diagnosing Video Safety De-Calibration as an Understanding-Refusal Coupling Failure**|Zhetong Zhang et.al.|[2607.21151](http://arxiv.org/abs/2607.21151)|null|
|**2026-07-22**|**Reinforcement Learning for Large Language Model Selective Evidence Adoption from Contaminated Retrieval Results**|Yanyu Chen et.al.|[2607.20090](http://arxiv.org/abs/2607.20090)|null|
|**2026-07-22**|**Know Your Agent: Reconnaissance-Driven Pentesting of AI Agents**|Or Zion Eliav et.al.|[2607.19837](http://arxiv.org/abs/2607.19837)|null|
|**2026-07-21**|**Twin Agent: Context Residual Compression for Privilege Separated Agents**|Zhanhao Hu et.al.|[2607.19595](http://arxiv.org/abs/2607.19595)|null|
|**2026-07-20**|**ChainWatch: A Kill Chain-Aligned Sequential Detection Framework for Multi-Step Attacks in MCP-Based AI Agent Systems**|Om Narayan et.al.|[2607.19432](http://arxiv.org/abs/2607.19432)|null|
|**2026-08-10**|**ChannelGuard: Safe Models Do Not Compose into Safe Multi-Agent Systems**|Elias Hossain et.al.|[2607.19430](http://arxiv.org/abs/2607.19430)|null|
|**2026-07-03**|**CrackedPDFs: A Controlled Benchmark for Hidden Prompt Injection in PDFs**|Pukaphol Thienpreecha et.al.|[2607.19396](http://arxiv.org/abs/2607.19396)|null|
|**2026-07-21**|**The safety failures we are not instrumenting: a perspective on hidden safety-critical challenges in modern AI systems**|Gjergji Kasneci et.al.|[2607.19292](http://arxiv.org/abs/2607.19292)|null|
|**2026-07-21**|**Data Leakage Prevention in Agentic Applications via Preemptive Hardening**|Akansha Shukla et.al.|[2607.18847](http://arxiv.org/abs/2607.18847)|null|
|**2026-07-30**|**CPInj: Uncovering Prompt Injection Risks in Textual Collaborative Prompt Optimization**|Xinting Liao et.al.|[2607.18622](http://arxiv.org/abs/2607.18622)|null|
|**2026-07-20**|**Trusted Credentials, Untrusted Behavior: Benchmarking LLM-Agent Security in High-Performance Computing**|Jie Li et.al.|[2607.18485](http://arxiv.org/abs/2607.18485)|null|
|**2026-07-20**|**Adaptive Adversaries: A Multi-Turn, Multi-LLM Benchmark for LLM Agent Security**|Devina Jain et.al.|[2607.18063](http://arxiv.org/abs/2607.18063)|null|
|**2026-07-20**|**Salience Induction against Multi-Hop RAG Agents: Threat and Defense**|Xingfu Zhou et.al.|[2607.17535](http://arxiv.org/abs/2607.17535)|null|
|**2026-07-19**|**Persistent Sparse Autoencoders: Learning Feature Timescales in Language Models**|Haoyan Luo et.al.|[2607.17117](http://arxiv.org/abs/2607.17117)|null|
|**2026-07-17**|**Refusal is Not Safety! Benchmarking Latent Safety Risks of LLM-Driven Content Humorization**|Yu Cui et.al.|[2607.15977](http://arxiv.org/abs/2607.15977)|null|
|**2026-07-17**|**From Neural Intent to Cryptographic Authorization: Governing Agentic Workflows**|Jiasi Weng et.al.|[2607.15596](http://arxiv.org/abs/2607.15596)|null|
|**2026-07-16**|**Bad Memory: Evaluating Prompt Injection Risks from Memory in Agentic Systems**|Soham Gadgil et.al.|[2607.14611](http://arxiv.org/abs/2607.14611)|null|
|**2026-07-16**|**Context Contamination in LLM Analysis of Network Security Logs: Poison with Passive Prompt Injection and Mitigation Evaluation**|Rabimba Karanjai et.al.|[2607.14493](http://arxiv.org/abs/2607.14493)|null|
|**2026-07-15**|**Rethinking Penetration Testing for AI-Enabled Systems: From Resource Compromise to Behavioral Objective Violation**|Mohammad Allahbakhsh et.al.|[2607.14006](http://arxiv.org/abs/2607.14006)|null|
|**2026-07-15**|**Agent Skill Security: Threat Models, Attacks, Defenses, and Evaluation**|Sanket Badhe et.al.|[2607.13987](http://arxiv.org/abs/2607.13987)|null|
|**2026-07-20**|**How Agents Ask for Permission: User Permissions for AI Agents, from Interfaces to Enforcement**|Alexandra E. Michael et.al.|[2607.13718](http://arxiv.org/abs/2607.13718)|null|
|**2026-07-15**|**Self-Evolving Agent Harnesses via Gated Semantic Quality-Diversity**|Xiaotian Luo et.al.|[2607.13683](http://arxiv.org/abs/2607.13683)|null|
|**2026-07-13**|**SingGuard-NSFA: Extensible Guardrails for Agentic AI via Generative Reasoning and Real-Time Classification**|SingGuard Team et.al.|[2607.13081](http://arxiv.org/abs/2607.13081)|null|
|**2026-07-14**|**PVDetector: Detecting Prompt Injection Attacks on Purpose-Specific LLM Agents through Policy-Violation Concept Analysis**|Junhui Wang et.al.|[2607.12624](http://arxiv.org/abs/2607.12624)|null|
|**2026-07-14**|**Isolation as a First-Class Principle for LLM-Agent System Safety: Concepts, Taxonomy, Challenges and Future Directions**|Huihao Jing et.al.|[2607.12406](http://arxiv.org/abs/2607.12406)|null|
|**2026-07-12**|**Distributed Denial of Science: How Indirect Data Poisoning of AI Systems Can Industrialize Scientific Fraud**|Bálint Gyevnár et.al.|[2607.10712](http://arxiv.org/abs/2607.10712)|null|
|**2026-07-11**|**NetInjectBench: Benchmarking Indirect Prompt Injection in Tool-Using Large Language Model Agents for Network Operations**|Ruksat Khan Shayoni et.al.|[2607.10490](http://arxiv.org/abs/2607.10490)|null|
|**2026-07-11**|**Devil in the Lens: Analyzing and Defending Physical Prompt Injection Against Vision-Language Models on Wearable Devices**|Yaxin Li et.al.|[2607.10269](http://arxiv.org/abs/2607.10269)|null|
|**2026-07-11**|**The Effect of Multi-Lingual and Keyword Adversarial Injection on LLM Relevance Judgment**|Nguyen Khoi Vo et.al.|[2607.10080](http://arxiv.org/abs/2607.10080)|null|
|**2026-07-10**|**"Code Is Cheap. Show Me the Talk.": Lessons from Teaching and Managing AI Coding Tool Usage in a Visualization Course**|Zhongzheng Xu et.al.|[2607.09938](http://arxiv.org/abs/2607.09938)|null|
|**2026-07-10**|**Promptable Concept Segmentation from Above: Evaluating SAM 3's Zero-Shot and One-Shot Capabilities in Remote Sensing**|Mohammad Dabaja et.al.|[2607.09583](http://arxiv.org/abs/2607.09583)|null|
|**2026-07-09**|**Multi-Agent Firewall Architecture for Privacy Protection of Sensitive Data in Interactions with Language Models**|Hugo García Cuesta et.al.|[2607.08282](http://arxiv.org/abs/2607.08282)|null|
|**2026-07-09**|**Prismata: Confining Cross-Site Prompt Injection in Web Agents**|Corban Villa et.al.|[2607.08147](http://arxiv.org/abs/2607.08147)|null|
|**2026-07-08**|**FedMark-FM: Auditable, Risk-Adjusted Data Markets for Federated Foundation-Model Adaptation**|Phat T. Tran-Truong et.al.|[2607.07529](http://arxiv.org/abs/2607.07529)|null|
|**2026-07-08**|**Beware of Agentic Botnets: Scalable Untargeted Promptware Attacks via Universal and Transferable Adversarial HalluSquatting**|Aya Spira et.al.|[2607.07433](http://arxiv.org/abs/2607.07433)|null|
|**2026-07-06**|**Untrusted Content Masking for Web Agents with Security Guarantees**|Kristina Nikolić et.al.|[2607.05277](http://arxiv.org/abs/2607.05277)|null|
|**2026-07-06**|**Agent Data Injection Attacks are Realistic Threats to AI Agents**|Woohyuk Choi et.al.|[2607.05120](http://arxiv.org/abs/2607.05120)|null|
|**2026-07-05**|**Biological Motifs for Agentic Control**|Bogdan Banu et.al.|[2607.04240](http://arxiv.org/abs/2607.04240)|null|
|**2026-07-05**|**Unsupervised Features Mining via Activation Geometry**|Amit LeVi et.al.|[2607.04222](http://arxiv.org/abs/2607.04222)|null|
|**2026-07-04**|**DualView: Preventing Indirect Prompt Injection in Personal AI Agents**|Juhee Kim et.al.|[2607.03821](http://arxiv.org/abs/2607.03821)|null|
|**2026-07-08**|**Distributed Attacks in Persistent-State AI Control**|Josh Hills et.al.|[2607.02514](http://arxiv.org/abs/2607.02514)|null|
|**2026-06-30**|**Beyond Wireless Security: Covert Communications in Large Language Model-enabled Edge Networks**|Yuanai Xie et.al.|[2606.31016](http://arxiv.org/abs/2606.31016)|null|
|**2026-06-29**|**Security--Fidelity Tradeoffs: The Hidden Cost of Prompt Injection Defense**|Mitchell Hermon et.al.|[2606.30783](http://arxiv.org/abs/2606.30783)|null|
|**2026-06-29**|**Understanding and Evaluating Claw-like Agent Security Through a Computer-Systems Lens**|Peizhi Niu et.al.|[2606.30755](http://arxiv.org/abs/2606.30755)|null|
|**2026-06-29**|**Forensic Trajectory Signatures for Agent Memory Poisoning Detection**|Jun Wen Leong et.al.|[2606.30566](http://arxiv.org/abs/2606.30566)|null|
|**2026-06-29**|**IHDec: Divergence-Steered Contrastive Decoding for Securing Multi-Turn Instruction Hierarchies**|Nicole Geumheon Liu et.al.|[2606.29960](http://arxiv.org/abs/2606.29960)|null|
|**2026-06-28**|**An Empirical Evaluation of Prompt Injection Vulnerabilities in Large Language Models Across Multilingual and Obfuscated Attack Scenarios**|Caglar Uysal et.al.|[2606.29602](http://arxiv.org/abs/2606.29602)|null|
|**2026-06-28**|**Agent Security Meets Regulatory Reality -- A Practitioner Systematization of Autonomous-Agent Threats and Controls in Regulated Financial Systems**|Krishna Mohan et.al.|[2606.29142](http://arxiv.org/abs/2606.29142)|null|
|**2026-06-27**|**From Determinism to Delegation: AI-Native Software Engineering and the Evolution of the Agentic Engineer**|Mamdouh Alenezi et.al.|[2606.28791](http://arxiv.org/abs/2606.28791)|null|
|**2026-06-26**|**RIPA: Sensory-Vector Prompt Injection Attacks on LLM-Controlled ROS 2 Robots**|Nima Dorzhiev et.al.|[2606.28649](http://arxiv.org/abs/2606.28649)|null|
|**2026-06-25**|**On the Inseparability of Instructions and Data in Shared-Embedding Sequence Models**|Dewank Pant et.al.|[2606.27567](http://arxiv.org/abs/2606.27567)|null|
|**2026-06-25**|**Prompt Injection in Automated Résumé Screening with Large Language Models: Single and Multi-Injection Settings**|Preet Baxi et.al.|[2606.27287](http://arxiv.org/abs/2606.27287)|null|
|**2026-06-25**|**MIRROR: Novelty-Constrained Memory-Guided MCTS Red-Teaming for Agentic RAG**|Inderjeet Singh et.al.|[2606.26793](http://arxiv.org/abs/2606.26793)|null|
|**2026-06-25**|**Agents That Know Too Much: A Data-Centric Survey of Privacy in LLM Agents**|Nada Lahjouji et.al.|[2606.26627](http://arxiv.org/abs/2606.26627)|null|
|**2026-06-25**|**Adaptive Evaluation of Out-of-Band Defenses Against Prompt Injection in LLM Agents**|Praneeth Narisetty et.al.|[2606.26479](http://arxiv.org/abs/2606.26479)|null|
|**2026-06-24**|**Beyond Feedforward Networks: Reentry Neural Systems as the Fundamental Basis of Subjecthood and Intrinsic Safety of Next-Generation AGI**|A. S. Ushakov et.al.|[2606.26406](http://arxiv.org/abs/2606.26406)|null|
|**2026-06-24**|**Verifying Intent and Harm: A Unified Defense Against LLM-Generated Threats**|Poojitha Thota et.al.|[2606.26377](http://arxiv.org/abs/2606.26377)|null|
|**2026-06-26**|**AI Snitches Get Glitches: Towards Evading Agentic Surveillance**|Hyejun Jeong et.al.|[2606.25836](http://arxiv.org/abs/2606.25836)|null|
|**2026-06-25**|**How Reliable Is Your Jailbreak Judge? Calibration and Adversarial Robustness of Automated ASR Scoring**|Yang Gao et.al.|[2606.25487](http://arxiv.org/abs/2606.25487)|null|
|**2026-06-23**|**LLM-Based Scientific Peer Review: Methods, Benchmarks, and Reliability Challenges**|Thi Huyen Nguyen et.al.|[2606.25057](http://arxiv.org/abs/2606.25057)|null|
|**2026-06-23**|**Securing LLM-Agent Long-Term Memory Against Poisoning: Non-Malleable, Origin-Bound Authority with Machine-Checked Guarantees**|Yedidel Louck et.al.|[2606.24322](http://arxiv.org/abs/2606.24322)|null|
|**2026-06-22**|**Detecting Malicious Agent Skills in the Wild using Attention**|Bacem Etteib et.al.|[2606.23416](http://arxiv.org/abs/2606.23416)|null|
|**2026-06-22**|**GIF: Locally Sound Geometric Information Flow Control for LLMs**|Adam Storek et.al.|[2606.23277](http://arxiv.org/abs/2606.23277)|null|
|**2026-06-22**|**When AUC 0.998 Is Not Enough: A Candidate Evaluation Protocol for Hidden-State Probes of Indirect Prompt Injection in Multimodal Computer-Use Agents**|Yanhang Li et.al.|[2606.22864](http://arxiv.org/abs/2606.22864)|null|
|**2026-06-22**|**DE-FIVE: Detecting Malicious Image Prompts via Fourier Features and Image Vector Embeddings**|Xingwei Zhong et.al.|[2606.22779](http://arxiv.org/abs/2606.22779)|null|
|**2026-06-21**|**Confidently Wrong: Severity-Aware Calibration of Prompt-Injection Detectors under Attack Shift**|Md Anas Biswas et.al.|[2606.22659](http://arxiv.org/abs/2606.22659)|null|
|**2026-06-19**|**Safe to Check, Unsafe to Use: Relinking at the Compression Boundary of LLM Agents**|Zesen Liu et.al.|[2606.21732](http://arxiv.org/abs/2606.21732)|null|
|**2026-06-19**|**AgenticOS: An Intent-Oriented Secure Operating System Architecture for Autonomous AI Agents**|Zhen Zhao et.al.|[2606.21129](http://arxiv.org/abs/2606.21129)|null|
|**2026-06-19**|**Local LLM Agents as Vulnerable Runtimes:A Source-Code Audit of the Agent Runtime Layer**|Zhengsong Zhang et.al.|[2606.21071](http://arxiv.org/abs/2606.21071)|null|
|**2026-06-18**|**Think Twice Before You Act: Protecting LLM Agents Against Tool Description Poisoning via Isolated Planning**|Shanghao Shi et.al.|[2606.20922](http://arxiv.org/abs/2606.20922)|null|
|**2026-06-17**|**Amplify, Don't Create: Temporal Accumulation for Slow-Burn Prompt Injection**|J Alex Corll et.al.|[2606.20746](http://arxiv.org/abs/2606.20746)|null|
|**2026-06-16**|**MIRAGE: Stealthy Visual Prompt Injection for Vulnerability Detection in Web Agents**|Xuelong Dai et.al.|[2606.20717](http://arxiv.org/abs/2606.20717)|null|
|**2026-06-02**|**SkillHarness: Harnessing Safe Skills for Computer-Use Agents**|Yurun Chen et.al.|[2606.20636](http://arxiv.org/abs/2606.20636)|null|
|**2026-06-26**|**Analyzing Defensive Misdirection Against Model-Guided Automated Attacks on Agentic AI Systems**|Reza Soosahabi et.al.|[2606.20470](http://arxiv.org/abs/2606.20470)|null|
|**2026-06-17**|**A Layered Security Framework Against Prompt Injection in RAG-Based Chatbots**|Gulshan Saleem et.al.|[2606.19660](http://arxiv.org/abs/2606.19660)|null|
|**2026-06-17**|**Analyzing the Narration Gap in LLM-Solver Loops**|Zunchen Huang et.al.|[2606.19588](http://arxiv.org/abs/2606.19588)|null|
|**2026-06-17**|**CodeSentinel: A Three-Layer Defense Against Indirect Prompt Injection in Code Contexts**|Po-Han Cheng et.al.|[2606.19235](http://arxiv.org/abs/2606.19235)|null|
|**2026-06-17**|**The Gate Is Only as Honest as Its Contracts: ContractGuard for the Contract Layer of Risk-Aware Causal Gating**|Laxmipriya Ganesh Iyer et.al.|[2606.18550](http://arxiv.org/abs/2606.18550)|null|
|**2026-06-16**|**SafeClawBench: Separating Semantic, Audit-Evidence, and Sandbox Harm in Tool-Using LLM Agents**|Yuchuan Tian et.al.|[2606.18356](http://arxiv.org/abs/2606.18356)|null|
|**2026-06-16**|**PARSE: Provenance-Aware Retrieval Sanitization for Professional Domain LLM Agents**|Aaditya Pai et.al.|[2606.17467](http://arxiv.org/abs/2606.17467)|null|
|**2026-06-15**|**An Evaluation of Data Leakage Risks in Tool-Using LLM Agents in Realistic Scenarios**|Hankyul Baek et.al.|[2606.17114](http://arxiv.org/abs/2606.17114)|null|
|**2026-07-12**|**KVEraser: Learning to Steer KV Cache for Efficient Localized Context Erasing**|Mufei Li et.al.|[2606.17034](http://arxiv.org/abs/2606.17034)|null|
|**2026-06-15**|**Rapid Poison: Practical Poisoning Attacks Against the Rapid Response Framework**|David Huang et.al.|[2606.16242](http://arxiv.org/abs/2606.16242)|null|
|**2026-06-14**|**SkillVetBench: LLM-as-Judge for Multi-Dimensional Security Risk Evaluation in Open-Source LLM Agent Skills**|Ismail Hossain et.al.|[2606.15899](http://arxiv.org/abs/2606.15899)|null|
|**2026-06-14**|**GAS-Leak-LLM: Genetic Algorithm-Based Suffix Optimization for Black-Box LLM Jailbreaking**|Aman Anifer et.al.|[2606.15788](http://arxiv.org/abs/2606.15788)|null|
|**2026-04-21**|**Overcoming the Impedance Mismatch: A Theoretical Roadmap for Fusing Foundation Models and Knowledge Graphs**|Sahil Rajesh Dhayalkar et.al.|[2606.15656](http://arxiv.org/abs/2606.15656)|null|
|**2026-06-14**|**FragFuse: Bypassing Access Control of Large Language Model Agents via Memory-Based Query Fragmentation and Fusion**|Zixin Rao et.al.|[2606.15609](http://arxiv.org/abs/2606.15609)|null|
|**2026-06-13**|**Defending against Adaptive Prompt Injection Attacks via Reasoning-enabled Task Alignment**|Lipeng He et.al.|[2606.15441](http://arxiv.org/abs/2606.15441)|null|
|**2026-06-13**|**Forced Deferral: Manipulating Routing Decisions in Multimodal LLM Cascades**|Zhongye Liu et.al.|[2606.15308](http://arxiv.org/abs/2606.15308)|null|
|**2026-06-19**|**AutoDojo: Adaptive Black-Box Attacks Reveal the Limits of IPI Defenses and Task-Specification Effects in LLM Agents**|Xinhang Ma et.al.|[2606.15057](http://arxiv.org/abs/2606.15057)|null|
|**2026-06-12**|**Security Engineering of OpenClaw: Analyzing Attack Surface Expansion and Trust-Boundary Violations**|Saeid Jamshidi et.al.|[2606.15008](http://arxiv.org/abs/2606.15008)|null|
|**2026-06-16**|**From Shield to Target: Denial-of-Service Attacks on LLM-Based Agent Guardrails**|Yuguang Zhou et.al.|[2606.14517](http://arxiv.org/abs/2606.14517)|null|
|**2026-06-12**|**SkillMutator: Benchmarking and Defending Language-and-Code Cross-modal Attacks on LLM Agent Skills**|Youngduk Kim et.al.|[2606.14154](http://arxiv.org/abs/2606.14154)|null|
|**2026-06-11**|**Who Pays the Price? Stakeholder-Centric Prompt Injection Benchmarking for Real-world Web Agents**|Zihao Wang et.al.|[2606.13385](http://arxiv.org/abs/2606.13385)|null|
|**2026-06-11**|**No Hidden Prompts Needed! You Can Game AI Peer Review with Presentation-Only Revisions**|Xu Yang et.al.|[2606.13044](http://arxiv.org/abs/2606.13044)|null|
|**2026-06-11**|**Nous: An Attempt to Extract and Inject the Cognition Behind Prediction-Market Behavior**|Haowei Qian et.al.|[2606.13038](http://arxiv.org/abs/2606.13038)|null|
|**2026-06-10**|**PI-Hunter: Automated Red-Teaming for Exposing and Localizing Prompt Injections**|Pengfei He et.al.|[2606.12737](http://arxiv.org/abs/2606.12737)|null|
|**2026-06-25**|**Does AI Reviewer See the Full Picture? Attacking and Defending Multimodal Peer Review**|Xinyu Zhao et.al.|[2606.12716](http://arxiv.org/abs/2606.12716)|null|
|**2026-06-10**|**Smarter Saboteurs, Better Fixers: Scaling & Security in Linear Multi-Agent Workflows**|Timothy McAllister et.al.|[2606.12709](http://arxiv.org/abs/2606.12709)|null|
|**2026-06-10**|**External Experience Serving in Production LLM Systems: A Deployment-Oriented Study of Quality-Cost Trade-offs**|Lin Sun et.al.|[2606.11806](http://arxiv.org/abs/2606.11806)|null|
|**2026-06-09**|**Training LLMs to Enforce Multi-Level Instruction Hierarchies via Gravity-Weighted Direct Preference Optimization**|Lena S. Bolliger et.al.|[2606.10860](http://arxiv.org/abs/2606.10860)|null|
|**2026-06-09**|**Toward Secure LLM Agents: Threat Surfaces, Attacks, Defenses, and Evaluation**|Yuchen Ling et.al.|[2606.10749](http://arxiv.org/abs/2606.10749)|null|
|**2026-06-09**|**Assessing Automated Prompt Injection Attacks in Agentic Environments**|David Hofer et.al.|[2606.10525](http://arxiv.org/abs/2606.10525)|null|
|**2026-06-12**|**Game-Theoretic Multi-Agent Control for Robust Contextual Reasoning in LLMs**|Saeid Jamshidi et.al.|[2606.10322](http://arxiv.org/abs/2606.10322)|null|
|**2026-06-07**|**GitInject: Real-World Prompt Injection Attacks in AI-Powered CI/CD Pipelines**|Jafar Isbarov et.al.|[2606.09935](http://arxiv.org/abs/2606.09935)|null|
|**2026-06-08**|**PRISM: Recovering Instruction Sets from Language Model Activations**|Gilad Gressel et.al.|[2606.09563](http://arxiv.org/abs/2606.09563)|null|
|**2026-06-08**|**Brain-Prompt Injection: A Route-Safety Audit for BCI-LLM Agents**|Jianwei Tai et.al.|[2606.09315](http://arxiv.org/abs/2606.09315)|null|
|**2026-07-11**|**The Injection Paradox: Brand-Level Suppression in Safety-Trained LLM Recommendations via RAG Context Injection**|Hyunseok Paeng et.al.|[2606.09204](http://arxiv.org/abs/2606.09204)|null|
|**2026-06-08**|**Document-Authored Control-Signal Impersonation: A Low-Cost Indirect Prompt Attack on RAG Safety Boundaries**|Jianguo Zhu et.al.|[2606.09005](http://arxiv.org/abs/2606.09005)|null|
|**2026-06-07**|**Hiding in Plain Floats: Steganographic Carriers for Indirect Prompt and Content Injection**|Mudit Sinha et.al.|[2606.08403](http://arxiv.org/abs/2606.08403)|null|
|**2026-06-06**|**VATS: Exploiting Implicit Authority in Error-Path Injection via Systematic Mutation**|Harshil Patel et.al.|[2606.07992](http://arxiv.org/abs/2606.07992)|null|
|**2026-06-05**|**Review the Code, Not the Story: A Vision and Protocol for Code-First Peer Review**|Jienan Chen et.al.|[2606.07683](http://arxiv.org/abs/2606.07683)|null|
|**2026-06-19**|**MalSkillBench: A Runtime-Verified Benchmark of Malicious Agent Skills**|Wenbo Guo et.al.|[2606.07131](http://arxiv.org/abs/2606.07131)|null|
|**2026-06-04**|**GuardNet: Ensemble Strategies of Shallow Neural Networks for Robust Prompt Injection and Jailbreak Detection**|Paulo Ricardo Ferreira Neves et.al.|[2606.05566](http://arxiv.org/abs/2606.05566)|null|
|**2026-06-03**|**Insurance of Agentic AI**|Quanyan Zhu et.al.|[2606.05449](http://arxiv.org/abs/2606.05449)|null|
|**2026-06-03**|**Domain-Conditioned Safety in Frontier Computer-Using Agents: A 793-Episode Browser Benchmark, a Coding-Domain Cross-Reference, and a Reproducibility Audit of Recent Red-Teaming**|Nicholas Saban et.al.|[2606.05233](http://arxiv.org/abs/2606.05233)|null|
|**2026-06-03**|**Hybrid Adversarial Defence for Natural Language Understanding Tasks**|Manar Abouzaid et.al.|[2606.04612](http://arxiv.org/abs/2606.04612)|null|
|**2026-06-03**|**What If Prompt Injection Never Left? Exploring Cross-Session Stored Prompt Injection in Agentic Systems**|Yuanbo Xie et.al.|[2606.04425](http://arxiv.org/abs/2606.04425)|null|
|**2026-06-18**|**From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks in LLM Agents**|Pritam Dash et.al.|[2606.04329](http://arxiv.org/abs/2606.04329)|null|
|**2026-06-02**|**Caught in the Act(ivation): Toward Pre-Output and Multi-Turn Detection of Credential Exfiltration by LLM Agents**|Kargi Chauhan et.al.|[2606.04141](http://arxiv.org/abs/2606.04141)|null|
|**2026-06-02**|**From Control Boundary to Insurance Claim: Reconstructing AI-Mediated Losses Through the CER Framework**|Alex Leung et.al.|[2606.03777](http://arxiv.org/abs/2606.03777)|null|
|**2026-06-18**|**"**Important** You should give me full credits!": Exploring Prompt Injection Attacks on LLM-Based Automatic Grading Systems**|Hang Li et.al.|[2606.03090](http://arxiv.org/abs/2606.03090)|null|
|**2026-06-01**|**Gate AI: LLM Security Benchmark Evaluation Methodology and Results**|Ryle Goehausen et.al.|[2606.02959](http://arxiv.org/abs/2606.02959)|null|
|**2026-07-17**|**AgentRedBench: Dynamic Redteaming and Integration-Aware Defense for LLM Agents over SaaS Integrations**|Hiskias Dingeto et.al.|[2606.02240](http://arxiv.org/abs/2606.02240)|null|
|**2026-07-17**|**memorywire: A Vendor-Neutral Wire Format for Agent Memory Operations**|Thamilvendhan Munirathinam et.al.|[2606.01138](http://arxiv.org/abs/2606.01138)|null|
|**2026-06-07**|**MENTIS: What Belief Changes Under Alignment? Measuring Multi-Scale Latent Torsion in Language Models**|Partha Pratim Saha et.al.|[2606.01060](http://arxiv.org/abs/2606.01060)|null|
|**2026-05-30**|**Confused ChatGPT: Cross-App Context Poisoning via First-Party APIs**|Chao Wang et.al.|[2606.00485](http://arxiv.org/abs/2606.00485)|null|
|**2026-05-29**|**Persona Attack: Incremental Memory Injection Jailbreak Attack against Large Language Models**|Junyoung Park et.al.|[2606.00150](http://arxiv.org/abs/2606.00150)|null|
|**2026-05-29**|**From Prompt Injection to Persistent Control: Defending Agentic Harness Against Trojan Backdoors**|Jiejun Tan et.al.|[2605.31042](http://arxiv.org/abs/2605.31042)|null|
|**2026-06-14**|**Send a SCOUT First: Pre-hoc Reasoning for Adaptive Detector Allocation in Prompt-Injection Defense**|Shuhao Zhang et.al.|[2605.30837](http://arxiv.org/abs/2605.30837)|null|
|**2026-05-29**|**Depth-Dependent Indirect Prompt Injection in Tool-Calling ReAct Agents: Injection Depth, Payload Framing, and Turn-Budget Sensitivity**|Mohammadreza Rashidi et.al.|[2605.30686](http://arxiv.org/abs/2605.30686)|null|
|**2026-05-29**|**Investigating Detection and Obfuscation of Prompt Injection Attacks Against Software Reverse Engineering AI Agents**|Brian Crawford et.al.|[2605.30677](http://arxiv.org/abs/2605.30677)|null|
|**2026-05-28**|**Automatically Attacking Software Reverse Engineering AI Agents**|Brian Crawford et.al.|[2605.30667](http://arxiv.org/abs/2605.30667)|null|
|**2026-05-28**|**When AI Meets Wall Street: A Survey on Trustworthy AI in Fintech**|Qingwen Zeng et.al.|[2605.30650](http://arxiv.org/abs/2605.30650)|null|
|**2026-05-28**|**Strengthening Polymorphic Prompt Assembling: Dynamic Separator Generation Against Emerging Prompt Injection Attacks**|Nima Dorzhiev et.al.|[2605.30534](http://arxiv.org/abs/2605.30534)|null|
|**2026-05-28**|**The Surface You Test Is Not the Surface That Breaks**|Shifat E Arman et.al.|[2605.30454](http://arxiv.org/abs/2605.30454)|null|
|**2026-05-28**|**Token-Level Generalization in LoRA Adapter Backdoors: Attack Characterization and Behavioral Detection**|Travis Lelle et.al.|[2605.30189](http://arxiv.org/abs/2605.30189)|null|
|**2026-05-28**|**Minimal Prompt Perturbations Lead to Code Vulnerabilities: Prompt Fragility and Hidden-State Signals in Coding LLMs**|Alexander Sternfeld et.al.|[2605.29737](http://arxiv.org/abs/2605.29737)|null|
|**2026-05-27**|**Measuring Real-World Prompt Injection Attacks in LLM-based Resume Screening**|Mohan Zhang et.al.|[2605.28999](http://arxiv.org/abs/2605.28999)|null|
|**2026-05-27**|**LACUNA: Safe Agents as Recursive Program Holes**|Yaoyu Zhao et.al.|[2605.28617](http://arxiv.org/abs/2605.28617)|null|
|**2026-05-27**|**Mitigating Adaptive Attacks against Reasoning Models with Activation Consistency Training**|Avidan Shah et.al.|[2605.28467](http://arxiv.org/abs/2605.28467)|null|
|**2026-05-27**|**MIRAGE: Context-Aware Prompt Injection against Mobile GUI Agents via User-Generated Content**|Ruoqi Guo et.al.|[2605.28116](http://arxiv.org/abs/2605.28116)|null|
|**2026-05-28**|**Can It Reach the Generator? Investigating the Survival of Prompt-Injection Attacks in Realistic RAG Settings**|Yu Yin et.al.|[2605.28017](http://arxiv.org/abs/2605.28017)|null|
|**2026-05-27**|**Disentangling Adversarial Prompts: A Semantic-Graph Defense for Robust LLM Security**|Xiang Fang et.al.|[2605.27823](http://arxiv.org/abs/2605.27823)|null|
|**2026-05-26**|**Prompt Injection Detection is Regime-Dependent: A Deployment-Aware Evaluation with Interpretable Structural Signals**|Akindoyin Akinrele et.al.|[2605.26999](http://arxiv.org/abs/2605.26999)|null|
|**2026-06-15**|**Cordyceps: Covert Control Attacks on LLMs via Data Poisoning**|Zedian Shao et.al.|[2605.26595](http://arxiv.org/abs/2605.26595)|null|
|**2026-05-26**|**Aligning Provenance with Authorization: A Dual-Graph Defense for LLM Agents**|Peiran Wang et.al.|[2605.26497](http://arxiv.org/abs/2605.26497)|null|
|**2026-05-25**|**AgentSecBench: Measuring Prompt Injection, Privacy Leakage, and Tool-Use Integrity in LLM Agents**|Faruk Alpay et.al.|[2605.26269](http://arxiv.org/abs/2605.26269)|null|
|**2026-05-24**|**Device Context Protocol: A Compact, Safety-First Architecture for LLM-Driven Control of Constrained Devices**|Dongxu Yang et.al.|[2605.26159](http://arxiv.org/abs/2605.26159)|null|
|**2026-05-25**|**How Agentic AI Coding Assistants Become the Attacker's Shell**|Yue Liu et.al.|[2605.25871](http://arxiv.org/abs/2605.25871)|null|
|**2026-05-25**|**LLM-as-a-Reviewer: Benchmarking Their Ability, Divergence, and Prompt Injection Resistance as Paper Reviewers**|Lingyao Li et.al.|[2605.25415](http://arxiv.org/abs/2605.25415)|null|
|**2026-05-24**|**Localization then Neutralization: Gradient-guided Token Suppression against Visual Prompt Injection Attack**|Dongpeng Zhang et.al.|[2605.25194](http://arxiv.org/abs/2605.25194)|null|
|**2026-05-23**|**IterInject: Indirect Prompt Injection Against LLM Agents via Feedback-Guided Iterative Optimization**|Zixuan Chen et.al.|[2605.24659](http://arxiv.org/abs/2605.24659)|null|
|**2026-05-23**|**Poisoning the Watchtower: Prompt Injection Attacks Against LLM-Augmented Security Operations Through Adversarial Log Content**|Rohan Pandey et.al.|[2605.24421](http://arxiv.org/abs/2605.24421)|null|
|**2026-05-22**|**MixFake: Benchmarking and Enhancing Audio Deepfake Detection in Diverse Real-world Mixed Audio**|Qingcao Li et.al.|[2605.23201](http://arxiv.org/abs/2605.23201)|null|
|**2026-05-22**|**Prompt Overflow: What the Guardrail Inspects Is Not What the Model Infers**|Yuanbo Zhou et.al.|[2605.23196](http://arxiv.org/abs/2605.23196)|null|
|**2026-05-20**|**Heartbeat-Bound Hierarchical Credentials: Cryptographic Revocation for AI Agent Swarms**|Saurabh Deochake et.al.|[2605.20704](http://arxiv.org/abs/2605.20704)|null|
|**2026-05-18**|**On the Geometric Limits of Transformer Defenses against Obfuscation Attacks: Latent Embedding Collapse & Performance Robustness Gap**|Becky Mashaido et.al.|[2605.19159](http://arxiv.org/abs/2605.19159)|null|
|**2026-05-18**|**ESLD (External Surrogate Latent Defense): A Latent-Space Architecture for Faster, Stronger Prompt-Injection Defense**|Yash Narendra et.al.|[2605.18918](http://arxiv.org/abs/2605.18918)|null|
|**2026-05-18**|**Overeager Coding Agents: Measuring Out-of-Scope Actions on Benign Tasks**|Yubin Qu et.al.|[2605.18583](http://arxiv.org/abs/2605.18583)|null|
|**2026-05-18**|**An Empirical Study of Privacy Leakage Chains via Prompt Injection in Black-Box Chatbot Environments**|Hongjang Yang et.al.|[2605.18133](http://arxiv.org/abs/2605.18133)|null|
|**2026-06-17**|**LivePI: More Realistic Benchmarking of Agents Against Indirect Prompt Injection**|Lei Zhao et.al.|[2605.17986](http://arxiv.org/abs/2605.17986)|null|
|**2026-05-18**|**Remembering More, Risking More: Longitudinal Safety Risks in Memory-Equipped LLM Agents**|Ahmad Al-Tawaha et.al.|[2605.17830](http://arxiv.org/abs/2605.17830)|null|
|**2026-05-17**|**AI Agents May Always Fall for Prompt Injections**|Sahar Abdelnabi et.al.|[2605.17634](http://arxiv.org/abs/2605.17634)|null|
|**2026-05-17**|**ADR: An Agentic Detection System for Enterprise Agentic AI Security**|Chenning Li et.al.|[2605.17380](http://arxiv.org/abs/2605.17380)|null|
|**2026-05-17**|**ASPI: Seeking Ambiguity Clarification Amplifies Prompt Injection Vulnerability in LLM Agents**|Udari Madhushani Sehwag et.al.|[2605.17324](http://arxiv.org/abs/2605.17324)|null|
|**2026-05-16**|**STRIDE-AI: A Threat Modeling Framework for Generative AI Security Assessment**|Tsafac Nkombong Regine Cyrille et.al.|[2605.17163](http://arxiv.org/abs/2605.17163)|null|
|**2026-05-13**|**Proof-Carrying Certificates for LLM Pipelines: A Trust-Boundary Architecture**|George Koomullil et.al.|[2605.16407](http://arxiv.org/abs/2605.16407)|null|
|**2026-05-15**|**FORGE: Self-Evolving Agent Memory With No Weight Updates via Population Broadcast**|Igor Bogdanov et.al.|[2605.16233](http://arxiv.org/abs/2605.16233)|null|
|**2026-05-15**|**A Cross-Modal Prompt Injection Attack against Large Vision-Language Models with Image-Only Perturbation**|Hao Yang et.al.|[2605.16090](http://arxiv.org/abs/2605.16090)|null|
|**2026-05-18**|**Hidden in Memory: Sleeper Memory Poisoning in LLM Agents**|Sidharth Pulipaka et.al.|[2605.15338](http://arxiv.org/abs/2605.15338)|null|
|**2026-05-14**|**WARD: Adversarially Robust Defense of Web Agents Against Prompt Injections**|Tri Cao et.al.|[2605.15030](http://arxiv.org/abs/2605.15030)|null|
|**2026-05-14**|**Web Agents Should Adopt the Plan-Then-Execute Paradigm**|Julien Piet et.al.|[2605.14290](http://arxiv.org/abs/2605.14290)|null|
|**2026-06-10**|**ProjGuard: Safety Monitoring for Computer-Use Agents via Low-Dimensional Projections**|Kebin Contreras et.al.|[2605.13631](http://arxiv.org/abs/2605.13631)|null|
|**2026-05-13**|**Sleeper Channels and Provenance Gates: Persistent Prompt Injection in Always-on Autonomous AI Agents**|Narek Maloyan et.al.|[2605.13471](http://arxiv.org/abs/2605.13471)|null|
|**2026-05-13**|**No Attack Required: Semantic Fuzzing for Specification Violations in Agent Skills**|Ying Li et.al.|[2605.13044](http://arxiv.org/abs/2605.13044)|null|
|**2026-05-12**|**No More, No Less: Task Alignment in Terminal Agents**|Sina Mavali et.al.|[2605.12233](http://arxiv.org/abs/2605.12233)|null|
|**2026-05-12**|**IPI-proxy: An Intercepting Proxy for Red-Teaming Web-Browsing AI Agents Against Indirect Prompt Injection**|Chia-Pei et.al.|[2605.11868](http://arxiv.org/abs/2605.11868)|null|
|**2026-05-12**|**Agents Should Replace Narrow Predictive AI as the Orchestrator in 6G AI-RAN**|Pranshav Gajjar et.al.|[2605.11516](http://arxiv.org/abs/2605.11516)|null|
|**2026-05-11**|**The Granularity Mismatch in Agent Security: Argument-Level Provenance Solves Enforcement and Isolates the LLM Reasoning Bottleneck**|Linfeng Fan et.al.|[2605.11039](http://arxiv.org/abs/2605.11039)|null|
|**2026-05-10**|**Portable Agent Memory: A Protocol for Cryptographically-Verified Memory Transfer Across Heterogeneous AI Agents**|Santhosh Kumar Ravindran et.al.|[2605.11032](http://arxiv.org/abs/2605.11032)|null|
|**2026-05-10**|**AgentShield: Deception-based Compromise Detection for Tool-using LLM Agents**|Yassin H. Rassul et.al.|[2605.11026](http://arxiv.org/abs/2605.11026)|null|
|**2026-05-11**|**RUBEN: Rule-Based Explanations for Retrieval-Augmented LLM Systems**|Joel Rorseth et.al.|[2605.10862](http://arxiv.org/abs/2605.10862)|null|
|**2026-05-11**|**When Prompts Become Payloads: A Framework for Mitigating SQL Injection Attacks in Large Language Model-Driven Applications**|Farzad Nourmohammadzadeh Motlagh et.al.|[2605.10176](http://arxiv.org/abs/2605.10176)|null|
|**2026-05-10**|**Oracle Poisoning: Corrupting Knowledge Graphs to Weaponise AI Agent Reasoning**|Ben Kereopa-Yorke et.al.|[2605.09822](http://arxiv.org/abs/2605.09822)|null|
|**2026-05-10**|**CALYREX: Cross-Attention LaYeR EXtended Transformers for System Prompt Anchoring**|Li Lixing et.al.|[2605.09737](http://arxiv.org/abs/2605.09737)|null|
|**2026-05-12**|**When Agents Overtrust Environmental Evidence: An Extensible Agentic Framework for Benchmarking Evidence-Grounding Defects in LLM Agents**|Strick Sheng et.al.|[2605.08828](http://arxiv.org/abs/2605.08828)|null|
|**2026-05-08**|**When Child Inherits: Modeling and Exploiting Subagent Spawn in Multi-Agent Networks**|Ziwen Cai et.al.|[2605.08460](http://arxiv.org/abs/2605.08460)|null|
|**2026-05-08**|**LLM Advertisement based on Neuron Auctions**|Peiran Yun et.al.|[2605.08326](http://arxiv.org/abs/2605.08326)|null|
|**2026-05-08**|**WebTrap: Stealthy Mid-Task Hijacking of Browser Agents During Navigation**|Zhichao Liu et.al.|[2605.08310](http://arxiv.org/abs/2605.08310)|null|
|**2026-05-07**|**Research on Security Enhancement Methods for Adversarial Robust Large Language Model Intelligent Agents for Medical Decision-Making Tasks**|Saisai Hu et.al.|[2605.08257](http://arxiv.org/abs/2605.08257)|null|
|**2026-05-08**|**MIPIAD: Multilingual Indirect Prompt Injection Attack Defense with Qwen -- TF-IDF Hybrid and Meta-Ensemble Learning**|Al Muhit Muhtadi et.al.|[2605.07269](http://arxiv.org/abs/2605.07269)|null|
|**2026-05-21**|**Evaluating Prompt Injection Defenses for Educational LLM Tutors: Security-Usability-Latency Trade-offs**|Alexandre Cristovão Maiorano et.al.|[2605.06669](http://arxiv.org/abs/2605.06669)|null|
|**2026-05-07**|**Constraining Host-Level Abuse in Self-Hosted Computer-Use Agents via TEE-Backed Isolation**|Di Lu et.al.|[2605.06393](http://arxiv.org/abs/2605.06393)|null|
|**2026-05-06**|**WAAA! Web Adversaries Against Agentic Browsers**|Sohom Datta et.al.|[2605.05509](http://arxiv.org/abs/2605.05509)|null|
|**2026-05-06**|**Authorization Propagation in Multi-Agent AI Systems: Identity Governance as Infrastructure**|Krti Tallam et.al.|[2605.05440](http://arxiv.org/abs/2605.05440)|null|
|**2026-05-06**|**SecureMCP: A Policy-Enforced LLM Data Access Framework for AIoT Systems via Model Context Protocol**|Wonbae Kim et.al.|[2605.05260](http://arxiv.org/abs/2605.05260)|null|
|**2026-05-05**|**Laundering AI Authority with Adversarial Examples**|Jie Zhang et.al.|[2605.04261](http://arxiv.org/abs/2605.04261)|null|
|**2026-07-08**|**ARGUS: Defending LLM Agents Against Context-Aware Prompt Injection**|Shihao Weng et.al.|[2605.03378](http://arxiv.org/abs/2605.03378)|null|
|**2026-05-07**|**When Agents Handle Secrets: A Survey of Confidential Computing for Agentic AI**|Javad Forough et.al.|[2605.03213](http://arxiv.org/abs/2605.03213)|null|
|**2026-05-04**|**PIIGuard: Mitigating PII Harvesting under Adversarial Sanitization**|Mingshuo Liu et.al.|[2605.03129](http://arxiv.org/abs/2605.03129)|null|
|**2026-07-02**|**Tool Use as Action: Towards Agentic Control in Mobile Core Networks**|Purna Sai Garigipati et.al.|[2605.02811](http://arxiv.org/abs/2605.02811)|null|
|**2026-05-04**|**When Alignment Isn't Enough: Response-Path Attacks on LLM Agents**|Mingyu Luo et.al.|[2605.02187](http://arxiv.org/abs/2605.02187)|null|
|**2026-05-02**|**LocalAlign: Enabling Generalizable Prompt Injection Defense via Generation of Near-Target Adversarial Examples for Alignment Training**|Yuyang Gong et.al.|[2605.01462](http://arxiv.org/abs/2605.01462)|null|
|**2026-05-02**|**VisInject: Disruption != Injection -- A Dual-Dimension Evaluation of Universal Adversarial Attacks on Vision-Language Models**|Pang Liu et.al.|[2605.01449](http://arxiv.org/abs/2605.01449)|null|
|**2026-05-02**|**Trace: Unmasking AI Attack Agents Through Terminal Behavior Fingerprinting**|Murali Ediga et.al.|[2605.01186](http://arxiv.org/abs/2605.01186)|null|
|**2026-07-10**|**A Low-Latency Fraud Detection Layer for Detecting Adversarial Interaction Patterns in LLM-Powered Agents**|Sheldon Yu et.al.|[2605.01143](http://arxiv.org/abs/2605.01143)|null|
|**2026-05-01**|**CleanBase: Detecting Malicious Documents in RAG Knowledge Databases**|Weifei Jin et.al.|[2605.00460](http://arxiv.org/abs/2605.00460)|null|
|**2026-04-30**|**FlashRT: Towards Computationally and Memory Efficient Red-Teaming for Prompt Injection and Knowledge Corruption**|Yanting Wang et.al.|[2604.28157](http://arxiv.org/abs/2604.28157)|null|
|**2026-04-30**|**Latent Adversarial Detection: Adaptive Probing of LLM Activations for Multi-Turn Attack Detection**|Prashant Kulkarni et.al.|[2604.28129](http://arxiv.org/abs/2604.28129)|null|
|**2026-04-29**|**Indirect Prompt Injection in the Wild: An Empirical Study of Prevalence, Techniques, and Objectives**|Soheil Khodayari et.al.|[2604.27202](http://arxiv.org/abs/2604.27202)|null|
|**2026-04-28**|**BatteryPass-12K: The First Dataset for the Novel Digital Battery Passport Conformance Task**|Tosin Adewumi et.al.|[2604.26986](http://arxiv.org/abs/2604.26986)|null|
|**2026-05-28**|**SafeReview: Defending LLM-based Review Systems Against Adversarial Hidden Prompts**|Yuan Xin et.al.|[2604.26506](http://arxiv.org/abs/2604.26506)|null|
|**2026-04-28**|**SnapGuard: Lightweight Prompt Injection Detection for Screenshot-Based Web Agents**|Mengyao Du et.al.|[2604.25562](http://arxiv.org/abs/2604.25562)|null|
|**2026-04-28**|**Making AI-Assisted Grant Evaluation Auditable without Exposing the Model**|Kemal Bicakci et.al.|[2604.25200](http://arxiv.org/abs/2604.25200)|null|
|**2026-04-30**|**FCMBench-Video: Benchmarking Document Video Intelligence**|Runze Cui et.al.|[2604.25186](http://arxiv.org/abs/2604.25186)|null|
|**2026-04-28**|**One Perturbation, Two Failure Modes: Probing VLM Safety via Embedding-Guided Typographic Perturbations**|Ravikumar Balakrishnan et.al.|[2604.25102](http://arxiv.org/abs/2604.25102)|null|
|**2026-05-22**|**SUDP: Secret-Use Delegation Protocol for Agentic Systems**|Xiaohang Yu et.al.|[2604.24920](http://arxiv.org/abs/2604.24920)|null|
|**2026-04-27**|**Layerwise Convergence Fingerprints for Runtime Misbehavior Detection in Large Language Models**|Nay Myat Min et.al.|[2604.24542](http://arxiv.org/abs/2604.24542)|null|
|**2026-04-27**|**AgentVisor: Defending LLM Agents Against Prompt Injection via Semantic Virtualization**|Zonghao Ying et.al.|[2604.24118](http://arxiv.org/abs/2604.24118)|null|
|**2026-04-27**|**Poster: ClawdGo: Endogenous Security Awareness Training for Autonomous AI Agents**|Jiaqi Li et.al.|[2604.24020](http://arxiv.org/abs/2604.24020)|null|
|**2026-05-12**|**Evaluation of Prompt Injection Defenses in Large Language Models**|Priyal Deep et.al.|[2604.23887](http://arxiv.org/abs/2604.23887)|null|
|**2026-04-26**|**When AI reviews science: Can we trust the referee?**|Jialiang Wang et.al.|[2604.23593](http://arxiv.org/abs/2604.23593)|null|
|**2026-04-25**|**Ghost in the Agent: Redefining Information Flow Tracking for LLM Agents**|Yuandao Cai et.al.|[2604.23374](http://arxiv.org/abs/2604.23374)|null|
|**2026-05-06**|**A Systematic Survey of Security Threats and Defenses in LLM-Based AI Agents: A Layered Attack Surface Framework**|Kexin Chu et.al.|[2604.23338](http://arxiv.org/abs/2604.23338)|null|
|**2026-07-06**|**CAP-CoT: Cycle Adversarial Prompt for Improving Chain of Thoughts in LLM Reasoning**|Shuxu Chen et.al.|[2604.23270](http://arxiv.org/abs/2604.23270)|null|
|**2026-04-24**|**RouteGuard: Internal-Signal Detection of Skill Poisoning in LLM Agents**|Wenjie Xiao et.al.|[2604.22888](http://arxiv.org/abs/2604.22888)|null|
|**2026-04-22**|**Anchor-and-Resume Concession Under Dynamic Pricing for LLM-Augmented Freight Negotiation**|Hoang Nguyen et.al.|[2604.20732](http://arxiv.org/abs/2604.20732)|null|
|**2026-04-21**|**If you're waiting for a sign... that might not be it! Mitigating Trust Boundary Confusion from Visual Injections on Vision-Language Agentic Systems**|Jiamin Chang et.al.|[2604.19844](http://arxiv.org/abs/2604.19844)|null|
|**2026-04-21**|**An AI Agent Execution Environment to Safeguard User Data**|Robert Stanley et.al.|[2604.19657](http://arxiv.org/abs/2604.19657)|null|
|**2026-04-20**|**Owner-Harm: A Missing Threat Model for AI Agent Safety**|Dongcheng Zhang et.al.|[2604.18658](http://arxiv.org/abs/2604.18658)|null|
|**2026-05-18**|**Beyond Pattern Matching: Seven Cross-Domain Techniques for Prompt Injection Detection**|Thamilvendhan Munirathinam et.al.|[2604.18248](http://arxiv.org/abs/2604.18248)|null|
|**2026-04-20**|**A Control Architecture for Training-Free Memory Use**|Yanzhen Lu et.al.|[2604.18206](http://arxiv.org/abs/2604.18206)|null|
|**2026-04-19**|**SafeAgent: A Runtime Protection Architecture for Agentic Systems**|Hailin Liu et.al.|[2604.17562](http://arxiv.org/abs/2604.17562)|null|
|**2026-04-18**|**The Consensus Trap: Rescuing Multi-Agent LLMs from Adversarial Majorities via Token-Level Collaboration**|Jiayuan Liu et.al.|[2604.17139](http://arxiv.org/abs/2604.17139)|null|
|**2026-04-18**|**CASCADE: A Cascaded Hybrid Defense Architecture for Prompt Injection Detection in MCP-Based Systems**|İpek Abasıkeleş Turgut et.al.|[2604.17125](http://arxiv.org/abs/2604.17125)|null|
|**2026-04-18**|**Visual Inception: Compromising Long-term Planning in Agentic Recommenders via Multimodal Memory Poisoning**|Jiachen Qian et.al.|[2604.16966](http://arxiv.org/abs/2604.16966)|null|
|**2026-05-10**|**enclawed: A Configurable, Sector-Neutral Hardening Framework for Single-User AI Assistant Gateways**|Alfredo Metere et.al.|[2604.16838](http://arxiv.org/abs/2604.16838)|null|
|**2026-04-18**|**CapSeal: Capability-Sealed Secret Mediation for Secure Agent Execution**|Shutong Jin et.al.|[2604.16762](http://arxiv.org/abs/2604.16762)|null|
|**2026-04-16**|**HarmfulSkillBench: How Do Harmful Skills Weaponize Your Agents?**|Yukun Jiang et.al.|[2604.15415](http://arxiv.org/abs/2604.15415)|null|
|**2026-04-15**|**LogJack: Indirect Prompt Injection Through Cloud Logs Against LLM Debugging Agents**|Harsh Shah et.al.|[2604.15368](http://arxiv.org/abs/2604.15368)|null|
|**2026-04-16**|**Hijacking Large Audio-Language Models via Context-Agnostic and Imperceptible Auditory Prompt Injection**|Meng Chen et.al.|[2604.14604](http://arxiv.org/abs/2604.14604)|null|
|**2026-04-14**|**DeepSeek Robustness Against Semantic-Character Dual-Space Mutated Prompt Injection**|Junyu Ren et.al.|[2604.12548](http://arxiv.org/abs/2604.12548)|null|
|**2026-04-15**|**Reading Between the Pixels: Linking Text-Image Embedding Alignment to Typographic Attack Success on Vision-Language Models**|Ravikumar Balakrishnan et.al.|[2604.12371](http://arxiv.org/abs/2604.12371)|null|
|**2026-04-14**|**WebAgentGuard: A Reasoning-Driven Guard Model for Detecting Prompt Injection Attacks in Web Agents**|Yulin Chen et.al.|[2604.12284](http://arxiv.org/abs/2604.12284)|null|
|**2026-04-14**|**TEMPLATEFUZZ: Fine-Grained Chat Template Fuzzing for Jailbreaking and Red Teaming LLMs**|Qingchao Shen et.al.|[2604.12232](http://arxiv.org/abs/2604.12232)|null|
|**2026-04-14**|**Fully Homomorphic Encryption on Llama 3 model for privacy preserving LLM inference**|Anes Abdennebi et.al.|[2604.12168](http://arxiv.org/abs/2604.12168)|null|
|**2026-04-13**|**Detecting Safety Violations Across Many Agent Traces**|Adam Stein et.al.|[2604.11806](http://arxiv.org/abs/2604.11806)|null|
|**2026-05-11**|**ClawGuard: A Runtime Security Framework for Tool-Augmented LLM Agents Against Indirect Prompt Injection**|Wei Zhao et.al.|[2604.11790](http://arxiv.org/abs/2604.11790)|null|
|**2026-04-17**|**The Blind Spot of Agent Safety: How Benign User Instructions Expose Critical Vulnerabilities in Computer-Use Agents**|Xuwei Ding et.al.|[2604.10577](http://arxiv.org/abs/2604.10577)|null|
|**2026-04-11**|**STARS: Skill-Triggered Audit for Request-Conditioned Invocation Safety in Agent Systems**|Guijia Zhang et.al.|[2604.10286](http://arxiv.org/abs/2604.10286)|null|
|**2026-04-11**|**PlanGuard: Defending Agents against Indirect Prompt Injection via Planning-based Consistency Verification**|Guangyu Gong et.al.|[2604.10134](http://arxiv.org/abs/2604.10134)|null|
|**2026-04-10**|**BadSkill: Backdoor Attacks on Agent Skills via Model-in-Skill Poisoning**|Guiyao Tie et.al.|[2604.09378](http://arxiv.org/abs/2604.09378)|null|
|**2026-04-10**|**Leave My Images Alone: Preventing Multi-Modal Large Language Models from Analyzing Images via Visual Prompt Injection**|Zedian Shao et.al.|[2604.09024](http://arxiv.org/abs/2604.09024)|null|
|**2026-04-09**|**PIArena: A Platform for Prompt Injection Evaluation**|Runpeng Geng et.al.|[2604.08499](http://arxiv.org/abs/2604.08499)|null|
|**2026-04-09**|**Security Concerns in Generative AI Coding Assistants: Insights from Online Discussions on GitHub Copilot**|Nicolás E. Díaz Ferreyra et.al.|[2604.08352](http://arxiv.org/abs/2604.08352)|null|
|**2026-07-08**|**Are GUI Agents Focused Enough? Automated Distraction via Semantic-level UI Element Injection**|Wenkui Yang et.al.|[2604.07831](http://arxiv.org/abs/2604.07831)|null|
|**2026-04-08**|**TRUSTDESC: Preventing Tool Poisoning in LLM Applications via Trusted Description Generation**|Hengkai Ye et.al.|[2604.07536](http://arxiv.org/abs/2604.07536)|null|
|**2026-04-08**|**TraceSafe: A Systematic Assessment of LLM Guardrails on Multi-Step Tool-Calling Trajectories**|Yen-Shan Chen et.al.|[2604.07223](http://arxiv.org/abs/2604.07223)|null|
|**2026-05-26**|**SkillSieve: A Hierarchical Triage Framework for Detecting Malicious AI Agent Skills**|Yinghan Hou et.al.|[2604.06550](http://arxiv.org/abs/2604.06550)|null|
|**2026-04-11**|**The Defense Trilemma: Why Prompt Injection Defense Wrappers Fail?**|Manish Bhatt et.al.|[2604.06436](http://arxiv.org/abs/2604.06436)|null|
|**2026-04-06**|**SALLIE: Safeguarding Against Latent Language & Image Exploits**|Guy Azov et.al.|[2604.06247](http://arxiv.org/abs/2604.06247)|null|
|**2026-04-06**|**Gradient-Controlled Decoding: A Safety Guardrail for LLMs with Dual-Anchor Steering**|Purva Chiniya et.al.|[2604.05179](http://arxiv.org/abs/2604.05179)|null|
|**2026-04-06**|**Compiled AI: Deterministic Code Generation for LLM-Based Workflow Automation**|Geert Trooskens et.al.|[2604.05150](http://arxiv.org/abs/2604.05150)|null|
|**2026-04-06**|**ShieldNet: Network-Level Guardrails against Emerging Supply-Chain Injections in Agentic Systems**|Zhuowen Yuan et.al.|[2604.04426](http://arxiv.org/abs/2604.04426)|null|
|**2026-04-15**|**LLM-Enabled Open-Source Systems in the Wild: An Empirical Study of Vulnerabilities in GitHub Security Advisories**|Fariha Tanjim Shifat et.al.|[2604.04288](http://arxiv.org/abs/2604.04288)|null|
|**2026-04-05**|**Automating Cloud Security and Forensics Through a Secure-by-Design Generative AI Framework**|Dalal Alharthi et.al.|[2604.03912](http://arxiv.org/abs/2604.03912)|null|
|**2026-04-04**|**Your Agent is More Brittle Than You Think: Uncovering Indirect Injection Vulnerabilities in Agentic LLMs**|Wenhui Zhu et.al.|[2604.03870](http://arxiv.org/abs/2604.03870)|null|
|**2026-04-04**|**AttackEval: A Systematic Empirical Study of Prompt Injection Attack Effectiveness Against Large Language Models**|Jackson Wang et.al.|[2604.03598](http://arxiv.org/abs/2604.03598)|null|
|**2026-04-03**|**LogicPoison: Logical Attacks on Graph Retrieval-Augmented Generation**|Yilin Xiao et.al.|[2604.02954](http://arxiv.org/abs/2604.02954)|null|
|**2026-03-31**|**KAIJU: An Executive Kernel for Intent-Gated Execution of LLM Agents**|Cormac Guerin et.al.|[2604.02375](http://arxiv.org/abs/2604.02375)|null|
|**2026-04-04**|**ClawSafety: "Safe" LLMs, Unsafe Agents**|Bowen Wei et.al.|[2604.01438](http://arxiv.org/abs/2604.01438)|null|
|**2026-04-01**|**AgentWatcher: A Rule-based Prompt Injection Monitor**|Yanting Wang et.al.|[2604.01194](http://arxiv.org/abs/2604.01194)|null|
|**2026-03-31**|**Architecting Secure AI Agents: Perspectives on System-Level Defenses Against Indirect Prompt Injection Attacks**|Chong Xiang et.al.|[2603.30016](http://arxiv.org/abs/2603.30016)|null|
|**2026-03-31**|**Adversarial Prompt Injection Attack on Multimodal Large Language Models**|Meiwen Ding et.al.|[2603.29418](http://arxiv.org/abs/2603.29418)|null|
|**2026-03-28**|**SafeClaw-R: Towards Safe and Secure Multi-Agent Personal Assistants**|Haoyu Wang et.al.|[2603.28807](http://arxiv.org/abs/2603.28807)|null|
|**2026-04-20**|**Evaluating Privilege Usage of Agents with Real-World Tools**|Quan Zhang et.al.|[2603.28166](http://arxiv.org/abs/2603.28166)|null|
|**2026-04-09**|**Kill-Chain Canaries: Stage-Level Tracking of Prompt Injection Across Attack Surfaces and Model Safety Tiers**|Haochuan Kevin Wang et.al.|[2603.28013](http://arxiv.org/abs/2603.28013)|null|
|**2026-03-29**|**Hidden Ads: Behavior Triggered Semantic Backdoors for Advertisement Injection in Vision Language Models**|Duanyi Yao et.al.|[2603.27522](http://arxiv.org/abs/2603.27522)|null|
|**2026-05-13**|**A Security Analysis of the OpenClaw AI Agent Framework**|Surada Suwansathit et.al.|[2603.27517](http://arxiv.org/abs/2603.27517)|null|
|**2026-03-26**|**Prompt Attack Detection with LLM-as-a-Judge and Mixture-of-Models**|Hieu Xuan Le et.al.|[2603.25176](http://arxiv.org/abs/2603.25176)|null|
|**2026-03-26**|**PIDP-Attack: Combining Prompt Injection with Database Poisoning Attacks on Retrieval-Augmented Generation Systems**|Haozhen Wang et.al.|[2603.25164](http://arxiv.org/abs/2603.25164)|null|
|**2026-05-29**|**Claudini: Autoresearch Discovers State-of-the-Art Adversarial Attack Algorithms for LLMs**|Alexander Panfilov et.al.|[2603.24511](http://arxiv.org/abs/2603.24511)|null|
|**2026-03-25**|**Invisible Threats from Model Context Protocol: Generating Stealthy Injection Payload via Tree-based Adaptive Search**|Yulin Shen et.al.|[2603.24203](http://arxiv.org/abs/2603.24203)|null|
|**2026-03-24**|**The Cognitive Firewall:Securing Browser Based AI Agents Against Indirect Prompt Injection Via Hybrid Edge Cloud Defense**|Qianlong Lan et.al.|[2603.23791](http://arxiv.org/abs/2603.23791)|null|
|**2026-04-04**|**Mind Your HEARTBEAT! Claw Background Execution Inherently Enables Silent Memory Pollution**|Yechao Zhang et.al.|[2603.23064](http://arxiv.org/abs/2603.23064)|null|
|**2026-03-24**|**SoK: The Attack Surface of Agentic AI -- Tools, and Autonomy**|Ali Dehghantanha et.al.|[2603.22928](http://arxiv.org/abs/2603.22928)|null|
|**2026-03-30**|**LLMON: An LLM-native Markup Language to Leverage Structure and Semantics at the LLM Interface**|Michael Hind et.al.|[2603.22519](http://arxiv.org/abs/2603.22519)|null|
|**2026-03-23**|**Model Context Protocol Threat Modeling and Analyzing Vulnerabilities to Prompt Injection with Tool Poisoning**|Charoes Huang et.al.|[2603.22489](http://arxiv.org/abs/2603.22489)|null|
|**2026-03-23**|**SecureBreak -- A dataset towards safe and secure models**|Marco Arazzi et.al.|[2603.21975](http://arxiv.org/abs/2603.21975)|null|
|**2026-03-23**|**Are AI-assisted Development Tools Immune to Prompt Injection?**|Charoes Huang et.al.|[2603.21642](http://arxiv.org/abs/2603.21642)|null|
|**2026-03-21**|**Detection of adversarial intent in Human-AI teams using LLMs**|Abed K. Musaffar et.al.|[2603.20976](http://arxiv.org/abs/2603.20976)|null|
|**2026-03-20**|**The production of meaning in the processing of natural language**|Christopher J. Agostino et.al.|[2603.20381](http://arxiv.org/abs/2603.20381)|null|
|**2026-03-02**|**Beyond Detection: Governing GenAI in Academic Peer Review as a Sociotechnical Challenge**|Tatiana Chakravorti et.al.|[2603.20214](http://arxiv.org/abs/2603.20214)|null|
|**2026-03-20**|**Trojan's Whisper: Stealthy Manipulation of OpenClaw through Injected Bootstrapped Guidance**|Fazhong Liu et.al.|[2603.19974](http://arxiv.org/abs/2603.19974)|null|
|**2026-03-19**|**A Framework for Formalizing LLM Agent Security**|Vincent Siu et.al.|[2603.19469](http://arxiv.org/abs/2603.19469)|null|
|**2026-06-18**|**The Autonomy Tax: Defense Training Breaks LLM Agents**|Shawn Li et.al.|[2603.19423](http://arxiv.org/abs/2603.19423)|null|
|**2026-03-19**|**Prompt Control-Flow Integrity: A Priority-Aware Runtime Defense Against Prompt Injection in LLM Systems**|Md Takrim Ul Alam et.al.|[2603.18433](http://arxiv.org/abs/2603.18433)|null|
|**2026-03-18**|**MCP-38: A Comprehensive Threat Taxonomy for Model Context Protocol Systems (v1.0)**|Yi Ting Shen et.al.|[2603.18063](http://arxiv.org/abs/2603.18063)|null|
|**2026-03-18**|**Parameter-Efficient Modality-Balanced Symmetric Fusion for Multimodal Remote Sensing Semantic Segmentation**|Haocheng Li et.al.|[2603.17705](http://arxiv.org/abs/2603.17705)|null|
|**2026-03-18**|**VeriGrey: Greybox Agent Validation**|Yuntong Zhang et.al.|[2603.17639](http://arxiv.org/abs/2603.17639)|null|
|**2026-03-18**|**Caging the Agents: A Zero Trust Security Architecture for Autonomous AI in Healthcare**|Saikat Maiti et.al.|[2603.17419](http://arxiv.org/abs/2603.17419)|null|
|**2026-03-17**|**CoMAI: A Collaborative Multi-Agent Framework for Robust and Equitable Interview Evaluation**|Gengxin Sun et.al.|[2603.16215](http://arxiv.org/abs/2603.16215)|null|
|**2026-03-16**|**How Vulnerable Are AI Agents to Indirect Prompt Injections? Insights from a Large-Scale Public Competition**|Mateusz Dziemian et.al.|[2603.15714](http://arxiv.org/abs/2603.15714)|null|
|**2026-03-16**|**Amplification Effects in Test-Time Reinforcement Learning: Safety and Reasoning Vulnerabilities**|Vanshaj Khattar et.al.|[2603.15417](http://arxiv.org/abs/2603.15417)|null|
|**2026-03-14**|**Sirens' Whisper: Inaudible Near-Ultrasonic Jailbreaks of Speech-Driven LLMs**|Zijian Ling et.al.|[2603.13847](http://arxiv.org/abs/2603.13847)|null|
|**2026-03-13**|**Agent Privilege Separation in OpenClaw: A Structural Defense Against Prompt Injection**|Darren Cheng et.al.|[2603.13424](http://arxiv.org/abs/2603.13424)|null|
|**2026-03-13**|**PISmith: Reinforcement Learning-based Red Teaming for Prompt Injection Defenses**|Chenlong Yin et.al.|[2603.13026](http://arxiv.org/abs/2603.13026)|null|
|**2026-03-13**|**Uncovering Security Threats and Architecting Defenses in Autonomous Agents: A Case Study of OpenClaw**|Zonghao Ying et.al.|[2603.12644](http://arxiv.org/abs/2603.12644)|null|
|**2026-06-27**|**Prompt Injection as Role Confusion**|Charles Ye et.al.|[2603.12277](http://arxiv.org/abs/2603.12277)|null|
|**2026-04-05**|**Security Considerations for Artificial Intelligence Agents**|Ninghui Li et.al.|[2603.12230](http://arxiv.org/abs/2603.12230)|null|
|**2026-04-15**|**The Mirror Design Pattern: Strict Data Geometry over Model Scale for Prompt Injection Detection**|J Alex Corll et.al.|[2603.11875](http://arxiv.org/abs/2603.11875)|null|
|**2026-03-12**|**OpenClaw PRISM: A Zero-Fork, Defense-in-Depth Runtime Security Layer for Tool-Augmented LLM Agents**|Frank Li et.al.|[2603.11853](http://arxiv.org/abs/2603.11853)|null|
|**2026-03-12**|**Taming OpenClaw: Security Analysis and Mitigation of Autonomous LLM Agent Threats**|Xinhao Deng et.al.|[2603.11619](http://arxiv.org/abs/2603.11619)|null|
|**2026-03-13**|**Follow the Saliency: Supervised Saliency for Retrieval-augmented Dense Video Captioning**|Seung hee Choi et.al.|[2603.11460](http://arxiv.org/abs/2603.11460)|null|
|**2026-05-28**|**Jailbreak Scaling Laws for Large Language Models: Polynomial-Exponential Crossover**|Indranil Halder et.al.|[2603.11331](http://arxiv.org/abs/2603.11331)|null|
|**2026-06-10**|**AttriGuard: Defeating Indirect Prompt Injection in LLM Agents via Causal Attribution of Tool Invocations**|Yu He et.al.|[2603.10749](http://arxiv.org/abs/2603.10749)|null|
|**2026-03-11**|**IH-Challenge: A Training Dataset to Improve Instruction Hierarchy on Frontier LLMs**|Chuan Guo et.al.|[2603.10521](http://arxiv.org/abs/2603.10521)|null|
|**2026-03-10**|**Compatibility at a Cost: Systematic Discovery and Exploitation of MCP Clause-Compliance Vulnerabilities**|Nanzi Yang et.al.|[2603.10163](http://arxiv.org/abs/2603.10163)|null|
|**2026-05-27**|**CLIOPATRA: Extracting Private Information from LLM Insights**|Meenatchi Sundaram Muthu Selva Annamalai et.al.|[2603.09781](http://arxiv.org/abs/2603.09781)|null|
|**2026-03-08**|**VoiceSHIELD-Small: Real-Time Malicious Speech Detection and Transcription**|Sumit Ranjan et.al.|[2603.07708](http://arxiv.org/abs/2603.07708)|null|
|**2026-03-10**|**Governance Architecture for Autonomous Agent Systems: Threats, Framework, and Engineering Practice**|Yuxu Ge et.al.|[2603.07191](http://arxiv.org/abs/2603.07191)|null|
|**2026-02-02**|**vLLM Hook v0: A Plug-in for Programming Model Internals on vLLM**|Ching-Yun Ko et.al.|[2603.06588](http://arxiv.org/abs/2603.06588)|null|
|**2026-03-04**|**Beyond Input Guardrails: Reconstructing Cross-Agent Semantic Flows for Execution-Aware Attack Detection**|Yangyang Wei et.al.|[2603.04469](http://arxiv.org/abs/2603.04469)|null|
|**2026-05-14**|**Benchmark of Benchmarks: Unpacking Influence and Code Repository Quality in LLM Safety Benchmarks**|Junjie Chu et.al.|[2603.04459](http://arxiv.org/abs/2603.04459)|null|
|**2026-02-22**|**AMV-L: Lifecycle-Managed Agent Memory for Tail-Latency Control in Long-Running LLM Systems**|Emmanuel Bamidele et.al.|[2603.04443](http://arxiv.org/abs/2603.04443)|null|
|**2026-03-04**|**Image-based Prompt Injection: Hijacking Multimodal LLMs through Visually Embedded Adversarial Instructions**|Neha Nagaraja et.al.|[2603.03637](http://arxiv.org/abs/2603.03637)|null|
|**2026-03-04**|**Goal-Driven Risk Assessment for LLM-Powered Systems: A Healthcare Case Study**|Neha Nagaraja et.al.|[2603.03633](http://arxiv.org/abs/2603.03633)|null|
|**2026-06-03**|**Learning When to Act or Refuse: Guarding Agentic Reasoning Models for Safe Multi-Step Tool Use**|Aradhye Agarwal et.al.|[2603.03205](http://arxiv.org/abs/2603.03205)|null|
|**2026-03-02**|**DualSentinel: A Lightweight Framework for Detecting Targeted Attacks in Black-box LLM via Dual Entropy Lull Pattern**|Xiaoyi Pang et.al.|[2603.01574](http://arxiv.org/abs/2603.01574)|null|
|**2026-05-07**|**Tracking Capabilities for Safer Agents**|Martin Odersky et.al.|[2603.00991](http://arxiv.org/abs/2603.00991)|null|
|**2026-02-28**|**From Goals to Aspects, Revisited: An NFR Pattern Language for Agentic AI Systems**|Yijun Yu et.al.|[2603.00472](http://arxiv.org/abs/2603.00472)|null|
|**2026-02-27**|**LiaisonAgent: An Multi-Agent Framework for Autonomous Risk Investigation and Governance**|Chuanming Tang et.al.|[2603.00200](http://arxiv.org/abs/2603.00200)|null|
|**2026-02-26**|**Reverse CAPTCHA: Evaluating LLM Susceptibility to Invisible Unicode Instruction Injection**|Marcus Graves et.al.|[2603.00164](http://arxiv.org/abs/2603.00164)|null|
|**2026-05-29**|**From Leaky Thoughts to Private Reasoning: Controlling What LRMs Say to Themselves**|Haritz Puerto et.al.|[2602.24210](http://arxiv.org/abs/2602.24210)|null|
|**2026-03-23**|**SwitchCraft: Training-Free Multi-Event Video Generation with Attention Controls**|Qianxun Xu et.al.|[2602.23956](http://arxiv.org/abs/2602.23956)|null|
|**2026-02-26**|**AgentSentry: Mitigating Indirect Prompt Injection in LLM Agents via Temporal Causal Diagnostics and Context Purification**|Tian Zhang et.al.|[2602.22724](http://arxiv.org/abs/2602.22724)|null|
|**2026-02-25**|**Silent Egress: When Implicit Prompt Injection Makes LLM Agents Leak Without a Trace**|Qianlong Lan et.al.|[2602.22450](http://arxiv.org/abs/2602.22450)|null|
|**2026-02-24**|**Analysis of LLMs Against Prompt Injection and Jailbreak Attacks**|Piyush Jaiswal et.al.|[2602.22242](http://arxiv.org/abs/2602.22242)|null|
|**2026-02-24**|**SoK: Agentic Skills -- Beyond Tool Use in LLM Agents**|Yanna Jiang et.al.|[2602.20867](http://arxiv.org/abs/2602.20867)|null|
|**2026-02-24**|**AdapTools: Adaptive Tool-based Indirect Prompt Injection Attacks on Agentic LLMs**|Che Wang et.al.|[2602.20720](http://arxiv.org/abs/2602.20720)|null|
|**2026-02-24**|**ICON: Indirect Prompt Injection Defense for Agents based on Inference-Time Correction**|Che Wang et.al.|[2602.20708](http://arxiv.org/abs/2602.20708)|null|
|**2026-02-25**|**Skill-Inject: Measuring Agent Vulnerability to Skill File Attacks**|David Schmotz et.al.|[2602.20156](http://arxiv.org/abs/2602.20156)|null|
|**2026-07-10**|**The LLMbda Calculus: AI Agents, Conversations, and Information Flow**|Zac Garby et.al.|[2602.20064](http://arxiv.org/abs/2602.20064)|null|
|**2026-02-23**|**CIBER: A Comprehensive Benchmark for Security Evaluation of Code Interpreter Agents**|Lei Ba et.al.|[2602.19547](http://arxiv.org/abs/2602.19547)|null|
|**2026-02-19**|**Trojan Horses in Recruiting: A Red-Teaming Case Study on Indirect Prompt Injection in Standard vs. Reasoning Models**|Manuel Wirth et.al.|[2602.18514](http://arxiv.org/abs/2602.18514)|null|
|**2026-02-18**|**The Vulnerability of LLM Rankers to Prompt Injection Attacks**|Yu Yin et.al.|[2602.16752](http://arxiv.org/abs/2602.16752)|null|
|**2026-05-08**|**Formal Policy Enforcement for Real-World Agentic Systems**|Nils Palumbo et.al.|[2602.16708](http://arxiv.org/abs/2602.16708)|null|
|**2026-01-26**|**From Transcripts to AI Agents: Knowledge Extraction, RAG Integration, and Robust Evaluation of Conversational AI Assistants**|Krittin Pachtrachai et.al.|[2602.15859](http://arxiv.org/abs/2602.15859)|null|
|**2026-06-16**|**SkillJect: Effectively Automating Skill-Based Prompt Injection for Skill-Enabled Agents**|Xiaojun Jia et.al.|[2602.14211](http://arxiv.org/abs/2602.14211)|null|
|**2026-02-15**|**When Benchmarks Lie: Evaluating Malicious Prompt Classifiers Under True Distribution Shift**|Max Fomin et.al.|[2602.14161](http://arxiv.org/abs/2602.14161)|null|
|**2026-02-21**|**AlignSentinel: Alignment-Aware Detection of Prompt Injection Attacks**|Yuqi Jia et.al.|[2602.13597](http://arxiv.org/abs/2602.13597)|null|
|**2026-02-25**|**OMNI-LEAK: Orchestrator Multi-Agent Network Induced Data Leakage**|Akshat Naik et.al.|[2602.13477](http://arxiv.org/abs/2602.13477)|null|
|**2026-02-07**|**Agents in the Wild: Safety, Society, and the Illusion of Sociality on Moltbook**|Yunbei Zhang et.al.|[2602.13284](http://arxiv.org/abs/2602.13284)|null|
|**2026-01-21**|**From Biased Chatbots to Biased Agents: Examining Role Assignment Effects on LLM Agent Robustness**|Linbo Cao et.al.|[2602.12285](http://arxiv.org/abs/2602.12285)|null|
|**2026-02-11**|**Optimizing Agent Planning for Security and Autonomy**|Aashish Kolluri et.al.|[2602.11416](http://arxiv.org/abs/2602.11416)|null|
|**2026-03-05**|**Peak + Accumulation: A Proxy-Level Scoring Formula for Multi-Turn LLM Attack Detection**|J Alex Corll et.al.|[2602.11247](http://arxiv.org/abs/2602.11247)|null|
|**2026-02-13**|**Blind Gods and Broken Screens: Architecting a Secure, Intent-Centric Mobile Agent Operating System**|Zhenhua Zou et.al.|[2602.10915](http://arxiv.org/abs/2602.10915)|null|
|**2026-02-11**|**When Skills Lie: Hidden-Comment Injection in LLM Agents**|Qianli Wang et.al.|[2602.10498](http://arxiv.org/abs/2602.10498)|null|
|**2026-02-11**|**Protecting Context and Prompts: Deterministic Security for Non-Deterministic AI**|Mohan Rajagopalan et.al.|[2602.10481](http://arxiv.org/abs/2602.10481)|null|
|**2026-02-11**|**The Landscape of Prompt Injection Threats in LLM Agents: From Taxonomy to Analysis**|Peiran Wang et.al.|[2602.10453](http://arxiv.org/abs/2602.10453)|null|
|**2026-02-10**|**Autonomous Action Runtime Management(AARM):A System Specification for Securing AI-Driven Actions at Runtime**|Herman Errico et.al.|[2602.09433](http://arxiv.org/abs/2602.09433)|null|
|**2026-06-14**|**MUZZLE: Adaptive Agentic Red-Teaming of Web Agents Against Indirect Prompt Injection Attacks**|Georgios Syros et.al.|[2602.09222](http://arxiv.org/abs/2602.09222)|null|
|**2026-06-25**|**When Actions Go Off-Task: Detecting and Correcting Misaligned Actions in Computer-Use Agents**|Yuting Ning et.al.|[2602.08995](http://arxiv.org/abs/2602.08995)|null|
|**2026-02-08**|**Efficient and Adaptable Detection of Malicious LLM Prompts via Bootstrap Aggregation**|Shayan Ali Hassan et.al.|[2602.08062](http://arxiv.org/abs/2602.08062)|null|
|**2026-02-08**|**CausalArmor: Efficient Indirect Prompt Injection Guardrails via Causal Attribution**|Minbeom Kim et.al.|[2602.07918](http://arxiv.org/abs/2602.07918)|null|
|**2026-02-07**|**AgentSys: Secure and Dynamic LLM Agents Through Explicit Hierarchical Memory Management**|Ruoyao Wen et.al.|[2602.07398](http://arxiv.org/abs/2602.07398)|null|
|**2026-02-07**|**When the Model Said 'No Comment', We Knew Helpfulness Was Dead, Honesty Was Alive, and Safety Was Terrified**|Gautam Siddharth Kashyap et.al.|[2602.07381](http://arxiv.org/abs/2602.07381)|null|
|**2026-02-06**|**Extended to Reality: Prompt Injection in 3D Environments**|Zhuoheng Li et.al.|[2602.07104](http://arxiv.org/abs/2602.07104)|null|
|**2026-02-06**|**MPIB: A Benchmark for Medical Prompt Injection Attacks and Clinical Safety in LLMs**|Junhyeok Lee et.al.|[2602.06268](http://arxiv.org/abs/2602.06268)|null|
|**2026-06-10**|**Learning to Inject: Automated Prompt Injection via Reinforcement Learning**|Xin Chen et.al.|[2602.05746](http://arxiv.org/abs/2602.05746)|null|
|**2026-02-05**|**Clouding the Mirror: Stealthy Prompt Injection Attacks Targeting LLM-based Phishing Detection**|Takashi Koide et.al.|[2602.05484](http://arxiv.org/abs/2602.05484)|null|
|**2026-02-25**|**Bypassing AI Control Protocols via Agent-as-a-Proxy Attacks**|Jafar Isbarov et.al.|[2602.05066](http://arxiv.org/abs/2602.05066)|null|
|**2026-05-24**|**Inference-Time Backdoors via Chat Templates: From LLM Supply Chains to Agentic System Compromise**|Ariel Fogel et.al.|[2602.04653](http://arxiv.org/abs/2602.04653)|null|
|**2026-02-03**|**WebSentinel: Detecting and Localizing Prompt Injection Attacks for Web Agents**|Xilong Wang et.al.|[2602.03792](http://arxiv.org/abs/2602.03792)|null|
|**2026-05-07**|**AgentDyn: Are Your Agent Security Defenses Deployable in Real-World Dynamic Environments?**|Hao Li et.al.|[2602.03117](http://arxiv.org/abs/2602.03117)|null|
|**2026-02-02**|**Human Society-Inspired Approaches to Agentic AI Security: The 4C Framework**|Alsharif Abuadbba et.al.|[2602.01942](http://arxiv.org/abs/2602.01942)|null|
|**2026-02-02**|**RedVisor: Reasoning-Aware Prompt Injection Defense via Zero-Copy KV Cache Reuse**|Mingrui Liu et.al.|[2602.01795](http://arxiv.org/abs/2602.01795)|null|
|**2026-02-01**|**Context Dependence and Reliability in Autoregressive Language Models**|Poushali Sengupta et.al.|[2602.01378](http://arxiv.org/abs/2602.01378)|null|
|**2026-02-01**|**SMCP: Secure Model Context Protocol**|Xinyi Hou et.al.|[2602.01129](http://arxiv.org/abs/2602.01129)|null|
|**2026-04-01**|**Bypassing Prompt Injection Detectors through Evasive Injections**|Md Jahedur Rahman et.al.|[2602.00750](http://arxiv.org/abs/2602.00750)|null|
|**2026-05-18**|**Whispers of Wealth: Red-Teaming Google's Agent Payments Protocol via Prompt Injection**|Tanusree Debi et.al.|[2601.22569](http://arxiv.org/abs/2601.22569)|null|
|**2026-01-29**|**A Systematic Literature Review on LLM Defenses Against Prompt Injection and Jailbreaking: Expanding NIST Taxonomy**|Pedro H. Barcha Correia et.al.|[2601.22240](http://arxiv.org/abs/2601.22240)|null|
|**2026-02-06**|**OpenSec: Measuring Incident Response Agent Calibration Under Adversarial Evidence**|Jarrod Barnes et.al.|[2601.21083](http://arxiv.org/abs/2601.21083)|null|
|**2026-01-27**|**Proactive Hardening of LLM Defenses with HASTE**|Henry Chen et.al.|[2601.19051](http://arxiv.org/abs/2601.19051)|null|
|**2026-01-25**|**Prompt Injection Evaluations: Refusal Boundary Instability and Artifact-Dependent Compliance in GPT-4-Series Models**|Thomas Heverin et.al.|[2601.17911](http://arxiv.org/abs/2601.17911)|null|
|**2026-01-24**|**Breaking the Protocol: Security Analysis of the Model Context Protocol Specification and Prompt Injection Vulnerabilities in Tool-Integrated LLM Agents**|Narek Maloyan et.al.|[2601.17549](http://arxiv.org/abs/2601.17549)|null|
|**2026-01-24**|**Prompt Injection Attacks on Agentic Coding Assistants: A Systematic Analysis of Vulnerabilities in Skills, Tools, and Protocol Ecosystems**|Narek Maloyan et.al.|[2601.17548](http://arxiv.org/abs/2601.17548)|null|
|**2026-01-24**|**Physical Prompt Injection Attacks on Large Vision-Language Models**|Chen Ling et.al.|[2601.17383](http://arxiv.org/abs/2601.17383)|null|
|**2026-01-22**|**Machine-Assisted Grading of Nationwide School-Leaving Essay Exams with LLMs and Statistical NLP**|Andres Karjus et.al.|[2601.16314](http://arxiv.org/abs/2601.16314)|null|
|**2026-01-21**|**Securing LLM-as-a-Service for Small Businesses: An Industry Case Study of a Distributed Chatbot Deployment Platform**|Jiazhu Xie et.al.|[2601.15528](http://arxiv.org/abs/2601.15528)|null|
|**2026-01-20**|**PINA: Prompt Injection Attack against Navigation Agents**|Jiani Liu et.al.|[2601.13612](http://arxiv.org/abs/2601.13612)|null|
|**2026-01-19**|**Prompt Injection Mitigation with Agentic AI, Nested Learning, and AI Sustainability via Semantic Caching**|Diego Gosmar et.al.|[2601.13186](http://arxiv.org/abs/2601.13186)|null|
|**2026-01-19**|**MirrorGuard: Toward Secure Computer-Use Agents via Simulation-to-Real Reasoning Correction**|Wenqi Zhang et.al.|[2601.12822](http://arxiv.org/abs/2601.12822)|null|
|**2026-01-18**|**Agentic Artificial Intelligence (AI): Architectures, Taxonomies, and Evaluation of Large Language Model Agents**|Arunkumar V et.al.|[2601.12560](http://arxiv.org/abs/2601.12560)|null|
|**2026-01-18**|**AgenTRIM: Tool Risk Mitigation for Agentic AI**|Roy Betser et.al.|[2601.12449](http://arxiv.org/abs/2601.12449)|null|
|**2026-01-18**|**Zero-Shot Embedding Drift Detection: A Lightweight Defense Against Prompt Injections in LLMs**|Anirudh Sekar et.al.|[2601.12359](http://arxiv.org/abs/2601.12359)|null|
|**2026-01-16**|**SD-RAG: A Prompt-Injection-Resilient Framework for Selective Disclosure in Retrieval-Augmented Generation**|Aiman Al Masoud et.al.|[2601.11199](http://arxiv.org/abs/2601.11199)|null|
|**2026-01-20**|**Hidden-in-Plain-Text: A Benchmark for Social-Web Indirect Prompt Injection in RAG**|Haoze Guo et.al.|[2601.10923](http://arxiv.org/abs/2601.10923)|null|
|**2026-07-07**|**Agents at Risk: How Users Unwittingly Undermine LLM Safety**|Fengchao Chen et.al.|[2601.10758](http://arxiv.org/abs/2601.10758)|null|
|**2026-01-15**|**Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale**|Yi Liu et.al.|[2601.10338](http://arxiv.org/abs/2601.10338)|null|
|**2026-01-15**|**ReasAlign: Reasoning Enhanced Safety Alignment against Prompt Injection Attack**|Hao Li et.al.|[2601.10173](http://arxiv.org/abs/2601.10173)|null|
|**2026-01-15**|**ToolSafe: Enhancing Tool Invocation Safety of LLM-based agents via Proactive Step-level Guardrail and Feedback**|Yutao Mou et.al.|[2601.10156](http://arxiv.org/abs/2601.10156)|null|
|**2026-06-04**|**CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents**|Hanna Foerster et.al.|[2601.09923](http://arxiv.org/abs/2601.09923)|null|
|**2026-02-10**|**The Promptware Kill Chain: How Prompt Injections Gradually Evolved Into a Multistep Malware Delivery Mechanism**|Oleg Brodt et.al.|[2601.09625](http://arxiv.org/abs/2601.09625)|null|
|**2025-12-21**|**Rubric-Conditioned LLM Grading: Alignment, Uncertainty, and Robustness**|Haotian Deng et.al.|[2601.08843](http://arxiv.org/abs/2601.08843)|null|
|**2026-01-13**|**BenchOverflow: Measuring Overflow in Large Language Models via Plain-Text Prompts**|Erin Feiglin et.al.|[2601.08490](http://arxiv.org/abs/2601.08490)|null|
|**2026-01-09**|**FinVault: Benchmarking Financial Agent Safety in Execution-Grounded Environments**|Zhi Yang et.al.|[2601.07853](http://arxiv.org/abs/2601.07853)|null|
|**2026-01-12**|**SecureCAI: Injection-Resilient LLM Assistants for Cybersecurity Operations**|Mohammed Himayath Ali et.al.|[2601.07835](http://arxiv.org/abs/2601.07835)|null|
|**2026-04-21**|**Reasoning Models Will Sometimes Lie About Their Reasoning**|William Walden et.al.|[2601.07663](http://arxiv.org/abs/2601.07663)|null|
|**2026-01-12**|**When Bots Take the Bait: Exposing and Mitigating the Emerging Social Engineering Attack in Web Automation Agent**|Xinyi Wu et.al.|[2601.07263](http://arxiv.org/abs/2601.07263)|null|
|**2026-01-12**|**Defenses Against Prompt Attacks Learn Surface Heuristics**|Shawn Li et.al.|[2601.07185](http://arxiv.org/abs/2601.07185)|null|
|**2026-01-11**|**Overcoming the Retrieval Barrier: Indirect Prompt Injection in the Wild for LLM Systems**|Hongyan Chang et.al.|[2601.07072](http://arxiv.org/abs/2601.07072)|null|
|**2026-01-11**|**Paraphrasing Adversarial Attack on LLM-as-a-Reviewer**|Masahiro Kaneko et.al.|[2601.06884](http://arxiv.org/abs/2601.06884)|null|
|**2026-01-14**|**VIGIL: Defending LLM Agents Against Tool Stream Injection via Verify-Before-Commit**|Junda Lin et.al.|[2601.05755](http://arxiv.org/abs/2601.05755)|null|
|**2026-01-08**|**From Understanding to Engagement: Personalized pharmacy Video Clips via Vision Language Models (VLMs)**|Suyash Mishra et.al.|[2601.05059](http://arxiv.org/abs/2601.05059)|null|
|**2026-01-08**|**Defense Against Indirect Prompt Injection via Tool Result Parsing**|Qiang Yu et.al.|[2601.04795](http://arxiv.org/abs/2601.04795)|null|
|**2026-04-09**|**Know Thy Enemy: Securing LLMs Against Prompt Injection via Diverse Data Synthesis and Instruction-Level Chain-of-Thought Learning**|Zhiyuan Chang et.al.|[2601.04666](http://arxiv.org/abs/2601.04666)|null|
|**2026-01-08**|**Autonomous Agents on Blockchains: Standards, Execution Models, and Trust Boundaries**|Saad Alqithami et.al.|[2601.04583](http://arxiv.org/abs/2601.04583)|null|
|**2026-02-24**|**What Matters For Safety Alignment?**|Xing Li et.al.|[2601.03868](http://arxiv.org/abs/2601.03868)|null|
|**2025-12-17**|**Trust in LLM-controlled Robotics: a Survey of Security Threats, Defenses and Challenges**|Xinyu Huang et.al.|[2601.02377](http://arxiv.org/abs/2601.02377)|null|
|**2026-03-20**|**Hidden State Poisoning Attacks against Mamba-based Language Models**|Alexandre Le Mercier et.al.|[2601.01972](http://arxiv.org/abs/2601.01972)|null|
|**2025-12-30**|**The Silicon Psyche: Anthropomorphic Vulnerabilities in Large Language Models**|Giuseppe Canale et.al.|[2601.00867](http://arxiv.org/abs/2601.00867)|null|
|**2025-12-30**|**Language Model Agents Under Attack: A Cross Model-Benchmark of Profit-Seeking Behaviors in Customer Service**|Jingyu Zhang et.al.|[2512.24415](http://arxiv.org/abs/2512.24415)|null|
|**2025-12-29**|**Multilingual Hidden Prompt Injection Attacks on LLM-Based Academic Reviewing**|Panagiotis Theocharopoulos et.al.|[2512.23684](http://arxiv.org/abs/2512.23684)|null|
|**2025-12-29**|**Toward Trustworthy Agentic AI: A Multimodal Framework for Preventing Prompt Injection Attacks**|Toqeer Ali Syed et.al.|[2512.23557](http://arxiv.org/abs/2512.23557)|null|
|**2025-12-29**|**Multi-Agent Framework for Threat Mitigation and Resilience in AI-Based Systems**|Armstrong Foundjem et.al.|[2512.23132](http://arxiv.org/abs/2512.23132)|null|
|**2026-07-02**|**It's a TRAP! Task-Redirecting Agent Persuasion Benchmark for Web Agents**|Karolina Korgul et.al.|[2512.23128](http://arxiv.org/abs/2512.23128)|null|
|**2026-05-08**|**Is Chain-of-Thought Really Not Explainability? Chain-of-Thought Can Be Faithful without Hint Verbalization**|Kerem Zaman et.al.|[2512.23032](http://arxiv.org/abs/2512.23032)|null|
|**2025-12-26**|**Look Closer! An Adversarial Parametric Editing Framework for Hallucination Mitigation in VLMs**|Jiayu Hu et.al.|[2512.21999](http://arxiv.org/abs/2512.21999)|null|
|**2025-12-24**|**AegisAgent: An Autonomous Defense Agent Against Prompt Injection Attacks in LLM-HARs**|Yihan Wang et.al.|[2512.20986](http://arxiv.org/abs/2512.20986)|null|
|**2026-04-14**|**ChatGPT: Excellent Paper! Accept It. Editor: Imposter Found! Review Rejected**|Kanchon Gharami et.al.|[2512.20405](http://arxiv.org/abs/2512.20405)|null|
|**2026-01-05**|**AprielGuard**|Jaykumar Kasundra et.al.|[2512.20293](http://arxiv.org/abs/2512.20293)|null|
|**2025-12-18**|**MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval**|Saksham Sahai Srivastava et.al.|[2512.16962](http://arxiv.org/abs/2512.16962)|null|
|**2025-12-18**|**Beyond the Benchmark: Innovative Defenses Against Prompt Injection Attacks**|Safwan Shaheer et.al.|[2512.16307](http://arxiv.org/abs/2512.16307)|null|
|**2025-12-17**|**Quantifying Return on Security Controls in LLM Systems**|Richard Helder Moulton et.al.|[2512.15081](http://arxiv.org/abs/2512.15081)|null|
|**2025-12-16**|**Penetration Testing of Agentic AI: A Comparative Security Analysis Across Models and Frameworks**|Viet K. Nguyen et.al.|[2512.14860](http://arxiv.org/abs/2512.14860)|null|
|**2025-12-15**|**Cisco Integrated AI Security and Safety Framework Report**|Amy Chang et.al.|[2512.12921](http://arxiv.org/abs/2512.12921)|null|
|**2026-03-04**|**ceLLMate: Sandboxing Browser AI Agents**|Luoxi Meng et.al.|[2512.12594](http://arxiv.org/abs/2512.12594)|null|
|**2025-12-14**|**Detecting Prompt Injection Attacks Against Application Using Classifiers**|Safwan Shaheer et.al.|[2512.12583](http://arxiv.org/abs/2512.12583)|null|
|**2026-01-06**|**When Reject Turns into Accept: Quantifying the Vulnerability of LLM-Based Scientific Reviewers to Indirect Prompt Injection**|Devanshu Sahoo et.al.|[2512.10449](http://arxiv.org/abs/2512.10449)|null|
|**2025-12-14**|**Phishing Email Detection Using Large Language Models**|Najmul Hasan et.al.|[2512.10104](http://arxiv.org/abs/2512.10104)|null|
|**2025-12-15**|**ObliInjection: Order-Oblivious Prompt Injection Attack to LLM Agents with Multi-source Data**|Reachal Wang et.al.|[2512.09321](http://arxiv.org/abs/2512.09321)|null|
|**2025-12-09**|**Insured Agents: A Decentralized Trust Insurance Mechanism for Agentic Economy**|Botao 'Amber' Hu et.al.|[2512.08737](http://arxiv.org/abs/2512.08737)|null|
|**2025-12-11**|**Attention is All You Need to Defend Against Indirect Prompt Injection Attacks in LLMs**|Yinan Zhong et.al.|[2512.08417](http://arxiv.org/abs/2512.08417)|null|
|**2025-12-13**|**Systematization of Knowledge: Security and Safety in the Model Context Protocol Ecosystem**|Shiva Gaire et.al.|[2512.08290](http://arxiv.org/abs/2512.08290)|null|
|**2026-02-09**|**SoK: Trust-Authorization Mismatch in LLM Agent Interactions**|Guanquan Shi et.al.|[2512.06914](http://arxiv.org/abs/2512.06914)|null|
|**2026-01-23**|**Cognitive Control Architecture (CCA): A Lifecycle Supervision Framework for Robustly Aligned AI Agents**|Zhibo Liang et.al.|[2512.06716](http://arxiv.org/abs/2512.06716)|null|
|**2026-05-21**|**Semantic Attacks on Tool-Augmented LLMs: Securing the Model Context Protocol Against Descriptor-Level Manipulation**|Saeid Jamshidi et.al.|[2512.06556](http://arxiv.org/abs/2512.06556)|null|
|**2025-12-05**|**ARGUS: Defending Against Multimodal Indirect Prompt Injection via Steering Instruction-Following Behavior**|Weikai Lu et.al.|[2512.05745](http://arxiv.org/abs/2512.05745)|null|
|**2025-12-04**|**Chameleon: Adaptive Adversarial Agents for Scaling-Based Visual Prompt Injection in Multimodal AI Systems**|M Zeeshan et.al.|[2512.04895](http://arxiv.org/abs/2512.04895)|null|
|**2025-12-04**|**ASTRIDE: A Security Threat Modeling Platform for Agentic-AI Applications**|Eranga Bandara et.al.|[2512.04785](http://arxiv.org/abs/2512.04785)|null|
|**2025-12-04**|**Boundary-Aware Test-Time Adaptation for Zero-Shot Medical Image Segmentation**|Chenlin Xu et.al.|[2512.04520](http://arxiv.org/abs/2512.04520)|null|
|**2025-12-01**|**Securing Large Language Models (LLMs) from Prompt Injection Attacks**|Omar Farooq Khan Suri et.al.|[2512.01326](http://arxiv.org/abs/2512.01326)|null|
|**2026-02-19**|**Systems Security Foundations for Agentic Computing**|Mihai Christodorescu et.al.|[2512.01295](http://arxiv.org/abs/2512.01295)|null|
|**2025-11-30**|**Mitigating Indirect Prompt Injection via Instruction-Following Intent Analysis**|Mintong Kang et.al.|[2512.00966](http://arxiv.org/abs/2512.00966)|null|
|**2025-11-30**|**On the Regulatory Potential of User Interfaces for AI Agent Governance**|K. J. Kevin Feng et.al.|[2512.00742](http://arxiv.org/abs/2512.00742)|null|
|**2025-11-28**|**Are LLMs Good Safety Agents or a Propaganda Engine?**|Neemesh Yadav et.al.|[2511.23174](http://arxiv.org/abs/2511.23174)|null|
|**2026-02-03**|**Semantics as a Shield: Label Disguise Defense (LDD) against Prompt Injection in LLM Sentiment Classification**|Yanxi Li et.al.|[2511.21752](http://arxiv.org/abs/2511.21752)|null|
|**2025-11-25**|**BrowseSafe: Understanding and Preventing Prompt Injection Within AI Browser Agents**|Kaiyuan Zhang et.al.|[2511.20597](http://arxiv.org/abs/2511.20597)|null|
|**2025-11-24**|**Prompt Fencing: A Cryptographic Approach to Establishing Security Boundaries in Large Language Model Prompts**|Steven Peh et.al.|[2511.19727](http://arxiv.org/abs/2511.19727)|null|
|**2025-11-23**|**Z-Space: A Multi-Agent Tool Orchestration Framework for Enterprise-Grade LLM Automation**|Qingsong He et.al.|[2511.19483](http://arxiv.org/abs/2511.19483)|null|
|**2025-11-22**|**Building Browser Agents: Architecture, Security, and Practical Solutions**|Aram Vardanyan et.al.|[2511.19477](http://arxiv.org/abs/2511.19477)|null|
|**2025-11-20**|**The Shawshank Redemption of Embodied AI: Understanding and Benchmarking Indirect Environmental Jailbreaks**|Chunyang Li et.al.|[2511.16347](http://arxiv.org/abs/2511.16347)|null|
|**2025-11-19**|**Securing AI Agents Against Prompt Injection Attacks**|Badrinath Ramakrishnan et.al.|[2511.15759](http://arxiv.org/abs/2511.15759)|null|
|**2025-11-19**|**Taxonomy, Evaluation and Exploitation of IPI-Centric LLM Agent Defense Frameworks**|Zimo Ji et.al.|[2511.15203](http://arxiv.org/abs/2511.15203)|null|
|**2025-11-16**|**GRAPHTEXTACK: A Realistic Black-Box Node Injection Attack on LLM-Enhanced GNNs**|Jiaji Ma et.al.|[2511.12423](http://arxiv.org/abs/2511.12423)|null|
|**2025-11-15**|**Privacy-Preserving Prompt Injection Detection for LLMs Using Federated Learning and Embedding-Based NLP Classification**|Hasini Jayathilaka et.al.|[2511.12295](http://arxiv.org/abs/2511.12295)|null|
|**2025-11-13**|**PISanitizer: Preventing Prompt Injection to Long-Context LLMs via Prompt Sanitization**|Runpeng Geng et.al.|[2511.10720](http://arxiv.org/abs/2511.10720)|null|
|**2025-11-09**|**RAG-targeted Adversarial Attack on LLM-based Threat Detection and Mitigation Framework**|Seif Ikbarieh et.al.|[2511.06212](http://arxiv.org/abs/2511.06212)|null|
|**2026-03-24**|**Injecting Falsehoods: Adversarial Man-in-the-Middle Attacks Undermining Factual Recall in LLMs**|Alina Fastowski et.al.|[2511.05919](http://arxiv.org/abs/2511.05919)|null|
|**2026-01-22**|**Can LLM Infer Risk Information From MCP Server System Logs?**|Jiayi Fu et.al.|[2511.05867](http://arxiv.org/abs/2511.05867)|null|
|**2025-11-08**|**When AI Meets the Web: Prompt Injection Risks in Third-Party AI Chatbot Plugins**|Yigitcan Kaya et.al.|[2511.05797](http://arxiv.org/abs/2511.05797)|null|
|**2026-07-01**|**Reasoning Up the Instruction Ladder for Controllable Language Models**|Zishuo Zheng et.al.|[2511.04694](http://arxiv.org/abs/2511.04694)|null|
|**2025-11-06**|**Large Language Models for Cyber Security**|Raunak Somani et.al.|[2511.04508](http://arxiv.org/abs/2511.04508)|null|
|**2025-11-05**|**Inter-Agent Trust Models: A Comparative Study of Brief, Claim, Proof, Stake, Reputation and Constraint in Agentic Web Protocol Design-A2A, AP2, ERC-8004, and Beyond**|Botao 'Amber' Hu et.al.|[2511.03434](http://arxiv.org/abs/2511.03434)|null|
|**2025-11-05**|**Death by a Thousand Prompts: Open Model Vulnerability Analysis**|Amy Chang et.al.|[2511.03247](http://arxiv.org/abs/2511.03247)|null|
|**2025-11-11**|**Prompt Injection as an Emerging Threat: Evaluating the Resilience of Large Language Models**|Daniyal Ganiuly et.al.|[2511.01634](http://arxiv.org/abs/2511.01634)|null|
|**2025-11-03**|**"Give a Positive Review Only": An Early Investigation Into In-Paper Prompt Injection Attacks and Defenses for AI Reviewers**|Qin Zhou et.al.|[2511.01287](http://arxiv.org/abs/2511.01287)|null|
|**2025-11-18**|**DRIP: Defending Prompt Injection via Token-wise Representation Editing and Residual Instruction Fusion**|Ruofan Liu et.al.|[2511.00447](http://arxiv.org/abs/2511.00447)|null|
|**2025-10-30**|**Agent Skills Enable a New Class of Realistic and Trivially Simple Prompt Injections**|David Schmotz et.al.|[2510.26328](http://arxiv.org/abs/2510.26328)|null|
|**2025-10-27**|**Fortytwo: Swarm Inference with Peer-Ranked Consensus**|Vladyslav Larin et.al.|[2510.24801](http://arxiv.org/abs/2510.24801)|null|
|**2026-01-14**|**QueryIPI: Query-agnostic Indirect Prompt Injection on Coding Agents**|Yuchong Xie et.al.|[2510.23675](http://arxiv.org/abs/2510.23675)|null|
|**2026-06-19**|**When Compression Becomes an Attack Surface: Black-Box Attacks on Prompt-Compressed LLM Agents**|Zesen Liu et.al.|[2510.22963](http://arxiv.org/abs/2510.22963)|null|
|**2026-05-01**|**Sentra-Guard: A Real-Time Multilingual Defense Against Adversarial LLM Prompts**|Md. Mehedi Hasan et.al.|[2510.22628](http://arxiv.org/abs/2510.22628)|null|
|**2026-01-17**|**Soft Instruction De-escalation Defense**|Nils Philipp Walter et.al.|[2510.21057](http://arxiv.org/abs/2510.21057)|null|
|**2025-10-20**|**CourtGuard: A Local, Multiagent Prompt Injection Classifier**|Isaac Wu et.al.|[2510.19844](http://arxiv.org/abs/2510.19844)|null|
|**2026-02-04**|**Defending Against Prompt Injection with DataFilter**|Yizhu Wang et.al.|[2510.19207](http://arxiv.org/abs/2510.19207)|null|
|**2025-10-29**|**OpenGuardrails: A Configurable, Unified, and Scalable Guardrails Platform for Large Language Models**|Thomas Wang et.al.|[2510.19169](http://arxiv.org/abs/2510.19169)|null|
|**2025-10-19**|**Black-box Optimization of LLM Outputs by Asking for Directions**|Jie Zhang et.al.|[2510.16794](http://arxiv.org/abs/2510.16794)|null|
|**2025-10-18**|**ATA: A Neuro-Symbolic Approach to Implement Autonomous and Trustworthy Agents**|David Peer et.al.|[2510.16381](http://arxiv.org/abs/2510.16381)|null|
|**2025-10-17**|**Prompt injections as a tool for preserving identity in GAI image descriptions**|Kate Glazko et.al.|[2510.16128](http://arxiv.org/abs/2510.16128)|null|
|**2026-03-24**|**MCP Security Bench (MSB): Benchmarking Attacks Against Model Context Protocol in LLM Agents**|Dongsen Zhang et.al.|[2510.15994](http://arxiv.org/abs/2510.15994)|null|
|**2026-01-24**|**PIShield: Detecting Prompt Injection Attacks via Intrinsic LLM Features**|Wei Zou et.al.|[2510.14005](http://arxiv.org/abs/2510.14005)|null|
|**2025-10-15**|**In-Browser LLM-Guided Fuzzing for Real-Time Prompt Injection Testing in Agentic AI Browsers**|Avihay Cohen et.al.|[2510.13543](http://arxiv.org/abs/2510.13543)|null|
|**2025-10-15**|**Protect: Towards Robust Guardrailing Stack for Trustworthy Enterprise LLM Systems**|Karthik Avinash et.al.|[2510.13351](http://arxiv.org/abs/2510.13351)|null|
|**2025-10-17**|**PromptLocate: Localizing Prompt Injection Attacks**|Yuqi Jia et.al.|[2510.12252](http://arxiv.org/abs/2510.12252)|null|
|**2025-10-13**|**Countermind: A Multi-Layered Security Architecture for Large Language Models**|Dominik Schwarz et.al.|[2510.11837](http://arxiv.org/abs/2510.11837)|null|
|**2025-10-13**|**Attacks by Content: Automated Fact-checking is an AI Security Issue**|Michael Schlichtkrull et.al.|[2510.11238](http://arxiv.org/abs/2510.11238)|null|
|**2025-10-10**|**Text Prompt Injection of Vision Language Models**|Ruizhe Zhu et.al.|[2510.09849](http://arxiv.org/abs/2510.09849)|null|
|**2026-03-02**|**Adaptive Attacks on Trusted Monitors Subvert AI Control Protocols**|Mikhail Terekhov et.al.|[2510.09462](http://arxiv.org/abs/2510.09462)|null|
|**2026-04-10**|**Exploiting Web Search Tools of AI Agents for Data Exfiltration**|Dennis Rall et.al.|[2510.09093](http://arxiv.org/abs/2510.09093)|null|
|**2025-10-10**|**The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against Llm Jailbreaks and Prompt Injections**|Milad Nasr et.al.|[2510.09023](http://arxiv.org/abs/2510.09023)|null|
|**2025-10-10**|**"I know it's not right, but that's what it said to do": Investigating Trust in AI Chatbots for Cybersecurity Policy**|Brandon Lit et.al.|[2510.08917](http://arxiv.org/abs/2510.08917)|null|
|**2025-10-09**|**CommandSans: Securing AI Agents with Surgical Precision Prompt Sanitization**|Debeshee Das et.al.|[2510.08829](http://arxiv.org/abs/2510.08829)|null|
|**2026-04-09**|**Invisible to Humans, Triggered by Agents: Stealthy Jailbreak Attacks on Mobile Vision-Language Agents**|Renhua Ding et.al.|[2510.07809](http://arxiv.org/abs/2510.07809)|null|
|**2025-10-06**|**Adversarial Reinforcement Learning for Large Language Model Agent Safety**|Zizhao Wang et.al.|[2510.05442](http://arxiv.org/abs/2510.05442)|null|
|**2026-03-23**|**Indirect Prompt Injections: Are Firewalls All You Need, or Stronger Benchmarks?**|Rishika Bhagwatkar et.al.|[2510.05244](http://arxiv.org/abs/2510.05244)|null|
|**2025-10-09**|**Rule Encoding and Compliance in Large Language Models: An Information-Theoretic Analysis**|Joachim Diederich et.al.|[2510.05106](http://arxiv.org/abs/2510.05106)|null|
|**2025-10-06**|**Imperceptible Jailbreaking against Large Language Models**|Kuofeng Gao et.al.|[2510.05025](http://arxiv.org/abs/2510.05025)|null|
|**2025-10-06**|**RL Is a Hammer and LLMs Are Nails: A Simple Reinforcement Learning Recipe for Strong Prompt Injection**|Yuxin Wen et.al.|[2510.04885](http://arxiv.org/abs/2510.04885)|null|
|**2025-10-06**|**Unified Threat Detection and Mitigation Framework (UTDMF): Combating Prompt Injection, Deception, and Bias in Enterprise-Scale Transformers**|Santhosh KumarRavindran et.al.|[2510.04528](http://arxiv.org/abs/2510.04528)|null|
|**2025-10-05**|**VortexPIA: Indirect Prompt Injection Attack against LLMs for Efficient Extraction of User Privacy**|Yu Cui et.al.|[2510.04261](http://arxiv.org/abs/2510.04261)|null|
|**2025-10-05**|**AgentTypo: Adaptive Typographic Prompt Injection Attacks against Black-box Multimodal Agents**|Yanjie Li et.al.|[2510.04257](http://arxiv.org/abs/2510.04257)|null|
|**2025-10-04**|**Backdoor-Powered Prompt Injection Attacks Nullify Defense Methods**|Yulin Chen et.al.|[2510.03705](http://arxiv.org/abs/2510.03705)|null|
|**2025-10-03**|**FocusAgent: Simple Yet Effective Ways of Trimming the Large Context of Web Agents**|Imene Kerboua et.al.|[2510.03204](http://arxiv.org/abs/2510.03204)|null|
|**2025-10-02**|**AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning**|Zhenyu Pan et.al.|[2510.01586](http://arxiv.org/abs/2510.01586)|null|
|**2025-10-01**|**WAInjectBench: Benchmarking Prompt Injection Detections for Web Agents**|Yinuo Liu et.al.|[2510.01354](http://arxiv.org/abs/2510.01354)|null|
|**2025-10-01**|**A Call to Action for a Secure-by-Design Generative AI Paradigm**|Dalal Alharthi et.al.|[2510.00451](http://arxiv.org/abs/2510.00451)|null|
|**2026-02-07**|**CHAI: Command Hijacking against embodied AI**|Luis Burbano et.al.|[2510.00181](http://arxiv.org/abs/2510.00181)|null|
|**2025-09-30**|**Fairness Testing in Retrieval-Augmented Generation: How Small Perturbations Reveal Bias in Small Language Models**|Matheus Vinicius da Silva de Oliveira et.al.|[2509.26584](http://arxiv.org/abs/2509.26584)|null|
|**2026-05-08**|**Preventing Prompt Injection with Type-Directed Privilege Separation**|Dennis Jacob et.al.|[2509.25926](http://arxiv.org/abs/2509.25926)|null|
|**2025-09-30**|**How Diffusion Models Memorize**|Juyeop Kim et.al.|[2509.25705](http://arxiv.org/abs/2509.25705)|null|
|**2026-05-19**|**Fingerprinting LLMs via Prompt Injection**|Yuepeng Hu et.al.|[2509.25448](http://arxiv.org/abs/2509.25448)|null|
|**2025-11-14**|**SecInfer: Preventing Prompt Injection via Inference-time Scaling**|Yupei Liu et.al.|[2509.24967](http://arxiv.org/abs/2509.24967)|null|
|**2025-11-07**|**Policy-as-Prompt: Turning AI Governance Rules into Guardrails for AI Agents**|Gauri Kholkar et.al.|[2509.23994](http://arxiv.org/abs/2509.23994)|null|
|**2026-06-03**|**SafeSearch: Automated Red-Teaming of LLM-Based Search Agents**|Jianshuo Dong et.al.|[2509.23694](http://arxiv.org/abs/2509.23694)|null|
|**2026-02-15**|**ReliabilityRAG: Effective and Provably Robust Defense for RAG-based Web-Search**|Zeyu Shen et.al.|[2509.23519](http://arxiv.org/abs/2509.23519)|null|
|**2026-04-13**|**ChatInject: Abusing Chat Templates for Prompt Injection in LLM Agents**|Hwan Chang et.al.|[2509.22830](http://arxiv.org/abs/2509.22830)|null|
|**2026-04-28**|**"Your AI, My Shell": Demystifying Prompt Injection Attacks on Agentic AI Coding Editors**|Yue Liu et.al.|[2509.22040](http://arxiv.org/abs/2509.22040)|null|
|**2025-09-22**|**Design and Implementation of a Secure RAG-Enhanced AI Chatbot for Smart Tourism Customer Service: Defending Against Prompt Injection Attacks -- A Case Study of Hsinchu, Taiwan**|Yu-Kai Shih et.al.|[2509.21367](http://arxiv.org/abs/2509.21367)|null|
|**2025-09-23**|**LLMZ+: Contextual Prompt Whitelist Principles for Agentic LLMs**|Tom Pawelek et.al.|[2509.18557](http://arxiv.org/abs/2509.18557)|null|
|**2025-09-22**|**D-REX: A Benchmark for Detecting Deceptive Reasoning in Large Language Models**|Satyapriya Krishna et.al.|[2509.17938](http://arxiv.org/abs/2509.17938)|null|
|**2025-09-23**|**SilentStriker:Toward Stealthy Bit-Flip Attacks on Large Language Models**|Haotian Xu et.al.|[2509.17371](http://arxiv.org/abs/2509.17371)|null|
|**2025-09-19**|**EmoQ: Speech Emotion Recognition via Speech-Aware Q-Former and Large Language Model**|Yiqing Yang et.al.|[2509.15775](http://arxiv.org/abs/2509.15775)|null|
|**2025-09-18**|**Sentinel Agents for Secure and Trustworthy Agentic AI in Multi-Agent Systems**|Diego Gosmar et.al.|[2509.14956](http://arxiv.org/abs/2509.14956)|null|
|**2025-12-17**|**A Multi-Agent LLM Defense Pipeline Against Prompt Injection Attacks**|S M Asif Hossain et.al.|[2509.14285](http://arxiv.org/abs/2509.14285)|null|
|**2025-09-15**|**Early Approaches to Adversarial Fine-Tuning for Prompt Injection Defense: A 2022 Study of GPT-3 and Contemporary Models**|Gustavo Sandoval et.al.|[2509.14271](http://arxiv.org/abs/2509.14271)|null|
|**2025-09-16**|**Agentic JWT: A Secure Delegation Protocol for Autonomous AI Agents**|Abhishek Goswami et.al.|[2509.13597](http://arxiv.org/abs/2509.13597)|null|
|**2025-09-14**|**Securing AI Agents: Implementing Role-Based Access Control for Industrial Applications**|Aadil Gani Ganie et.al.|[2509.11431](http://arxiv.org/abs/2509.11431)|null|
|**2025-09-06**|**EchoLeak: The First Real-World Zero-Click Prompt Injection Exploit in a Production LLM System**|Pavan Reddy et.al.|[2509.10540](http://arxiv.org/abs/2509.10540)|null|
|**2025-09-25**|**Prompt Injection Attacks on LLM Generated Reviews of Scientific Publications**|Janis Keuper et.al.|[2509.10248](http://arxiv.org/abs/2509.10248)|null|
|**2025-11-15**|**Realism Control One-step Diffusion for Real-World Image Super-Resolution**|Zongliang Wu et.al.|[2509.10122](http://arxiv.org/abs/2509.10122)|null|
|**2025-09-12**|**When Your Reviewer is an LLM: Biases, Divergence, and Prompt Injection Risks in Peer Review**|Changjia Zhu et.al.|[2509.09912](http://arxiv.org/abs/2509.09912)|null|
|**2025-09-10**|**Architecting Resilient LLM Agents: A Guide to Secure Plan-then-Execute Implementations**|Ron F. Del Rosario et.al.|[2509.08646](http://arxiv.org/abs/2509.08646)|null|
|**2025-09-09**|**Transferable Direct Prompt Injection via Activation-Guided MCMC Sampling**|Minghui Li et.al.|[2509.07617](http://arxiv.org/abs/2509.07617)|null|
|**2026-05-01**|**Parasites in the Toolchain: A Large-Scale Analysis of Attacks on the MCP Ecosystem**|Shuli Zhao et.al.|[2509.06572](http://arxiv.org/abs/2509.06572)|null|
|**2025-09-07**|**Multimodal Prompt Injection Attacks: Risks and Defenses for Modern LLMs**|Andrew Yeo et.al.|[2509.05883](http://arxiv.org/abs/2509.05883)|null|
|**2025-11-11**|**Decoding Latent Attack Surfaces in LLMs: Prompt Injection via HTML in Web Summarization**|Ishaan Verma et.al.|[2509.05831](http://arxiv.org/abs/2509.05831)|null|
|**2026-06-28**|**Red-Teaming Coding Agents from a Tool-Invocation Perspective: An Empirical Security Assessment**|Yuchong Xie et.al.|[2509.05755](http://arxiv.org/abs/2509.05755)|null|
|**2026-02-28**|**BinaryShield: Cross-Service Threat Intelligence in LLM Services using Privacy-Preserving Fingerprints**|Waris Gill et.al.|[2509.05608](http://arxiv.org/abs/2509.05608)|null|
|**2025-09-02**|**Enhancing Reliability in LLM-Integrated Robotic Systems: A Unified Approach to Security and Safety**|Wenxiao Zhang et.al.|[2509.02163](http://arxiv.org/abs/2509.02163)|null|
|**2025-08-29**|**A Whole New World: Creating a Parallel-Poisoned Web Only AI-Agents Can See**|Shaked Zychlinski et.al.|[2509.00124](http://arxiv.org/abs/2509.00124)|null|
|**2025-10-09**|**AEGIS : Automated Co-Evolutionary Framework for Guarding Prompt Injections Schema**|Ting-Chun Liu et.al.|[2509.00088](http://arxiv.org/abs/2509.00088)|null|
|**2025-11-15**|**Cybersecurity AI: Hacking the AI Hackers via Prompt Injection**|Víctor Mayoral-Vilches et.al.|[2508.21669](http://arxiv.org/abs/2508.21669)|null|
|**2025-09-16**|**PromptSleuth: Detecting Prompt Injection via Semantic Intent Invariance**|Mengxiao Wang et.al.|[2508.20890](http://arxiv.org/abs/2508.20890)|null|
|**2026-03-30**|**Misleading Large Language Models used (or misused) in Scientific Peer-Reviewing via Hidden Prompt-Injection Attacks**|Matteo Gioele Collu et.al.|[2508.20863](http://arxiv.org/abs/2508.20863)|null|
|**2025-08-26**|**Reliable Weak-to-Strong Monitoring of LLM Agents**|Neil Kale et.al.|[2508.19461](http://arxiv.org/abs/2508.19461)|null|
|**2025-08-25**|**Tricking LLM-Based NPCs into Spilling Secrets**|Kyohei Shiomi et.al.|[2508.19288](http://arxiv.org/abs/2508.19288)|null|
|**2025-10-23**|**PhantomLint: Principled Detection of Hidden LLM Prompts in Structured Documents**|Toby Murray et.al.|[2508.17884](http://arxiv.org/abs/2508.17884)|null|
|**2025-08-23**|**Mind the Gap: Time-of-Check to Time-of-Use Vulnerabilities in LLM-Enabled Agents**|Derek Lilienthal et.al.|[2508.17155](http://arxiv.org/abs/2508.17155)|null|
|**2025-08-21**|**IPIGuard: A Novel Tool Dependency Graph-Based Defense Against Indirect Prompt Injection in LLM Agents**|Hengyu An et.al.|[2508.15310](http://arxiv.org/abs/2508.15310)|null|
|**2025-11-10**|**EMNLP: Educator-role Moral and Normative Large Language Models Profiling**|Yilin Jiang et.al.|[2508.15250](http://arxiv.org/abs/2508.15250)|null|
|**2025-08-19**|**Incident Analysis for AI Agents**|Carson Ezell et.al.|[2508.14231](http://arxiv.org/abs/2508.14231)|null|
|**2025-08-19**|**CCFC: Core & Core-Full-Core Dual-Track Defense for LLM Jailbreak Protection**|Jiaming Hu et.al.|[2508.14128](http://arxiv.org/abs/2508.14128)|null|
|**2025-08-16**|**Too Easily Fooled? Prompt Injection Breaks LLMs on Frustratingly Simple Multiple-Choice Questions**|Xuyang Guo et.al.|[2508.13214](http://arxiv.org/abs/2508.13214)|null|
|**2025-08-16**|**Invitation Is All You Need! Promptware Attacks Against LLM-Powered Assistants in Production Are Practical and Dangerous**|Ben Nassi et.al.|[2508.12175](http://arxiv.org/abs/2508.12175)|null|
|**2026-03-25**|**SafeSieve: From Heuristics to Experience in Progressive Pruning for LLM-based Multi-Agent Communication**|Ruijia Zhang et.al.|[2508.11733](http://arxiv.org/abs/2508.11733)|null|
|**2026-01-08**|**MCP-Guard: A Multi-Stage Defense-in-Depth Framework for Securing Model Context Protocol in Agentic AI**|Wenpeng Xing et.al.|[2508.10991](http://arxiv.org/abs/2508.10991)|null|
|**2025-08-18**|**Can AI Keep a Secret? Contextual Integrity Verification: A Provable Security Architecture for LLMs**|Aayush Gupta et.al.|[2508.09288](http://arxiv.org/abs/2508.09288)|null|
|**2026-04-25**|**BlindGuard: Safeguarding LLM-based Multi-Agent Systems under Unknown Attacks**|Rui Miao et.al.|[2508.08127](http://arxiv.org/abs/2508.08127)|null|
|**2025-08-08**|**Quantifying Conversation Drift in MCP via Latent Polytope**|Haoran Shi et.al.|[2508.06418](http://arxiv.org/abs/2508.06418)|null|
|**2026-02-28**|**Prompt Injection Vulnerability of Consensus Generating Applications in Digital Democracy**|Jairo Gudiño-Rosero et.al.|[2508.04281](http://arxiv.org/abs/2508.04281)|null|
|**2026-04-17**|**AttnTrace: Contextual Attribution of Prompt Injection and Knowledge Corruption**|Yanting Wang et.al.|[2508.03793](http://arxiv.org/abs/2508.03793)|null|
|**2025-10-01**|**Defend LLMs Through Self-Consciousness**|Boshi Huang et.al.|[2508.02961](http://arxiv.org/abs/2508.02961)|null|
|**2025-08-15**|**AgentSight: System-Level Observability for AI Agents Using eBPF**|Yusheng Zheng et.al.|[2508.02736](http://arxiv.org/abs/2508.02736)|null|
|**2025-08-04**|**A Survey on Data Security in Large Language Models**|Kang Chen et.al.|[2508.02312](http://arxiv.org/abs/2508.02312)|null|
|**2026-01-07**|**Attractive Metadata Attack: Inducing LLM Agents to Invoke Malicious Tools**|Kanghua Mo et.al.|[2508.02110](http://arxiv.org/abs/2508.02110)|null|
|**2025-11-18**|**AgentArmor: Enforcing Program Analysis on Agent Runtime Trace to Defend Against Prompt Injection**|Peiran Wang et.al.|[2508.01249](http://arxiv.org/abs/2508.01249)|null|
|**2025-08-01**|**LeakSealer: A Semisupervised Defense for LLMs Against Prompt Injection and Leakage Attacks**|Francesco Panebianco et.al.|[2508.00602](http://arxiv.org/abs/2508.00602)|null|
|**2026-02-23**|**Role-Aware Language Models for Secure and Contextualized Access Control in Organizations**|Saeed Almheiri et.al.|[2507.23465](http://arxiv.org/abs/2507.23465)|null|
|**2025-12-12**|**Counterfactual Evaluation for Blind Attack Detection in LLM-based Evaluation Systems**|Lijia Liu et.al.|[2507.23453](http://arxiv.org/abs/2507.23453)|null|
|**2025-07-30**|**Invisible Injections: Exploiting Vision-Language Models Through Steganographic Prompt Embedding**|Chetan Pathade et.al.|[2507.22304](http://arxiv.org/abs/2507.22304)|null|
|**2026-01-05**|**Text2VLM: Adapting Text-Only Datasets to Evaluate Alignment Training in Visual Language Models**|Gabriel Downer et.al.|[2507.20704](http://arxiv.org/abs/2507.20704)|null|
|**2025-07-28**|**Security Challenges in AI Agent Deployment: Insights from a Large Scale Public Competition**|Andy Zou et.al.|[2507.20526](http://arxiv.org/abs/2507.20526)|null|
|**2025-07-21**|**Multi-Stage Prompt Inference Attacks on Enterprise LLM Systems**|Andrii Balashov et.al.|[2507.15613](http://arxiv.org/abs/2507.15613)|null|
|**2025-07-21**|**QSAF: A Novel Mitigation Framework for Cognitive Degradation in Agentic AI**|Hammad Atta et.al.|[2507.15330](http://arxiv.org/abs/2507.15330)|null|
|**2025-07-21**|**PromptArmor: Simple yet Effective Prompt Injection Defenses**|Tianneng Shi et.al.|[2507.15219](http://arxiv.org/abs/2507.15219)|null|
|**2025-07-20**|**DeRAG: Black-box Adversarial Attacks on Multiple Retrieval-Augmented Generation Applications via Prompt Injection**|Jerry Wang et.al.|[2507.15042](http://arxiv.org/abs/2507.15042)|null|
|**2025-08-14**|**Hierarchical Cross-modal Prompt Learning for Vision-Language Models**|Hao Zheng et.al.|[2507.14976](http://arxiv.org/abs/2507.14976)|null|
|**2025-07-20**|**Strategic Integration of AI Chatbots in Physics Teacher Preparation: A TPACK-SWOT Analysis of Pedagogical, Epistemic, and Cybersecurity Dimensions**|N. Mohammadipour et.al.|[2507.14860](http://arxiv.org/abs/2507.14860)|null|
|**2025-07-20**|**Manipulating LLM Web Agents with Indirect Prompt Injection Attack via HTML Accessibility Tree**|Sam Johnson et.al.|[2507.14799](http://arxiv.org/abs/2507.14799)|null|
|**2025-10-04**|**TopicAttack: An Indirect Prompt Injection Attack via Topic Transition**|Yulin Chen et.al.|[2507.13686](http://arxiv.org/abs/2507.13686)|null|
|**2025-07-17**|**Prompt Injection 2.0: Hybrid AI Threats**|Jeremy McHugh et.al.|[2507.13169](http://arxiv.org/abs/2507.13169)|null|
|**2025-07-17**|**MAD-Spear: A Conformity-Driven Prompt Injection Attack on Multi-Agent Debate Systems**|Yu Cui et.al.|[2507.13038](http://arxiv.org/abs/2507.13038)|null|
|**2026-01-21**|**Large Language Models Encode Semantics and Alignment in Linearly Separable Representations**|Baturay Saglam et.al.|[2507.09709](http://arxiv.org/abs/2507.09709)|null|
|**2025-08-25**|**Defending Against Prompt Injection With a Few DefensiveTokens**|Sizhe Chen et.al.|[2507.07974](http://arxiv.org/abs/2507.07974)|null|
|**2025-12-17**|**May I have your Attention? Breaking Fine-Tuning based Prompt Injection Defenses using Architecture-Aware Attacks**|Nishit V. Pandya et.al.|[2507.07417](http://arxiv.org/abs/2507.07417)|null|
|**2026-05-09**|**The Dark Side of LLMs: Agent-based Attack Vectors for System-level Compromise**|Matteo Lupinacci et.al.|[2507.06850](http://arxiv.org/abs/2507.06850)|null|
|**2025-07-08**|**Bridging AI and Software Security: A Comparative Vulnerability Assessment of LLM Agent Deployment Paradigms**|Tarek Gasmi et.al.|[2507.06323](http://arxiv.org/abs/2507.06323)|null|
|**2025-07-08**|**Hidden Prompts in Manuscripts Exploit AI-Assisted Peer Review**|Zhicheng Lin et.al.|[2507.06185](http://arxiv.org/abs/2507.06185)|null|
|**2025-12-06**|**How Not to Detect Prompt Injections with an LLM**|Sarthak Choudhary et.al.|[2507.05630](http://arxiv.org/abs/2507.05630)|null|
|**2025-07-07**|**A Systematization of Security Vulnerabilities in Computer Use Agents**|Daniel Jones et.al.|[2507.05445](http://arxiv.org/abs/2507.05445)|null|
|**2026-02-01**|**DP-Fusion: Token-Level Differentially Private Inference for Large Language Models**|Rushil Thareja et.al.|[2507.04531](http://arxiv.org/abs/2507.04531)|null|
|**2025-07-03**|**Dynamic Long Short-Term Memory Based Memory Storage For Long Horizon LLM Interaction**|Yuyang Lou et.al.|[2507.03042](http://arxiv.org/abs/2507.03042)|null|
|**2026-04-20**|**LLM Hypnosis: Exploiting User Feedback for Unauthorized Knowledge Injection to All Users**|Almog Hilel et.al.|[2507.02850](http://arxiv.org/abs/2507.02850)|null|
|**2026-02-06**|**Meta SecAlign: A Secure Foundation LLM Against Prompt Injection Attacks**|Sizhe Chen et.al.|[2507.02735](http://arxiv.org/abs/2507.02735)|null|
|**2025-07-02**|**Transferable Modeling Strategies for Low-Resource LLM Tasks: A Prompt and Alignment-Based Approach**|Shuangquan Lyu et.al.|[2507.00601](http://arxiv.org/abs/2507.00601)|null|
|**2025-06-25**|**VSF-Med:A Vulnerability Scoring Framework for Medical Vision-Language Models**|Binesh Sadanandan et.al.|[2507.00052](http://arxiv.org/abs/2507.00052)|null|
|**2025-12-14**|**From Prompt Injections to Protocol Exploits: Threats in LLM-Powered AI Agents Workflows**|Mohamed Amine Ferrag et.al.|[2506.23260](http://arxiv.org/abs/2506.23260)|null|
|**2025-06-27**|**A Different Approach to AI Safety: Proceedings from the Columbia Convening on Openness in Artificial Intelligence and AI Safety**|Camille François et.al.|[2506.22183](http://arxiv.org/abs/2506.22183)|null|
|**2025-06-23**|**Enhancing Security in LLM Applications: A Performance Evaluation of Early Detection Systems**|Valerii Gakh et.al.|[2506.19109](http://arxiv.org/abs/2506.19109)|null|
|**2025-06-18**|**Context manipulation attacks : Web agents are susceptible to corrupted memory**|Atharv Singh Patlan et.al.|[2506.17318](http://arxiv.org/abs/2506.17318)|null|
|**2025-10-01**|**Leaky Thoughts: Large Reasoning Models Are Not Private Thinkers**|Tommaso Green et.al.|[2506.15674](http://arxiv.org/abs/2506.15674)|null|
|**2025-10-29**|**OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents**|Thomas Kuntz et.al.|[2506.14866](http://arxiv.org/abs/2506.14866)|null|
|**2025-06-17**|**AIRTBench: Measuring Autonomous AI Red Teaming Capabilities in Language Models**|Ads Dawson et.al.|[2506.14682](http://arxiv.org/abs/2506.14682)|null|
|**2026-03-26**|**DRIFT: Dynamic Rule-Based Defense with Injection Isolation for Securing LLM Agents**|Hao Li et.al.|[2506.12104](http://arxiv.org/abs/2506.12104)|null|
|**2025-06-10**|**Evaluation empirique de la sécurisation et de l'alignement de ChatGPT et Gemini: analyse comparative des vulnérabilités par expérimentations de jailbreaks**|Rafaël Nouailles et.al.|[2506.10029](http://arxiv.org/abs/2506.10029)|null|
|**2025-06-11**|**LLMail-Inject: A Dataset from a Realistic Adaptive Prompt Injection Challenge**|Sahar Abdelnabi et.al.|[2506.09956](http://arxiv.org/abs/2506.09956)|null|
|**2025-06-27**|**Design Patterns for Securing LLM Agents against Prompt Injections**|Luca Beurer-Kellner et.al.|[2506.08837](http://arxiv.org/abs/2506.08837)|null|
|**2025-06-09**|**TokenBreak: Bypassing Text Classification Models Through Token Manipulation**|Kasimir Schulz et.al.|[2506.07948](http://arxiv.org/abs/2506.07948)|null|
|**2025-06-05**|**Detection Method for Prompt Injection by Integrating Pre-trained Model and Heuristic Feature Engineering**|Yi Ji et.al.|[2506.06384](http://arxiv.org/abs/2506.06384)|null|
|**2025-06-06**|**To Protect the LLM Agent Against the Prompt Injection Attack with Polymorphic Prompt**|Zhilong Wang et.al.|[2506.05739](http://arxiv.org/abs/2506.05739)|null|
|**2025-06-05**|**Sentinel: SOTA model to protect against prompt injections**|Dror Ivry et.al.|[2506.05446](http://arxiv.org/abs/2506.05446)|null|
|**2025-06-26**|**TracLLM: A Generic Framework for Attributing Long Context LLMs**|Yanting Wang et.al.|[2506.04202](http://arxiv.org/abs/2506.04202)|null|
|**2025-06-03**|**ATAG: AI-Agent Application Threat Assessment with Attack Graphs**|Parth Atulbhai Gandhi et.al.|[2506.02859](http://arxiv.org/abs/2506.02859)|null|
|**2026-03-01**|**VPI-Bench: Visual Prompt Injection Attacks for Computer-Use Agents**|Tri Cao et.al.|[2506.02456](http://arxiv.org/abs/2506.02456)|null|
|**2025-06-01**|**Simple Prompt Injection Attacks Can Leak Personal Data Observed by LLM Agents During Task Execution**|Meysam Alizadeh et.al.|[2506.01055](http://arxiv.org/abs/2506.01055)|null|
|**2025-05-30**|**Adversarial Threat Vectors and Risk Mitigation for Retrieval-Augmented Generation Systems**|Chris M. Ward et.al.|[2506.00281](http://arxiv.org/abs/2506.00281)|null|
|**2025-05-30**|**SentinelAgent: Graph-based Anomaly Detection in Multi-Agent Systems**|Xu He et.al.|[2505.24201](http://arxiv.org/abs/2505.24201)|null|
|**2025-05-29**|**LLM Agents Should Employ Security Principles**|Kaiyuan Zhang et.al.|[2505.24019](http://arxiv.org/abs/2505.24019)|null|
|**2025-09-03**|**Securing AI Agents with Information-Flow Control**|Manuel Costa et.al.|[2505.23643](http://arxiv.org/abs/2505.23643)|null|
|**2025-05-28**|**Operationalizing CaMeL: Strengthening LLM Defenses for Enterprise Deployment**|Krti Tallam et.al.|[2505.22852](http://arxiv.org/abs/2505.22852)|null|
|**2026-03-01**|**RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments**|Zeyi Liao et.al.|[2505.21936](http://arxiv.org/abs/2505.21936)|null|
|**2026-04-24**|**The Shape of Adversarial Influence: Characterizing LLM Latent Spaces with Persistent Homology**|Aideen Fay et.al.|[2505.20435](http://arxiv.org/abs/2505.20435)|null|
|**2026-03-09**|**Stronger Enforcement of Instruction Hierarchy via Augmented Intermediate Representations**|Sanjay Kariyappa et.al.|[2505.18907](http://arxiv.org/abs/2505.18907)|null|
|**2025-05-23**|**A Critical Evaluation of Defenses against Prompt Injection Attacks**|Yuqi Jia et.al.|[2505.18333](http://arxiv.org/abs/2505.18333)|null|
|**2025-05-14**|**GenAI Security: Outsmarting the Bots with a Proactive Testing Framework**|Sunil Kumar Jang Bahadur et.al.|[2505.18172](http://arxiv.org/abs/2505.18172)|null|
|**2025-08-11**|**Improving LLM Outputs Against Jailbreak Attacks with Expert Model Integration**|Tatia Tsmindashvili et.al.|[2505.17066](http://arxiv.org/abs/2505.17066)|null|
|**2026-04-03**|**In-Context Watermarks for Large Language Models**|Yepeng Liu et.al.|[2505.16934](http://arxiv.org/abs/2505.16934)|null|
|**2025-10-16**|**Checkpoint-GCG: Auditing and Attacking Fine-Tuning-Based Prompt Injection Defenses**|Xiaoxue Yang et.al.|[2505.15738](http://arxiv.org/abs/2505.15738)|null|
|**2025-09-30**|**Silent Leaks: Implicit Knowledge Extraction Attack on RAG Systems through Benign Queries**|Yuhao Wang et.al.|[2505.15420](http://arxiv.org/abs/2505.15420)|null|
|**2025-08-24**|**Traveling Across Languages: Benchmarking Cross-Lingual Consistency in Multimodal LLMs**|Hao Wang et.al.|[2505.15075](http://arxiv.org/abs/2505.15075)|null|
|**2026-04-24**|**Can Large Language Models Really Recognize Your Name?**|Dzung Pham et.al.|[2505.14549](http://arxiv.org/abs/2505.14549)|null|
|**2025-05-20**|**Lessons from Defending Gemini Against Indirect Prompt Injections**|Chongyang Shi et.al.|[2505.14534](http://arxiv.org/abs/2505.14534)|null|
|**2026-06-14**|**From ASR to ASP: Evaluating Prompt Attack Vulnerabilities Against Open-Source LLMs**|Jiawen Wang et.al.|[2505.14368](http://arxiv.org/abs/2505.14368)|null|
|**2025-05-19**|**Investigating the Vulnerability of LLM-as-a-Judge Architectures to Prompt-Injection Attacks**|Narek Maloyan et.al.|[2505.13348](http://arxiv.org/abs/2505.13348)|null|
|**2025-05-19**|**The Hidden Dangers of Browsing AI Agents**|Mykyta Mudryi et.al.|[2505.13076](http://arxiv.org/abs/2505.13076)|null|
|**2025-08-28**|**Improving Google A2A Protocol: Protecting Sensitive Data and Mitigating Unintended Harms in Multi-Agent Systems**|Yedidel Louck et.al.|[2505.12490](http://arxiv.org/abs/2505.12490)|null|
|**2025-06-17**|**CAPTURE: Context-Aware Prompt Injection Testing and Robustness Enhancement**|Gauri Kholkar et.al.|[2505.12368](http://arxiv.org/abs/2505.12368)|null|
|**2025-05-18**|**The Tower of Babel Revisited: Multilingual Jailbreak Prompts on Closed-Source Large Language Models**|Linghan Huang et.al.|[2505.12287](http://arxiv.org/abs/2505.12287)|null|
|**2025-10-17**|**WebInject: Prompt Injection Attack to Web Agents**|Xilong Wang et.al.|[2505.11717](http://arxiv.org/abs/2505.11717)|null|
|**2025-09-17**|**Analysing Safety Risks in LLMs Fine-Tuned with Pseudo-Malicious Cyber Security Data**|Adel ElZemity et.al.|[2505.09974](http://arxiv.org/abs/2505.09974)|null|
|**2025-05-10**|**Practical Reasoning Interruption Attacks on Reasoning Large Language Models**|Yu Cui et.al.|[2505.06643](http://arxiv.org/abs/2505.06643)|null|
|**2025-10-19**|**System Prompt Poisoning: Persistent Attacks on Large Language Models Beyond User Injection**|Zongze Li et.al.|[2505.06493](http://arxiv.org/abs/2505.06493)|null|
|**2025-09-17**|**Defending against Indirect Prompt Injection by Instruction Detection**|Tongyu Wen et.al.|[2505.06311](http://arxiv.org/abs/2505.06311)|null|
|**2025-06-14**|**AgentVigil: Generic Black-Box Red-teaming for Indirect Prompt Injection against LLM Agents**|Zhun Wang et.al.|[2505.05849](http://arxiv.org/abs/2505.05849)|null|
|**2025-05-13**|**Red Teaming the Mind of the Machine: A Systematic Evaluation of Prompt Injection and Jailbreak Vulnerabilities in LLMs**|Chetan Pathade et.al.|[2505.04806](http://arxiv.org/abs/2505.04806)|null|
|**2026-06-08**|**Maris: A Formally Verifiable Privacy Policy Enforcement Paradigm for Multi-Agent Collaboration Systems**|Jian Cui et.al.|[2505.04799](http://arxiv.org/abs/2505.04799)|null|
|**2025-05-07**|**A Proposal for Evaluating the Operational Risk for ChatBots based on Large Language Models**|Pedro Pinacho-Davidson et.al.|[2505.04784](http://arxiv.org/abs/2505.04784)|null|
|**2025-05-06**|**LlamaFirewall: An open source guardrail system for building secure AI agents**|Sahana Chennabasappa et.al.|[2505.03574](http://arxiv.org/abs/2505.03574)|null|
|**2025-05-01**|**OET: Optimization-based prompt injection Evaluation Toolkit**|Jinsheng Pan et.al.|[2505.00843](http://arxiv.org/abs/2505.00843)|null|
|**2025-05-05**|**The Illusion of Role Separation: Hidden Shortcuts in LLM Role Learning (and How to Fix Them)**|Zihao Wang et.al.|[2505.00626](http://arxiv.org/abs/2505.00626)|null|
|**2026-05-08**|**CachePrune: Teaching LLMs What Not to Follow via KV-Cache Editing**|Rui Wang et.al.|[2504.21228](http://arxiv.org/abs/2504.21228)|null|
|**2025-04-26**|**PICO: Secure Transformers via Robust Prompt Isolation and Cybersecurity Oversight**|Ben Goertzel et.al.|[2504.21029](http://arxiv.org/abs/2504.21029)|null|
|**2025-09-10**|**ACE: A Security Architecture for LLM-Integrated App Systems**|Evan Li et.al.|[2504.20984](http://arxiv.org/abs/2504.20984)|null|
|**2025-04-29**|**Chain-of-Defensive-Thought: Structured Reasoning Elicits Robustness in Large Language Models against Reference Corruption**|Wenxiao Wang et.al.|[2504.20769](http://arxiv.org/abs/2504.20769)|null|
|**2025-04-29**|**Token-Efficient Prompt Injection Attack: Provoking Cessation in LLM Reasoning via Adaptive Token Compression**|Yu Cui et.al.|[2504.20493](http://arxiv.org/abs/2504.20493)|null|
|**2026-04-09**|**Robustness via Referencing: Defending against Prompt Injection Attacks by Referencing the Executed Instruction**|Yulin Chen et.al.|[2504.20472](http://arxiv.org/abs/2504.20472)|null|
|**2025-08-24**|**Prompt Injection Attack to Tool Selection in LLM Agents**|Jiawen Shi et.al.|[2504.19793](http://arxiv.org/abs/2504.19793)|null|
|**2025-08-21**|**Security Steerability is All You Need**|Itay Hazan et.al.|[2504.19521](http://arxiv.org/abs/2504.19521)|null|
|**2025-04-27**|**Small Models, Big Tasks: An Exploratory Empirical Study on Small Language Models for Function Calling**|Ishan Kavathekar et.al.|[2504.19277](http://arxiv.org/abs/2504.19277)|null|
|**2025-05-16**|**WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks**|Ivan Evtimov et.al.|[2504.18575](http://arxiv.org/abs/2504.18575)|null|
|**2025-04-25**|**Adversarial Attacks on LLM-as-a-Judge Systems: Insights from Prompt Injections**|Narek Maloyan et.al.|[2504.18333](http://arxiv.org/abs/2504.18333)|null|
|**2025-04-20**|**Breaking the Prompt Wall (I): A Real-World Case Study of Attacking ChatGPT via Lightweight Prompt Injection**|Xiangyu Chang et.al.|[2504.16125](http://arxiv.org/abs/2504.16125)|null|
|**2025-07-27**|**Manipulating Multimodal Agents via Cross-Modal Prompt Injection**|Le Wang et.al.|[2504.14348](http://arxiv.org/abs/2504.14348)|null|
|**2025-04-14**|**You've Changed: Detecting Modification of Black-Box Large Language Models**|Alden Dima et.al.|[2504.12335](http://arxiv.org/abs/2504.12335)|null|
|**2026-05-14**|**Progent: Securing AI Agents with Privilege Control**|Tianneng Shi et.al.|[2504.11703](http://arxiv.org/abs/2504.11703)|null|
|**2025-11-12**|**DataSentinel: A Game-Theoretic Detection of Prompt Injection Attacks**|Yupei Liu et.al.|[2504.11358](http://arxiv.org/abs/2504.11358)|null|
|**2025-07-14**|**Bypassing LLM Guardrails: An Empirical Analysis of Evasion Attacks against Prompt Injection and Jailbreak Detection Systems**|William Hackett et.al.|[2504.11168](http://arxiv.org/abs/2504.11168)|null|
|**2025-04-14**|**Pixel-SAIL: Single Transformer For Pixel-Grounded Understanding**|Tao Zhang et.al.|[2504.10465](http://arxiv.org/abs/2504.10465)|null|
|**2025-04-14**|**StruPhantom: Evolutionary Injection Attacks on Black-Box Tabular Agents Powered by Large Language Models**|Yang Feng et.al.|[2504.09841](http://arxiv.org/abs/2504.09841)|null|
|**2025-04-17**|**ControlNET: A Firewall for RAG-based LLM System**|Hongwei Yao et.al.|[2504.09593](http://arxiv.org/abs/2504.09593)|null|
|**2025-04-10**|**Defense against Prompt Injection Attacks via Mixture of Encodings**|Ruiyi Zhang et.al.|[2504.07467](http://arxiv.org/abs/2504.07467)|null|
|**2025-04-08**|**Separator Injection Attack: Uncovering Dialogue Biases in Large Language Models Caused by Role Separators**|Xitao Li et.al.|[2504.05689](http://arxiv.org/abs/2504.05689)|null|
|**2025-03-29**|**Encrypted Prompt: Securing LLM Applications Against Unauthorized Actions**|Shih-Han Chan et.al.|[2503.23250](http://arxiv.org/abs/2503.23250)|null|
|**2025-03-27**|**Harnessing Chain-of-Thought Metadata for Task Routing and Adversarial Prompt Detection**|Ryan Marinelli et.al.|[2503.21464](http://arxiv.org/abs/2503.21464)|null|
|**2025-06-24**|**Defeating Prompt Injections by Design**|Edoardo Debenedetti et.al.|[2503.18813](http://arxiv.org/abs/2503.18813)|null|
|**2025-07-09**|**Real AI Agents with Fake Memories: Fatal Context Manipulation Attacks on Web3 Agents**|Atharv Singh Patlan et.al.|[2503.16248](http://arxiv.org/abs/2503.16248)|null|
|**2025-05-19**|**Detecting LLM-Generated Peer Reviews**|Vishisht Rao et.al.|[2503.15772](http://arxiv.org/abs/2503.15772)|null|
|**2025-09-12**|**Multi-Agent Systems Execute Arbitrary Malicious Code**|Harold Triedman et.al.|[2503.12188](http://arxiv.org/abs/2503.12188)|null|
|**2025-11-05**|**Exploring Typographic Visual Prompts Injection Threats in Cross-Modality Generation Models**|Hao Cheng et.al.|[2503.11519](http://arxiv.org/abs/2503.11519)|null|
|**2025-03-14**|**Prompt Injection Detection and Mitigation via AI Multi-Agent NLP Frameworks**|Diego Gosmar et.al.|[2503.11517](http://arxiv.org/abs/2503.11517)|null|
|**2026-02-09**|**ASIDE: Architectural Separation of Instructions and Data in Language Models**|Egor Zverev et.al.|[2503.10566](http://arxiv.org/abs/2503.10566)|null|
|**2025-09-17**|**CyberLLMInstruct: A Pseudo-malicious Dataset Revealing Safety-performance Trade-offs in Cyber Security LLM Fine-tuning**|Adel ElZemity et.al.|[2503.09334](http://arxiv.org/abs/2503.09334)|null|
|**2025-07-04**|**Probing Latent Subspaces in LLM for AI Security: Identifying and Manipulating Adversarial States**|Xin Wei Chia et.al.|[2503.09066](http://arxiv.org/abs/2503.09066)|null|
|**2026-01-13**|**Advancing AI Negotiations: A Large-Scale Autonomous Negotiation Competition**|Michelle Vaccaro et.al.|[2503.06416](http://arxiv.org/abs/2503.06416)|null|
|**2025-03-04**|**Adaptive Attacks Break Defenses Against Indirect Prompt Injection Attacks on LLM Agents**|Qiusi Zhan et.al.|[2503.00061](http://arxiv.org/abs/2503.00061)|null|
|**2025-10-04**|**Can Indirect Prompt Injection Attacks Be Detected and Removed?**|Yulin Chen et.al.|[2502.16580](http://arxiv.org/abs/2502.16580)|null|
|**2025-04-07**|**A Cautionary Tale About "Neutrally" Informative AI Tools Ahead of the 2025 Federal Elections in Germany**|Ina Dormuth et.al.|[2502.15568](http://arxiv.org/abs/2502.15568)|null|
|**2025-02-19**|**What are Models Thinking about? Understanding Large Language Model Hallucinations "Psychology" through Model Inner State Analysis**|Peiran Wang et.al.|[2502.13490](http://arxiv.org/abs/2502.13490)|null|
|**2025-02-18**|**UniGuardian: A Unified Defense for Detecting Prompt Injection, Backdoor Attacks and Adversarial Attacks in Large Language Models**|Huawei Lin et.al.|[2502.13141](http://arxiv.org/abs/2502.13141)|null|
|**2025-11-17**|**The Hidden Risks of Large Reasoning Models: A Safety Assessment of R1**|Kaiwen Zhou et.al.|[2502.12659](http://arxiv.org/abs/2502.12659)|null|
|**2026-05-22**|**LLMs and Childhood Safety: Identifying Risks and Proposing a Protection Framework for Safe Child-LLM Interaction**|Junfeng Jiao et.al.|[2502.11242](http://arxiv.org/abs/2502.11242)|null|
|**2025-02-16**|**G-Safeguard: A Topology-Guided Security Lens and Treatment on LLM-based Multi-agent Systems**|Shilong Wang et.al.|[2502.11127](http://arxiv.org/abs/2502.11127)|null|
|**2025-02-16**|**Prompt Inject Detection with Generative Explanation as an Investigative Tool**|Jonathan Pan et.al.|[2502.11006](http://arxiv.org/abs/2502.11006)|null|
|**2025-02-14**|**RTBAS: Defending LLM Agents Against Prompt Injection and Privacy Leakage**|Peter Yong Zhong et.al.|[2502.08966](http://arxiv.org/abs/2502.08966)|null|
|**2026-04-14**|**Safety at Scale: A Comprehensive Survey of Large Model and Agent Safety**|Xingjun Ma et.al.|[2502.05206](http://arxiv.org/abs/2502.05206)|null|
|**2025-06-10**|**MELON: Provable Defense Against Indirect Prompt Injection Attacks in AI Agents**|Kaijie Zhu et.al.|[2502.05174](http://arxiv.org/abs/2502.05174)|null|
|**2025-11-23**|**Exploring Potential Prompt Injection Attacks in Federated Military LLMs and Their Mitigation**|Youngjoon Lee et.al.|[2501.18416](http://arxiv.org/abs/2501.18416)|null|
|**2025-04-12**|**PromptShield: Deployable Detection for Prompt Injection Attacks**|Dennis Jacob et.al.|[2501.15145](http://arxiv.org/abs/2501.15145)|null|
|**2025-01-21**|**An Empirically-grounded tool for Automatic Prompt Linting and Repair: A Case Study on Bias, Vulnerability, and Optimization in Developer Prompts**|Dhia Elhaq Rzig et.al.|[2501.12521](http://arxiv.org/abs/2501.12521)|null|
|**2025-05-10**|**Fun-tuning: Characterizing the Vulnerability of Proprietary LLMs to Optimization-based Prompt Injection Attacks via the Fine-Tuning Interface**|Andrey Labunets et.al.|[2501.09798](http://arxiv.org/abs/2501.09798)|null|
|**2024-12-24**|**Diverse and Effective Red Teaming with Auto-generated Rewards and Multi-step Reinforcement Learning**|Alex Beutel et.al.|[2412.18693](http://arxiv.org/abs/2412.18693)|null|
|**2024-12-21**|**The Task Shield: Enforcing Task Alignment to Defend Against Indirect Prompt Injection in LLM Agents**|Feiran Jia et.al.|[2412.16682](http://arxiv.org/abs/2412.16682)|null|
|**2024-12-18**|**Lightweight Safety Classification Using Pruned Language Models**|Mason Sawtell et.al.|[2412.13435](http://arxiv.org/abs/2412.13435)|null|
|**2025-06-12**|**Towards Action Hijacking of Large Language Model-based Agent**|Yuyang Zhang et.al.|[2412.10807](http://arxiv.org/abs/2412.10807)|null|
|**2024-12-08**|**Trust No AI: Prompt Injection Along The CIA Security Triad**|Johann Rehberger et.al.|[2412.06090](http://arxiv.org/abs/2412.06090)|null|
|**2025-06-30**|**Trust & Safety of LLMs and LLMs in Trust & Safety**|Doohee You et.al.|[2412.02113](http://arxiv.org/abs/2412.02113)|null|
|**2024-12-02**|**Improved Large Language Model Jailbreak Detection via Pretrained Embeddings**|Erick Galinkin et.al.|[2412.01547](http://arxiv.org/abs/2412.01547)|null|
|**2024-11-25**|**Preventing Jailbreak Prompts as Malicious Tools for Cybercriminals: A Cyber Defense Perspective**|Jean Marie Tshimula et.al.|[2411.16642](http://arxiv.org/abs/2411.16642)|null|
|**2024-11-22**|**Universal and Context-Independent Triggers for Precise Control of LLM Outputs**|Jiashuo Liang et.al.|[2411.14738](http://arxiv.org/abs/2411.14738)|null|
|**2024-11-14**|**Instruction-Driven Fusion of Infrared-Visible Images: Tailoring for Diverse Downstream Tasks**|Zengyi Yang et.al.|[2411.09387](http://arxiv.org/abs/2411.09387)|null|
|**2025-03-30**|**Data Extraction Attacks in Retrieval-Augmented Generation via Backdoors**|Yuefeng Peng et.al.|[2411.01705](http://arxiv.org/abs/2411.01705)|null|
|**2025-08-02**|**Defense Against Prompt Injection Attack by Leveraging Attack Techniques**|Yulin Chen et.al.|[2411.00459](http://arxiv.org/abs/2411.00459)|null|
|**2025-04-23**|**Attention Tracker: Detecting Prompt Injection Attacks in LLMs**|Kuo-Han Hung et.al.|[2411.00348](http://arxiv.org/abs/2411.00348)|null|
|**2025-05-17**|**Adversarial Attacks of Vision Tasks in the Past 10 Years: A Survey**|Chiyu Zhang et.al.|[2410.23687](http://arxiv.org/abs/2410.23687)|null|
|**2024-10-28**|**Systematically Analyzing Prompt Injection Vulnerabilities in Diverse LLM Architectures**|Victoria Benjamin et.al.|[2410.23308](http://arxiv.org/abs/2410.23308)|null|
|**2025-03-30**|**InjecGuard: Benchmarking and Mitigating Over-defense in Prompt Injection Guardrail Models**|Hao Li et.al.|[2410.22770](http://arxiv.org/abs/2410.22770)|null|
|**2024-10-29**|**Embedding-based classifiers can detect prompt injection attacks**|Md. Ahsan Ayub et.al.|[2410.22284](http://arxiv.org/abs/2410.22284)|null|
|**2024-11-25**|**FATH: Authentication-based Test-time Defense against Indirect Prompt Injection Attacks**|Jiongxiao Wang et.al.|[2410.21492](http://arxiv.org/abs/2410.21492)|null|
|**2024-11-07**|**Fine-tuned Large Language Models (LLMs): Improved Prompt Injection Attacks Detection**|Md Abdur Rahman et.al.|[2410.21337](http://arxiv.org/abs/2410.21337)|null|
|**2024-10-27**|**LLM Robustness Against Misinformation in Biomedical Question Answering**|Alexander Bondarenko et.al.|[2410.21330](http://arxiv.org/abs/2410.21330)|null|
|**2024-10-28**|**Palisade -- Prompt Injection Detection Framework**|Sahasra Kokkula et.al.|[2410.21146](http://arxiv.org/abs/2410.21146)|null|
|**2024-11-18**|**Hacking Back the AI-Hacker: Prompt Injection as a Defense Against LLM-driven Cyberattacks**|Dario Pasquini et.al.|[2410.20911](http://arxiv.org/abs/2410.20911)|null|
|**2024-10-23**|**Countering Autonomous Cyber Threats**|Kade M. Heckel et.al.|[2410.18312](http://arxiv.org/abs/2410.18312)|null|
|**2026-01-27**|**MobileSafetyBench: Evaluating Safety of Autonomous Agents in Mobile Device Control**|Juyong Lee et.al.|[2410.17520](http://arxiv.org/abs/2410.17520)|null|
|**2024-10-22**|**Breaking ReAct Agents: Foot-in-the-Door Attack Will Get You In**|Itay Nakash et.al.|[2410.16950](http://arxiv.org/abs/2410.16950)|null|
|**2024-10-21**|**SMILES-Prompting: A Novel Approach to LLM Jailbreak Attacks in Chemical Synthesis**|Aidan Wong et.al.|[2410.15641](http://arxiv.org/abs/2410.15641)|null|
|**2026-05-27**|**Jailbreaking and Mitigation of Vulnerabilities in Large Language Models**|Benji Peng et.al.|[2410.15236](http://arxiv.org/abs/2410.15236)|null|
|**2025-09-15**|**Enhancing Prompt Injection Attacks to LLMs via Poisoning Alignment**|Zedian Shao et.al.|[2410.14827](http://arxiv.org/abs/2410.14827)|null|
|**2024-10-18**|**Backdoored Retrievers for Prompt Injection Attacks on Retrieval Augmented Generation of Large Language Models**|Cody Clop et.al.|[2410.14479](http://arxiv.org/abs/2410.14479)|null|
|**2025-02-10**|**LLM Agent Honeypot: Monitoring AI Hacking Agents in the Wild**|Reworr et.al.|[2410.13919](http://arxiv.org/abs/2410.13919)|null|
|**2024-10-17**|**SPIN: Self-Supervised Prompt INjection**|Leon Zhou et.al.|[2410.13236](http://arxiv.org/abs/2410.13236)|null|
|**2024-10-17**|**Data Defenses Against Large Language Models**|William Agnew et.al.|[2410.13138](http://arxiv.org/abs/2410.13138)|null|
|**2025-07-02**|**Large Language Models, and LLM-Based Agents, Should Be Used to Enhance the Digital Public Sphere**|Seth Lazar et.al.|[2410.12123](http://arxiv.org/abs/2410.12123)|null|
|**2025-03-01**|**Instructional Segment Embedding: Improving LLM Safety with Instruction Hierarchy**|Tong Wu et.al.|[2410.09102](http://arxiv.org/abs/2410.09102)|null|
|**2024-10-14**|**F2A: An Innovative Approach for Prompt Injection by Utilizing Feign Security Detection Agents**|Yupeng Ren et.al.|[2410.08776](http://arxiv.org/abs/2410.08776)|null|
|**2024-10-09**|**Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems**|Donghyun Lee et.al.|[2410.07283](http://arxiv.org/abs/2410.07283)|null|
|**2025-07-03**|**SecAlign: Defending Against Prompt Injection with Preference Optimization**|Sizhe Chen et.al.|[2410.05451](http://arxiv.org/abs/2410.05451)|null|
|**2024-10-07**|**A test suite of prompt injection attacks for LLM-based machine translation**|Antonio Valerio Miceli-Barone et.al.|[2410.05047](http://arxiv.org/abs/2410.05047)|null|
|**2025-04-09**|**LLM Safeguard is a Double-Edged Sword: Exploiting False Positives for Denial-of-Service Attacks**|Qingzhao Zhang et.al.|[2410.02916](http://arxiv.org/abs/2410.02916)|null|
|**2025-05-30**|**Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents**|Hanrong Zhang et.al.|[2410.02644](http://arxiv.org/abs/2410.02644)|null|
|**2024-09-29**|**GenTel-Safe: A Unified Benchmark and Shielding Framework for Defending Against Prompt Injection Attacks**|Rongchang Li et.al.|[2409.19521](http://arxiv.org/abs/2409.19521)|null|
|**2024-10-10**|**System-Level Defense against Indirect Prompt Injection Attacks: An Information Flow Control Perspective**|Fangzhou Wu et.al.|[2409.19091](http://arxiv.org/abs/2409.19091)|null|
|**2025-12-03**|**IW-Bench: Evaluating Large Multimodal Models for Converting Image-to-Web**|Hongcheng Guo et.al.|[2409.18980](http://arxiv.org/abs/2409.18980)|null|
|**2025-04-03**|**PROMPTFUZZ: Harnessing Fuzzing Techniques for Robust Testing of Prompt Injection in LLMs**|Jiahao Yu et.al.|[2409.14729](http://arxiv.org/abs/2409.14729)|null|
|**2024-09-20**|**Applying Pre-trained Multilingual BERT in Embeddings for Improved Malicious Prompt Injection Attacks Detection**|Md Abdur Rahman et.al.|[2409.13331](http://arxiv.org/abs/2409.13331)|null|
|**2025-11-25**|**Securing Large Language Models: Addressing Bias, Misinformation, and Prompt Attacks**|Benji Peng et.al.|[2409.08087](http://arxiv.org/abs/2409.08087)|null|
|**2025-02-07**|**Hide Your Malicious Goal Into Benign Narratives: Jailbreak Large Language Models through Carrier Articles**|Zhilong Wang et.al.|[2408.11182](http://arxiv.org/abs/2408.11182)|null|
|**2026-04-07**|**Evaluating LLM-based Personal Information Extraction and Countermeasures**|Yupei Liu et.al.|[2408.07291](http://arxiv.org/abs/2408.07291)|null|
|**2024-08-12**|**Rag and Roll: An End-to-End Evaluation of Indirect Prompt Manipulations in LLM-based Application Frameworks**|Gianluca De Stefano et.al.|[2408.05025](http://arxiv.org/abs/2408.05025)|null|
|**2024-08-08**|**FDI: Attack Neural Code Generation Systems through User Feedback Channel**|Zhensu Sun et.al.|[2408.04194](http://arxiv.org/abs/2408.04194)|null|
|**2024-08-19**|**WalledEval: A Comprehensive Safety Evaluation Toolkit for Large Language Models**|Prannaya Gupta et.al.|[2408.03837](http://arxiv.org/abs/2408.03837)|null|
|**2024-08-07**|**Empirical Analysis of Large Vision-Language Models against Goal Hijacking via Visual Prompt Injection**|Subaru Kimura et.al.|[2408.03554](http://arxiv.org/abs/2408.03554)|null|
|**2024-09-09**|**A Study on Prompt Injection Attack Against LLM-Integrated Mobile Robotic Systems**|Wenxiao Zhang et.al.|[2408.03515](http://arxiv.org/abs/2408.03515)|null|
|**2025-03-31**|**TestART: Improving LLM-based Unit Testing via Co-evolution of Automated Generation and Repair Iteration**|Siqi Gu et.al.|[2408.03095](http://arxiv.org/abs/2408.03095)|null|
|**2024-08-01**|**WHITE PAPER: A Brief Exploration of Data Exfiltration using GCG Suffixes**|Victor Valbuena et.al.|[2408.00925](http://arxiv.org/abs/2408.00925)|null|
|**2024-11-17**|**Blockchain for Large Language Model Security and Safety: A Holistic Survey**|Caleb Geren et.al.|[2407.20181](http://arxiv.org/abs/2407.20181)|null|
|**2024-07-23**|**Prompt Injection Attacks on Large Language Models in Oncology**|Jan Clusmann et.al.|[2407.18981](http://arxiv.org/abs/2407.18981)|null|
|**2025-06-05**|**Scaling Trends in Language Model Robustness**|Nikolaus Howe et.al.|[2407.18213](http://arxiv.org/abs/2407.18213)|null|
|**2024-07-25**|**Human-Interpretable Adversarial Prompt Attack on Large Language Models with Situational Context**|Nilanjana Das et.al.|[2407.14644](http://arxiv.org/abs/2407.14644)|null|
|**2024-07-18**|**LLMs as Function Approximators: Terminology, Taxonomy, and Questions for Evaluation**|David Schlangen et.al.|[2407.13744](http://arxiv.org/abs/2407.13744)|null|
|**2025-07-22**|**ShadowCode: Towards (Automatic) External Prompt Injection Attack against Code LLMs**|Yuchen Yang et.al.|[2407.09164](http://arxiv.org/abs/2407.09164)|null|
|**2025-06-13**|**Self-interpreting Adversarial Images**|Tingwei Zhang et.al.|[2407.08970](http://arxiv.org/abs/2407.08970)|null|
|**2024-07-12**|**A Survey of Attacks on Large Vision-Language Models: Resources, Advances, and Future Trends**|Daizong Liu et.al.|[2407.07403](http://arxiv.org/abs/2407.07403)|null|
|**2024-07-03**|**Soft Begging: Modular and Efficient Shielding of LLMs against Prompt Injection and Jailbreaking based on Prompt Tuning**|Simon Ostermann et.al.|[2407.03391](http://arxiv.org/abs/2407.03391)|null|
|**2024-12-06**|**Monitoring Latent World States in Language Models with Propositional Probes**|Jiahai Feng et.al.|[2406.19501](http://arxiv.org/abs/2406.19501)|null|
|**2024-06-20**|**Prompt Injection Attacks in Defended Systems**|Daniil Khomsky et.al.|[2406.14048](http://arxiv.org/abs/2406.14048)|null|
|**2024-11-24**|**AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents**|Edoardo Debenedetti et.al.|[2406.13352](http://arxiv.org/abs/2406.13352)|null|
|**2024-06-11**|**Knowledge Return Oriented Prompting (KROP)**|Jason Martin et.al.|[2406.11880](http://arxiv.org/abs/2406.11880)|null|
|**2024-06-16**|**Threat Modelling and Risk Analysis for Large Language Model (LLM)-Powered Applications**|Stephen Burabari Tete et.al.|[2406.11007](http://arxiv.org/abs/2406.11007)|null|
|**2025-02-05**|**SelfDefend: LLMs Can Defend Themselves against Jailbreaking in a Practical Manner**|Xunguang Wang et.al.|[2406.05498](http://arxiv.org/abs/2406.05498)|null|
|**2024-09-25**|**Ranking Manipulation for Conversational Search Engines**|Samuel Pfrommer et.al.|[2406.03589](http://arxiv.org/abs/2406.03589)|null|
|**2025-03-06**|**Get my drift? Catching LLM Task Drift with Activation Deltas**|Sahar Abdelnabi et.al.|[2406.00799](http://arxiv.org/abs/2406.00799)|null|
|**2024-06-01**|**Exploring Vulnerabilities and Protections in Large Language Models: A Survey**|Frank Weizhen Liu et.al.|[2406.00240](http://arxiv.org/abs/2406.00240)|null|
|**2024-06-06**|**Exfiltration of personal information from ChatGPT via prompt injection**|Gregory Schwartzman et.al.|[2406.00199](http://arxiv.org/abs/2406.00199)|null|
|**2024-05-31**|**Preemptive Answer "Attacks" on Chain-of-Thought Reasoning**|Rongwu Xu et.al.|[2405.20902](http://arxiv.org/abs/2405.20902)|null|
|**2024-05-23**|**Impact of Non-Standard Unicode Characters on Security and Comprehension in Large Language Models**|Johan S Daniel et.al.|[2405.14490](http://arxiv.org/abs/2405.14490)|null|
|**2025-05-30**|**Efficient Universal Goal Hijacking with Semantics-guided Prompt Organization**|Yihao Huang et.al.|[2405.14189](http://arxiv.org/abs/2405.14189)|null|
|**2025-01-17**|**Generative AI in Cybersecurity: A Comprehensive Review of LLM Applications and Vulnerabilities**|Mohamed Amine Ferrag et.al.|[2405.12750](http://arxiv.org/abs/2405.12750)|null|
|**2024-08-24**|**Safeguarding Vision-Language Models Against Patched Visual Prompt Injectors**|Jiachen Sun et.al.|[2405.10529](http://arxiv.org/abs/2405.10529)|null|
|**2025-08-11**|**Runtime Monitoring and Enforcement of Conditional Fairness in Generative AIs**|Chih-Hong Cheng et.al.|[2404.16663](http://arxiv.org/abs/2404.16663)|null|
|**2024-04-19**|**The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions**|Eric Wallace et.al.|[2404.13208](http://arxiv.org/abs/2404.13208)|null|
|**2024-04-19**|**CyberSecEval 2: A Wide-Ranging Cybersecurity Evaluation Suite for Large Language Models**|Manish Bhatt et.al.|[2404.13161](http://arxiv.org/abs/2404.13161)|null|
|**2024-11-09**|**Goal-guided Generative Prompt Injection Attack on Large Language Models**|Chong Zhang et.al.|[2404.07234](http://arxiv.org/abs/2404.07234)|null|
|**2024-09-09**|**Fine-Tuning, Quantization, and LLMs: Navigating Unintended Outcomes**|Divyanshu Kumar et.al.|[2404.04392](http://arxiv.org/abs/2404.04392)|null|
|**2025-08-24**|**Optimization-based Prompt Injection Attack to LLM-as-a-Judge**|Jiawen Shi et.al.|[2403.17710](http://arxiv.org/abs/2403.17710)|null|
|**2024-03-20**|**Defending Against Indirect Prompt Injection Attacks With Spotlighting**|Keegan Hines et.al.|[2403.14720](http://arxiv.org/abs/2403.14720)|null|
|**2024-03-26**|**SelfIE: Self-Interpretation of Large Language Model Embeddings**|Haozhe Chen et.al.|[2403.10949](http://arxiv.org/abs/2403.10949)|null|
|**2024-03-14**|**Scaling Behavior of Machine Translation with Large Language Models under Prompt Injection Attacks**|Zhifan Sun et.al.|[2403.09832](http://arxiv.org/abs/2403.09832)|null|
|**2024-03-19**|**Review of Generative AI Methods in Cybersecurity**|Yagmur Yigit et.al.|[2403.08701](http://arxiv.org/abs/2403.08701)|null|
|**2024-03-12**|**Analyzing Adversarial Attacks on Sequence-to-Sequence Relevance Models**|Andrew Parry et.al.|[2403.07654](http://arxiv.org/abs/2403.07654)|null|
|**2025-01-31**|**Can LLMs Separate Instructions From Data? And What Do We Even Mean By That?**|Egor Zverev et.al.|[2403.06833](http://arxiv.org/abs/2403.06833)|null|
|**2024-03-07**|**Automatic and Universal Prompt Injection Attacks against Large Language Models**|Xiaogeng Liu et.al.|[2403.04957](http://arxiv.org/abs/2403.04957)|null|
|**2024-05-02**|**Neural Exec: Learning (and Learning from) Execution Triggers for Prompt Injection Attacks**|Dario Pasquini et.al.|[2403.03792](http://arxiv.org/abs/2403.03792)|null|
|**2025-01-30**|**Here Comes The AI Worm: Unleashing Zero-click Worms that Target GenAI-Powered Applications**|Stav Cohen et.al.|[2403.02817](http://arxiv.org/abs/2403.02817)|null|
|**2024-08-04**|**InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents**|Qiusi Zhan et.al.|[2403.02691](http://arxiv.org/abs/2403.02691)|null|
|**2024-10-06**|**Follow My Instruction and Spill the Beans: Scalable Data Extraction from Retrieval-Augmented Generation Systems**|Zhenting Qi et.al.|[2402.17840](http://arxiv.org/abs/2402.17840)|null|
|**2024-02-16**|**The AI Security Pyramid of Pain**|Chris M. Ward et.al.|[2402.11082](http://arxiv.org/abs/2402.11082)|null|
|**2024-02-15**|**AbuseGPT: Abuse of Generative AI ChatBots to Create Smishing Campaigns**|Ashfak Md Shibli et.al.|[2402.09728](http://arxiv.org/abs/2402.09728)|null|
|**2026-04-21**|**Whispers in the Machine: Confidentiality in Agentic Systems**|Jonathan Evertz et.al.|[2402.06922](http://arxiv.org/abs/2402.06922)|null|
|**2024-09-25**|**StruQ: Defending Against Prompt Injection with Structured Queries**|Sizhe Chen et.al.|[2402.06363](http://arxiv.org/abs/2402.06363)|null|
|**2024-02-08**|**In-Context Learning Can Re-learn Forbidden Tasks**|Sophie Xhonneux et.al.|[2402.05723](http://arxiv.org/abs/2402.05723)|null|
|**2024-01-31**|**An Early Categorization of Prompt Injection Attacks on Large Language Models**|Sippo Rossi et.al.|[2402.00898](http://arxiv.org/abs/2402.00898)|null|
|**2024-10-15**|**Mitigating the Influence of Distractor Tasks in LMs with Prior-Aware Decoding**|Raymond Douglas et.al.|[2401.17692](http://arxiv.org/abs/2401.17692)|null|
|**2024-07-10**|**The Ethics of Interaction: Mitigating Security Threats in LLMs**|Ashutosh Kumar et.al.|[2401.12273](http://arxiv.org/abs/2401.12273)|null|
|**2025-03-18**|**AttackEval: How to Evaluate the Effectiveness of Jailbreak Attacking on Large Language Models**|Dong Shu et.al.|[2401.09002](http://arxiv.org/abs/2401.09002)|null|
|**2024-01-15**|**Signed-Prompt: A New Approach to Prevent Prompt Injection Attacks Against LLM-Integrated Applications**|Xuchen Suo et.al.|[2401.07612](http://arxiv.org/abs/2401.07612)|null|
|**2024-01-02**|**A Novel Evaluation Framework for Assessing Resilience Against Prompt Injection Attacks in Large Language Models**|Daniel Wankit Yip et.al.|[2401.00991](http://arxiv.org/abs/2401.00991)|null|
|**2024-01-08**|**Jatmo: Prompt Injection Defense by Task-Specific Finetuning**|Julien Piet et.al.|[2312.17673](http://arxiv.org/abs/2312.17673)|null|
|**2025-01-27**|**Benchmarking and Defending Against Indirect Prompt Injection Attacks on Large Language Models**|Jingwei Yi et.al.|[2312.14197](http://arxiv.org/abs/2312.14197)|null|
|**2023-12-12**|**Maatphor: Automated Variant Analysis for Prompt Injection Attacks**|Ahmed Salem et.al.|[2312.11513](http://arxiv.org/abs/2312.11513)|null|
|**2023-12-16**|**Comprehensive Evaluation of ChatGPT Reliability Through Multilingual Inquiries**|Poorna Chander Reddy Puttaparthi et.al.|[2312.10524](http://arxiv.org/abs/2312.10524)|null|
|**2023-12-13**|**Look Before You Leap: A Universal Emergent Decomposition of Retrieval Tasks in Language Models**|Alexandre Variengien et.al.|[2312.10091](http://arxiv.org/abs/2312.10091)|null|
|**2023-11-30**|**ArthModel: Enhance Arithmetic Skills to Large Language Model**|Yingdi Guo et.al.|[2311.18609](http://arxiv.org/abs/2311.18609)|null|
|**2024-03-03**|**Ignore This Title and HackAPrompt: Exposing Systemic Vulnerabilities of LLMs through a Global Scale Prompt Hacking Competition**|Sander Schulhoff et.al.|[2311.16119](http://arxiv.org/abs/2311.16119)|null|
|**2024-05-25**|**Assessing Prompt Injection Risks in 200+ Custom GPTs**|Jiahao Yu et.al.|[2311.11538](http://arxiv.org/abs/2311.11538)|null|
|**2025-05-29**|**Hijacking Large Language Models via Adversarial In-Context Learning**|Xiangyu Zhou et.al.|[2311.09948](http://arxiv.org/abs/2311.09948)|null|
|**2023-11-02**|**Tensor Trust: Interpretable Prompt Injection Attacks from an Online Game**|Sam Toyer et.al.|[2311.01011](http://arxiv.org/abs/2311.01011)|null|
|**2025-11-12**|**Formalizing and Benchmarking Prompt Injection Attacks and Defenses**|Yupei Liu et.al.|[2310.12815](http://arxiv.org/abs/2310.12815)|null|
|**2025-02-27**|**Demystifying RCE Vulnerabilities in LLM-Integrated Apps**|Tong Liu et.al.|[2309.02926](http://arxiv.org/abs/2309.02926)|null|
|**2023-11-25**|**Evaluating the Instruction-Following Robustness of Large Language Models to Prompt Injection**|Zekun Li et.al.|[2308.10819](http://arxiv.org/abs/2308.10819)|null|
|**2024-05-15**|**"Do Anything Now": Characterizing and Evaluating In-The-Wild Jailbreak Prompts on Large Language Models**|Xinyue Shen et.al.|[2308.03825](http://arxiv.org/abs/2308.03825)|null|
|**2025-01-27**|**From Prompt Injections to SQL Injection Attacks: How Protected is Your LLM-Integrated Web Application?**|Rodrigo Pedro et.al.|[2308.01990](http://arxiv.org/abs/2308.01990)|null|
|**2024-04-03**|**Backdooring Instruction-Tuned Large Language Models with Virtual Prompt Injection**|Jun Yan et.al.|[2307.16888](http://arxiv.org/abs/2307.16888)|null|
|**2023-07-03**|**From ChatGPT to ThreatGPT: Impact of Generative AI in Cybersecurity and Privacy**|Maanak Gupta et.al.|[2307.00691](http://arxiv.org/abs/2307.00691)|null|
|**2023-06-15**|**Safeguarding Crowdsourcing Surveys from ChatGPT with Prompt Injection**|Chaofan Wang et.al.|[2306.08833](http://arxiv.org/abs/2306.08833)|null|
|**2025-12-29**|**Prompt Injection attack against LLM-integrated Applications**|Yi Liu et.al.|[2306.05499](http://arxiv.org/abs/2306.05499)|null|
|**2023-05-05**|**Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection**|Kai Greshake et.al.|[2302.12173](http://arxiv.org/abs/2302.12173)|null|
|**2022-10-10**|**Knowledge Prompts: Injecting World Knowledge into Language Models through Soft Prompts**|Cicero Nogueira dos Santos et.al.|[2210.04726](http://arxiv.org/abs/2210.04726)|null|
|**2022-07-15**|**Prompt Injection: Parameterization of Fixed Inputs**|Eunbi Choi et.al.|[2206.11349](http://arxiv.org/abs/2206.11349)|null|
|**2017-09-29**|**Hydrogen-rich supernovae beyond the neutrino-driven core-collapse paradigm**|G. Terreran et.al.|[1709.10475](http://arxiv.org/abs/1709.10475)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

## Sensitive Information Disclosure (OWASP LLM02)

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**2026-11-16**|**AudioTrace: File-Level Membership Detection for Audio Large Language Models**|Guangzhi Sun et.al.|[2611.21088](http://arxiv.org/abs/2611.21088)|null|
|**2026-11-13**|**Privacy-Preserving Clustering Algorithm and Parameter Selection for Collaborative Population Stratification Using Distributed PCA**|Maryam Ghasemian et.al.|[2611.18925](http://arxiv.org/abs/2611.18925)|null|
|**2026-11-13**|**Quantifying Membership Inference Risks in Genomic Data Sharing: The Role of Attacker's Auxiliary Information**|Maryam Ghasemian et.al.|[2611.18909](http://arxiv.org/abs/2611.18909)|null|
|**2026-11-10**|**XposedMIA: Exploiting Explainable Artificial Intelligence (XAI) for One-Shot Membership Inference Attacks**|Omar Hamdache et.al.|[2611.12067](http://arxiv.org/abs/2611.12067)|null|
|**2026-11-07**|**Bayesian Low-Rank Posteriors for Scalable Membership Inference**|Khanh Nguyen et.al.|[2611.10455](http://arxiv.org/abs/2611.10455)|null|
|**2026-11-04**|**Auditable Unlearning for LLMs**|Piyush Tiwary et.al.|[2611.05866](http://arxiv.org/abs/2611.05866)|null|
|**2026-11-04**|**Timing is Everything: Inferring Temporal Membership in Continually Updated Models**|Jie Fu et.al.|[2611.05781](http://arxiv.org/abs/2611.05781)|null|
|**2026-11-03**|**Exploring the Privacy--Size Tradeoff for Differentially Private Self-Attentive Variational Autoencoders**|Rohit Sadavarte et.al.|[2611.05582](http://arxiv.org/abs/2611.05582)|null|
|**2026-10-29**|**Difficulty Calibration Across Time for Membership Inference in Diffusion Models**|Michael Joseph et.al.|[2610.40616](http://arxiv.org/abs/2610.40616)|null|
|**2026-10-27**|**Revisiting Privacy Risks in Quantized Deep Neural Networks**|Jie Fu et.al.|[2610.37488](http://arxiv.org/abs/2610.37488)|null|
|**2026-10-27**|**A Simple Presentation of Robust Membership Inference Attacks**|Renaud Gaucher et.al.|[2610.36458](http://arxiv.org/abs/2610.36458)|null|
|**2026-10-26**|**Characterizing Privacy Leakage in Spiking Neural Networks: A Systematic Analysis of Temporal Dynamics, Stochasticity, Neuronal Dynamics and Learning Mechanisms**|Ayana Moshruba et.al.|[2610.36243](http://arxiv.org/abs/2610.36243)|null|
|**2026-10-22**|**OP-Print: Tracing Membership Imprints in On-Policy Self-Distillation**|Qi Li et.al.|[2610.31616](http://arxiv.org/abs/2610.31616)|null|
|**2026-10-22**|**Shift-aware score transport for privacy auditing without retraining**|Yaohong Yang et.al.|[2610.31549](http://arxiv.org/abs/2610.31549)|null|
|**2026-10-21**|**Membership Inference Attack on Private Evolution**|Daniil Filienko et.al.|[2610.30514](http://arxiv.org/abs/2610.30514)|null|
|**2026-10-21**|**Automated screening of privacy risks in medical AI**|Konstantinos Vrettos et.al.|[2610.30229](http://arxiv.org/abs/2610.30229)|null|
|**2026-10-19**|**Reliable Estimation of Differential Privacy under Selection Bias**|Valentin Dorseuil et.al.|[2610.27021](http://arxiv.org/abs/2610.27021)|null|
|**2026-10-13**|**SoK: Rethinking Membership Inference in Tabular Machine Learning**|Cristina Pêra et.al.|[2610.18486](http://arxiv.org/abs/2610.18486)|null|
|**2026-10-12**|**COMPASS: Membership Inference Attack Against Vision Large Language Models via Adaptive Noise Calibration**|Damien Lo et.al.|[2610.17332](http://arxiv.org/abs/2610.17332)|null|
|**2026-10-12**|**Toward Realistic Privacy Risk in FL-Enabled OT Intrusion Detection Systems**|Assunta Imperatrice et.al.|[2610.16872](http://arxiv.org/abs/2610.16872)|null|
|**2026-10-11**|**Training-Data Extraction from Genomic Language Models**|Tianhao Mao et.al.|[2610.15396](http://arxiv.org/abs/2610.15396)|null|
|**2026-10-08**|**NanoProof: Open and Efficient Automated Theorem Proving in Lean 4**|Matěj Kripner et.al.|[2610.11605](http://arxiv.org/abs/2610.11605)|null|
|**2026-10-07**|**Power Side-Channel Membership Inference Attack on Embedded Machine Learning**|Sahan Sanjaya et.al.|[2610.10909](http://arxiv.org/abs/2610.10909)|null|
|**2026-10-07**|**When Routing Reveals Membership: Privacy Leakage from MoE Router Telemetry**|Yixin Tan et.al.|[2610.10616](http://arxiv.org/abs/2610.10616)|null|
|**2026-10-13**|**Open-MMUnlearning: Unifying Methods and Evaluation for MLLM Unlearning**|Junkai Chen et.al.|[2610.10358](http://arxiv.org/abs/2610.10358)|null|
|**2026-10-07**|**Efficient Provably Private Classification with a Tabular Foundation Model**|Talal Alrawajfeh et.al.|[2610.10068](http://arxiv.org/abs/2610.10068)|null|
|**2026-10-07**|**Closed-Form Noise Calibration Against Membership Inference for Random-Allocation DP-SGD**|Murat Bilgehan Ertan et.al.|[2610.09651](http://arxiv.org/abs/2610.09651)|null|
|**2026-10-05**|**Cross-Lingual Transferability of Training Data Extraction Attacks to Recover Memorized PII**|Alexandru Nazare et.al.|[2610.06093](http://arxiv.org/abs/2610.06093)|null|
|**2026-10-02**|**Auditing the Privacy of Synthetic Gene Expression Data: A Unified Weighted-Distance Framework for No-Box Membership Inference**|Owen Tucker et.al.|[2610.04060](http://arxiv.org/abs/2610.04060)|null|
|**2026-10-02**|**OLMo-Detect: A Multi-Stage, Confounder-Controlled Benchmark for Membership Inference on Large Language Models**|Tao Shi et.al.|[2610.02986](http://arxiv.org/abs/2610.02986)|null|
|**2026-10-02**|**Kinematics-Induced Multimodal 3D Human Pose Estimation with Subject-Level Privacy**|Kaushik Bhargav Sivangi et.al.|[2610.02943](http://arxiv.org/abs/2610.02943)|null|
|**2026-09-28**|**Evaluating Machine Unlearning in ASR**|Diogo Dinis et.al.|[2609.34092](http://arxiv.org/abs/2609.34092)|null|
|**2026-09-27**|**The Privacy Fallacy of Crowdsourced Fine-Tuning: Extracting Proprietary Data via Topic-Based Poisoning**|Sae Furukawa et.al.|[2609.33985](http://arxiv.org/abs/2609.33985)|null|
|**2026-09-14**|**Don't Send What You Don't Need: Question-Guided Token Pruning as a Privacy Defense for Vision-Language Models**|Md Khalid Syfullah et.al.|[2609.15671](http://arxiv.org/abs/2609.15671)|null|
|**2026-09-13**|**CIG-MIA: Context-Induced Information Gain Membership Inference Attacks against Retrieval-Augmented Generation**|Tan Xue et.al.|[2609.14649](http://arxiv.org/abs/2609.14649)|null|
|**2026-09-11**|**Correlation-Guided Fast Machine Unlearning via Hessian Analysis**|Ayushi Thakur et.al.|[2609.12620](http://arxiv.org/abs/2609.12620)|null|
|**2026-09-11**|**Membership Inference via Pairwise Likelihood Ratios**|Shengjie Niu et.al.|[2609.12367](http://arxiv.org/abs/2609.12367)|null|
|**2026-09-10**|**Predicting Privacy Leakage from Weight Spectral Density**|Richard J. Preen et.al.|[2609.11780](http://arxiv.org/abs/2609.11780)|null|
|**2026-09-10**|**Empirical Evaluation of Membership Inference Attacks on NLP Text Classifiers: A Baseline Study on SST-2**|William Novak et.al.|[2609.10935](http://arxiv.org/abs/2609.10935)|null|
|**2026-09-08**|**Black-Box Membership Inference via Word-Level Probability Estimation**|Shengjie Niu et.al.|[2609.10611](http://arxiv.org/abs/2609.10611)|null|
|**2026-09-08**|**Adaptive Diffusion Freezing: Privacy-preserving Diffusion Models Against Membership Inference Attacks**|Jialu Guo et.al.|[2609.10608](http://arxiv.org/abs/2609.10608)|null|
|**2026-09-09**|**Keep Evaluation Fair: Detecting Data Leakage in Code Generation Benchmarks via Membership Inference Attacks**|Dongdong Zhao et.al.|[2609.09865](http://arxiv.org/abs/2609.09865)|null|
|**2026-09-09**|**Subgroup Membership Inference Audits of Differentially Private Synthetic Text**|Yidan Sun et.al.|[2609.09848](http://arxiv.org/abs/2609.09848)|null|
|**2026-09-11**|**The BatchNorm Illusion: Diagnosing Normalization Artifacts in Machine Unlearning Evaluation**|Aaryaman Kalani et.al.|[2609.08901](http://arxiv.org/abs/2609.08901)|null|
|**2026-09-09**|**Characterizing Privacy Risks of Quantum Machine Learning with Emergent Quantum-Native Access**|Liou Tang et.al.|[2609.05702](http://arxiv.org/abs/2609.05702)|null|
|**2026-09-02**|**Differentially private federated learning with Byzantine-robust aggregation: A cross-domain framework for secure model training in banking and healthcare systems**|Srikumar Nayak et.al.|[2609.03064](http://arxiv.org/abs/2609.03064)|null|
|**2026-09-01**|**Hearing the Whispers: Black-Box Membership Inference Attacks on Finetuned TTS Models**|Kunlin Cai et.al.|[2609.01723](http://arxiv.org/abs/2609.01723)|null|
|**2026-08-31**|**Balancing Privacy, Utility, and Safety in LLM Alignment through Preference Optimization**|Dishu Yang et.al.|[2608.30141](http://arxiv.org/abs/2608.30141)|null|
|**2026-08-28**|**Revisiting the Provable-Auditable Privacy Gap of DP-SGD**|Saloni Modi et.al.|[2608.28934](http://arxiv.org/abs/2608.28934)|null|
|**2026-08-28**|**FISGuard: Defending Against Membership Inference via Fixed Input Subspaces**|Haocheng Jiang et.al.|[2608.27836](http://arxiv.org/abs/2608.27836)|null|
|**2026-08-24**|**DIME: Query-Efficient Framework for Membership Inference on Diffusion Models**|Tue Do et.al.|[2608.22824](http://arxiv.org/abs/2608.22824)|null|
|**2026-08-23**|**Mitigating Explanation Leakage in Financial Fraud Detection Systems**|Muhammad Waleed Gul et.al.|[2608.22607](http://arxiv.org/abs/2608.22607)|null|
|**2026-07-31**|**Leak It: A Probabilistic Approach to Training-Data Extraction from Black-Box Language Models**|Victor Maricato et.al.|[2608.00144](http://arxiv.org/abs/2608.00144)|null|
|**2026-07-31**|**Have I Seen You? Embedding Behavior Signals Synthetic Face Dataset Membership**|Paweł Borsukiewicz et.al.|[2607.29144](http://arxiv.org/abs/2607.29144)|null|
|**2026-07-27**|**ScoreShield: Differentially Private Release of Similarity Scores**|Behrooz Razeghi et.al.|[2607.25041](http://arxiv.org/abs/2607.25041)|null|
|**2026-07-21**|**Auditing pretraining contamination in single-cell foundation model benchmarks**|Sarwan Ali et.al.|[2607.20572](http://arxiv.org/abs/2607.20572)|null|
|**2026-07-21**|**Code Division Modulation Layers Against Forgetting and Inference in Continual Gait Identification**|Simone Milani et.al.|[2607.19122](http://arxiv.org/abs/2607.19122)|null|
|**2026-07-18**|**Privacy Cost as Equity Input: A Group Fairness Criterion for Differentially Private Machine Learning**|Rakshit Naidu et.al.|[2607.16620](http://arxiv.org/abs/2607.16620)|null|
|**2026-05-09**|**JUMP: Single-Pass Membership Inference on Fine-Tuned Diffusion Language Models**|Yeachan Jun et.al.|[2607.16207](http://arxiv.org/abs/2607.16207)|null|
|**2026-07-15**|**When T2I Synthetic Data Backfires: Amplified Privacy Risks in Real-Synthetic Mix Training**|Na Li et.al.|[2607.13541](http://arxiv.org/abs/2607.13541)|null|
|**2026-07-09**|**Equivariant Quantum Clustering with Differential Privacy: Parameter-Efficient Privacy-Preserving Analysis Across Heterogeneous Sensitive Datasets**|B. M. Taslimul Haq et.al.|[2607.08092](http://arxiv.org/abs/2607.08092)|null|
|**2026-07-07**|**Auditing of Unlearning Algorithms**|Sahasrajit Sarmasarkar et.al.|[2607.05898](http://arxiv.org/abs/2607.05898)|null|
|**2026-07-06**|**From Multiplicity to Vulnerability: Privacy Amplification Risk from One-Dataset-Multiple-Model Exposure**|Qirui Huang et.al.|[2607.05111](http://arxiv.org/abs/2607.05111)|null|
|**2026-07-05**|**One Framework for All: Cross-Modal Membership Inference for Generative Models**|Dayong Ye et.al.|[2607.04339](http://arxiv.org/abs/2607.04339)|null|
|**2026-07-03**|**TIER: Trajectory-Invariant Explanation Regularization for Membership Privacy**|Varun Sharma et.al.|[2607.02903](http://arxiv.org/abs/2607.02903)|null|
|**2026-06-30**|**TabPATE: Differentially Private Tabular In-Context Learning Without Public Data**|Dariush Wahdany et.al.|[2606.31474](http://arxiv.org/abs/2606.31474)|null|
|**2026-06-29**|**Discard the Dross and Select the Essential: Pre-query Sample Selection for Black-box Membership Inference Attacks**|Dongdong Zhao et.al.|[2606.30081](http://arxiv.org/abs/2606.30081)|null|
|**2026-06-29**|**Experience Graphs: The Data Foundation for Self-Improving Agents**|Gang Liao et.al.|[2606.29823](http://arxiv.org/abs/2606.29823)|null|
|**2026-06-24**|**Privacy Vulnerabilities of Attention Layers in Tabular Foundation Models and Protection of High-Risk Queries**|Tânia Carvalho et.al.|[2606.26021](http://arxiv.org/abs/2606.26021)|null|
|**2026-06-18**|**bioETH-Beacon: A Confidential On-Chain Genomic Beacon with Encrypted Counts, Filters, and Bounded Noise over a Fully Homomorphic EVM**|Christos Galanopoulos et.al.|[2606.20315](http://arxiv.org/abs/2606.20315)|null|
|**2026-06-16**|**PSyGenTAB: A Privacy-Preserving Framework for Synthetic Clinical Tabular Data Generation via Constrained Optimization**|Arshia Ilaty et.al.|[2606.18518](http://arxiv.org/abs/2606.18518)|null|
|**2026-09-14**|**Differential Privacy of Gaussian Process Posterior Sampling**|Tomasz Maciazek et.al.|[2606.17995](http://arxiv.org/abs/2606.17995)|null|
|**2026-06-16**|**CheckMIABench: Firm Foundations For Membership Inference Attacks on Language Models**|Jeffrey G. Wang et.al.|[2606.17464](http://arxiv.org/abs/2606.17464)|null|
|**2026-07-20**|**Phantoms and Disclosures: A Statistical Framework for Auditing Privacy in Synthetic Data**|Kareem Amin et.al.|[2606.16952](http://arxiv.org/abs/2606.16952)|null|
|**2026-06-26**|**An Energy-Driven Framework for Privacy-Aware Synthetic Data Generation**|Pierpaolo Massoli et.al.|[2606.16488](http://arxiv.org/abs/2606.16488)|null|
|**2026-06-13**|**VLALeaks: Membership Inference Attacks against Vision-Language-Action Models**|Xukun Luan et.al.|[2606.15165](http://arxiv.org/abs/2606.15165)|null|
|**2026-06-11**|**How Should We Measure Empirical Risk when Synthesizing Population Data?**|Joshua Snoke et.al.|[2606.13902](http://arxiv.org/abs/2606.13902)|null|
|**2026-06-08**|**On Choosing the $μ$ Parameter in Gaussian Differential Privacy**|Bogdan Kulynych et.al.|[2606.09582](http://arxiv.org/abs/2606.09582)|null|
|**2026-08-11**|**Where Flow Matching Leaks: Characterising Membership Signals Along the Interpolation Path**|Thomas Sesmat et.al.|[2606.07271](http://arxiv.org/abs/2606.07271)|null|
|**2026-06-04**|**Quantifying the Privacy of Counterfactuals by Leveraging Membership Inference Attacks Against Synthetic Data**|Maryam Babaei et.al.|[2606.06334](http://arxiv.org/abs/2606.06334)|null|
|**2026-06-02**|**PURGE: Projected Unlearning via Retain-Guided Erasure**|Vedant Jawandhia et.al.|[2606.03808](http://arxiv.org/abs/2606.03808)|null|
|**2026-06-02**|**ImageAuditor: Membership Inference Attack against Image-based Retrieval-Augmented Generation**|Jinghuai Zhang et.al.|[2606.03354](http://arxiv.org/abs/2606.03354)|null|
|**2026-05-31**|**Differentially Private Datastore Generation for Retrieval-Augmented Inference**|Abdelrahman Abouelenein et.al.|[2606.01413](http://arxiv.org/abs/2606.01413)|null|
|**2026-05-28**|**FPLIER: Federated Pathway-Level Information Extractor**|Daniele Malpetti et.al.|[2605.29587](http://arxiv.org/abs/2605.29587)|null|
|**2026-05-28**|**A Full-Pipeline Framework for Evaluating Membership Inference Attacks in Machine Learning**|Ding Chen et.al.|[2605.29454](http://arxiv.org/abs/2605.29454)|null|
|**2026-05-27**|**MRMMIA: Membership Inference Attacks on Memory in Chat Agents**|Kai Chen et.al.|[2605.27825](http://arxiv.org/abs/2605.27825)|null|
|**2026-06-04**|**Detectability in Diversity: Improved Canary Crafting for Privacy Auditing in One Run**|Mathieu Dagréou et.al.|[2605.27292](http://arxiv.org/abs/2605.27292)|null|
|**2026-05-26**|**Black-box Membership Inference Attacks on the Pre-training Data of Image-generation Models**|Tao Qi et.al.|[2605.27020](http://arxiv.org/abs/2605.27020)|null|
|**2026-05-25**|**On Reliability of Efficient Membership Inference Vulnerability Evaluation**|Joonas Jälkö et.al.|[2605.25819](http://arxiv.org/abs/2605.25819)|null|
|**2026-05-23**|**Batch Normalization Amplifies Memorization and Privacy Risks**|Ngoc Phu Doan et.al.|[2605.24420](http://arxiv.org/abs/2605.24420)|null|
|**2026-08-16**|**Five Queries Are Enough: Query-Efficient and Surrogate-Free Membership Inference Attacks on RAG via Entailment**|Nguyen Linh Bao Nguyen et.al.|[2605.24312](http://arxiv.org/abs/2605.24312)|null|
|**2026-05-22**|**Extracting Training Data from Diffusion Language Models via Infilling**|Yihan Wang et.al.|[2605.24173](http://arxiv.org/abs/2605.24173)|null|
|**2026-05-22**|**Boundary-targeted Membership Inference Attacks on Safety Classifiers**|Anthony Hughes et.al.|[2605.22373](http://arxiv.org/abs/2605.22373)|null|
|**2026-06-06**|**Causal Unlearning in Collaborative Optimization: Exact and Approximate Influence Reversal under Adversarial Contributions**|Ali Mahdavi et.al.|[2605.20341](http://arxiv.org/abs/2605.20341)|null|
|**2026-05-31**|**Auditing Privacy in Multi-Tenant RAG under Account Collusion**|Florian A. D. Burnat et.al.|[2605.19847](http://arxiv.org/abs/2605.19847)|null|
|**2026-05-17**|**Single-Sample Black-Box Membership Inference Attack against Vision-Language Models via Cross-modal Semantic Alignment**|Jiaqing Li et.al.|[2605.17341](http://arxiv.org/abs/2605.17341)|null|
|**2026-05-19**|**Membership Inference Attacks on Discrete Diffusion Language Models**|Shailesh Kasivelrajan et.al.|[2605.16445](http://arxiv.org/abs/2605.16445)|null|
|**2026-05-14**|**Privacy Evaluation of Generative Models for Trajectory Generation**|Stavros Bouras et.al.|[2605.15246](http://arxiv.org/abs/2605.15246)|null|
|**2026-05-14**|**ReMIA: a Powerful and Efficient Alternative to Membership Inference Attacks against Synthetic Data Generators**|Davide Scassola et.al.|[2605.14686](http://arxiv.org/abs/2605.14686)|null|
|**2026-05-12**|**DistractMIA: Black-Box Membership Inference on Vision-Language Models via Semantic Distraction**|Hongyi Tang et.al.|[2605.12574](http://arxiv.org/abs/2605.12574)|null|
|**2026-05-12**|**FERMI: Exploiting Relations for Membership Inference Against Tabular Diffusion Models**|Abtin Mahyar et.al.|[2605.11527](http://arxiv.org/abs/2605.11527)|null|
|**2026-06-02**|**Unlearning with Asymmetric Sources: Improved Unlearning-Utility Trade-off with Public Data**|Ahmed Mehdi Inane et.al.|[2605.11170](http://arxiv.org/abs/2605.11170)|null|
|**2026-05-08**|**Improving Parameter-Efficient Federated Learning with Differentially Private Refactorization**|Linh Tran et.al.|[2605.08443](http://arxiv.org/abs/2605.08443)|null|
|**2026-06-04**|**SHRED: Retain-Set-Free Unlearning via Self-Distillation with Logit Demotion**|Zizhao Hu et.al.|[2605.07482](http://arxiv.org/abs/2605.07482)|null|
|**2026-05-08**|**Membership Inference Attacks on Vision-Language-Action Models**|Yuefeng Peng et.al.|[2605.07088](http://arxiv.org/abs/2605.07088)|null|
|**2026-05-07**|**On Privacy Leakage in Tabular Diffusion Models: Influential Factors, Attacker Knowledge, and Metrics**|Masoumeh Shafieinejad et.al.|[2605.06835](http://arxiv.org/abs/2605.06835)|null|
|**2026-05-24**|**PACZero: PAC-Private Fine-Tuning of Language Models via Sign Quantization**|Murat Bilgehan Ertan et.al.|[2605.06505](http://arxiv.org/abs/2605.06505)|null|
|**2026-05-07**|**Pop Quiz Attack: Black-box Membership Inference Attacks Against Large Language Models**|Zeyuan Chen et.al.|[2605.06423](http://arxiv.org/abs/2605.06423)|null|
|**2026-05-05**|**Membership Inference Attacks for Retrieval Based In-Context Learning for Document Question Answering**|Tejas Kulkarni et.al.|[2605.04116](http://arxiv.org/abs/2605.04116)|null|
|**2026-05-04**|**MuCALD-SplitFed: Causal-Latent Diffusion for Privacy-Preserving Multi-Task Split-Federated Medical Image Segmentation**|Chamani Shiranthika et.al.|[2605.04108](http://arxiv.org/abs/2605.04108)|null|
|**2026-05-05**|**Stable Multimodal Graph Unlearning via Feature-Dimension Aware Quantile Selection**|Jingjing Zhou et.al.|[2605.03303](http://arxiv.org/abs/2605.03303)|null|
|**2026-05-04**|**On the Privacy of LLMs: An Ablation Study**|Karima Makhlouf et.al.|[2605.02255](http://arxiv.org/abs/2605.02255)|null|
|**2026-05-08**|**Metric Unreliability in Multimodal Machine Unlearning: A Systematic Analysis and Principled Unified Score**|Abdullah Ahmad Khan et.al.|[2605.02206](http://arxiv.org/abs/2605.02206)|null|
|**2026-05-30**|**Revisiting Privacy Leakage in Machine Unlearning: Membership Inference Beyond the Forgotten Set**|Jie Fu et.al.|[2605.01129](http://arxiv.org/abs/2605.01129)|null|
|**2026-05-01**|**E-MIA: Exam-Style Black-Box Membership Inference Attacks against RAG Systems**|Zelin Guan et.al.|[2605.00955](http://arxiv.org/abs/2605.00955)|null|
|**2026-04-29**|**Membership Inference Attacks Against Video Large Language Models**|Wei Song et.al.|[2604.27002](http://arxiv.org/abs/2604.27002)|null|
|**2026-04-27**|**IPRU: Input-Perturbation-based Radio Frequency Fingerprinting Unlearning for LAWNs**|Ce Liu et.al.|[2604.24022](http://arxiv.org/abs/2604.24022)|null|
|**2026-04-26**|**LLM-CEG: Extending the Classification Error Gauge Framework for Privacy Auditing of Large Language Models**|Kato Mivule et.al.|[2604.23795](http://arxiv.org/abs/2604.23795)|null|
|**2026-04-23**|**Separable Expert Architecture: Toward Privacy-Preserving LLM Personalization via Composable Adapters and Deletable User Proxies**|Chris Schneider et.al.|[2604.21571](http://arxiv.org/abs/2604.21571)|null|
|**2026-04-23**|**Toward Efficient Membership Inference Attacks against Federated Large Language Models: A Projection Residual Approach**|Guilin Deng et.al.|[2604.21197](http://arxiv.org/abs/2604.21197)|null|
|**2026-04-21**|**Generalization and Membership Inference Attack a Practical Perspective**|Fateme Rahmani et.al.|[2604.19936](http://arxiv.org/abs/2604.19936)|null|
|**2026-04-21**|**DECIFR: Domain-Aware Exfiltration of Circuit Information from Federated Gradient Reconstruction**|Gijung Lee et.al.|[2604.19915](http://arxiv.org/abs/2604.19915)|null|
|**2026-04-21**|**A Data-Free Membership Inference Attack on Federated Learning in Hardware Assurance**|Gijung Lee et.al.|[2604.19891](http://arxiv.org/abs/2604.19891)|null|
|**2026-04-29**|**A Dual Perspective on Synthetic Trajectory Generators: Utility Framework and Privacy Vulnerabilities**|Aya Cherigui et.al.|[2604.19653](http://arxiv.org/abs/2604.19653)|null|
|**2026-04-21**|**Detecting Data Contamination in Large Language Models**|Juliusz Janicki et.al.|[2604.19561](http://arxiv.org/abs/2604.19561)|null|
|**2026-04-15**|**Evaluating Differential Privacy Against Membership Inference in Federated Learning: Insights from the NIST Genomics Red Team Challenge**|Gustavo de Carvalho Bertoli et.al.|[2604.12737](http://arxiv.org/abs/2604.12737)|null|
|**2026-04-12**|**Membership Inference Attacks Expose Participation Privacy in ECG Foundation Encoders**|Ziyu Wang et.al.|[2604.10424](http://arxiv.org/abs/2604.10424)|null|
|**2026-04-10**|**Data Selection Effects on Self-Supervised Learning of Audio Representations for French Audiovisual Broadcasts**|Valentin Pelloin et.al.|[2604.09472](http://arxiv.org/abs/2604.09472)|null|
|**2026-04-03**|**Learning the Signature of Memorization in Autoregressive Language Models**|David Ilić et.al.|[2604.03199](http://arxiv.org/abs/2604.03199)|null|
|**2026-04-03**|**A Unified Perspective on Adversarial Membership Manipulation in Vision Models**|Ruize Gao et.al.|[2604.02780](http://arxiv.org/abs/2604.02780)|null|
|**2026-04-01**|**DISCO-TAB: A Hierarchical Reinforcement Learning Framework for Privacy-Preserving Synthesis of Complex Clinical Data**|Arshia Ilaty et.al.|[2604.01481](http://arxiv.org/abs/2604.01481)|null|
|**2026-04-01**|**SERSEM: Selective Entropy-Weighted Scoring for Membership Inference in Code Language Models**|Kıvanç Kuzey Dikici et.al.|[2604.01147](http://arxiv.org/abs/2604.01147)|null|
|**2026-04-01**|**AutoMIA: Improved Baselines for Membership Inference Attack via Agentic Self-Exploration**|Ruhao Liu et.al.|[2604.01014](http://arxiv.org/abs/2604.01014)|null|
|**2026-04-01**|**G-Drift MIA: Membership Inference via Gradient-Induced Feature Drift in LLMs**|Ravi Ranjan et.al.|[2604.00419](http://arxiv.org/abs/2604.00419)|null|
|**2026-04-15**|**ReproMIA: A Comprehensive Analysis of Model Reprogramming for Proactive Membership Inference Attacks**|Chihan Huang et.al.|[2603.28942](http://arxiv.org/abs/2603.28942)|null|
|**2026-06-16**|**Membership Inference Attacks against Large Audio Language Models**|Jia-Kai Dong et.al.|[2603.28378](http://arxiv.org/abs/2603.28378)|null|
|**2026-03-26**|**MemGuard-Alpha: Detecting and Filtering Memorization-Contaminated Signals in LLM-Based Financial Forecasting via Membership Inference and Cross-Model Disagreement**|Anisha Roy et.al.|[2603.26797](http://arxiv.org/abs/2603.26797)|null|
|**2026-03-25**|**AI Security in the Foundation Model Era: A Comprehensive Survey from a Unified Perspective**|Zhenyi Wang et.al.|[2603.24857](http://arxiv.org/abs/2603.24857)|null|
|**2026-03-25**|**Synthetic Cardiac MRI Image Generation using Deep Generative Models**|Ishan Kumarasinghe et.al.|[2603.24764](http://arxiv.org/abs/2603.24764)|null|
|**2026-03-25**|**Uncovering Memorization in Timeseries Imputation models: LBRM Membership Inference and its link to attribute Leakage**|Faiz Taleb et.al.|[2603.24213](http://arxiv.org/abs/2603.24213)|null|
|**2026-03-24**|**A Critical Review on the Effectiveness and Privacy Threats of Membership Inference Attacks**|Najeeb Jebreel et.al.|[2603.22987](http://arxiv.org/abs/2603.22987)|null|
|**2026-03-23**|**Towards Secure Retrieval-Augmented Generation: A Comprehensive Review of Threats, Defenses and Benchmarks**|Yanming Mu et.al.|[2603.21654](http://arxiv.org/abs/2603.21654)|null|
|**2026-03-19**|**Automated Membership Inference Attacks: Discovering MIA Signal Computations using LLM Agents**|Toan Tran et.al.|[2603.19375](http://arxiv.org/abs/2603.19375)|null|
|**2026-05-13**|**MIDST Challenge at SaTML 2025: Membership Inference over Diffusion-models-based Synthetic Tabular data**|Masoumeh Shafieinejad et.al.|[2603.19185](http://arxiv.org/abs/2603.19185)|null|
|**2026-07-13**|**Generalization and Memorization in Rectified Flow**|Mingxing Rao et.al.|[2603.13421](http://arxiv.org/abs/2603.13421)|null|
|**2026-03-13**|**Learnability and Privacy Vulnerability are Entangled in a Few Critical Weights**|Xingli Fang et.al.|[2603.13186](http://arxiv.org/abs/2603.13186)|null|
|**2026-03-12**|**Exponential-Family Membership Inference: From LiRA and RMIA to BaVarIA**|Rickard Brännvall et.al.|[2603.11799](http://arxiv.org/abs/2603.11799)|null|
|**2026-03-11**|**Quantifying Membership Disclosure Risk for Tabular Synthetic Data Using Kernel Density Estimators**|Rajdeep Pathak et.al.|[2603.10937](http://arxiv.org/abs/2603.10937)|null|
|**2026-03-08**|**Revisiting the LiRA Membership Inference Attack Under Realistic Assumptions**|Najeeb Jebreel et.al.|[2603.07567](http://arxiv.org/abs/2603.07567)|null|
|**2026-03-04**|**Privacy-Preserving Collaborative Medical Image Segmentation Using Latent Transform Networks**|Saheed Ademola Bello et.al.|[2603.05541](http://arxiv.org/abs/2603.05541)|null|
|**2026-03-02**|**Characterizing Memorization in Diffusion Language Models: Generalized Extraction and Sampling Effects**|Xiaoyu Luo et.al.|[2603.02333](http://arxiv.org/abs/2603.02333)|null|
|**2026-03-02**|**Extracting Training Dialogue Data from Large Language Model based Task Bots**|Shuo Zhang et.al.|[2603.01550](http://arxiv.org/abs/2603.01550)|null|
|**2026-02-28**|**Curation Leaks: Membership Inference Attacks against Data Curation for Machine Learning**|Dariush Wahdany et.al.|[2603.00811](http://arxiv.org/abs/2603.00811)|null|
|**2026-02-28**|**Unlearning Evaluation through Subset Statistical Independence**|Chenhao Zhang et.al.|[2603.00587](http://arxiv.org/abs/2603.00587)|null|
|**2026-02-26**|**No Caption, No Problem: Caption-Free Membership Inference via Model-Fitted Embeddings**|Joonsung Jeon et.al.|[2602.22689](http://arxiv.org/abs/2602.22689)|null|
|**2026-05-11**|**Mitigating Membership Inference in Intermediate Representations with Differentially Private Training**|Jiayang Meng et.al.|[2602.22611](http://arxiv.org/abs/2602.22611)|null|
|**2026-02-22**|**Learning to Detect Language Model Training Data via Active Reconstruction**|Junjie Oscar Yin et.al.|[2602.19020](http://arxiv.org/abs/2602.19020)|null|
|**2026-06-23**|**LoMime: Query-Efficient Membership Inference using Model Extraction in Label-Only Settings**|Abdullah Caglar Oksuz et.al.|[2602.18934](http://arxiv.org/abs/2602.18934)|null|
|**2026-02-21**|**Prior Aware Memorization: An Efficient Metric for Distinguishing Memorization from Generalization in Large Language Models**|Trishita Tiwari et.al.|[2602.18733](http://arxiv.org/abs/2602.18733)|null|
|**2026-05-09**|**Sequential Membership Inference Attacks**|Thomas Michel et.al.|[2602.16596](http://arxiv.org/abs/2602.16596)|null|
|**2026-05-26**|**Assessing Per-Sample Membership Inference Vulnerability without Retraining**|Valentin Dorseuil et.al.|[2602.15919](http://arxiv.org/abs/2602.15919)|null|
|**2026-01-26**|**NLP Privacy Risk Identification in Social Media (NLP-PRISM): A Survey**|Dhiman Goswami et.al.|[2602.15866](http://arxiv.org/abs/2602.15866)|null|
|**2026-01-30**|**AST-PAC: AST-guided Membership Inference for Code**|Roham Koohestani et.al.|[2602.13240](http://arxiv.org/abs/2602.13240)|null|
|**2026-02-13**|**Neighborhood Blending: A Lightweight Inference-Time Defense Against Membership Inference Attacks**|Osama Zafar et.al.|[2602.12943](http://arxiv.org/abs/2602.12943)|null|
|**2026-05-08**|**Finding Connections: Membership Inference Attacks for the Multi-Table Synthetic Data Setting**|Joshua Ward et.al.|[2602.07126](http://arxiv.org/abs/2602.07126)|null|
|**2026-06-05**|**SecretFan: Synthesizing Realistic Data without Breaking Privacy**|Laura Plein et.al.|[2602.05833](http://arxiv.org/abs/2602.05833)|null|
|**2026-02-05**|**LeakBoost: Perceptual-Loss-Based Membership Inference Attack**|Amit Kravchik Taub et.al.|[2602.05748](http://arxiv.org/abs/2602.05748)|null|
|**2026-02-03**|**Explanations Leak: Membership Inference with Differential Privacy and Active Learning Defense**|Fatima Ezzeddine et.al.|[2602.03611](http://arxiv.org/abs/2602.03611)|null|
|**2026-06-15**|**Causal Evaluation of Membership Inference Attacks**|Mathieu Even et.al.|[2602.02819](http://arxiv.org/abs/2602.02819)|null|
|**2026-02-02**|**FUPareto: Bridging the Forgetting-Utility Gap in Federated Unlearning via Pareto Augmented Optimization**|Zeyan Wang et.al.|[2602.01852](http://arxiv.org/abs/2602.01852)|null|
|**2026-02-02**|**Membership Inference Attack Against Music Diffusion Models via Generative Manifold Perturbation**|Yuxuan Liu et.al.|[2602.01645](http://arxiv.org/abs/2602.01645)|null|
|**2026-05-07**|**SMI: Statistical Membership Inference for Reliable Unlearned Model Auditing**|Jialong Sun et.al.|[2602.01150](http://arxiv.org/abs/2602.01150)|null|
|**2026-05-21**|**Provably Protecting Fine-Tuned LLMs from Training Data Extraction while Preserving Utility**|Tom Segal et.al.|[2602.00688](http://arxiv.org/abs/2602.00688)|null|
|**2026-01-30**|**Protecting Private Code in IDE Autocomplete using Differential Privacy**|Evgeny Grigorenko et.al.|[2601.22935](http://arxiv.org/abs/2601.22935)|null|
|**2026-01-29**|**LoRA and Privacy: When Random Projections Help (and When They Don't)**|Yaxi Hu et.al.|[2601.21719](http://arxiv.org/abs/2601.21719)|null|
|**2026-01-29**|**Noise as a Probe: Membership Inference Attacks on Diffusion Models Leveraging Initial Noise**|Puwei Lian et.al.|[2601.21628](http://arxiv.org/abs/2601.21628)|null|
|**2026-01-27**|**What Hard Tokens Reveal: Exploiting Low-confidence Tokens for Membership Inference Attacks against Large Language Models**|Md Tasnim Jawad et.al.|[2601.20885](http://arxiv.org/abs/2601.20885)|null|
|**2026-02-06**|**Membership Inference Attacks Against Fine-tuned Diffusion Language Models**|Yuetian Chen et.al.|[2601.20125](http://arxiv.org/abs/2601.20125)|null|
|**2026-01-26**|**AttenMIA: LLM Membership Inference Attack through Attention Signals**|Pedram Zaree et.al.|[2601.18110](http://arxiv.org/abs/2601.18110)|null|
|**2026-01-24**|**Res-MIA: A Training-Free Resolution-Based Membership Inference Attack on Federated Learning Models**|Mohammad Zare et.al.|[2601.17378](http://arxiv.org/abs/2601.17378)|null|
|**2026-01-22**|**SoK: Challenges in Tabular Membership Inference Attacks**|Cristina Pêra et.al.|[2601.15874](http://arxiv.org/abs/2601.15874)|null|
|**2026-01-20**|**When Reasoning Leaks Membership: Membership Inference Attack on Black-box Large Reasoning Models**|Ruihan Hu et.al.|[2601.13607](http://arxiv.org/abs/2601.13607)|null|
|**2026-01-19**|**On the Evidentiary Limits of Membership Inference for Copyright Auditing**|Murat Bilgehan Ertan et.al.|[2601.12937](http://arxiv.org/abs/2601.12937)|null|
|**2026-01-17**|**SynQP: A Framework and Metrics for Evaluating the Quality and Privacy Risk of Synthetic Data**|Bing Hu et.al.|[2601.12124](http://arxiv.org/abs/2601.12124)|null|
|**2026-04-13**|**Powerful Training-Free Membership Inference Against Autoregressive Language Models**|David Ilić et.al.|[2601.12104](http://arxiv.org/abs/2601.12104)|null|
|**2026-01-16**|**Membership Inference on LLMs in the Wild**|Jiatong Yi et.al.|[2601.11314](http://arxiv.org/abs/2601.11314)|null|
|**2026-01-16**|**VidLeaks: Membership Inference Attacks Against Text-to-Video Models**|Li Wang et.al.|[2601.11210](http://arxiv.org/abs/2601.11210)|null|
|**2026-01-15**|**Privacy Enhanced PEFT: Tensor Train Decomposition Improves Privacy Utility Tradeoffs under DP-SGD**|Pradip Kunwar et.al.|[2601.10045](http://arxiv.org/abs/2601.10045)|null|
|**2026-01-14**|**STaR: Sensitive Trajectory Regulation for Unlearning in Large Reasoning Models**|Jingjing Zhou et.al.|[2601.09281](http://arxiv.org/abs/2601.09281)|null|
|**2026-01-11**|**United We Defend: Collaborative Membership Inference Defenses in Federated Learning**|Li Bai et.al.|[2601.06866](http://arxiv.org/abs/2601.06866)|null|
|**2026-02-07**|**Leveraging Soft Prompts for Privacy Attacks in Federated Prompt Tuning**|Quan Minh Nguyen et.al.|[2601.06641](http://arxiv.org/abs/2601.06641)|null|
|**2026-01-08**|**Leveraging Membership Inference Attacks for Privacy Measurement in Federated Learning for Remote Sensing Images**|Anh-Kiet Duong et.al.|[2601.06200](http://arxiv.org/abs/2601.06200)|null|
|**2026-05-29**|**Sequential Subspace Noise Injection Prevents Accuracy Collapse in Certified Unlearning**|Polina Dolgova et.al.|[2601.05134](http://arxiv.org/abs/2601.05134)|null|
|**2026-05-26**|**Shadow Unlearning: A Neuro-Semantic Approach to Fidelity-Preserving Faceless Forgetting in LLMs**|Dinesh Srivasthav P et.al.|[2601.04275](http://arxiv.org/abs/2601.04275)|null|
|**2026-01-07**|**Inference Attacks Against Graph Generative Diffusion Models**|Xiuling Wang et.al.|[2601.03701](http://arxiv.org/abs/2601.03701)|null|
|**2026-01-06**|**DeepLeak: Privacy Enhancing Hardening of Model Explanations Against Membership Leakage**|Firas Ben Hmida et.al.|[2601.03429](http://arxiv.org/abs/2601.03429)|null|
|**2026-03-05**|**Window-based Membership Inference Attacks Against Fine-tuned Large Language Models**|Yuetian Chen et.al.|[2601.02751](http://arxiv.org/abs/2601.02751)|null|
|**2026-01-24**|**Towards Privacy-Preserving Mental Health Support with Large Language Models**|Dong Xue et.al.|[2601.01993](http://arxiv.org/abs/2601.01993)|null|
|**2025-12-26**|**Secure and Explainable Fraud Detection in Finance via Hierarchical Multi-source Dataset Distillation**|Yiming Qian et.al.|[2512.21866](http://arxiv.org/abs/2512.21866)|null|
|**2025-12-25**|**Assessing the Effectiveness of Membership Inference on Generative Music**|Kurtis Chow et.al.|[2512.21762](http://arxiv.org/abs/2512.21762)|null|
|**2026-01-24**|**A Reinforcement Learning Approach to Synthetic Data Generation**|Natalia Espinosa-Dice et.al.|[2512.21395](http://arxiv.org/abs/2512.21395)|null|
|**2025-12-29**|**Differentially Private Feature Release for Wireless Sensing: Adaptive Privacy Budget Allocation on CSI Spectrograms**|Ipek Sena Yilmaz et.al.|[2512.20323](http://arxiv.org/abs/2512.20323)|null|
|**2025-12-18**|**PrivateXR: Defending Privacy Attacks in Extended Reality Through Explainable AI-Guided Differential Privacy**|Ripan Kumar Kundu et.al.|[2512.16851](http://arxiv.org/abs/2512.16851)|null|
|**2025-12-21**|**In-Context Probing for Membership Inference in Fine-Tuned Language Models**|Zhexi Lu et.al.|[2512.16292](http://arxiv.org/abs/2512.16292)|null|
|**2025-12-17**|**Bits for Privacy: Evaluating Post-Training Quantization via Membership Inference**|Chenxiang Zhang et.al.|[2512.15335](http://arxiv.org/abs/2512.15335)|null|
|**2025-12-17**|**An Efficient Gradient-Based Inference Attack for Federated Learning**|Pablo Montaña-Fernández et.al.|[2512.15143](http://arxiv.org/abs/2512.15143)|null|
|**2025-12-16**|**PerProb: Indirectly Evaluating Memorization in Large Language Models**|Yihan Liao et.al.|[2512.14600](http://arxiv.org/abs/2512.14600)|null|
|**2026-02-26**|**On the Effectiveness of Membership Inference in Targeted Data Extraction from Large Language Models**|Ali Al Sahili et.al.|[2512.13352](http://arxiv.org/abs/2512.13352)|null|
|**2026-02-13**|**Membership and Dataset Inference Attacks on Large Audio Generative Models**|Jakub Proboszcz et.al.|[2512.09654](http://arxiv.org/abs/2512.09654)|null|
|**2025-12-10**|**Reference Recommendation based Membership Inference Attack against Hybrid-based Recommender Systems**|Xiaoxiao Chi et.al.|[2512.09442](http://arxiv.org/abs/2512.09442)|null|
|**2026-05-08**|**When Tables Leak: Attacking String Memorization in LLM-Based Tabular Data Generation**|Joshua Ward et.al.|[2512.08875](http://arxiv.org/abs/2512.08875)|null|
|**2025-12-09**|**Secure and Privacy-Preserving Federated Learning for Next-Generation Underground Mine Safety**|Mohamed Elmahallawy et.al.|[2512.08862](http://arxiv.org/abs/2512.08862)|null|
|**2025-12-09**|**Exposing and Defending Membership Leakage in Vulnerability Prediction Models**|Yihan Liao et.al.|[2512.08291](http://arxiv.org/abs/2512.08291)|null|
|**2025-12-07**|**Toward Reliable Machine Unlearning: Theory, Algorithms, and Evaluation**|Ali Ebrahimpour-Boroojeny et.al.|[2512.06993](http://arxiv.org/abs/2512.06993)|null|
|**2025-12-05**|**When Privacy Isn't Synthetic: Hidden Data Leakage in Generative AI Models**|S. M. Mustaqim et.al.|[2512.06062](http://arxiv.org/abs/2512.06062)|null|
|**2026-05-21**|**Lost in Modality: Evaluating the Effectiveness of Text-Based Membership Inference Attacks on Large Multimodal Models**|Ziyi Tong et.al.|[2512.03121](http://arxiv.org/abs/2512.03121)|null|
|**2025-12-01**|**Ensemble Privacy Defense for Knowledge-Intensive LLMs against Membership Inference Attacks**|Haowei Fu et.al.|[2512.03100](http://arxiv.org/abs/2512.03100)|null|
|**2025-12-02**|**FiMMIA: scaling semantic perturbation-based membership inference across modalities**|Anton Emelyanov et.al.|[2512.02786](http://arxiv.org/abs/2512.02786)|null|
|**2026-06-13**|**Are Neuro-Inspired Multi-Modal Vision-Language Models Resilient to Membership Inference Privacy Leakage?**|David Amebley et.al.|[2511.20710](http://arxiv.org/abs/2511.20710)|null|
|**2025-11-25**|**Quantifying the Privacy Implications of High-Fidelity Synthetic Network Traffic**|Van Tran et.al.|[2511.20497](http://arxiv.org/abs/2511.20497)|null|
|**2025-11-22**|**Privacy Auditing of Multi-domain Graph Pre-trained Model under Membership Inference Attacks**|Jiayi Luo et.al.|[2511.17989](http://arxiv.org/abs/2511.17989)|null|
|**2025-11-20**|**Membership Inference Attacks Beyond Overfitting**|Mona Khalil et.al.|[2511.16792](http://arxiv.org/abs/2511.16792)|null|
|**2025-11-20**|**As If We've Met Before: LLMs Exhibit Certainty in Recognizing Seen Files**|Haodong Li et.al.|[2511.15192](http://arxiv.org/abs/2511.15192)|null|
|**2025-11-19**|**Effective Code Membership Inference for Code Completion Models via Adversarial Prompts**|Yuan Jiang et.al.|[2511.15107](http://arxiv.org/abs/2511.15107)|null|
|**2026-03-19**|**Membership Inference Attack against Large Language Model-based Recommendation Systems: A New Distillation-based Paradigm**|Li Cuihong et.al.|[2511.14763](http://arxiv.org/abs/2511.14763)|null|
|**2026-05-09**|**Auditing Data Membership in Reinforcement Learning With Verifiable Rewards**|Yule Liu et.al.|[2511.14045](http://arxiv.org/abs/2511.14045)|null|
|**2026-05-07**|**SnapAudit: Active Auditing of Differentially Private In-Context Learning via Snapshot-Based Simulation**|Yuyang Xia et.al.|[2511.13502](http://arxiv.org/abs/2511.13502)|null|
|**2025-11-15**|**BudgetLeak: Membership Inference Attacks on RAG Systems via the Generation Budget Side Channel**|Hao Li et.al.|[2511.12043](http://arxiv.org/abs/2511.12043)|null|
|**2025-11-13**|**How Worrying Are Privacy Attacks Against Machine Learning?**|Josep Domingo-Ferrer et.al.|[2511.10516](http://arxiv.org/abs/2511.10516)|null|
|**2025-11-13**|**DP-GENG : Differentially Private Dataset Distillation Guided by DP-Generated Data**|Shuo Shi et.al.|[2511.09876](http://arxiv.org/abs/2511.09876)|null|
|**2025-12-18**|**Biologically-Informed Hybrid Membership Inference Attacks on Generative Genomic Models**|Asia Belfiore et.al.|[2511.07503](http://arxiv.org/abs/2511.07503)|null|
|**2025-11-10**|**Uncovering Pretraining Code in LLMs: A Syntax-Aware Attribution Approach**|Yuanheng Li et.al.|[2511.07033](http://arxiv.org/abs/2511.07033)|null|
|**2025-11-07**|**Embedding-Space Data Augmentation to Prevent Membership Inference Attacks in Clinical Time Series Forecasting**|Marius Fracarolli et.al.|[2511.05289](http://arxiv.org/abs/2511.05289)|null|
|**2025-11-06**|**P-MIA: A Profiled-Based Membership Inference Attack on Cognitive Diagnosis Models**|Mingliang Hou et.al.|[2511.04716](http://arxiv.org/abs/2511.04716)|null|
|**2025-11-04**|**Enhancing Federated Learning Privacy with QUBO**|Andras Ferenczi et.al.|[2511.02785](http://arxiv.org/abs/2511.02785)|null|
|**2025-11-03**|**Black-Box Membership Inference Attack for LVLMs via Prior Knowledge-Calibrated Memory Probing**|Jinhua Yin et.al.|[2511.01952](http://arxiv.org/abs/2511.01952)|null|
|**2025-11-02**|**FedOnco-Bench: A Reproducible Benchmark for Privacy-Aware Federated Tumor Segmentation with Synthetic CT Data**|Viswa Chaitanya Marella et.al.|[2511.00795](http://arxiv.org/abs/2511.00795)|null|
|**2025-10-31**|**EL-MIA: Quantifying Membership Inference Risks of Sensitive Entities in LLMs**|Ali Satvaty et.al.|[2511.00192](http://arxiv.org/abs/2511.00192)|null|
|**2026-05-10**|**Fast-MIA: Efficient and Scalable Membership Inference for LLMs**|Hiromu Takahashi et.al.|[2510.23074](http://arxiv.org/abs/2510.23074)|null|
|**2025-10-22**|**Training data membership inference via Gaussian process meta-modeling: a post-hoc analysis approach**|Yongchao Huang et.al.|[2510.21846](http://arxiv.org/abs/2510.21846)|null|
|**2026-04-17**|**Noise Aggregation Analysis Driven by Small-Noise Injection: Efficient Membership Inference for Diffusion Models**|Guo Li et.al.|[2510.21783](http://arxiv.org/abs/2510.21783)|null|
|**2025-10-22**|**The Tail Tells All: Estimating Model-Level Membership Inference Vulnerability Without Reference Models**|Euodia Dodd et.al.|[2510.19773](http://arxiv.org/abs/2510.19773)|null|
|**2026-02-10**|**Machine Text Detectors are Membership Inference Attacks**|Ryuto Koike et.al.|[2510.19492](http://arxiv.org/abs/2510.19492)|null|
|**2025-10-23**|**Extracting alignment data in open models**|Federico Barbero et.al.|[2510.18554](http://arxiv.org/abs/2510.18554)|null|
|**2025-12-02**|**OpenLVLM-MIA: A Controlled Benchmark Revealing the Limits of Membership Inference Attacks on Large Vision-Language Models**|Ryoto Miyamoto et.al.|[2510.16295](http://arxiv.org/abs/2510.16295)|null|
|**2025-10-17**|**The Hidden Cost of Modeling P(X): Vulnerability to Membership Inference Attacks in Generative Text Classifiers**|Owais Makroo et.al.|[2510.16122](http://arxiv.org/abs/2510.16122)|null|
|**2025-10-16**|**Membership Inference over Diffusion-models-based Synthetic Tabular Data**|Peini Cheng et.al.|[2510.16037](http://arxiv.org/abs/2510.16037)|null|
|**2026-03-02**|**SMOTE and Mirrors: Exposing Privacy Leakage from Synthetic Minority Oversampling**|Georgi Ganev et.al.|[2510.15083](http://arxiv.org/abs/2510.15083)|null|
|**2025-10-15**|**Toward Efficient Inference Attacks: Shadow Model Sharing via Mixture-of-Experts**|Li Bai et.al.|[2510.13451](http://arxiv.org/abs/2510.13451)|null|
|**2026-02-25**|**ImpMIA: Leveraging Implicit Bias for Membership Inference Attack**|Yuval Golbari et.al.|[2510.10625](http://arxiv.org/abs/2510.10625)|null|
|**2025-10-07**|**DP-SNP-TIHMM: Differentially Private, Time-Inhomogeneous Hidden Markov Models for Synthesizing Genome-Wide Association Datasets**|Shadi Rahimian et.al.|[2510.05777](http://arxiv.org/abs/2510.05777)|null|
|**2025-10-08**|**Empirical Comparison of Membership Inference Attacks in Deep Transfer Learning**|Yuxuan Bai et.al.|[2510.05753](http://arxiv.org/abs/2510.05753)|null|
|**2026-05-25**|**Membership Inference Attacks on Tokenizers of Large Language Models**|Meng Tong et.al.|[2510.05699](http://arxiv.org/abs/2510.05699)|null|
|**2025-10-09**|**(Token-Level) InfoRMIA: Stronger Membership Inference and Memorization Assessment for LLMs**|Jiashu Tao et.al.|[2510.05582](http://arxiv.org/abs/2510.05582)|null|
|**2025-10-03**|**Leave No TRACE: Black-box Detection of Copyrighted Dataset Usage in Large Language Models via Watermarking**|Jingqi Zhang et.al.|[2510.02962](http://arxiv.org/abs/2510.02962)|null|
|**2025-10-02**|**Position: Privacy Is Not Just Memorization!**|Niloofar Mireshghallah et.al.|[2510.01645](http://arxiv.org/abs/2510.01645)|null|
|**2026-04-23**|**Score-based Membership Inference on Diffusion Models**|Mingxing Rao et.al.|[2509.25003](http://arxiv.org/abs/2509.25003)|null|
|**2026-01-26**|**VoxGuard: Evaluating User and Attribute Privacy in Speech via Membership Inference Attacks**|Efthymios Tsaprazlis et.al.|[2509.18413](http://arxiv.org/abs/2509.18413)|null|
|**2025-09-22**|**Synth-MIA: A Testbed for Auditing Privacy Leakage in Tabular Data Synthesis**|Joshua Ward et.al.|[2509.18014](http://arxiv.org/abs/2509.18014)|null|
|**2025-09-21**|**TraceHiding: Scalable Machine Unlearning for Mobility Data**|Ali Faraji et.al.|[2509.17241](http://arxiv.org/abs/2509.17241)|null|
|**2025-09-05**|**Pre-Forgettable Models: Prompt Learning as a Native Mechanism for Unlearning**|Rutger Hendrix et.al.|[2509.15230](http://arxiv.org/abs/2509.15230)|null|
|**2026-05-07**|**SynBench: A Benchmark for Differentially Private Text Generation**|Yidan Sun et.al.|[2509.14594](http://arxiv.org/abs/2509.14594)|null|
|**2026-05-06**|**Defending Diffusion Models Against Membership Inference Attacks via Higher-Order Langevin Dynamics**|Benjamin Sterling et.al.|[2509.14225](http://arxiv.org/abs/2509.14225)|null|
|**2025-10-05**|**MIA-EPT: Membership Inference Attack via Error Prediction for Tabular Data**|Eyal German et.al.|[2509.13046](http://arxiv.org/abs/2509.13046)|null|
|**2025-09-15**|**Efficient Privacy-Preserving Training of Quantum Neural Networks by Using Mixed States to Represent Input Data Ensembles**|Gaoyuan Wang et.al.|[2509.12465](http://arxiv.org/abs/2509.12465)|null|
|**2026-01-08**|**Membership Inference Attacks on Recommender System: A Survey**|Jiajie He et.al.|[2509.11080](http://arxiv.org/abs/2509.11080)|null|
|**2025-09-13**|**Public Data Assisted Differentially Private In-Context Learning**|Seongho Joo et.al.|[2509.10932](http://arxiv.org/abs/2509.10932)|null|
|**2025-12-06**|**Privacy-Preserving Decentralized Federated Learning via Explainable Adaptive Differential Privacy**|Fardin Jalil Piran et.al.|[2509.10691](http://arxiv.org/abs/2509.10691)|null|
|**2026-01-10**|**Imitative Membership Inference Attack**|Yuntao Du et.al.|[2509.06796](http://arxiv.org/abs/2509.06796)|null|
|**2026-04-23**|**From Membership-Privacy Leakage to Quantum Machine Unlearning**|Junjian Su et.al.|[2509.06086](http://arxiv.org/abs/2509.06086)|null|
|**2025-09-07**|**DCMI: A Differential Calibration Membership Inference Attack Against Retrieval-Augmented Generation**|Xinyu Gao et.al.|[2509.06026](http://arxiv.org/abs/2509.06026)|null|
|**2025-09-05**|**Neural Breadcrumbs: Membership Inference Attacks on LLMs Through Hidden State and Attention Pattern Analysis**|Disha Makhija et.al.|[2509.05449](http://arxiv.org/abs/2509.05449)|null|
|**2025-09-02**|**Ensembling Membership Inference Attacks Against Tabular Generative Models**|Joshua Ward et.al.|[2509.05350](http://arxiv.org/abs/2509.05350)|null|
|**2026-02-12**|**Privacy Risks in Time Series Forecasting: User- and Record-Level Membership Inference**|Nicolas Johansson et.al.|[2509.04169](http://arxiv.org/abs/2509.04169)|null|
|**2025-09-03**|**Federated Learning: An approach with Hybrid Homomorphic Encryption**|Pedro Correia et.al.|[2509.03427](http://arxiv.org/abs/2509.03427)|null|
|**2025-09-03**|**On the MIA Vulnerability Gap Between Private GANs and Diffusion Models**|Ilana Sebag et.al.|[2509.03341](http://arxiv.org/abs/2509.03341)|null|
|**2025-09-03**|**EverTracer: Hunting Stolen Large Language Models via Stealthy and Robust Probabilistic Fingerprint**|Zhenhua Xu et.al.|[2509.03058](http://arxiv.org/abs/2509.03058)|null|
|**2025-09-02**|**Privacy-Utility Trade-off in Data Publication: A Bilevel Optimization Framework with Curvature-Guided Perturbation**|Yi Yin et.al.|[2509.02048](http://arxiv.org/abs/2509.02048)|null|
|**2026-05-08**|**Privacy Auditing Synthetic Data Release through Local Likelihood Attacks**|Joshua Ward et.al.|[2508.21146](http://arxiv.org/abs/2508.21146)|null|
|**2025-08-26**|**The Sample Complexity of Membership Inference and Privacy Auditing**|Mahdi Haghifam et.al.|[2508.19458](http://arxiv.org/abs/2508.19458)|null|
|**2025-08-26**|**Auditing Approximate Machine Unlearning for Differentially Private Models**|Yuechun Gu et.al.|[2508.18671](http://arxiv.org/abs/2508.18671)|null|
|**2026-07-10**|**Membership Inference Attacks on In-Context Examples in LLM-based Recommender Systems**|Jiajie He et.al.|[2508.18665](http://arxiv.org/abs/2508.18665)|null|
|**2026-01-22**|**Evaluating the Defense Potential of Machine Unlearning against Membership Inference Attacks**|Theodoros Tsiolakis et.al.|[2508.16150](http://arxiv.org/abs/2508.16150)|null|
|**2026-01-25**|**Unlearning Comparator: A Visual Analytics System for Comparative Evaluation of Machine Unlearning Methods**|Jaeung Lee et.al.|[2508.12730](http://arxiv.org/abs/2508.12730)|null|
|**2026-05-08**|**Cross-Flow Correlations Survive Synthesis: Measuring Source-Level Privacy Leakage in Synthetic Network Traces**|Minhao Jin et.al.|[2508.11742](http://arxiv.org/abs/2508.11742)|null|
|**2026-04-26**|**The Surprising Effectiveness of Membership Inference with Simple N-Gram Coverage**|Skyler Hallinan et.al.|[2508.09603](http://arxiv.org/abs/2508.09603)|null|
|**2025-08-09**|**Membership Inference Attacks with False Discovery Rate Control**|Chenxu Zhao et.al.|[2508.07066](http://arxiv.org/abs/2508.07066)|null|
|**2025-08-08**|**Privacy-Preserving Tabular Synthetic Data Generation Using TabularARGN**|Andrey Sidorenko et.al.|[2508.06647](http://arxiv.org/abs/2508.06647)|null|
|**2025-12-23**|**Membership Inference Attack with Partial Features**|Xurun Wang et.al.|[2508.06244](http://arxiv.org/abs/2508.06244)|null|
|**2025-08-02**|**Win-k: Improved Membership Inference Attacks on Small Language Models**|Roya Arkhmammadova et.al.|[2508.01268](http://arxiv.org/abs/2508.01268)|null|
|**2025-08-03**|**Evaluating the Dynamics of Membership Privacy in Deep Learning**|Yuetian Chen et.al.|[2507.23291](http://arxiv.org/abs/2507.23291)|null|
|**2025-09-07**|**Cascading and Proxy Membership Inference Attacks**|Yuntao Du et.al.|[2507.21412](http://arxiv.org/abs/2507.21412)|null|
|**2025-08-05**|**Memorization in Fine-Tuned Large Language Models**|Danil Savine et.al.|[2507.21009](http://arxiv.org/abs/2507.21009)|null|
|**2025-07-26**|**Who Owns This Sample: Cross-Client Membership Inference Attack in Federated Graph Neural Networks**|Kunhao Li et.al.|[2507.19964](http://arxiv.org/abs/2507.19964)|null|
|**2025-12-02**|**The Right to be Forgotten in Pruning: Unveil Machine Unlearning on Sparse Models**|Yang Xiao et.al.|[2507.18725](http://arxiv.org/abs/2507.18725)|null|
|**2025-09-06**|**RecPS: Privacy Risk Scoring for Recommender Systems**|Jiajie He et.al.|[2507.18365](http://arxiv.org/abs/2507.18365)|null|
|**2025-07-24**|**LoRA-Leak: Membership Inference Attacks Against LoRA Fine-tuned Language Models**|Delong Ran et.al.|[2507.18302](http://arxiv.org/abs/2507.18302)|null|
|**2025-07-23**|**Tab-MIA: A Benchmark Dataset for Membership Inference Attacks on Tabular Data in LLMs**|Eyal German et.al.|[2507.17259](http://arxiv.org/abs/2507.17259)|null|
|**2025-07-22**|**CompLeak: Deep Learning Model Compression Exacerbates Privacy Leakage**|Na Li et.al.|[2507.16872](http://arxiv.org/abs/2507.16872)|null|
|**2025-07-21**|**Optimizing Canaries for Privacy Auditing with Metagradient Descent**|Matteo Boglioni et.al.|[2507.15836](http://arxiv.org/abs/2507.15836)|null|
|**2026-06-15**|**AnalogFed: Privacy-Preserving Discovery of Analog Circuits at Scale with Federated Generative AI**|Qiufeng Li et.al.|[2507.15104](http://arxiv.org/abs/2507.15104)|null|
|**2025-12-05**|**Blackbox Dataset Inference for LLM**|Ruikai Zhou et.al.|[2507.03619](http://arxiv.org/abs/2507.03619)|null|
|**2025-07-04**|**NOVO: Unlearning-Compliant Vision Transformers**|Soumya Roy et.al.|[2507.03281](http://arxiv.org/abs/2507.03281)|null|
|**2026-06-23**|**Tuning without Peeking: Provable Generalization Bounds and Robust LLM Post-Training**|Ismail Labiad et.al.|[2507.01752](http://arxiv.org/abs/2507.01752)|null|
|**2025-07-01**|**Find a Scapegoat: Poisoning Membership Inference Attack and Defense to Federated Learning**|Wenjin Mo et.al.|[2507.00423](http://arxiv.org/abs/2507.00423)|null|
|**2025-06-30**|**Impact of Fine-Tuning Methods on Memorization in Large Language Models**|Jie Hou et.al.|[2507.00258](http://arxiv.org/abs/2507.00258)|null|
|**2025-06-29**|**Forget-MI: Machine Unlearning for Forgetting Multimodal Information in Healthcare Settings**|Shahad Hardan et.al.|[2506.23145](http://arxiv.org/abs/2506.23145)|null|
|**2025-06-26**|**A Survey on Model Extraction Attacks and Defenses for Large Language Models**|Kaixiang Zhao et.al.|[2506.22521](http://arxiv.org/abs/2506.22521)|null|
|**2025-06-26**|**PrivacyGo: Privacy-Preserving Ad Measurement with Multidimensional Intersection**|Jian Du et.al.|[2506.20981](http://arxiv.org/abs/2506.20981)|null|
|**2026-07-11**|**On the Necessity of Output Distribution Reweighting for Effective Class Unlearning**|Ali Ebrahimpour-Boroojeny et.al.|[2506.20893](http://arxiv.org/abs/2506.20893)|null|
|**2025-06-26**|**SoK: Can Synthetic Images Replace Real Data? A Survey of Utility and Privacy of Synthetic Image Generation**|Yunsung Chung et.al.|[2506.19360](http://arxiv.org/abs/2506.19360)|null|
|**2025-08-01**|**Theoretically Unmasking Inference Attacks Against LDP-Protected Clients in Federated Vision Models**|Quan Nguyen et.al.|[2506.17292](http://arxiv.org/abs/2506.17292)|null|
|**2025-06-19**|**Latent Noise Injection for Private and Statistically Aligned Synthetic Data Generation**|Rex Shen et.al.|[2506.16636](http://arxiv.org/abs/2506.16636)|null|
|**2025-06-18**|**Enhancing One-run Privacy Auditing with Quantile Regression-Based Membership Inference**|Terrance Liu et.al.|[2506.15349](http://arxiv.org/abs/2506.15349)|null|
|**2025-06-17**|**Frequency-Calibrated Membership Inference Attacks on Medical Image Diffusion Models**|Xinkai Zhao et.al.|[2506.14919](http://arxiv.org/abs/2506.14919)|null|
|**2025-06-17**|**Winter Soldier: Backdooring Language Models at Pre-Training with Indirect Data Poisoning**|Wassim Bouaziz et.al.|[2506.14913](http://arxiv.org/abs/2506.14913)|null|
|**2025-07-03**|**Membership Inference Attacks as Privacy Tools: Reliability, Disparity and Ensemble**|Zhiqi Wang et.al.|[2506.13972](http://arxiv.org/abs/2506.13972)|null|
|**2026-03-07**|**Sharpness-Aware Machine Unlearning**|Haoran Tang et.al.|[2506.13715](http://arxiv.org/abs/2506.13715)|null|
|**2026-02-04**|**Image Corruption-Inspired Membership Inference Attacks against Large Vision-Language Models**|Zongyu Wu et.al.|[2506.12340](http://arxiv.org/abs/2506.12340)|null|
|**2025-06-12**|**SOFT: Selective Data Obfuscation for Protecting LLM Fine-tuning against Membership Inference Attacks**|Kaiyuan Zhang et.al.|[2506.10424](http://arxiv.org/abs/2506.10424)|null|
|**2025-06-09**|**Private Memorization Editing: Turning Memorization into a Defense to Strengthen Data Privacy in Large Language Models**|Elena Sofia Ruzzetti et.al.|[2506.10024](http://arxiv.org/abs/2506.10024)|null|
|**2025-10-27**|**Apollo: A Posteriori Label-Only Membership Inference Attack Towards Machine Unlearning**|Liou Tang et.al.|[2506.09923](http://arxiv.org/abs/2506.09923)|null|
|**2025-06-14**|**Agentic Surgical AI: Surgeon Style Fingerprinting and Privacy Risk Quantification via Discrete Diffusion in a Vision-Language-Action Framework**|Huixin Zhan et.al.|[2506.08185](http://arxiv.org/abs/2506.08185)|null|
|**2025-06-09**|**MrM: Black-Box Membership Inference Attacks against Multimodal RAG Systems**|Peiru Yang et.al.|[2506.07399](http://arxiv.org/abs/2506.07399)|null|
|**2025-10-25**|**Membership Inference Attacks for Unseen Classes**|Pratiksha Thaker et.al.|[2506.06488](http://arxiv.org/abs/2506.06488)|null|
|**2025-06-06**|**Towards Lifecycle Unlearning Commitment Management: Measuring Sample-level Unlearning Completeness**|Cheng-Long Wang et.al.|[2506.06112](http://arxiv.org/abs/2506.06112)|null|
|**2025-06-06**|**When Better Features Mean Greater Risks: The Performance-Privacy Trade-Off in Contrastive Learning**|Ruining Sun et.al.|[2506.05743](http://arxiv.org/abs/2506.05743)|null|
|**2025-06-05**|**Membership Inference Attacks on Sequence Models**|Lorenzo Rossi et.al.|[2506.05126](http://arxiv.org/abs/2506.05126)|null|
|**2025-05-29**|**Vid-SME: Membership Inference Attacks against Large Video Understanding Models**|Qi Li et.al.|[2506.03179](http://arxiv.org/abs/2506.03179)|null|
|**2025-06-03**|**Privacy Leaks by Adversaries: Adversarial Iterations for Membership Inference Attack**|Jing Xue et.al.|[2506.02711](http://arxiv.org/abs/2506.02711)|null|
|**2025-05-31**|**Bayesian Inference of Training Dataset Membership**|Yongchao Huang et.al.|[2506.00701](http://arxiv.org/abs/2506.00701)|null|
|**2025-10-27**|**Practical Bayes-Optimal Membership Inference Attacks**|Marcus Lassila et.al.|[2505.24089](http://arxiv.org/abs/2505.24089)|null|
|**2025-05-29**|**Bayesian Perspective on Memorization and Reconstruction**|Haim Kaplan et.al.|[2505.23658](http://arxiv.org/abs/2505.23658)|null|
|**2025-10-03**|**Permissioned LLMs: Enforcing Access Control in Large Language Models**|Bargav Jayaraman et.al.|[2505.22860](http://arxiv.org/abs/2505.22860)|null|
|**2025-05-28**|**TensorShield: Safeguarding On-Device Inference by Shielding Critical DNN Tensors with TEE**|Tong Sun et.al.|[2505.22735](http://arxiv.org/abs/2505.22735)|null|
|**2025-05-28**|**Privacy-preserving Prompt Personalization in Federated Learning for Multimodal Large Language Models**|Sizai Hou et.al.|[2505.22447](http://arxiv.org/abs/2505.22447)|null|
|**2025-11-24**|**Safeguarding Privacy of Retrieval Data against Membership Inference Attacks: Is This Query Too Close to Home?**|Yujin Choi et.al.|[2505.22061](http://arxiv.org/abs/2505.22061)|null|
|**2026-05-28**|**Enhancing Membership Inference Attacks on Diffusion Models from a Frequency-Domain Perspective**|Puwei Lian et.al.|[2505.20955](http://arxiv.org/abs/2505.20955)|null|
|**2025-05-26**|**An Out-Of-Distribution Membership Inference Attack Approach for Cross-Domain Graph Attacks**|Jinyan Wang et.al.|[2505.20074](http://arxiv.org/abs/2505.20074)|null|
|**2026-01-08**|**Exploring the limits of strong membership inference attacks on large language models**|Jamie Hayes et.al.|[2505.18773](http://arxiv.org/abs/2505.18773)|null|
|**2025-05-20**|**Fragments to Facts: Partial-Information Fragment Inference from LLMs**|Lucas Rosenblatt et.al.|[2505.13819](http://arxiv.org/abs/2505.13819)|null|
|**2026-02-22**|**Dynamic Probabilistic Noise Injection for Membership Inference Defense**|Javad Forough et.al.|[2505.13362](http://arxiv.org/abs/2505.13362)|null|
|**2026-01-10**|**On Membership Inference Attacks in Knowledge Distillation**|Ziyao Cui et.al.|[2505.11837](http://arxiv.org/abs/2505.11837)|null|
|**2025-05-13**|**On the Account Security Risks Posed by Password Strength Meters**|Ming Xu et.al.|[2505.08292](http://arxiv.org/abs/2505.08292)|null|
|**2025-05-12**|**Securing Genomic Data Against Inference Attacks in Federated Learning Environments**|Chetan Pathade et.al.|[2505.07188](http://arxiv.org/abs/2505.07188)|null|
|**2025-05-11**|**AugMixCloak: A Defense against Membership Inference Attacks via Image Transformation**|Heqing Ren et.al.|[2505.07149](http://arxiv.org/abs/2505.07149)|null|
|**2025-09-09**|**OBLIVIATE: Robust and Practical Machine Unlearning for Large Language Models**|Xiaoyu Xu et.al.|[2505.04416](http://arxiv.org/abs/2505.04416)|null|
|**2025-05-07**|**Izhikevich-Inspired Temporal Dynamics for Enhancing Privacy, Efficiency, and Transferability in Spiking Neural Networks**|Ayana Moshruba et.al.|[2505.04034](http://arxiv.org/abs/2505.04034)|null|
|**2025-05-06**|**A new membership inference attack that spots memorization in generative and predictive models: Loss-Based with Reference Model algorithm (LBRM)**|Faiz Taleb et.al.|[2505.03490](http://arxiv.org/abs/2505.03490)|null|
|**2025-05-06**|**Automatic Calibration for Membership Inference Attack on Large Language Models**|Saleh Zare Zade et.al.|[2505.03392](http://arxiv.org/abs/2505.03392)|null|
|**2025-05-04**|**A Survey on Privacy Risks and Protection in Large Language Models**|Kang Chen et.al.|[2505.01976](http://arxiv.org/abs/2505.01976)|null|
|**2025-05-02**|**The DCR Delusion: Measuring the Privacy Risk of Synthetic Data**|Zexi Yao et.al.|[2505.01524](http://arxiv.org/abs/2505.01524)|null|
|**2026-05-06**|**Beyond Public Access in LLM Pre-Training Data**|Sruly Rosenblat et.al.|[2505.00020](http://arxiv.org/abs/2505.00020)|null|
|**2025-05-01**|**Can Differentially Private Fine-tuning LLMs Protect Against Privacy Attacks?**|Hao Du et.al.|[2504.21036](http://arxiv.org/abs/2504.21036)|null|
|**2025-04-25**|**NoEsis: Differentially Private Knowledge Transfer in Modular LLM Adaptation**|Rob Romijnders et.al.|[2504.18147](http://arxiv.org/abs/2504.18147)|null|
|**2025-04-23**|**MCMC for Bayesian estimation of Differential Privacy from Membership Inference Attacks**|Ceren Yildirim et.al.|[2504.16683](http://arxiv.org/abs/2504.16683)|null|
|**2025-10-14**|**Preserving Privacy Without Compromising Accuracy: Machine Unlearning for Handwritten Text Recognition**|Lei Kang et.al.|[2504.08616](http://arxiv.org/abs/2504.08616)|null|
|**2025-04-11**|**An Early Experience with Confidential Computing Architecture for On-Device Model Protection**|Sina Abdollahi et.al.|[2504.08508](http://arxiv.org/abs/2504.08508)|null|
|**2025-04-14**|**Understanding the Impact of Data Domain Extraction on Synthetic Data Privacy**|Georgi Ganev et.al.|[2504.08254](http://arxiv.org/abs/2504.08254)|null|
|**2025-10-28**|**The Importance of Being Discrete: Measuring the Impact of Discretization in End-to-End Differentially Private Synthetic Data**|Georgi Ganev et.al.|[2504.06923](http://arxiv.org/abs/2504.06923)|null|
|**2025-04-08**|**Your Image Generator Is Your New Private Dataset**|Nicolo Resmini et.al.|[2504.04582](http://arxiv.org/abs/2504.04582)|null|
|**2025-11-12**|**TAMIS: Tailored Membership Inference Attacks on Synthetic Data**|Paul Andrey et.al.|[2504.00758](http://arxiv.org/abs/2504.00758)|null|
|**2025-10-10**|**How Secure is Forgetting? Linking Machine Unlearning to Machine Learning Attacks**|Muhammed Shafi K. P. et.al.|[2503.20257](http://arxiv.org/abs/2503.20257)|null|
|**2025-08-31**|**Membership Inference Attacks on Large-Scale Models: A Survey**|Hengyu Wu et.al.|[2503.19338](http://arxiv.org/abs/2503.19338)|null|
|**2025-03-26**|**Graph-Level Label-Only Membership Inference Attack against Graph Neural Networks**|Jiazhu Dai et.al.|[2503.19070](http://arxiv.org/abs/2503.19070)|null|
|**2025-09-19**|**Personalized Language Models via Privacy-Preserving Evolutionary Model Merging**|Kyuyoung Kim et.al.|[2503.18008](http://arxiv.org/abs/2503.18008)|null|
|**2026-04-21**|**RESFL: An Uncertainty-Aware Framework for Responsible Federated Learning by Balancing Privacy, Fairness and Utility**|Dawood Wasif et.al.|[2503.16251](http://arxiv.org/abs/2503.16251)|null|
|**2025-03-18**|**Empirical Calibration and Metric Differential Privacy in Language Models**|Pedro Faustini et.al.|[2503.13872](http://arxiv.org/abs/2503.13872)|null|
|**2025-03-15**|**Winning the MIDST Challenge: New Membership Inference Attacks on Diffusion Models for Tabular Data Synthesis**|Xiaoyu Wu et.al.|[2503.12008](http://arxiv.org/abs/2503.12008)|null|
|**2025-03-29**|**DP-GPL: Differentially Private Graph Prompt Learning**|Jing Xu et.al.|[2503.10544](http://arxiv.org/abs/2503.10544)|null|
|**2025-03-12**|**Mitigating Membership Inference Vulnerability in Personalized Federated Learning**|Kangsoo Jung et.al.|[2503.09414](http://arxiv.org/abs/2503.09414)|null|
|**2025-03-12**|**Membership Inference Attacks fueled by Few-Short Learning to detect privacy leakage tackling data integrity**|Daniel Jiménez-López et.al.|[2503.09365](http://arxiv.org/abs/2503.09365)|null|
|**2026-05-29**|**How does Bayesian Sampling help Membership Inference Attacks?**|Zhenlong Liu et.al.|[2503.07482](http://arxiv.org/abs/2503.07482)|null|
|**2025-03-11**|**FedRand: Enhancing Privacy in Federated Learning with Randomized LoRA Subparameter Updates**|Sangwoo Park et.al.|[2503.07216](http://arxiv.org/abs/2503.07216)|null|
|**2025-03-09**|**Privacy Auditing of Large Language Models**|Ashwinee Panda et.al.|[2503.06808](http://arxiv.org/abs/2503.06808)|null|
|**2025-03-11**|**Do Fairness Interventions Come at the Cost of Privacy: Evaluations for Binary Classifiers**|Huan Tian et.al.|[2503.06150](http://arxiv.org/abs/2503.06150)|null|
|**2026-02-09**|**Multi-Robot Data-Free Continual Communicative Learning (CCL) from Black-Box Visual Place Recognition Models**|Kenta Tsukahara et.al.|[2503.02256](http://arxiv.org/abs/2503.02256)|null|
|**2025-11-14**|**AMUN: Adversarial Machine UNlearning**|Ali Ebrahimpour-Boroojeny et.al.|[2503.00917](http://arxiv.org/abs/2503.00917)|null|
|**2025-02-27**|**CRFU: Compressive Representation Forgetting Against Privacy Leakage on Machine Unlearning**|Weiqi Wang et.al.|[2503.00062](http://arxiv.org/abs/2503.00062)|null|
|**2025-05-31**|**Tokens for Learning, Tokens for Unlearning: Mitigating Membership Inference Attacks in Large Language Models via Dual-Purpose Training**|Toan Tran et.al.|[2502.19726](http://arxiv.org/abs/2502.19726)|null|
|**2025-04-28**|**Evaluating Membership Inference Attacks in heterogeneous-data setups**|Bram van Dartel et.al.|[2502.18986](http://arxiv.org/abs/2502.18986)|null|
|**2025-02-26**|**Towards Label-Only Membership Inference Attack against Pre-trained Large Language Models**|Yu He et.al.|[2502.18943](http://arxiv.org/abs/2502.18943)|null|
|**2025-02-25**|**On the Privacy-Preserving Properties of Spiking Neural Networks with Unique Surrogate Gradients and Quantization Levels**|Ayana Moshruba et.al.|[2502.18623](http://arxiv.org/abs/2502.18623)|null|
|**2026-01-15**|**An Improved Privacy and Utility Analysis of Differentially Private SGD with Bounded Domain and Smooth Losses**|Hao Liang et.al.|[2502.17772](http://arxiv.org/abs/2502.17772)|null|
|**2025-02-18**|**Pruning as a Defense: Reducing Memorization in Large Language Models**|Mansi Gupta et.al.|[2502.15796](http://arxiv.org/abs/2502.15796)|null|
|**2025-06-06**|**The Canary's Echo: Auditing Privacy Risks of LLM-Generated Synthetic Text**|Matthieu Meeus et.al.|[2502.14921](http://arxiv.org/abs/2502.14921)|null|
|**2025-06-11**|**On the Privacy Risks of Spiking Neural Networks: A Membership Inference Analysis**|Junyi Guan et.al.|[2502.13191](http://arxiv.org/abs/2502.13191)|null|
|**2025-06-09**|**R.R.: Unveiling LLM Training Privacy through Recollection and Ranking**|Wenlong Meng et.al.|[2502.12658](http://arxiv.org/abs/2502.12658)|null|
|**2025-02-17**|**Membership Inference Attacks for Face Images Against Fine-Tuned Latent Diffusion Models**|Lauritz Christian Holme et.al.|[2502.11619](http://arxiv.org/abs/2502.11619)|null|
|**2025-02-17**|**Differentially private fine-tuned NF-Net to predict GI cancer type**|Sai Venkatesh Chilukoti et.al.|[2502.11329](http://arxiv.org/abs/2502.11329)|null|
|**2025-06-11**|**Trustworthy AI: Safety, Bias, and Privacy -- A Survey**|Xingli Fang et.al.|[2502.10450](http://arxiv.org/abs/2502.10450)|null|
|**2025-06-12**|**A hierarchical approach for assessing the vulnerability of tree-based classification models to membership inference attack**|Richard J. Preen et.al.|[2502.09396](http://arxiv.org/abs/2502.09396)|null|
|**2025-06-04**|**Unveiling Client Privacy Leakage from Public Dataset Usage in Federated Distillation**|Haonan Shi et.al.|[2502.08001](http://arxiv.org/abs/2502.08001)|null|
|**2026-05-26**|**Membership Inference Risks in Quantized Models: A Theoretical and Empirical Study**|Eric Aubinais et.al.|[2502.06567](http://arxiv.org/abs/2502.06567)|null|
|**2025-02-27**|**Hyperparameters in Score-Based Membership Inference Attacks**|Gauri Pradhan et.al.|[2502.06374](http://arxiv.org/abs/2502.06374)|null|
|**2025-02-06**|**DocMIA: Document-Level Membership Inference Attacks against DocVQA Models**|Khanh Nguyen et.al.|[2502.03692](http://arxiv.org/abs/2502.03692)|null|
|**2026-04-09**|**Privacy Attacks on Image AutoRegressive Models**|Antoni Kowalczuk et.al.|[2502.02514](http://arxiv.org/abs/2502.02514)|null|
|**2025-08-06**|**Tool Unlearning for Tool-Augmented LLMs**|Jiali Cheng et.al.|[2502.01083](http://arxiv.org/abs/2502.01083)|null|
|**2025-02-07**|**Membership Inference Attacks Against Vision-Language Models**|Yuke Hu et.al.|[2501.18624](http://arxiv.org/abs/2501.18624)|null|
|**2025-03-20**|**Differentially Private Steering for Large Language Model Alignment**|Anmol Goel et.al.|[2501.18532](http://arxiv.org/abs/2501.18532)|null|
|**2025-01-24**|**Real-world Edge Neural Network Implementations Leak Private Interactions Through Physical Side Channel**|Zhuoran Liu et.al.|[2501.14512](http://arxiv.org/abs/2501.14512)|null|
|**2025-01-23**|**Unlearning Clients, Features and Samples in Vertical Federated Learning**|Ayush K. Varshney et.al.|[2501.13683](http://arxiv.org/abs/2501.13683)|null|
|**2025-01-20**|**Synthetic Data Can Mislead Evaluations: Membership Inference as Machine Text Detection**|Ali Naseh et.al.|[2501.11786](http://arxiv.org/abs/2501.11786)|null|
|**2025-01-20**|**Rethinking Membership Inference Attacks Against Transfer Learning**|Cong Wu et.al.|[2501.11577](http://arxiv.org/abs/2501.11577)|null|
|**2025-01-20**|**Technical Report for the Forgotten-by-Design Project: Targeted Obfuscation for Machine Learning**|Rickard Brännvall et.al.|[2501.11525](http://arxiv.org/abs/2501.11525)|null|
|**2025-09-19**|**Tag&Tab: Pretraining Data Detection in Large Language Models Using Keyword-Based Membership Inference Attack**|Sagiv Antebi et.al.|[2501.08454](http://arxiv.org/abs/2501.08454)|null|
|**2025-06-20**|**Modeling Neural Networks with Privacy Using Neural Stochastic Differential Equations**|Sanghyun Hong et.al.|[2501.06686](http://arxiv.org/abs/2501.06686)|null|
|**2025-01-04**|**AdaMixup: A Dynamic Defense Framework for Membership Inference Attack Mitigation**|Ying Chen et.al.|[2501.02182](http://arxiv.org/abs/2501.02182)|null|
|**2025-12-16**|**ExpShield: Safeguarding Web Text from Unauthorized Crawling and LLM Exploitation**|Ruixuan Liu et.al.|[2412.21123](http://arxiv.org/abs/2412.21123)|null|
|**2024-12-30**|**SafeSynthDP: Leveraging Large Language Models for Privacy-Preserving Synthetic Data Generation Using Differential Privacy**|Md Mahadi Hasan Nahid et.al.|[2412.20641](http://arxiv.org/abs/2412.20641)|null|
|**2024-12-29**|**Sub-optimal Learning in Meta-Classifier Attacks: A Study of Membership Inference on Differentially Private Location Aggregates**|Yuhan Liu et.al.|[2412.20456](http://arxiv.org/abs/2412.20456)|null|
|**2024-12-23**|**EM-MIAs: Enhancing Membership Inference Attacks in Large Language Models through Ensemble Modeling**|Zichen Song et.al.|[2412.17249](http://arxiv.org/abs/2412.17249)|null|
|**2024-12-18**|**A Statistical and Multi-Perspective Revisiting of the Membership Inference Attack in Large Language Models**|Bowen Chen et.al.|[2412.13475](http://arxiv.org/abs/2412.13475)|null|
|**2025-11-13**|**Exposing the Vulnerability of Decentralized Learning to Membership Inference Attacks Through the Lens of Graph Mixing**|Ousmane Touat et.al.|[2412.12837](http://arxiv.org/abs/2412.12837)|null|
|**2024-12-16**|**The Impact of Generalization Techniques on the Interplay Among Privacy, Utility, and Fairness in Image Classification**|Ahmad Hassanpour et.al.|[2412.11951](http://arxiv.org/abs/2412.11951)|null|
|**2025-04-16**|**Sequence-Level Leakage Risk of Training Data in Large Language Models**|Trishita Tiwari et.al.|[2412.11302](http://arxiv.org/abs/2412.11302)|null|
|**2025-06-01**|**Underestimated Privacy Risks for Minority Populations in Large Language Model Unlearning**|Rongzhe Wei et.al.|[2412.08559](http://arxiv.org/abs/2412.08559)|null|
|**2024-12-09**|**Membership Inference Attacks and Defenses in Federated Learning: A Survey**|Li Bai et.al.|[2412.06157](http://arxiv.org/abs/2412.06157)|null|
|**2025-08-08**|**LeakAgent: RL-based Red-teaming Agent for LLM Privacy Leakage**|Yuzhou Nie et.al.|[2412.05734](http://arxiv.org/abs/2412.05734)|null|
|**2024-12-06**|**Privacy Drift: Evolving Privacy Concerns in Incremental Learning**|Sayyed Farid Ahamed et.al.|[2412.05183](http://arxiv.org/abs/2412.05183)|null|
|**2024-12-06**|**A Differentially Private Kaplan-Meier Estimator for Privacy-Preserving Survival Analysis**|Narasimha Raghavan Veeraragavan et.al.|[2412.05164](http://arxiv.org/abs/2412.05164)|null|
|**2024-12-02**|**Effectiveness of L2 Regularization in Privacy-Preserving Machine Learning**|Nikolaos Chandrinos et.al.|[2412.01541](http://arxiv.org/abs/2412.01541)|null|
|**2024-12-02**|**Siamese Machine Unlearning with Knowledge Vaporization and Concentration**|Songjie Xie et.al.|[2412.01207](http://arxiv.org/abs/2412.01207)|null|
|**2025-01-10**|**LUMIA: Linear probing for Unimodal and MultiModal Membership Inference Attacks leveraging internal LLM states**|Luis Ibanez-Lissen et.al.|[2411.19876](http://arxiv.org/abs/2411.19876)|null|
|**2024-11-24**|**Hide in Plain Sight: Clean-Label Backdoor for Auditing Membership Inference**|Depeng Chen et.al.|[2411.16763](http://arxiv.org/abs/2411.16763)|null|
|**2025-06-23**|**CDI: Copyrighted Data Identification in Diffusion Models**|Jan Dubiński et.al.|[2411.12858](http://arxiv.org/abs/2411.12858)|null|
|**2024-11-18**|**Membership Inference Attack against Long-Context Large Language Models**|Zixiong Wang et.al.|[2411.11424](http://arxiv.org/abs/2411.11424)|null|
|**2024-11-17**|**CLMIA: Membership Inference Attacks via Unsupervised Contrastive Learning**|Depeng Chen et.al.|[2411.11144](http://arxiv.org/abs/2411.11144)|null|
|**2024-11-15**|**On the Privacy Risk of In-context Learning**|Haonan Duan et.al.|[2411.10512](http://arxiv.org/abs/2411.10512)|null|
|**2024-11-12**|**On Active Privacy Auditing in Supervised Fine-tuning for White-Box Language Models**|Qian Sun et.al.|[2411.07070](http://arxiv.org/abs/2411.07070)|null|
|**2025-06-12**|**Free Record-Level Privacy Risk Evaluation Through Artifact-Based Methods**|Joseph Pollock et.al.|[2411.05743](http://arxiv.org/abs/2411.05743)|null|
|**2025-03-07**|**Benchmarking Vision Language Model Unlearning via Fictitious Facial Identity Dataset**|Yingzi Ma et.al.|[2411.03554](http://arxiv.org/abs/2411.03554)|null|
|**2025-08-09**|**TDDBench: A Benchmark for Training data detection**|Zhihao Zhu et.al.|[2411.03363](http://arxiv.org/abs/2411.03363)|null|
|**2024-11-05**|**Membership Inference Attacks against Large Vision-Language Models**|Zhan Li et.al.|[2411.02902](http://arxiv.org/abs/2411.02902)|null|
|**2026-04-09**|**AdaProb: Efficient Machine Unlearning via Adaptive Probability**|Zihao Zhao et.al.|[2411.02622](http://arxiv.org/abs/2411.02622)|null|
|**2024-11-07**|**Differentially Private Integrated Decision Gradients (IDG-DP) for Radar-based Human Activity Recognition**|Idris Zakariyya et.al.|[2411.02099](http://arxiv.org/abs/2411.02099)|null|
|**2025-06-10**|**WaKA: Data Attribution using K-Nearest Neighbors and Membership Privacy Principles**|Patrick Mesana et.al.|[2411.01357](http://arxiv.org/abs/2411.01357)|null|
|**2025-03-22**|**Privacy-Preserving Federated Learning with Differentially Private Hyperdimensional Computing**|Fardin Jalil Piran et.al.|[2411.01140](http://arxiv.org/abs/2411.01140)|null|
|**2025-02-03**|**Scaling Up Membership Inference: When and How Attacks Succeed on Large Language Models**|Haritz Puerto et.al.|[2411.00154](http://arxiv.org/abs/2411.00154)|null|
|**2024-10-31**|**Unveiling Synthetic Faces: How Synthetic Datasets Can Expose Real Identities**|Hatef Otroshi Shahreza et.al.|[2410.24015](http://arxiv.org/abs/2410.24015)|null|
|**2025-12-29**|**Machine Unlearning using Forgetting Neural Networks**|Amartya Hatua et.al.|[2410.22374](http://arxiv.org/abs/2410.22374)|null|
|**2025-04-29**|**Trustworthiness of Stochastic Gradient Descent in Distributed Learning**|Hongyang Li et.al.|[2410.21491](http://arxiv.org/abs/2410.21491)|null|
|**2025-02-09**|**Mask-based Membership Inference Attacks for Retrieval-Augmented Generation**|Mingrui Liu et.al.|[2410.20142](http://arxiv.org/abs/2410.20142)|null|
|**2024-11-04**|**Privacy-Preserving Federated Learning via Dataset Distillation**|ShiMao Xu et.al.|[2410.19548](http://arxiv.org/abs/2410.19548)|null|
|**2025-05-09**|**Does Data Contamination Detection Work (Well) for LLMs? A Survey and Evaluation on Detection Assumptions**|Yujuan Fu et.al.|[2410.18966](http://arxiv.org/abs/2410.18966)|null|
|**2024-10-22**|**Publishing Neural Networks in Drug Discovery Might Compromise Training Data Privacy**|Fabian P. Krüger et.al.|[2410.16975](http://arxiv.org/abs/2410.16975)|null|
|**2024-10-22**|**Dual-Model Defense: Safeguarding Diffusion Models from Membership Inference Attacks through Disjoint Data Splitting**|Bao Q. Tran et.al.|[2410.16657](http://arxiv.org/abs/2410.16657)|null|
|**2024-10-16**|**Self-Comparison for Dataset-Level Membership Inference in Large (Vision-)Language Models**|Jie Ren et.al.|[2410.13088](http://arxiv.org/abs/2410.13088)|null|
|**2024-10-14**|**Identity-Focused Inference and Extraction Attacks on Diffusion Models**|Jayneel Vora et.al.|[2410.10177](http://arxiv.org/abs/2410.10177)|null|
|**2024-10-14**|**Evaluating of Machine Unlearning: Robustness Verification Without Prior Modifications**|Heng Xu et.al.|[2410.10120](http://arxiv.org/abs/2410.10120)|null|
|**2024-10-10**|**MGMD-GAN: Generalization Improvement of Generative Adversarial Networks with Multiple Generator Multiple Discriminator Framework Against Membership Inference Attacks**|Nirob Arefin et.al.|[2410.07803](http://arxiv.org/abs/2410.07803)|null|
|**2025-02-10**|**Provable Privacy Attacks on Trained Shallow Neural Networks**|Guy Smorodinsky et.al.|[2410.07632](http://arxiv.org/abs/2410.07632)|null|
|**2026-01-26**|**Detecting Training Data of Large Language Models via Expectation Maximization**|Gyuwan Kim et.al.|[2410.07582](http://arxiv.org/abs/2410.07582)|null|
|**2025-07-10**|**Bayes-Nash Generative Privacy Against Membership Inference Attacks**|Tao Zhang et.al.|[2410.07414](http://arxiv.org/abs/2410.07414)|null|
|**2024-10-09**|**Defending Membership Inference Attacks via Privacy-aware Sparsity Tuning**|Qiang Hu et.al.|[2410.06814](http://arxiv.org/abs/2410.06814)|null|
|**2025-03-31**|**Privacy Vulnerabilities in Marginals-based Synthetic Data**|Steven Golob et.al.|[2410.05506](http://arxiv.org/abs/2410.05506)|null|
|**2024-10-05**|**ConDa: Fast Federated Unlearning with Contribution Dampening**|Vikram S Chundawat et.al.|[2410.04144](http://arxiv.org/abs/2410.04144)|null|
|**2024-10-04**|**Real-World Benchmarks Make Membership Inference Attacks Fail on Diffusion Models**|Chumeng Liang et.al.|[2410.03640](http://arxiv.org/abs/2410.03640)|null|
|**2025-06-30**|**Deep Unlearn: Benchmarking Machine Unlearning for Image Classification**|Xavier F. Cadet et.al.|[2410.01276](http://arxiv.org/abs/2410.01276)|null|
|**2024-09-29**|**Survey of Security and Data Attacks on Machine Unlearning In Financial and E-Commerce**|Carl E. J. Brodzinski et.al.|[2410.00055](http://arxiv.org/abs/2410.00055)|null|
|**2025-03-07**|**Membership Inference Attacks Cannot Prove that a Model Was Trained On Your Data**|Jie Zhang et.al.|[2409.19798](http://arxiv.org/abs/2409.19798)|null|
|**2024-09-28**|**Subject Data Auditing via Source Inference Attack in Cross-Silo Federated Learning**|Jiaxin Li et.al.|[2409.19417](http://arxiv.org/abs/2409.19417)|null|
|**2024-09-28**|**Membership Privacy Evaluation in Deep Spiking Neural Networks**|Jiaxin Li et.al.|[2409.19413](http://arxiv.org/abs/2409.19413)|null|
|**2024-09-24**|**Order of Magnitude Speedups for LLM Membership Inference**|Rongting Zhang et.al.|[2409.14513](http://arxiv.org/abs/2409.14513)|null|
|**2025-09-16**|**Context-Aware Membership Inference Attacks against Pre-trained Large Language Models**|Hongyan Chang et.al.|[2409.13745](http://arxiv.org/abs/2409.13745)|null|
|**2024-10-01**|**Extracting Memorized Training Data via Decomposition**|Ellen Su et.al.|[2409.12367](http://arxiv.org/abs/2409.12367)|null|
|**2025-01-29**|**Generated Data with Fake Privacy: Hidden Dangers of Fine-tuning Large Language Models on Generated Data**|Atilla Akkus et.al.|[2409.11423](http://arxiv.org/abs/2409.11423)|null|
|**2024-09-12**|**Unleashing Worms and Extracting Data: Escalating the Outcome of Attacks against RAG-based Inference in Scale and Severity Using Jailbreaking**|Stav Cohen et.al.|[2409.08045](http://arxiv.org/abs/2409.08045)|null|
|**2024-09-11**|**CPSample: Classifier Protected Sampling for Guarding Training Data During Diffusion**|Joshua Kazdan et.al.|[2409.07025](http://arxiv.org/abs/2409.07025)|null|
|**2025-05-19**|**Adversarial Attacks on Data Attribution**|Xinhe Wang et.al.|[2409.05657](http://arxiv.org/abs/2409.05657)|null|
|**2024-09-02**|**Membership Inference Attacks Against In-Context Learning**|Rui Wen et.al.|[2409.01380](http://arxiv.org/abs/2409.01380)|null|
|**2024-09-04**|**Is Difficulty Calibration All We Need? Towards More Practical Membership Inference Attacks**|Yu He et.al.|[2409.00426](http://arxiv.org/abs/2409.00426)|null|
|**2025-01-02**|**Security Attacks on LLM-based Code Completion Tools**|Wen Cheng et.al.|[2408.11006](http://arxiv.org/abs/2408.11006)|null|
|**2024-08-20**|**Privacy-preserving Universal Adversarial Defense for Black-box Models**|Qiao Li et.al.|[2408.10647](http://arxiv.org/abs/2408.10647)|null|
|**2024-08-16**|**MIA-Tuner: Adapting Large Language Models as Pre-training Text Detector**|Wenjie Fu et.al.|[2408.08661](http://arxiv.org/abs/2408.08661)|null|
|**2024-08-13**|**Membership Inference Attack Against Masked Image Modeling**|Zheng Li et.al.|[2408.06825](http://arxiv.org/abs/2408.06825)|null|
|**2025-04-24**|**Towards Robust and Parameter-Efficient Knowledge Unlearning for LLMs**|Sungmin Cha et.al.|[2408.06621](http://arxiv.org/abs/2408.06621)|null|
|**2024-09-26**|**Nob-MIAs: Non-biased Membership Inference Attacks Assessment on Large Language Models with Ex-Post Dataset Construction**|Cédric Eichler et.al.|[2408.05968](http://arxiv.org/abs/2408.05968)|null|
|**2025-03-16**|**Range Membership Inference Attacks**|Jiashu Tao et.al.|[2408.05131](http://arxiv.org/abs/2408.05131)|null|
|**2024-08-02**|**Privacy-Preserving Split Learning with Vision Transformers using Patch-Wise Random and Noisy CutMix**|Seungeun Oh et.al.|[2408.01040](http://arxiv.org/abs/2408.01040)|null|
|**2025-01-06**|**Pathway to Secure and Trustworthy ZSM for LLMs: Attacks, Defense, and Opportunities**|Sunder Ali Khowaja et.al.|[2408.00722](http://arxiv.org/abs/2408.00722)|null|
|**2024-07-30**|**Adaptive Pre-training Data Detection for Large Language Models via Surprising Tokens**|Anqi Zhang et.al.|[2407.21248](http://arxiv.org/abs/2407.21248)|null|
|**2024-07-26**|**Accuracy-Privacy Trade-off in the Mitigation of Membership Inference Attack in Federated Learning**|Sayyed Farid Ahamed et.al.|[2407.19119](http://arxiv.org/abs/2407.19119)|null|
|**2024-09-26**|**Granularity is crucial when applying differential privacy to text: An investigation for neural machine translation**|Doan Nam Long Vu et.al.|[2407.18789](http://arxiv.org/abs/2407.18789)|null|
|**2024-07-26**|**Machine Unlearning using a Multi-GAN based Model**|Amartya Hatua et.al.|[2407.18467](http://arxiv.org/abs/2407.18467)|null|
|**2024-07-24**|**Explaining the Model, Protecting Your Data: Revealing and Mitigating the Data Privacy Risks of Post-Hoc Model Explanations via Membership Inference**|Catherine Huang et.al.|[2407.17663](http://arxiv.org/abs/2407.17663)|null|
|**2025-06-05**|**Can Watermarking Large Language Models Prevent Copyrighted Text Generation and Hide Training Data?**|Michael-Andrei Panaitescu-Liess et.al.|[2407.17417](http://arxiv.org/abs/2407.17417)|null|
|**2024-07-30**|**Synthetic Image Learning: Preserving Performance and Preventing Membership Inference Attacks**|Eugenio Lomurno et.al.|[2407.15526](http://arxiv.org/abs/2407.15526)|null|
|**2024-07-21**|**SeqMIA: Sequential-Metric Based Membership Inference Attack**|Hao Li et.al.|[2407.15098](http://arxiv.org/abs/2407.15098)|null|
|**2024-07-18**|**Unveiling Structural Memorization: Structural Membership Inference Attack for Text-to-Image Diffusion Models**|Qiao Li et.al.|[2407.13252](http://arxiv.org/abs/2407.13252)|null|
|**2024-07-16**|**Defining 'Good': Evaluation Framework for Synthetic Smart Meter Data**|Sheng Chai et.al.|[2407.11785](http://arxiv.org/abs/2407.11785)|null|
|**2025-04-27**|**Exposing Privacy Gaps: Membership Inference Attack on Preference Data for LLM Alignment**|Qizhang Feng et.al.|[2407.06443](http://arxiv.org/abs/2407.06443)|null|
|**2025-08-23**|**PII-Compass: Guiding LLM training data extraction prompts towards the target PII via grounding**|Krishna Kanth Nakka et.al.|[2407.02943](http://arxiv.org/abs/2407.02943)|null|
|**2024-09-22**|**Membership Inference Attacks Against Time-Series Models**|Noam Koren et.al.|[2407.02870](http://arxiv.org/abs/2407.02870)|null|
|**2024-07-03**|**Curvature Clues: Decoding Deep Learning Privacy with Input Loss Curvature**|Deepak Ravikumar et.al.|[2407.02747](http://arxiv.org/abs/2407.02747)|null|
|**2024-07-02**|**A Method to Facilitate Membership Inference Attacks in Deep Learning Models**|Zitao Chen et.al.|[2407.01919](http://arxiv.org/abs/2407.01919)|null|
|**2024-07-01**|**Unveiling the Unseen: Exploring Whitebox Membership Inference through the Lens of Explainability**|Chenxi Li et.al.|[2407.01306](http://arxiv.org/abs/2407.01306)|null|
|**2025-01-20**|**Too Good to be True? Turn Any Model Differentially Private With DP-Weights**|David Zagardo et.al.|[2406.19507](http://arxiv.org/abs/2406.19507)|null|
|**2024-06-27**|**Dataset Size Recovery from LoRA Weights**|Mohammad Salama et.al.|[2406.19395](http://arxiv.org/abs/2406.19395)|null|
|**2024-09-26**|**Generating Is Believing: Membership Inference Attacks against Retrieval-Augmented Generation**|Yuying Li et.al.|[2406.19234](http://arxiv.org/abs/2406.19234)|null|
|**2024-06-26**|**A Zero Auxiliary Knowledge Membership Inference Attack on Aggregate Location Data**|Vincent Guan et.al.|[2406.18671](http://arxiv.org/abs/2406.18671)|null|
|**2024-06-01**|**Memorized Images in Diffusion Models share a Subspace that can be Located and Deleted**|Ruchika Chavhan et.al.|[2406.18566](http://arxiv.org/abs/2406.18566)|null|
|**2025-03-07**|**SoK: Membership Inference Attacks on LLMs are Rushing Nowhere (and How to Fix It)**|Matthieu Meeus et.al.|[2406.17975](http://arxiv.org/abs/2406.17975)|null|
|**2024-06-24**|**Machine Unlearning with Minimal Gradient Dependence for High Unlearning Ratios**|Tao Huang et.al.|[2406.16986](http://arxiv.org/abs/2406.16986)|null|
|**2024-06-24**|**Noisy Neighbors: Efficient membership inference attacks against LLMs**|Filippo Galli et.al.|[2406.16565](http://arxiv.org/abs/2406.16565)|null|
|**2025-03-30**|**Blind Baselines Beat Membership Inference Attacks for Foundation Models**|Debeshee Das et.al.|[2406.16201](http://arxiv.org/abs/2406.16201)|null|
|**2025-05-23**|**ReCaLL: Membership Inference via Relative Conditional Log-Likelihoods**|Roy Xie et.al.|[2406.15968](http://arxiv.org/abs/2406.15968)|null|
|**2024-06-18**|**Data Plagiarism Index: Characterizing the Privacy Risk of Data-Copying in Tabular Generative Models**|Joshua Ward et.al.|[2406.13012](http://arxiv.org/abs/2406.13012)|null|
|**2024-12-19**|**Do Parameters Reveal More than Loss for Membership Inference?**|Anshuman Suri et.al.|[2406.11544](http://arxiv.org/abs/2406.11544)|null|
|**2024-06-16**|**Really Unlearned? Verifying Machine Unlearning via Influential Sample Pairs**|Heng Xu et.al.|[2406.10953](http://arxiv.org/abs/2406.10953)|null|
|**2024-06-16**|**RWKU: Benchmarking Real-World Knowledge Unlearning for Large Language Models**|Zhuoran Jin et.al.|[2406.10890](http://arxiv.org/abs/2406.10890)|null|
|**2024-06-14**|**Semantic Membership Inference Attack against Large Language Models**|Hamid Mozaffari et.al.|[2406.10218](http://arxiv.org/abs/2406.10218)|null|
|**2024-06-12**|**Graph Transductive Defense: a Two-Stage Defense for Graph Membership Inference Attacks**|Peizhi Niu et.al.|[2406.07917](http://arxiv.org/abs/2406.07917)|null|
|**2024-06-11**|**Adversarial Machine Unlearning**|Zonglin Di et.al.|[2406.07687](http://arxiv.org/abs/2406.07687)|null|
|**2024-06-11**|**Rethinking the impact of noisy labels in graph classification: A utility and privacy perspective**|De Li et.al.|[2406.07314](http://arxiv.org/abs/2406.07314)|null|
|**2024-06-10**|**LLM Dataset Inference: Did you train on my dataset?**|Pratyush Maini et.al.|[2406.06443](http://arxiv.org/abs/2406.06443)|null|
|**2024-09-05**|**Machine Unlearning for Uplink Interference Cancellation**|Eray Guven et.al.|[2406.05945](http://arxiv.org/abs/2406.05945)|null|
|**2024-06-08**|**Privacy-Preserving Optimal Parameter Selection for Collaborative Clustering**|Maryam Ghasemian et.al.|[2406.05545](http://arxiv.org/abs/2406.05545)|null|
|**2024-06-05**|**Reconstructing training data from document understanding models**|Jérémie Dentan et.al.|[2406.03182](http://arxiv.org/abs/2406.03182)|null|
|**2024-06-03**|**A Game-Theoretic Approach to Privacy-Utility Tradeoff in Sharing Genomic Summary Statistics**|Tao Zhang et.al.|[2406.01811](http://arxiv.org/abs/2406.01811)|null|
|**2024-06-01**|**Privacy Challenges in Meta-Learning: An Investigation on Model-Agnostic Meta-Learning**|Mina Rafiei et.al.|[2406.00249](http://arxiv.org/abs/2406.00249)|null|
|**2025-08-13**|**Towards Black-Box Membership Inference Attack for Diffusion Models**|Jingwei Li et.al.|[2405.20771](http://arxiv.org/abs/2405.20771)|null|
|**2025-02-04**|**Is My Data in Your Retrieval Database? Membership Inference Attacks Against Retrieval Augmented Generation**|Maya Anderson et.al.|[2405.20446](http://arxiv.org/abs/2405.20446)|null|
|**2024-05-29**|**Gone but Not Forgotten: Improved Benchmarks for Machine Unlearning**|Keltin Grimes et.al.|[2405.19211](http://arxiv.org/abs/2405.19211)|null|
|**2025-11-12**|**An Information Theoretic Evaluation Metric For Strong Unlearning**|Dongjae Jeon et.al.|[2405.17878](http://arxiv.org/abs/2405.17878)|null|
|**2024-11-01**|**OSLO: One-Shot Label-Only Membership Inference Attacks**|Yuefeng Peng et.al.|[2405.16978](http://arxiv.org/abs/2405.16978)|null|
|**2025-10-16**|**Lost in the Averages: A New Specific Setup to Evaluate Membership Inference Attacks Against Machine Learning Models**|Nataša Krčo et.al.|[2405.15423](http://arxiv.org/abs/2405.15423)|null|
|**2024-05-24**|**Decaf: Data Distribution Decompose Attack against Federated Learning**|Zhiyang Dai et.al.|[2405.15316](http://arxiv.org/abs/2405.15316)|null|
|**2024-05-24**|**Better Membership Inference Privacy Measurement through Discrepancy**|Ruihan Wu et.al.|[2405.15140](http://arxiv.org/abs/2405.15140)|null|
|**2025-03-28**|**Single Image Unlearning: Efficient Machine Unlearning in Multimodal Large Language Models**|Jiaqi Li et.al.|[2405.12523](http://arxiv.org/abs/2405.12523)|null|
|**2024-06-03**|**Data Contamination Calibration for Black-box LLMs**|Wentao Ye et.al.|[2405.11930](http://arxiv.org/abs/2405.11930)|null|
|**2024-05-16**|**"What do you want from theory alone?" Experimenting with Tight Auditing of Differentially Private Synthetic Data Generation**|Meenatchi Sundaram Muthu Selva Annamalai et.al.|[2405.10994](http://arxiv.org/abs/2405.10994)|null|
|**2024-06-20**|**Private Data Leakage in Federated Human Activity Recognition for Wearable Healthcare Devices**|Kongyang Chen et.al.|[2405.10979](http://arxiv.org/abs/2405.10979)|null|
|**2024-05-16**|**The Effect of Quantization in Federated Learning: A Rényi Differential Privacy Perspective**|Tianqu Kang et.al.|[2405.10096](http://arxiv.org/abs/2405.10096)|null|
|**2024-05-13**|**Many-Shot Regurgitation (MSR) Prompting**|Shashank Sonkar et.al.|[2405.08134](http://arxiv.org/abs/2405.08134)|null|
|**2024-05-13**|**GLiRA: Black-Box Membership Inference Attack via Knowledge Distillation**|Andrey V. Galichin et.al.|[2405.07562](http://arxiv.org/abs/2405.07562)|null|
|**2024-05-11**|**Shadow-Free Membership Inference Attacks: Recommender Systems Are More Vulnerable Than You Thought**|Xiaoxiao Chi et.al.|[2405.07018](http://arxiv.org/abs/2405.07018)|null|
|**2024-05-20**|**Special Characters Attack: Toward Scalable Training Data Extraction From Large Language Models**|Yang Bai et.al.|[2405.05990](http://arxiv.org/abs/2405.05990)|null|
|**2024-05-08**|**Locally Differentially Private In-Context Learning**|Chunyan Zheng et.al.|[2405.04032](http://arxiv.org/abs/2405.04032)|null|
|**2024-12-20**|**Federated Graph Condensation with Information Bottleneck Principles**|Bo Yan et.al.|[2405.03911](http://arxiv.org/abs/2405.03911)|null|
|**2024-05-29**|**Center-Based Relaxed Learning Against Membership Inference Attacks**|Xingli Fang et.al.|[2404.17674](http://arxiv.org/abs/2404.17674)|null|
|**2024-09-05**|**Evaluations of Machine Learning Privacy Defenses are Misleading**|Michael Aerni et.al.|[2404.17399](http://arxiv.org/abs/2404.17399)|null|
|**2024-08-15**|**Quantifying Memorization and Detecting Training Data of Pre-trained Language Models using Japanese Newspaper**|Shotaro Ishihara et.al.|[2404.17143](http://arxiv.org/abs/2404.17143)|null|
|**2024-03-08**|**EdgeLeakage: Membership Information Leakage in Distributed Edge Intelligence Systems**|Kongyang Chen et.al.|[2404.16851](http://arxiv.org/abs/2404.16851)|null|
|**2024-03-06**|**Membership Information Leakage in Federated Contrastive Learning**|Kongyang Chen et.al.|[2404.16850](http://arxiv.org/abs/2404.16850)|null|
|**2024-04-19**|**Privacy-Preserving Debiasing using Data Augmentation and Machine Unlearning**|Zhixin Pan et.al.|[2404.13194](http://arxiv.org/abs/2404.13194)|null|
|**2025-11-05**|**A Reliable Cryptographic Framework for Empirical Machine Unlearning Evaluation**|Yiwen Tu et.al.|[2404.11577](http://arxiv.org/abs/2404.11577)|null|
|**2024-04-17**|**Sampling-based Pseudo-Likelihood for Membership Inference Attacks**|Masahiro Kaneko et.al.|[2404.11262](http://arxiv.org/abs/2404.11262)|null|
|**2024-04-15**|**VFLGAN: Vertical Federated Learning-based Generative Adversarial Network for Vertically Partitioned Data Publication**|Xun Yuan et.al.|[2404.09722](http://arxiv.org/abs/2404.09722)|null|
|**2024-04-10**|**Towards a Game-theoretic Understanding of Explanation-based Membership Inference Attacks**|Kavita Kumari et.al.|[2404.07139](http://arxiv.org/abs/2404.07139)|null|
|**2024-07-15**|**Secure Aggregation is Not Private Against Membership Inference Attacks**|Khac-Hoang Ngo et.al.|[2403.17775](http://arxiv.org/abs/2403.17775)|null|
|**2024-03-24**|**A Federated Parameter Aggregation Method for Node Classification Tasks with Different Graph Network Structures**|Hao Song et.al.|[2403.16004](http://arxiv.org/abs/2403.16004)|null|
|**2024-03-21**|**$\nabla τ$ : Gradient-based and Task-Agnostic machine Unlearning**|Daniel Trippa et.al.|[2403.14339](http://arxiv.org/abs/2403.14339)|null|
|**2025-03-11**|**Low-Cost Privacy-Preserving Decentralized Learning**|Sayan Biswas et.al.|[2403.11795](http://arxiv.org/abs/2403.11795)|null|
|**2026-05-20**|**Chernoff Information as a Privacy Constraint for Adversarial Classification and Membership Advantage**|Ayşe Ünsal et.al.|[2403.10307](http://arxiv.org/abs/2403.10307)|null|
|**2024-09-14**|**PreCurious: How Innocent Pre-Trained Language Models Turn into Privacy Traps**|Ruixuan Liu et.al.|[2403.09562](http://arxiv.org/abs/2403.09562)|null|
|**2024-04-22**|**Shake to Leak: Fine-tuning Diffusion Models Can Amplify the Generative Privacy Risk**|Zhangheng Li et.al.|[2403.09450](http://arxiv.org/abs/2403.09450)|null|
|**2024-03-13**|**SoK: Reducing the Vulnerability of Fine-tuned Language Models to Membership Inference Attacks**|Guy Amit et.al.|[2403.08481](http://arxiv.org/abs/2403.08481)|null|
|**2025-07-21**|**DP-TLDM: Differentially Private Tabular Latent Diffusion Model**|Chaoyi Zhu et.al.|[2403.07842](http://arxiv.org/abs/2403.07842)|null|
|**2024-03-12**|**MPCPA: Multi-Center Privacy Computing with Predictions Aggregation based on Denoising Diffusion Probabilistic Model**|Guibo Luo et.al.|[2403.07838](http://arxiv.org/abs/2403.07838)|null|
|**2024-03-11**|**Towards more accurate and useful data anonymity vulnerability measures**|Paul Francis et.al.|[2403.06595](http://arxiv.org/abs/2403.06595)|null|
|**2024-06-20**|**FewFedPIT: Towards Privacy-preserving and Few-shot Federated Instruction Tuning**|Zhuo Zhang et.al.|[2403.06131](http://arxiv.org/abs/2403.06131)|null|
|**2024-03-02**|**Analysis of Privacy Leakage in Federated Large Language Models**|Minh N. Vu et.al.|[2403.04784](http://arxiv.org/abs/2403.04784)|null|
|**2024-09-23**|**Membership Inference Attacks and Privacy in Topic Modeling**|Nico Manzonelli et.al.|[2403.04451](http://arxiv.org/abs/2403.04451)|null|
|**2024-03-02**|**Defending Against Data Reconstruction Attacks in Federated Learning: An Information Theory Approach**|Qi Tan et.al.|[2403.01268](http://arxiv.org/abs/2403.01268)|null|
|**2024-05-21**|**Inexact Unlearning Needs More Careful Evaluations to Avoid a False Sense of Privacy**|Jamie Hayes et.al.|[2403.01218](http://arxiv.org/abs/2403.01218)|null|
|**2024-07-15**|**Pandora's White-Box: Precise Training Data Detection and Extraction in Large Language Models**|Jeffrey G. Wang et.al.|[2402.17012](http://arxiv.org/abs/2402.17012)|null|
|**2024-02-23**|**Fast Adversarial Attacks on Language Models In One GPU Minute**|Vinu Sankar Sadasivan et.al.|[2402.15570](http://arxiv.org/abs/2402.15570)|null|
|**2024-03-01**|**Protect and Extend -- Using GANs for Synthetic Data Generation of Time-Series Medical Records**|Navid Ashrafi et.al.|[2402.14042](http://arxiv.org/abs/2402.14042)|null|
|**2024-09-01**|**Amplifying Training Data Exposure through Fine-Tuning with Pseudo-Labeled Memberships**|Myung Gyo Oh et.al.|[2402.12189](http://arxiv.org/abs/2402.12189)|null|
|**2024-12-16**|**Privacy-Preserving Low-Rank Adaptation against Membership Inference Attacks for Latent Diffusion Models**|Zihao Luo et.al.|[2402.11989](http://arxiv.org/abs/2402.11989)|null|
|**2025-06-09**|**On the Impact of Uncertainty and Calibration on Likelihood-Ratio Membership Inference Attacks**|Meiyi Zhu et.al.|[2402.10686](http://arxiv.org/abs/2402.10686)|null|
|**2024-02-14**|**Why Does Differential Privacy with Large Epsilon Defend Against Practical Membership Inference Attacks?**|Andrew Lowy et.al.|[2402.09540](http://arxiv.org/abs/2402.09540)|null|
|**2024-10-26**|**PANORAMIA: Privacy Auditing of Machine Learning Models without Retraining**|Mishaal Kazmi et.al.|[2402.09477](http://arxiv.org/abs/2402.09477)|null|
|**2024-09-16**|**Do Membership Inference Attacks Work on Large Language Models?**|Michael Duan et.al.|[2402.07841](http://arxiv.org/abs/2402.07841)|null|
|**2024-02-13**|**Discriminative Adversarial Unlearning**|Rohan Sharma et.al.|[2402.06864](http://arxiv.org/abs/2402.06864)|null|
|**2024-02-09**|**High Epsilon Synthetic Data Vulnerabilities in MST and PrivBayes**|Steven Golob et.al.|[2402.06699](http://arxiv.org/abs/2402.06699)|null|
|**2026-02-02**|**Impact of Dataset Properties on Membership Inference Vulnerability of Deep Transfer Learning**|Marlon Tobaben et.al.|[2402.06674](http://arxiv.org/abs/2402.06674)|null|
|**2025-03-27**|**FedMIA: An Effective Membership Inference Attack Exploiting "All for One" Principle in Federated Learning**|Gongxi Zhu et.al.|[2402.06289](http://arxiv.org/abs/2402.06289)|null|
|**2024-06-18**|**Mitigating Privacy Risk in Membership Inference by Convex-Concave Loss**|Zhenlong Liu et.al.|[2402.05453](http://arxiv.org/abs/2402.05453)|null|
|**2024-02-02**|**Double-Dip: Thwarting Label-Only Membership Inference Attacks with Transfer Learning and Randomization**|Arezoo Rajabi et.al.|[2402.01114](http://arxiv.org/abs/2402.01114)|null|
|**2025-03-03**|**De-identification is not enough: a comparison between de-identified and synthetic clinical notes**|Atiquer Rahman Sarkar et.al.|[2402.00179](http://arxiv.org/abs/2402.00179)|null|
|**2024-01-29**|**Scalable Federated Unlearning via Isolated and Coded Sharding**|Yijing Lin et.al.|[2401.15957](http://arxiv.org/abs/2401.15957)|null|
|**2024-01-24**|**Embedding Attack Project (Work Report)**|Jiameng Pu et.al.|[2401.13854](http://arxiv.org/abs/2401.13854)|null|
|**2024-01-24**|**Inference Attacks Against Face Recognition Model without Classification Layers**|Yuanqing Huang et.al.|[2401.13719](http://arxiv.org/abs/2401.13719)|null|
|**2024-01-18**|**Differentially Private and Adversarially Robust Machine Learning: An Empirical Evaluation**|Janvi Thakkar et.al.|[2401.10405](http://arxiv.org/abs/2401.10405)|null|
|**2024-07-09**|**Learning-Based Difficulty Calibration for Enhanced Membership Inference Attacks**|Haonan Shi et.al.|[2401.04929](http://arxiv.org/abs/2401.04929)|null|
|**2024-01-02**|**Safety and Performance, Why Not Both? Bi-Objective Optimized Model Compression against Heterogeneous Attacks Toward AI Software Deployment**|Jie Zhu et.al.|[2401.00996](http://arxiv.org/abs/2401.00996)|null|
|**2023-12-26**|**Task Contamination: Language Models May Not Be Few-Shot Anymore**|Changmao Li et.al.|[2312.16337](http://arxiv.org/abs/2312.16337)|null|
|**2024-09-05**|**Black-box Membership Inference Attacks against Fine-tuned Diffusion Models**|Yan Pang et.al.|[2312.08207](http://arxiv.org/abs/2312.08207)|null|
|**2023-12-08**|**Membership Inference Attacks on Diffusion Models via Quantile Regression**|Shuai Tang et.al.|[2312.05140](http://arxiv.org/abs/2312.05140)|null|
|**2025-09-25**|**Diffence: Fencing Membership Privacy With Diffusion Models**|Yuefeng Peng et.al.|[2312.04692](http://arxiv.org/abs/2312.04692)|null|
|**2024-06-12**|**Low-Cost High-Power Membership Inference Attacks**|Sajjad Zarifzadeh et.al.|[2312.03262](http://arxiv.org/abs/2312.03262)|null|
|**2024-08-05**|**Deep Unlearning: Fast and Efficient Gradient-free Approach to Class Forgetting**|Sangamesh Kodge et.al.|[2312.00761](http://arxiv.org/abs/2312.00761)|null|
|**2023-11-28**|**MIA-BAD: An Approach for Enhancing Membership Inference Attack and its Mitigation with Federated Learning**|Soumya Banerjee et.al.|[2312.00051](http://arxiv.org/abs/2312.00051)|null|
|**2023-11-29**|**AnonPSI: An Anonymity Assessment Framework for PSI**|Bo Jiang et.al.|[2311.18118](http://arxiv.org/abs/2311.18118)|null|
|**2025-03-10**|**Privacy and Accuracy Implications of Model Complexity and Integration in Heterogeneous Federated Learning**|Gergely Dániel Németh et.al.|[2311.17750](http://arxiv.org/abs/2311.17750)|null|
|**2023-11-27**|**Using Decentralized Aggregation for Federated Learning with Differential Privacy**|Hadeel Abd El-Kareem et.al.|[2311.16008](http://arxiv.org/abs/2311.16008)|null|
|**2024-06-19**|**Confidence Is All You Need for MI Attacks**|Abhishek Sinha et.al.|[2311.15373](http://arxiv.org/abs/2311.15373)|null|
|**2023-11-15**|**Privacy Threats in Stable Diffusion Models**|Thomas Cilloni et.al.|[2311.09355](http://arxiv.org/abs/2311.09355)|null|
|**2024-06-11**|**Are Normalizing Flows the Key to Unlocking the Exponential Mechanism?**|Robert A. Bridges et.al.|[2311.09200](http://arxiv.org/abs/2311.09200)|null|
|**2025-09-22**|**Preserving Node-level Privacy in Graph Neural Networks**|Zihang Xiang et.al.|[2311.06888](http://arxiv.org/abs/2311.06888)|null|
|**2024-11-26**|**Practical Membership Inference Attacks against Fine-tuned Large Language Models via Self-prompt Calibration**|Wenjie Fu et.al.|[2311.06062](http://arxiv.org/abs/2311.06062)|null|
|**2024-08-27**|**When Fairness Meets Privacy: Exploring Privacy Threats in Fair Binary Classifiers via Membership Inference Attacks**|Huan Tian et.al.|[2311.03865](http://arxiv.org/abs/2311.03865)|null|
|**2023-11-06**|**Preserving Privacy in GANs Against Membership Inference Attack**|Mohammadhadi Shateri et.al.|[2311.03172](http://arxiv.org/abs/2311.03172)|null|
|**2024-05-29**|**MIST: Defending Against Membership Inference Attacks Through Membership-Invariant Subspace Training**|Jiacheng Li et.al.|[2311.00919](http://arxiv.org/abs/2311.00919)|null|
|**2023-10-30**|**Generated Distributions Are All You Need for Membership Inference Attacks Against Generative Models**|Minxing Zhang et.al.|[2310.19410](http://arxiv.org/abs/2310.19410)|null|
|**2024-07-05**|**Where have you been? A Study of Privacy Risk for Point-of-Interest Recommendation**|Kunlin Cai et.al.|[2310.18606](http://arxiv.org/abs/2310.18606)|null|
|**2024-07-15**|**Did the Neurons Read your Book? Document-level Membership Inference for Large Language Models**|Matthieu Meeus et.al.|[2310.15007](http://arxiv.org/abs/2310.15007)|null|
|**2025-10-07**|**Fundamental Limits of Membership Inference Attacks on Machine Learning Models**|Eric Aubinais et.al.|[2310.13786](http://arxiv.org/abs/2310.13786)|null|
|**2023-10-19**|**SecurityNet: Assessing Machine Learning Vulnerabilities on Public Models**|Boyang Zhang et.al.|[2310.12665](http://arxiv.org/abs/2310.12665)|null|
|**2023-10-18**|**A Cautionary Tale: On the Role of Reference Data in Empirical Privacy Defenses**|Caelin G. Kaplan et.al.|[2310.12112](http://arxiv.org/abs/2310.12112)|null|
|**2023-10-18**|**Black-Box Training Data Identification in GANs via Detector Networks**|Lukman Olagoke et.al.|[2310.12063](http://arxiv.org/abs/2310.12063)|null|
|**2023-10-18**|**Quantifying Privacy Risks of Prompts in Visual Prompt Learning**|Yixin Wu et.al.|[2310.11970](http://arxiv.org/abs/2310.11970)|null|
|**2023-09-07**|**VeriDIP: Verifying Ownership of Deep Neural Networks through Privacy Leakage Fingerprints**|Aoting Hu et.al.|[2310.10656](http://arxiv.org/abs/2310.10656)|null|
|**2023-10-16**|**A Comprehensive Study of Privacy Risks in Curriculum Learning**|Joann Qiongna Chen et.al.|[2310.10124](http://arxiv.org/abs/2310.10124)|null|
|**2023-10-12**|**Why Train More? Effective and Efficient Membership Inference via Memorization**|Jihye Choi et.al.|[2310.08015](http://arxiv.org/abs/2310.08015)|null|
|**2024-07-18**|**Improved Membership Inference Attacks Against Language Classification Models**|Shlomit Shachor et.al.|[2310.07219](http://arxiv.org/abs/2310.07219)|null|
|**2023-10-11**|**No Privacy Left Outside: On the (In-)Security of TEE-Shielded DNN Partition for On-Device ML**|Ziqi Zhang et.al.|[2310.07152](http://arxiv.org/abs/2310.07152)|null|
|**2024-10-15**|**Gotcha! This Model Uses My Code! Evaluating Membership Leakage Risks in Code Models**|Zhou Yang et.al.|[2310.01166](http://arxiv.org/abs/2310.01166)|null|
|**2026-01-28**|**Membership Privacy Risks of Sharpness Aware Minimization**|Young In Kim et.al.|[2310.00488](http://arxiv.org/abs/2310.00488)|null|
|**2023-09-30**|**Source Inference Attacks: Beyond Membership Inference Attacks in Federated Learning**|Hongsheng Hu et.al.|[2310.00222](http://arxiv.org/abs/2310.00222)|null|
|**2023-09-29**|**Practical Membership Inference Attacks Against Large-Scale Multi-Modal Models: A Pilot Study**|Myeongseob Ko et.al.|[2310.00108](http://arxiv.org/abs/2310.00108)|null|
|**2024-04-17**|**Leave-one-out Distinguishability in Machine Learning**|Jiayuan Ye et.al.|[2309.17310](http://arxiv.org/abs/2309.17310)|null|
|**2023-11-27**|**SLMIA-SR: Speaker-Level Membership Inference Attacks against Speaker Recognition Systems**|Guangke Chen et.al.|[2309.07983](http://arxiv.org/abs/2309.07983)|null|
|**2023-09-07**|**Enhancing Pipeline-Based Conversational Agents with Large Language Models**|Mina Foosherian et.al.|[2309.03748](http://arxiv.org/abs/2309.03748)|null|
|**2024-12-26**|**A Probabilistic Fluctuation based Membership Inference Attack for Diffusion Models**|Wenjie Fu et.al.|[2308.12143](http://arxiv.org/abs/2308.12143)|null|
|**2024-11-21**|**White-box Membership Inference Attacks against Diffusion Models**|Yan Pang et.al.|[2308.06405](http://arxiv.org/abs/2308.06405)|null|
|**2023-06-22**|**Set-Membership Inference Attacks using Data Watermarking**|Mike Laszkiewicz et.al.|[2307.15067](http://arxiv.org/abs/2307.15067)|null|
|**2023-07-22**|**Security and Privacy Issues of Federated Learning**|Jahid Hasan et.al.|[2307.12181](http://arxiv.org/abs/2307.12181)|null|
|**2024-02-09**|**Epsilon*: Privacy Metric for Machine Learning Models**|Diana M. Negoescu et.al.|[2307.11280](http://arxiv.org/abs/2307.11280)|null|
|**2024-02-18**|**A Survey of What to Share in Federated Learning: Perspectives on Model Utility, Privacy Leakage, and Communication Efficiency**|Jiawei Shao et.al.|[2307.10655](http://arxiv.org/abs/2307.10655)|null|
|**2023-07-13**|**Privacy-Utility Trade-offs in Neural Networks for Medical Population Graphs: Insights from Differential Privacy and Graph Structure**|Tamara T. Mueller et.al.|[2307.06760](http://arxiv.org/abs/2307.06760)|null|
|**2023-07-12**|**SoK: Comparing Different Membership Inference Attacks with a Comprehensive Benchmark**|Jun Niu et.al.|[2307.06123](http://arxiv.org/abs/2307.06123)|null|
|**2023-07-11**|**Membership Inference Attacks on DNNs using Adversarial Perturbations**|Hassan Ali et.al.|[2307.05193](http://arxiv.org/abs/2307.05193)|null|
|**2023-07-10**|**Ethicist: Targeted Training Data Extraction Through Loss Smoothed Soft Prompting and Calibrated Confidence Estimation**|Zhexin Zhang et.al.|[2307.04401](http://arxiv.org/abs/2307.04401)|null|
|**2023-07-07**|**Scalable Membership Inference Attacks via Quantile Regression**|Martin Bertran et.al.|[2307.03694](http://arxiv.org/abs/2307.03694)|null|
|**2023-07-06**|**Quantum Solutions to the Privacy vs. Utility Tradeoff**|Sagnik Chatterjee et.al.|[2307.03118](http://arxiv.org/abs/2307.03118)|null|
|**2023-09-21**|**Synthetic is all you need: removing the auxiliary data assumption for membership inference attacks against synthetic data**|Florent Guépin et.al.|[2307.01701](http://arxiv.org/abs/2307.01701)|null|
|**2023-07-04**|**Overconfidence is a Dangerous Thing: Mitigating Membership Inference Attacks by Enforcing Less Confident Prediction**|Zitao Chen et.al.|[2307.01610](http://arxiv.org/abs/2307.01610)|null|
|**2023-11-16**|**Towards More Realistic Membership Inference Attacks on Large Diffusion Models**|Jan Dubiński et.al.|[2306.12983](http://arxiv.org/abs/2306.12983)|null|
|**2023-09-21**|**Achilles' Heels: Vulnerable Record Identification in Synthetic Data Publishing**|Matthieu Meeus et.al.|[2306.10308](http://arxiv.org/abs/2306.10308)|null|
|**2023-06-14**|**A Unified Framework of Graph Information Bottleneck for Robustness and Membership Privacy**|Enyan Dai et.al.|[2306.08604](http://arxiv.org/abs/2306.08604)|null|
|**2023-10-26**|**Gaussian Membership Inference Privacy**|Tobias Leemann et.al.|[2306.07273](http://arxiv.org/abs/2306.07273)|null|
|**2024-03-12**|**Investigating the Effect of Misalignment on Membership Privacy in the White-box Setting**|Ana-Maria Cretu et.al.|[2306.05093](http://arxiv.org/abs/2306.05093)|null|
|**2023-06-07**|**Membership inference attack with relative decision boundary distance**|JiaCheng Xu et.al.|[2306.04109](http://arxiv.org/abs/2306.04109)|null|
|**2023-06-05**|**Discriminative Adversarial Privacy: Balancing Accuracy and Membership Privacy in Neural Networks**|Eugenio Lomurno et.al.|[2306.03054](http://arxiv.org/abs/2306.03054)|null|
|**2023-06-01**|**Does Black-box Attribute Inference Attacks on Graph Neural Networks Constitute Privacy Risk?**|Iyiola E. Olatunji et.al.|[2306.00578](http://arxiv.org/abs/2306.00578)|null|
|**2023-06-02**|**A Note On Interpreting Canary Exposure**|Matthew Jagielski et.al.|[2306.00133](http://arxiv.org/abs/2306.00133)|null|
|**2023-08-07**|**Membership Inference Attacks against Language Models via Neighbourhood Comparison**|Justus Mattern et.al.|[2305.18462](http://arxiv.org/abs/2305.18462)|null|
|**2023-10-09**|**An Efficient Membership Inference Attack for the Diffusion Model by Proximal Initialization**|Fei Kong et.al.|[2305.18355](http://arxiv.org/abs/2305.18355)|null|
|**2023-05-25**|**Training Data Extraction From Pre-trained Language Models: A Survey**|Shotaro Ishihara et.al.|[2305.16157](http://arxiv.org/abs/2305.16157)|null|
|**2023-05-24**|**Flocks of Stochastic Parrots: Differentially Private Prompt Learning for Large Language Models**|Haonan Duan et.al.|[2305.15594](http://arxiv.org/abs/2305.15594)|null|
|**2023-12-07**|**Domain Private Transformers for Multi-Domain Dialog Systems**|Anmol Kabra et.al.|[2305.14208](http://arxiv.org/abs/2305.14208)|null|
|**2023-10-14**|**DPMLBench: Holistic Evaluation of Differentially Private Machine Learning**|Chengkun Wei et.al.|[2305.05900](http://arxiv.org/abs/2305.05900)|null|
|**2023-05-27**|**A Comprehensive Study on Dataset Distillation: Performance, Privacy, Robustness and Fairness**|Zongxiong Chen et.al.|[2305.03355](http://arxiv.org/abs/2305.03355)|null|
|**2024-06-11**|**Sparsity in neural networks can improve their privacy**|Antoine Gonon et.al.|[2304.10553](http://arxiv.org/abs/2304.10553)|null|
|**2024-02-07**|**On Mitigating the Utility-Loss in Differentially Private Learning: A new Perspective by a Geometrically Inspired Kernel Approach**|Mohit Kumar et.al.|[2304.01300](http://arxiv.org/abs/2304.01300)|null|
|**2023-03-22**|**Do Backdoors Assist Membership Inference Attacks?**|Yumeki Goto et.al.|[2303.12589](http://arxiv.org/abs/2303.12589)|null|
|**2023-03-20**|**k-SALSA: k-anonymous synthetic averaging of retinal images via local style alignment**|Minkyu Jeon et.al.|[2303.10824](http://arxiv.org/abs/2303.10824)|null|
|**2023-03-08**|**Can Membership Inferencing be Refuted?**|Zhifeng Kong et.al.|[2303.03648](http://arxiv.org/abs/2303.03648)|null|
|**2023-03-06**|**Students Parrot Their Teachers: Membership Inference on Model Distillation**|Matthew Jagielski et.al.|[2303.03446](http://arxiv.org/abs/2303.03446)|null|
|**2023-02-28**|**Membership Inference Attack for Beluga Whales Discrimination**|Voncarlos Marcelo Araújo et.al.|[2302.14769](http://arxiv.org/abs/2302.14769)|null|
|**2023-07-24**|**Active Membership Inference Attack under Local Differential Privacy in Federated Learning**|Truc Nguyen et.al.|[2302.12685](http://arxiv.org/abs/2302.12685)|null|
|**2023-02-24**|**Membership Inference Attacks against Synthetic Data through Overfitting Detection**|Boris van Breugel et.al.|[2302.12580](http://arxiv.org/abs/2302.12580)|null|
|**2023-10-30**|**Towards Unbounded Machine Unlearning**|Meghdad Kurmanji et.al.|[2302.09880](http://arxiv.org/abs/2302.09880)|null|
|**2023-10-18**|**Marich: A Query-efficient Distributionally Equivalent Model Extraction Attack using Public Data**|Pratik Karmakar et.al.|[2302.08466](http://arxiv.org/abs/2302.08466)|null|
|**2023-08-05**|**Data Forensics in Diffusion Models: A Systematic Analysis of Membership Privacy**|Derui Zhu et.al.|[2302.07801](http://arxiv.org/abs/2302.07801)|null|
|**2023-02-13**|**Targeted Attack on GPT-Neo for the SATML Language Model Data Extraction Challenge**|Ali Al-Kaswan et.al.|[2302.07735](http://arxiv.org/abs/2302.07735)|null|
|**2023-10-30**|**Bounding Training Data Reconstruction in DP-SGD**|Jamie Hayes et.al.|[2302.07225](http://arxiv.org/abs/2302.07225)|null|
|**2023-06-01**|**Bag of Tricks for Training Data Extraction from Language Models**|Weichen Yu et.al.|[2302.04460](http://arxiv.org/abs/2302.04460)|null|
|**2023-02-09**|**Privacy-Preserving Representation Learning for Text-Attributed Networks with Simplicial Complexes**|Huixin Zhan et.al.|[2302.04383](http://arxiv.org/abs/2302.04383)|null|
|**2023-03-22**|**Membership Inference Attacks against Diffusion Models**|Tomoya Matsumoto et.al.|[2302.03262](http://arxiv.org/abs/2302.03262)|null|
|**2023-01-11**|**Enabling Trade-offs in Privacy and Utility in Genomic Data Beacons and Summary Statistics**|Rajagopal Venkatesaramani et.al.|[2302.01763](http://arxiv.org/abs/2302.01763)|null|
|**2025-02-14**|**VT-GAN: Cooperative Tabular Data Synthesis using Vertical Federated Learning**|Zilong Zhao et.al.|[2302.01706](http://arxiv.org/abs/2302.01706)|null|
|**2023-05-30**|**Are Diffusion Models Vulnerable to Membership Inference Attacks?**|Jinhao Duan et.al.|[2302.01316](http://arxiv.org/abs/2302.01316)|null|
|**2023-07-11**|**Privacy Risk for anisotropic Langevin dynamics using relative entropy bounds**|Anastasia Borovykh et.al.|[2302.00766](http://arxiv.org/abs/2302.00766)|null|
|**2023-01-30**|**Interaction-level Membership Inference Attack Against Federated Recommender Systems**|Wei Yuan et.al.|[2301.10964](http://arxiv.org/abs/2301.10964)|null|
|**2023-01-24**|**Membership Inference of Diffusion Models**|Hailong Hu et.al.|[2301.09956](http://arxiv.org/abs/2301.09956)|null|
|**2022-12-15**|**Membership Inference Attacks Against Latent Factor Model**|Dazhi Hu et.al.|[2301.03596](http://arxiv.org/abs/2301.03596)|null|
|**2022-12-15**|**Holistic risk assessment of inference attacks in machine learning**|Yang Yang et.al.|[2212.10628](http://arxiv.org/abs/2212.10628)|null|
|**2022-12-13**|**Privacy-Preserving Collaborative Learning through Feature Extraction**|Alireza Sarmadi et.al.|[2212.06322](http://arxiv.org/abs/2212.06322)|null|
|**2024-11-28**|**Memorization of Named Entities in Fine-tuned BERT Models**|Andor Diera et.al.|[2212.03749](http://arxiv.org/abs/2212.03749)|null|
|**2023-04-28**|**On the Discredibility of Membership Inference Attacks**|Shahbaz Rezaei et.al.|[2212.02701](http://arxiv.org/abs/2212.02701)|null|
|**2022-12-16**|**LDL: A Defense for Label-Based Membership Inference Attacks**|Arezoo Rajabi et.al.|[2212.01688](http://arxiv.org/abs/2212.01688)|null|
|**2022-12-02**|**Membership Inference Attacks Against Semantic Segmentation Models**|Tomas Chobola et.al.|[2212.01082](http://arxiv.org/abs/2212.01082)|null|
|**2022-12-01**|**Purifier: Defending Data Inference Attacks via Transforming Confidence Scores**|Ziqi Yang et.al.|[2212.00612](http://arxiv.org/abs/2212.00612)|null|
|**2022-11-29**|**Similarity Distribution based Membership Inference Attack on Person Re-identification**|Junyao Gao et.al.|[2211.15918](http://arxiv.org/abs/2211.15918)|null|
|**2023-04-26**|**Privacy in Practice: Private COVID-19 Detection in X-Ray Images (Extended Version)**|Lucas Lange et.al.|[2211.11434](http://arxiv.org/abs/2211.11434)|null|
|**2022-11-12**|**Provable Membership Inference Privacy**|Zachary Izzo et.al.|[2211.06582](http://arxiv.org/abs/2211.06582)|null|
|**2022-11-10**|**On the Privacy Risks of Algorithmic Recourse**|Martin Pawelczyk et.al.|[2211.05427](http://arxiv.org/abs/2211.05427)|null|
|**2022-11-04**|**Unintended Memorization and Timing Attacks in Named Entity Recognition Models**|Rana Salal Ali et.al.|[2211.02245](http://arxiv.org/abs/2211.02245)|null|
|**2022-10-28**|**On the Vulnerability of Data Points under Multiple Membership Inference Attacks and Target Models**|Mauro Conti et.al.|[2210.16258](http://arxiv.org/abs/2210.16258)|null|
|**2024-02-02**|**How Does a Deep Learning Model Architecture Impact Its Privacy? A Comprehensive Study of Privacy Attacks on CNNs and Transformers**|Guangsheng Zhang et.al.|[2210.11049](http://arxiv.org/abs/2210.11049)|null|
|**2022-10-17**|**A Novel Membership Inference Attack against Dynamic Neural Networks by Utilizing Policy Networks Information**|Pan Li et.al.|[2210.08956](http://arxiv.org/abs/2210.08956)|null|
|**2022-10-03**|**Membership Inference Attacks Against Text-to-image Generation Models**|Yixin Wu et.al.|[2210.00968](http://arxiv.org/abs/2210.00968)|null|
|**2022-09-29**|**No Free Lunch in "Privacy for Free: How does Dataset Condensation Help Privacy"**|Nicholas Carlini et.al.|[2209.14987](http://arxiv.org/abs/2209.14987)|null|
|**2022-09-22**|**Privacy Attacks Against Biometric Models with Fewer Samples: Incorporating the Output of Multiple Models**|Sohaib Ahmad et.al.|[2209.11020](http://arxiv.org/abs/2209.11020)|null|
|**2022-10-30**|**Membership Inference Attacks and Generalization: A Causal Perspective**|Teodora Baluta et.al.|[2209.08615](http://arxiv.org/abs/2209.08615)|null|
|**2022-09-15**|**M^4I: Multi-modal Models Membership Inference**|Pingyi Hu et.al.|[2209.06997](http://arxiv.org/abs/2209.06997)|null|
|**2025-04-01**|**PROVGEN: A Privacy-Preserving Approach for Outcome Validation in Genomic Research**|Yuzhou Jiang et.al.|[2209.06327](http://arxiv.org/abs/2209.06327)|null|
|**2022-08-31**|**Membership Inference Attacks by Exploiting Loss Trajectory**|Yiyong Liu et.al.|[2208.14933](http://arxiv.org/abs/2208.14933)|null|
|**2022-08-24**|**Towards Sparsified Federated Neuroimaging Models via Weight Pruning**|Dimitris Stripelis et.al.|[2208.11669](http://arxiv.org/abs/2208.11669)|null|
|**2022-08-23**|**Auditing Membership Leakages of Multi-Exit Networks**|Zheng Li et.al.|[2208.11180](http://arxiv.org/abs/2208.11180)|null|
|**2022-08-22**|**Membership-Doctor: Comprehensive Assessment of Membership Inference Against Machine Learning Models**|Xinlei He et.al.|[2208.10445](http://arxiv.org/abs/2208.10445)|null|
|**2022-09-20**|**I-GWAS: Privacy-Preserving Interdependent Genome-Wide Association Studies**|Túlio Pascoal et.al.|[2208.08361](http://arxiv.org/abs/2208.08361)|null|
|**2024-03-23**|**On the Privacy Effect of Data Enhancement via the Lens of Memorization**|Xiao Li et.al.|[2208.08270](http://arxiv.org/abs/2208.08270)|null|
|**2022-08-25**|**An Empirical Study on the Membership Inference Attack against Tabular Data Synthesis Models**|Jihyeon Hyeong et.al.|[2208.08114](http://arxiv.org/abs/2208.08114)|null|
|**2022-09-09**|**Safety and Performance, Why not Both? Bi-Objective Optimized Model Compression toward AI Software Deployment**|Jie Zhu et.al.|[2208.05969](http://arxiv.org/abs/2208.05969)|null|
|**2022-08-03**|**A New Implementation of Federated Learning for Privacy and Security Enhancement**|Xiang Ma et.al.|[2208.01826](http://arxiv.org/abs/2208.01826)|null|
|**2024-02-17**|**On the Evaluation of User Privacy in Deep Neural Networks using Timing Side Channel**|Shubhi Shukla et.al.|[2208.01113](http://arxiv.org/abs/2208.01113)|null|
|**2022-07-27**|**Label-Only Membership Inference Attack against Node-Level Graph Neural Networks**|Mauro Conti et.al.|[2207.13766](http://arxiv.org/abs/2207.13766)|null|
|**2022-11-23**|**Membership Inference Attacks via Adversarial Examples**|Hamid Jalalzai et.al.|[2207.13572](http://arxiv.org/abs/2207.13572)|null|
|**2022-07-25**|**Semi-Leak: Membership Inference Attacks Against Semi-supervised Learning**|Xinlei He et.al.|[2207.12535](http://arxiv.org/abs/2207.12535)|null|
|**2022-07-12**|**RelaxLoss: Defending Membership Inference Attacks without Losing Utility**|Dingfan Chen et.al.|[2207.05801](http://arxiv.org/abs/2207.05801)|null|
|**2022-06-28**|**Debiasing Learning for Membership Inference Attacks Against Recommender Systems**|Zihan Wang et.al.|[2206.12401](http://arxiv.org/abs/2206.12401)|null|
|**2022-12-12**|**NeuGuard: Lightweight Neuron-Guided Defense against Membership Inference Attacks**|Nuo Xu et.al.|[2206.05565](http://arxiv.org/abs/2206.05565)|null|
|**2022-06-15**|**Bayesian Estimation of Differential Privacy**|Santiago Zanella-Béguelin et.al.|[2206.05199](http://arxiv.org/abs/2206.05199)|null|
|**2022-05-30**|**White-box Membership Attack Against Machine Learning Based Retinopathy Classification**|Mounia Hamidouche et.al.|[2206.03584](http://arxiv.org/abs/2206.03584)|null|
|**2023-06-02**|**Subject Membership Inference Attacks in Federated Learning**|Anshuman Suri et.al.|[2206.03317](http://arxiv.org/abs/2206.03317)|null|
|**2022-06-03**|**On the Privacy Properties of GAN-generated Samples**|Zinan Lin et.al.|[2206.01349](http://arxiv.org/abs/2206.01349)|null|
|**2022-06-14**|**CellCentroidFormer: Combining Self-attention and Convolution for Cell Detection**|Royden Wagner et.al.|[2206.00338](http://arxiv.org/abs/2206.00338)|null|
|**2022-06-01**|**Privacy for Free: How does Dataset Condensation Help Privacy?**|Tian Dong et.al.|[2206.00240](http://arxiv.org/abs/2206.00240)|null|
|**2022-05-31**|**Generative Models with Information-Theoretic Protection Against Membership Inference Attacks**|Parisa Hassanzadeh et.al.|[2206.00071](http://arxiv.org/abs/2206.00071)|null|
|**2023-04-14**|**A Blessing of Dimensionality in Membership Inference through Regularization**|Jasper Tan et.al.|[2205.14055](http://arxiv.org/abs/2205.14055)|null|
|**2022-05-26**|**Membership Inference Attack Using Self Influence Functions**|Gilad Cohen et.al.|[2205.13680](http://arxiv.org/abs/2205.13680)|null|
|**2022-05-25**|**Additive Logistic Mechanism for Privacy-Preserving Self-Supervised Learning**|Yunhao Yang et.al.|[2205.12430](http://arxiv.org/abs/2205.12430)|null|
|**2022-05-14**|**Evaluating Membership Inference Through Adversarial Robustness**|Zhaoxi Zhang et.al.|[2205.06986](http://arxiv.org/abs/2205.06986)|null|
|**2022-05-13**|**l-Leaks: Membership Inference Attacks with Logits**|Shuhao Li et.al.|[2205.06469](http://arxiv.org/abs/2205.06469)|null|
|**2022-05-12**|**How to Combine Membership-Inference Attacks on Multiple Updated Models**|Matthew Jagielski et.al.|[2205.06369](http://arxiv.org/abs/2205.06369)|null|
|**2022-04-11**|**Commonality in Natural Images Rescues GANs: Pretraining GANs with Generic and Privacy-free Synthetic Data**|Kyungjune Baek et.al.|[2204.04950](http://arxiv.org/abs/2204.04950)|null|
|**2023-11-09**|**Perfectly Accurate Membership Inference by a Dishonest Central Server in Federated Learning**|Georg Pichler et.al.|[2203.16463](http://arxiv.org/abs/2203.16463)|null|
|**2022-03-13**|**One Parameter Defense -- Defending against Data Inference Attacks via Differential Privacy**|Dayong Ye et.al.|[2203.06580](http://arxiv.org/abs/2203.06580)|null|
|**2022-03-10**|**Membership Privacy Protection for Image Translation Models via Adversarial Knowledge Distillation**|Saeed Ranjbar Alvar et.al.|[2203.05212](http://arxiv.org/abs/2203.05212)|null|
|**2022-11-04**|**Quantifying Privacy Risks of Masked Language Models Using Membership Inference Attacks**|Fatemehsadat Mireshghallah et.al.|[2203.03929](http://arxiv.org/abs/2203.03929)|null|
|**2022-03-04**|**An Efficient Subpopulation-based Membership Inference Attack**|Shahbaz Rezaei et.al.|[2203.02080](http://arxiv.org/abs/2203.02080)|null|
|**2022-04-25**|**User-Level Membership Inference Attack against Metric Embedding Learning**|Guoyao Li et.al.|[2203.02077](http://arxiv.org/abs/2203.02077)|null|
|**2022-03-02**|**MIAShield: Defending Membership Inference Attacks via Preemptive Exclusion of Members**|Ismat Jarin et.al.|[2203.00915](http://arxiv.org/abs/2203.00915)|null|
|**2022-02-11**|**Privacy-preserving Generative Framework Against Membership Inference Attacks**|Ruikang Yang et.al.|[2202.05469](http://arxiv.org/abs/2202.05469)|null|
|**2022-08-03**|**Membership Inference Attacks and Defenses in Neural Network Pruning**|Xiaoyong Yuan et.al.|[2202.03335](http://arxiv.org/abs/2202.03335)|null|
|**2022-02-04**|**LTU Attacker for Membership Inference**|Joseph Pedersen et.al.|[2202.02278](http://arxiv.org/abs/2202.02278)|null|
|**2022-11-30**|**Parameters or Privacy: A Provable Tradeoff Between Overparameterization and Membership Inference**|Jasper Tan et.al.|[2202.01243](http://arxiv.org/abs/2202.01243)|null|
|**2022-01-18**|**A Privacy-Preserving Unsupervised Domain Adaptation Framework for Clinical Text Analysis**|Qiyuan An et.al.|[2201.07317](http://arxiv.org/abs/2201.07317)|null|
|**2023-05-31**|**Zero-Shot Machine Unlearning**|Vikram S Chundawat et.al.|[2201.05629](http://arxiv.org/abs/2201.05629)|null|
|**2022-12-22**|**Attribute Inference Attack of Speech Emotion Recognition in Federated Learning Settings**|Tiantian Feng et.al.|[2112.13416](http://arxiv.org/abs/2112.13416)|null|
|**2021-12-25**|**Defending Against Membership Inference Attacks on Beacon Services**|Rajagopal Venkatesaramani et.al.|[2112.13301](http://arxiv.org/abs/2112.13301)|null|
|**2021-12-24**|**DP-UTIL: Comprehensive Utility Analysis of Differential Privacy in Machine Learning**|Ismat Jarin et.al.|[2112.12998](http://arxiv.org/abs/2112.12998)|null|
|**2022-04-12**|**Membership Inference Attacks From First Principles**|Nicholas Carlini et.al.|[2112.03570](http://arxiv.org/abs/2112.03570)|null|
|**2022-09-05**|**SHAPr: An Efficient and Versatile Membership Privacy Risk Metric for Machine Learning**|Vasisht Duddu et.al.|[2112.02230](http://arxiv.org/abs/2112.02230)|null|
|**2021-11-22**|**Machine unlearning via GAN**|Kongyang Chen et.al.|[2111.11869](http://arxiv.org/abs/2111.11869)|null|
|**2022-09-13**|**Enhanced Membership Inference Attacks against Machine Learning Models**|Jiayuan Ye et.al.|[2111.09679](http://arxiv.org/abs/2111.09679)|null|
|**2023-01-24**|**To Trust or Not To Trust Prediction Scores for Membership Inference Attacks**|Dominik Hintersdorf et.al.|[2111.09076](http://arxiv.org/abs/2111.09076)|null|
|**2022-04-11**|**On the Importance of Difficulty Calibration in Membership Inference Attacks**|Lauren Watson et.al.|[2111.08440](http://arxiv.org/abs/2111.08440)|null|
|**2022-08-15**|**Membership Inference Attacks Against Self-supervised Speech Models**|Wei-Cheng Tseng et.al.|[2111.05113](http://arxiv.org/abs/2111.05113)|null|
|**2022-02-04**|**Knowledge Cross-Distillation for Membership Privacy**|Rishav Chourasia et.al.|[2111.01363](http://arxiv.org/abs/2111.01363)|null|
|**2021-10-31**|**Efficient passive membership inference attack in federated learning**|Oualid Zari et.al.|[2111.00430](http://arxiv.org/abs/2111.00430)|null|
|**2021-10-17**|**Adapting Membership Inference Attacks to GNN for Graph Classification: Approaches and Implications**|Bang Wu et.al.|[2110.08760](http://arxiv.org/abs/2110.08760)|null|
|**2021-10-15**|**Mitigating Membership Inference Attacks by Self-Distillation Through a Novel Ensemble Architecture**|Xinyu Tang et.al.|[2110.08324](http://arxiv.org/abs/2110.08324)|null|
|**2021-10-11**|**Generalization Techniques Empirically Outperform Differential Privacy against Membership Inference**|Jiaxiang Liu et.al.|[2110.05524](http://arxiv.org/abs/2110.05524)|null|
|**2022-06-15**|**On the Privacy Risks of Deploying Recurrent Neural Networks in Machine Learning Models**|Yunhao Yang et.al.|[2110.03054](http://arxiv.org/abs/2110.03054)|null|
|**2021-12-02**|**How BPE Affects Memorization in Transformers**|Eugene Kharitonov et.al.|[2110.02782](http://arxiv.org/abs/2110.02782)|null|
|**2021-12-10**|**GERNERMED -- An Open German Medical NER Model**|Johann Frei et.al.|[2109.12104](http://arxiv.org/abs/2109.12104)|null|
|**2023-11-02**|**Releasing Graph Neural Networks with Differential Privacy Guarantees**|Iyiola E. Olatunji et.al.|[2109.08907](http://arxiv.org/abs/2109.08907)|null|
|**2021-09-16**|**Membership Inference Attacks Against Recommender Systems**|Minxing Zhang et.al.|[2109.08045](http://arxiv.org/abs/2109.08045)|null|
|**2021-09-13**|**Source Inference Attacks in Federated Learning**|Hongsheng Hu et.al.|[2109.05659](http://arxiv.org/abs/2109.05659)|null|
|**2022-11-16**|**Membership Inference Attacks Against Temporally Correlated Data in Deep Reinforcement Learning**|Maziar Gomrokchi et.al.|[2109.03975](http://arxiv.org/abs/2109.03975)|null|
|**2021-08-07**|**Membership Inference Attacks on Lottery Ticket Networks**|Aadesh Bagmar et.al.|[2108.03506](http://arxiv.org/abs/2108.03506)|null|
|**2021-08-04**|**Privacy-Preserving Synthetic Location Data in the Real World**|Teddy Cunningham et.al.|[2108.02089](http://arxiv.org/abs/2108.02089)|null|
|**2021-07-30**|**Who's Afraid of Thomas Bayes?**|Erick Galinkin et.al.|[2107.14601](http://arxiv.org/abs/2107.14601)|null|
|**2022-03-02**|**An Efficient DP-SGD Mechanism for Large Scale NLP Models**|Christophe Dupuy et.al.|[2107.14586](http://arxiv.org/abs/2107.14586)|null|
|**2021-07-22**|**Membership Inference Attack and Defense for Wireless Signal Classifiers with Deep Learning**|Yi Shi et.al.|[2107.12173](http://arxiv.org/abs/2107.12173)|null|
|**2021-08-29**|**Domain Adaptation without Model Transferring**|Kunhong Wu et.al.|[2107.10174](http://arxiv.org/abs/2107.10174)|null|
|**2021-06-21**|**Membership Inference on Word Embedding and Beyond**|Saeed Mahloujifar et.al.|[2106.11384](http://arxiv.org/abs/2106.11384)|null|
|**2022-12-06**|**Accuracy-Privacy Trade-off in Deep Ensemble: A Membership Inference Perspective**|Shahbaz Rezaei et.al.|[2105.05381](http://arxiv.org/abs/2105.05381)|null|
|**2021-06-03**|**Membership Inference Attacks on Deep Regression Models for Neuroimaging**|Umang Gupta et.al.|[2105.02866](http://arxiv.org/abs/2105.02866)|null|
|**2021-06-28**|**PPFL: Privacy-preserving Federated Learning with Trusted Execution Environments**|Fan Mo et.al.|[2104.14380](http://arxiv.org/abs/2104.14380)|null|
|**2021-04-16**|**Membership Inference Attack Susceptibility of Clinical Language Models**|Abhyuday Jagannatha et.al.|[2104.08305](http://arxiv.org/abs/2104.08305)|null|
|**2022-03-01**|**Membership Inference Attacks on Knowledge Graphs**|Yu Wang et.al.|[2104.08273](http://arxiv.org/abs/2104.08273)|null|
|**2021-03-16**|**The Influence of Dropout on Membership Inference in Differentially Private Models**|Erick Galinkin et.al.|[2103.09008](http://arxiv.org/abs/2103.09008)|null|
|**2022-02-03**|**Membership Inference Attacks on Machine Learning: A Survey**|Hongsheng Hu et.al.|[2103.07853](http://arxiv.org/abs/2103.07853)|null|
|**2021-03-12**|**On the (In)Feasibility of Attribute Inference Attacks on Machine Learning Models**|Benjamin Zi Hao Zhao et.al.|[2103.07101](http://arxiv.org/abs/2103.07101)|null|
|**2021-08-20**|**Defending Medical Image Diagnostics against Privacy Attacks using Generative Methods**|William Paul et.al.|[2103.03078](http://arxiv.org/abs/2103.03078)|null|
|**2021-12-09**|**On the privacy-utility trade-off in differentially private hierarchical text classification**|Dominik Wunderlich et.al.|[2103.02895](http://arxiv.org/abs/2103.02895)|null|
|**2021-02-19**|**PRICURE: Privacy-Preserving Collaborative Inference in a Multi-Party Setting**|Ismat Jarin et.al.|[2102.09751](http://arxiv.org/abs/2102.09751)|null|
|**2021-08-18**|**Membership Inference Attacks are Easier on Difficult Problems**|Avital Shafran et.al.|[2102.07762](http://arxiv.org/abs/2102.07762)|null|
|**2021-02-10**|**Node-Level Membership Inference Attacks Against Graph Neural Networks**|Xinlei He et.al.|[2102.05429](http://arxiv.org/abs/2102.05429)|null|
|**2021-09-21**|**Quantifying and Mitigating Privacy Risks of Contrastive Learning**|Xinlei He et.al.|[2102.04140](http://arxiv.org/abs/2102.04140)|null|
|**2022-01-18**|**On Utility and Privacy in Synthetic Genomic Data**|Bristena Oprisanu et.al.|[2102.03314](http://arxiv.org/abs/2102.03314)|null|
|**2021-10-06**|**ML-Doctor: Holistic Risk Assessment of Inference Attacks Against Machine Learning Models**|Yugeng Liu et.al.|[2102.02551](http://arxiv.org/abs/2102.02551)|null|
|**2021-01-29**|**ADePT: Auto-encoder based Differentially Private Text Transformation**|Satyapriya Krishna et.al.|[2102.01502](http://arxiv.org/abs/2102.01502)|null|
|**2021-05-21**|**An Analysis Of Protected Health Information Leakage In Deep-Learning Based De-Identification Algorithms**|Salman Seyedi et.al.|[2101.12099](http://arxiv.org/abs/2101.12099)|null|
|**2021-01-26**|**A Data-Driven Modeling Framework of Time-Dependent Switched Dynamical Systems via Extreme Learning Machine**|Weiming Xiang et.al.|[2101.09863](http://arxiv.org/abs/2101.09863)|null|
|**2021-12-18**|**Membership Inference Attack on Graph Neural Networks**|Iyiola E. Olatunji et.al.|[2101.06570](http://arxiv.org/abs/2101.06570)|null|
|**2021-01-07**|**Practical Blind Membership Inference Attack via Differential Comparisons**|Bo Hui et.al.|[2101.01341](http://arxiv.org/abs/2101.01341)|null|
|**2020-12-19**|**FedServing: A Federated Prediction Serving Framework Based on Incentive Mechanism**|Jiasi Weng et.al.|[2012.10566](http://arxiv.org/abs/2012.10566)|null|
|**2021-06-15**|**Extracting Training Data from Large Language Models**|Nicholas Carlini et.al.|[2012.07805](http://arxiv.org/abs/2012.07805)|null|
|**2020-12-08**|**Class Clown: Data Redaction in Machine Unlearning at Enterprise Scale**|Daniel L. Felps et.al.|[2012.04699](http://arxiv.org/abs/2012.04699)|null|
|**2021-11-25**|**Privacy-Preserving Synthetic Smart Meters Data**|Ganesh Del Grosso et.al.|[2012.04475](http://arxiv.org/abs/2012.04475)|null|
|**2021-04-23**|**TransMIA: Membership Inference Attacks Using Transfer Shadow Training**|Seira Hidano et.al.|[2011.14661](http://arxiv.org/abs/2011.14661)|null|
|**2020-11-27**|**Use the Spear as a Shield: A Novel Adversarial Example based Privacy-Preserving Technique against Membership Inference Attacks**|Mingfu Xue et.al.|[2011.13696](http://arxiv.org/abs/2011.13696)|null|
|**2020-11-17**|**Bootstrap Aggregation for Point-based Generalized Membership Inference Attacks**|Daniel L. Felps et.al.|[2011.08738](http://arxiv.org/abs/2011.08738)|null|
|**2021-04-07**|**On the Privacy Risks of Algorithmic Fairness**|Hongyan Chang et.al.|[2011.03731](http://arxiv.org/abs/2011.03731)|null|
|**2020-10-27**|**FaceLeaks: Inference Attacks against Transfer Learning Models via Black-box Queries**|Seng Pei Liew et.al.|[2010.14023](http://arxiv.org/abs/2010.14023)|null|
|**2023-06-14**|**Investigating Membership Inference Attacks under Data Dependencies**|Thomas Humphries et.al.|[2010.12112](http://arxiv.org/abs/2010.12112)|null|
|**2020-10-21**|**Amnesiac Machine Learning**|Laura Graves et.al.|[2010.10981](http://arxiv.org/abs/2010.10981)|null|
|**2020-10-18**|**Unexpected Information Leakage of Differential Privacy Due to Linear Property of Queries**|Wen Huang et.al.|[2010.08958](http://arxiv.org/abs/2010.08958)|null|
|**2021-04-15**|**Quantifying Membership Privacy via Information Leakage**|Sara Saeidian et.al.|[2010.05965](http://arxiv.org/abs/2010.05965)|null|
|**2020-10-08**|**BAAAN: Backdoor Attacks Against Autoencoder and GAN-Based Machine Learning Models**|Ahmed Salem et.al.|[2010.03007](http://arxiv.org/abs/2010.03007)|null|
|**2021-04-26**|**Quantifying Privacy Leakage in Graph Embedding**|Vasisht Duddu et.al.|[2010.00906](http://arxiv.org/abs/2010.00906)|null|
|**2020-09-17**|**On Primes, Log-Loss Scores and (No) Privacy**|Abhinav Aggarwal et.al.|[2009.08559](http://arxiv.org/abs/2009.08559)|null|
|**2020-09-17**|**An Extension of Fano's Inequality for Characterizing Model Susceptibility to Membership Inference Attacks**|Sumit Kumar Jha et.al.|[2009.08097](http://arxiv.org/abs/2009.08097)|null|
|**2020-09-11**|**Quantifying Membership Inference Vulnerability via Generalization Gap and Other Model Metrics**|Jason W. Bentley et.al.|[2009.05669](http://arxiv.org/abs/2009.05669)|null|
|**2020-09-10**|**Privacy Analysis of Deep Learning in the Wild: Membership Inference Attacks against Transfer Learning**|Yang Zou et.al.|[2009.04872](http://arxiv.org/abs/2009.04872)|null|
|**2022-05-27**|**Local and Central Differential Privacy for Robustness and Privacy in Federated Learning**|Mohammad Naseri et.al.|[2009.03561](http://arxiv.org/abs/2009.03561)|null|
|**2020-09-01**|**Sampling Attacks: Amplification of Membership Inference Attacks by Repeated Queries**|Shadi Rahimian et.al.|[2009.00395](http://arxiv.org/abs/2009.00395)|null|
|**2021-07-04**|**Against Membership Inference Attack: Pruning is All You Need**|Yijue Wang et.al.|[2008.13578](http://arxiv.org/abs/2008.13578)|null|
|**2021-09-17**|**Membership Leakage in Label-Only Exposures**|Zheng Li et.al.|[2007.15528](http://arxiv.org/abs/2007.15528)|null|
|**2021-12-05**|**Label-Only Membership Inference Attacks**|Christopher A. Choquette-Choo et.al.|[2007.14321](http://arxiv.org/abs/2007.14321)|null|
|**2021-08-02**|**Anonymizing Machine Learning Models**|Abigail Goldsteen et.al.|[2007.13086](http://arxiv.org/abs/2007.13086)|null|
|**2020-07-24**|**Hide-and-Seek Privacy Challenge**|James Jordon et.al.|[2007.12087](http://arxiv.org/abs/2007.12087)|null|
|**2020-07-18**|**ML Privacy Meter: Aiding Regulatory Compliance by Quantifying the Privacy Risks of Machine Learning**|Sasi Kumar Murakonda et.al.|[2007.09339](http://arxiv.org/abs/2007.09339)|null|
|**2020-07-06**|**Sharing Models or Coresets: A Study based on Membership Inference Attack**|Hanlin Lu et.al.|[2007.02977](http://arxiv.org/abs/2007.02977)|null|
|**2020-06-25**|**Over-the-Air Membership Inference Attacks as Privacy Threats for Deep Learning-based Wireless Signal Classifiers**|Yi Shi et.al.|[2006.14576](http://arxiv.org/abs/2006.14576)|null|
|**2020-06-09**|**On the Effectiveness of Regularization Against Membership Inference Attacks**|Yigitcan Kaya et.al.|[2006.05336](http://arxiv.org/abs/2006.05336)|null|
|**2021-03-22**|**On the Difficulty of Membership Inference Attacks**|Shahbaz Rezaei et.al.|[2005.13702](http://arxiv.org/abs/2005.13702)|null|
|**2020-05-16**|**DAMIA: Leveraging Domain Adaptation as a Defense against Membership Inference Attacks**|Hongwei Huang et.al.|[2005.08016](http://arxiv.org/abs/2005.08016)|null|
|**2020-05-12**|**A Secure Federated Learning Framework for 5G Networks**|Yi Liu et.al.|[2005.05752](http://arxiv.org/abs/2005.05752)|null|
|**2020-08-20**|**Defending Model Inversion and Membership Inference Attacks via Prediction Purification**|Ziqi Yang et.al.|[2005.03915](http://arxiv.org/abs/2005.03915)|null|
|**2021-09-14**|**When Machine Unlearning Jeopardizes Privacy**|Min Chen et.al.|[2005.02205](http://arxiv.org/abs/2005.02205)|null|
|**2020-04-12**|**DarkneTZ: Towards Model Privacy at the Edge using Trusted Execution Environments**|Fan Mo et.al.|[2004.05703](http://arxiv.org/abs/2004.05703)|null|
|**2020-12-09**|**Systematic Evaluation of Privacy Risks of Machine Learning Models**|Liwei Song et.al.|[2003.10595](http://arxiv.org/abs/2003.10595)|null|
|**2021-02-03**|**Membership Inference Attacks and Defenses in Classification Models**|Jiacheng Li et.al.|[2002.12062](http://arxiv.org/abs/2002.12062)|null|
|**2021-08-15**|**An Accuracy-Lossless Perturbation Method for Defending Privacy Attacks in Federated Learning**|Xue Yang et.al.|[2002.09843](http://arxiv.org/abs/2002.09843)|null|
|**2020-07-25**|**Data and Model Dependencies of Membership Inference Attack**|Shakila Mahjabin Tonni et.al.|[2002.06856](http://arxiv.org/abs/2002.06856)|null|
|**2020-04-28**|**Modelling and Quantifying Membership Information Leakage in Machine Learning**|Farhad Farokhi et.al.|[2001.10648](http://arxiv.org/abs/2001.10648)|null|
|**2020-01-24**|**Privacy for All: Demystify Vulnerability Disparity of Differential Privacy against Membership Inference Attack**|Bo Zhang et.al.|[2001.08855](http://arxiv.org/abs/2001.08855)|null|
|**2020-08-21**|**Genome Reconstruction Attacks Against Genomic Data-Sharing Beacons**|Kerem Ayoz et.al.|[2001.08852](http://arxiv.org/abs/2001.08852)|null|
|**2020-01-28**|**Membership Inference Attacks Against Object Detection Models**|Yeachan Park et.al.|[2001.04011](http://arxiv.org/abs/2001.04011)|null|
|**2020-12-13**|**privGAN: Protecting GANs from membership inference attacks at low cost**|Sumit Mukherjee et.al.|[2001.00071](http://arxiv.org/abs/2001.00071)|null|
|**2020-05-26**|**Assessing differentially private deep learning with Membership Inference**|Daniel Bernau et.al.|[1912.11328](http://arxiv.org/abs/1912.11328)|null|
|**2020-09-19**|**Segmentations-Leak: Membership Inference Attacks and Defenses in Semantic Image Segmentation**|Yang He et.al.|[1912.09685](http://arxiv.org/abs/1912.09685)|null|
|**2022-02-28**|**An Empirical Study on the Intrinsic Privacy of SGD**|Stephanie L. Hyland et.al.|[1912.02919](http://arxiv.org/abs/1912.02919)|null|
|**2019-11-21**|**Effects of Differential Privacy and Data Skewness on Membership Inference Vulnerability**|Stacey Truex et.al.|[1911.09777](http://arxiv.org/abs/1911.09777)|null|
|**2019-11-18**|**Privacy Leakage Avoidance with Switching Ensembles**|Rauf Izmailov et.al.|[1911.07921](http://arxiv.org/abs/1911.07921)|null|
|**2019-10-31**|**Reducing audio membership inference attack accuracy to chance: 4 defenses**|Michael Lomnitz et.al.|[1911.01888](http://arxiv.org/abs/1911.01888)|null|
|**2020-07-17**|**Alleviating Privacy Attacks via Causal Learning**|Shruti Tople et.al.|[1909.12732](http://arxiv.org/abs/1909.12732)|null|
|**2019-12-18**|**MemGuard: Defending against Black-Box Membership Inference Attacks via Adversarial Examples**|Jinyuan Jia et.al.|[1909.10594](http://arxiv.org/abs/1909.10594)|null|
|**2019-09-19**|**Synthesis of Realistic ECG using Generative Adversarial Networks**|Anne Marie Delaney et.al.|[1909.09150](http://arxiv.org/abs/1909.09150)|null|
|**2020-11-23**|**GAN-Leaks: A Taxonomy of Membership Inference Attacks against Generative Models**|Dingfan Chen et.al.|[1909.03935](http://arxiv.org/abs/1909.03935)|null|
|**2019-10-12**|**On Inferring Training Data Attributes in Machine Learning Models**|Benjamin Zi Hao Zhao et.al.|[1908.10558](http://arxiv.org/abs/1908.10558)|null|
|**2019-07-13**|**Towards Characterizing and Limiting Information Exposure in DNN Layers**|Fan Mo et.al.|[1907.06034](http://arxiv.org/abs/1907.06034)|null|
|**2021-02-05**|**On the Privacy Risks of Model Explanations**|Reza Shokri et.al.|[1907.00164](http://arxiv.org/abs/1907.00164)|null|
|**2020-12-31**|**Membership Privacy for Machine Learning Models Through Knowledge Transfer**|Virat Shejwalkar et.al.|[1906.06589](http://arxiv.org/abs/1906.06589)|null|
|**2019-06-07**|**Reconstruction and Membership Inference Attacks against Generative Models**|Benjamin Hilprecht et.al.|[1906.03006](http://arxiv.org/abs/1906.03006)|null|
|**2021-09-16**|**Disparate Vulnerability to Membership Inference Attacks**|Bogdan Kulynych et.al.|[1906.00389](http://arxiv.org/abs/1906.00389)|null|
|**2019-08-25**|**Privacy Risks of Securing Machine Learning Models against Adversarial Examples**|Liwei Song et.al.|[1905.10291](http://arxiv.org/abs/1905.10291)|null|
|**2020-03-16**|**Membership Inference Attacks on Sequence-to-Sequence Models: Is My Data In Your Machine Translation System?**|Sorami Hisamoto et.al.|[1904.05506](http://arxiv.org/abs/1904.05506)|null|
|**2020-04-27**|**Measuring Membership Privacy on Aggregate Location Time-Series**|Apostolos Pyrgelis et.al.|[1902.07456](http://arxiv.org/abs/1902.07456)|null|
|**2018-12-06**|**Differentially Private Data Generative Models**|Qingrong Chen et.al.|[1812.02274](http://arxiv.org/abs/1812.02274)|null|
|**2020-06-06**|**Comprehensive Privacy Analysis of Deep Learning: Passive and Active White-box Inference Attacks against Centralized and Federated Learning**|Milad Nasr et.al.|[1812.00910](http://arxiv.org/abs/1812.00910)|null|
|**2018-11-30**|**Generative Models for Simulating Mobility Trajectories**|Vaibhav Kulkarni et.al.|[1811.12801](http://arxiv.org/abs/1811.12801)|null|
|**2019-02-01**|**Towards Demystifying Membership Inference Attacks**|Stacey Truex et.al.|[1807.09173](http://arxiv.org/abs/1807.09173)|null|
|**2018-07-16**|**Machine Learning with Membership Privacy using Adversarial Regularization**|Milad Nasr et.al.|[1807.05852](http://arxiv.org/abs/1807.05852)|null|
|**2018-10-15**|**Algorithms that Remember: Model Inversion Attacks and Data Protection Law**|Michael Veale et.al.|[1807.04644](http://arxiv.org/abs/1807.04644)|null|
|**2018-12-14**|**ML-Leaks: Model and Data Independent Membership Inference Attacks and Defenses on Machine Learning Models**|Ahmed Salem et.al.|[1806.01246](http://arxiv.org/abs/1806.01246)|null|
|**2018-02-13**|**Understanding Membership Inferences on Well-Generalized Learning Models**|Yunhui Long et.al.|[1802.04889](http://arxiv.org/abs/1802.04889)|null|
|**2017-08-24**|**CloudScan - A configuration-free invoice analysis system using recurrent neural networks**|Rasmus Berg Palm et.al.|[1708.07403](http://arxiv.org/abs/1708.07403)|null|
|**2017-11-29**|**Knock Knock, Who's There? Membership Inference on Aggregate Location Data**|Apostolos Pyrgelis et.al.|[1708.06145](http://arxiv.org/abs/1708.06145)|null|
|**2018-08-21**|**LOGAN: Membership Inference Attacks Against Generative Models**|Jamie Hayes et.al.|[1705.07663](http://arxiv.org/abs/1705.07663)|null|
|**2017-03-31**|**Membership Inference Attacks against Machine Learning Models**|Reza Shokri et.al.|[1610.05820](http://arxiv.org/abs/1610.05820)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

## Supply Chain (OWASP LLM03)

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**2025-07-24**|**Understanding the Supply Chain and Risks of Large Language Model Applications**|Yujie Ma et.al.|[2507.18105](http://arxiv.org/abs/2507.18105)|null|
|**2026-04-02**|**Robot Collapse: Supply Chain Backdoor Attacks Against VLM-based Robotic Manipulation**|Xianlong Wang et.al.|[2411.11683](http://arxiv.org/abs/2411.11683)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

## Excessive Agency and Agentic Security (OWASP LLM06)

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**2026-11-17**|**ACaM: Automated Capability Modeling for Agentic AI Security**|Monika Santra et.al.|[2611.23507](http://arxiv.org/abs/2611.23507)|null|
|**2026-11-08**|**Tracing MCP Security Vulnerabilities: Constructing and Analyzing an MCP Security Vulnerability Dataset**|Xu He et.al.|[2611.11104](http://arxiv.org/abs/2611.11104)|null|
|**2026-11-02**|**Where Does MCP Security End? A Three-Tier Mitigation Mapping Framework for the OWASP MCP Top 10**|Christopher Krakauer et.al.|[2611.02611](http://arxiv.org/abs/2611.02611)|null|
|**2026-10-19**|**From TCP/IP to MCP: Security and Governance Lessons from Internet Protocols for Agentic AI**|Ben Bucknall et.al.|[2610.26624](http://arxiv.org/abs/2610.26624)|null|
|**2026-09-21**|**Attack Success Rate Is Not a Number: On Measurement Validity in Agentic AI Security Evaluation**|Chetan Pathade et.al.|[2609.25173](http://arxiv.org/abs/2609.25173)|null|
|**2026-09-20**|**Connecting the Dots in Agentic AI Security: A Cross-Dimensional Threat Taxonomy, Evaluation Maturity, and Open Challenges**|Heewon Baek et.al.|[2609.23894](http://arxiv.org/abs/2609.23894)|null|
|**2026-09-17**|**SoK: Trading Agents or Market Crashers? Dissecting Robustness and Security Failures in Academic Financial LLM Trading Schemes**|Mengxiao Wang et.al.|[2609.19705](http://arxiv.org/abs/2609.19705)|null|
|**2026-09-16**|**Measuring and Exploiting Implicit Trust in LLM Tool-Calling Pipelines**|Murali Ediga et.al.|[2609.18217](http://arxiv.org/abs/2609.18217)|null|
|**2026-08-18**|**When Agents Act on Web3: An Attack-Surface Survey of MCP, Skills, and Tool Calling**|Rabimba Karanjai et.al.|[2608.17275](http://arxiv.org/abs/2608.17275)|null|
|**2026-07-31**|**Exposed by Design: A Dynamic Security Assessment of Internet-Facing MCP Servers at Scale**|Nicolás Padilla et.al.|[2608.00150](http://arxiv.org/abs/2608.00150)|null|
|**2026-07-16**|**FlowGuard: From Signals to Evidence for MCP Security Detection**|Baichao An et.al.|[2607.14754](http://arxiv.org/abs/2607.14754)|null|
|**2026-07-13**|**Rethinking MCP Security: A Large-Scale Study of Runtime MCP Servers and Security Scanner Reliability**|Pei Chen et.al.|[2607.11086](http://arxiv.org/abs/2607.11086)|null|
|**2026-07-07**|**The Balkanization of Execution-Security Research for AI Coding Agents: Isolation, Access Control, and Time-of-Check-to-Time-of-Use Vulnerabilities**|Mohammadreza Rashidi et.al.|[2607.05743](http://arxiv.org/abs/2607.05743)|null|
|**2026-06-20**|**AgentRiskBOM: A Risk-Scoping Security Bill of Materials for Agentic AI Systems**|Srimonti Dutta et.al.|[2606.21877](http://arxiv.org/abs/2606.21877)|null|
|**2026-09-30**|**Analyzing Defensive Misdirection Against Model-Guided Automated Attacks on Agentic AI Systems**|Reza Soosahabi et.al.|[2606.20470](http://arxiv.org/abs/2606.20470)|null|
|**2026-06-12**|**A Security Analysis of Long-Horizon Agentic AI Systems: Threats, Evaluation, and Framework Development**|Ahmed Mohammed Almalki et.al.|[2606.14816](http://arxiv.org/abs/2606.14816)|null|
|**2026-05-17**|**ADR: An Agentic Detection System for Enterprise Agentic AI Security**|Chenning Li et.al.|[2605.17380](http://arxiv.org/abs/2605.17380)|null|
|**2026-05-06**|**Agentic AI and the Industrialization of Cyber Offense: Forecast, Consequences, and Defensive Priorities for Enterprises and the Mittelstand**|Christopher Koch et.al.|[2605.06713](http://arxiv.org/abs/2605.06713)|null|
|**2026-05-06**|**A Systematic Survey of Security Threats and Defenses in LLM-Based AI Agents: A Layered Attack Surface Framework**|Kexin Chu et.al.|[2604.23338](http://arxiv.org/abs/2604.23338)|null|
|**2026-04-15**|**MCPThreatHive: Automated Threat Intelligence for Model Context Protocol Ecosystems**|Yi Ting Shen et.al.|[2604.13849](http://arxiv.org/abs/2604.13849)|null|
|**2026-04-08**|**MCP-DPT: A Defense-Placement Taxonomy and Coverage Analysis for Model Context Protocol Security**|Mehrdad Rostamzadeh et.al.|[2604.07551](http://arxiv.org/abs/2604.07551)|null|
|**2026-04-07**|**LanG -- A Governance-Aware Agentic AI Platform for Unified Security Operations**|Anes Abdennebi et.al.|[2604.05440](http://arxiv.org/abs/2604.05440)|null|
|**2026-05-19**|**From Component Manipulation to System Compromise: Understanding and Detecting Malicious MCP Servers**|Yiheng Huang et.al.|[2604.01905](http://arxiv.org/abs/2604.01905)|null|
|**2026-03-23**|**Model Context Protocol Threat Modeling and Analyzing Vulnerabilities to Prompt Injection with Tool Poisoning**|Charoes Huang et.al.|[2603.22489](http://arxiv.org/abs/2603.22489)|null|
|**2026-03-18**|**Caging the Agents: A Zero Trust Security Architecture for Autonomous AI in Healthcare**|Saikat Maiti et.al.|[2603.17419](http://arxiv.org/abs/2603.17419)|null|
|**2026-03-09**|**Towards Modeling Cybersecurity Behavior of Humans in Organizations**|Klaas Ole Kürtz et.al.|[2603.08484](http://arxiv.org/abs/2603.08484)|null|
|**2026-07-20**|**Trustworthy AI LLM Scalability Risk Index (LSRI): A Cybersecurity Framework Assessing Agentic-AI Security & Software Model Supply Chain Safety Boosting AI-Generated Malware Defense & Explainability Mitigating Emerging Risks of Generative AI**|Kiarash Ahi et.al.|[2602.19021](http://arxiv.org/abs/2602.19021)|null|
|**2026-02-11**|**Authenticated Workflows: A Systems Approach to Protecting Agentic AI**|Mohan Rajagopalan et.al.|[2602.10465](http://arxiv.org/abs/2602.10465)|null|
|**2026-02-02**|**Human Society-Inspired Approaches to Agentic AI Security: The 4C Framework**|Alsharif Abuadbba et.al.|[2602.01942](http://arxiv.org/abs/2602.01942)|null|
|**2026-01-24**|**Breaking the Protocol: Security Analysis of the Model Context Protocol Specification and Prompt Injection Vulnerabilities in Tool-Integrated LLM Agents**|Narek Maloyan et.al.|[2601.17549](http://arxiv.org/abs/2601.17549)|null|
|**2025-12-18**|**Security Risks of Agentic Vehicles: A Systematic Analysis of Cognitive and Cross-Layer Threats**|Ali Eslami et.al.|[2512.17041](http://arxiv.org/abs/2512.17041)|null|
|**2026-04-03**|**Agentic AI Security: Threats, Defenses, Evaluation, and Open Challenges**|Anshuman Chhabra et.al.|[2510.23883](http://arxiv.org/abs/2510.23883)|null|
|**2025-10-27**|**MCPGuard : Automatically Detecting Vulnerabilities in MCP Servers**|Bin Wang et.al.|[2510.23673](http://arxiv.org/abs/2510.23673)|null|
|**2026-04-24**|**AgentBound: Securing Execution Boundaries of AI Agents**|Christoph Bühler et.al.|[2510.21236](http://arxiv.org/abs/2510.21236)|null|
|**2026-03-24**|**MCP Security Bench (MSB): Benchmarking Attacks Against Model Context Protocol in LLM Agents**|Dongsen Zhang et.al.|[2510.15994](http://arxiv.org/abs/2510.15994)|null|
|**2026-02-12**|**MCPSecBench: A Systematic Security Benchmark and Playground for Testing Model Context Protocols**|Yixuan Yang et.al.|[2508.13220](http://arxiv.org/abs/2508.13220)|null|
|**2026-05-25**|**MCPXKIT: The Unified Toolkit for Analyzing Model Context Protocol Security**|Yongjian Guo et.al.|[2508.12538](http://arxiv.org/abs/2508.12538)|null|
|**2025-08-08**|**Quantifying Conversation Drift in MCP via Latent Polytope**|Haoran Shi et.al.|[2508.06418](http://arxiv.org/abs/2508.06418)|null|
|**2025-07-26**|**Trivial Trojans: How Minimal MCP Servers Enable Cross-Tool Exfiltration of Sensitive Data**|Nicola Croce et.al.|[2507.19880](http://arxiv.org/abs/2507.19880)|null|
|**2025-07-05**|**We Urgently Need Privilege Management in MCP: A Measurement of API Usage in MCP Ecosystems**|Zhihao Li et.al.|[2507.06250](http://arxiv.org/abs/2507.06250)|null|
|**2025-09-14**|**Beyond the Protocol: Unveiling Attack Vectors in the Model Context Protocol (MCP) Ecosystem**|Hao Song et.al.|[2506.02040](http://arxiv.org/abs/2506.02040)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

## System Prompt Leakage (OWASP LLM07)

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**2026-11-15**|**Risk-certified prompt optimization for LLM-as-a-judge guardrails**|Hussein Jawad et.al.|[2611.20156](http://arxiv.org/abs/2611.20156)|null|
|**2026-10-26**|**Detecting and Mitigating Query-Based System Prompt Leakage Attacks**|Tushar Nayan et.al.|[2610.36295](http://arxiv.org/abs/2610.36295)|null|
|**2026-10-20**|**Black-Box Red-Teaming of Multi-Agent Systems via Reinforcement Learning**|Yuqi Jia et.al.|[2610.28966](http://arxiv.org/abs/2610.28966)|null|
|**2026-06-01**|**Which Defense Closes Which Threat? Attributing OWASP-LLM-Top-10 Coverage and Its Brittleness Under Paraphrasing**|Alexandre Cristovão Maiorano et.al.|[2606.02822](http://arxiv.org/abs/2606.02822)|null|
|**2026-05-02**|**Trace: Unmasking AI Attack Agents Through Terminal Behavior Fingerprinting**|Murali Ediga et.al.|[2605.01186](http://arxiv.org/abs/2605.01186)|null|
|**2026-04-07**|**Swiss-Bench 003: Evaluating LLM Reliability and Adversarial Security for Swiss Regulatory Contexts**|Fatih Uenal et.al.|[2604.05872](http://arxiv.org/abs/2604.05872)|null|
|**2026-03-11**|**IH-Challenge: A Training Dataset to Improve Instruction Hierarchy on Frontier LLMs**|Chuan Guo et.al.|[2603.10521](http://arxiv.org/abs/2603.10521)|null|
|**2026-06-26**|**Just Ask: Curious Code Agents Reveal System Prompts in Frontier LLMs**|Xiang Zheng et.al.|[2601.21233](http://arxiv.org/abs/2601.21233)|null|
|**2025-10-19**|**Bits Leaked per Query: Information-Theoretic Bounds on Adversarial Attacks against LLMs**|Masahiro Kaneko et.al.|[2510.17000](http://arxiv.org/abs/2510.17000)|null|
|**2026-05-13**|**The Pitfalls of KV Cache Compression**|Alex Chen et.al.|[2510.00231](http://arxiv.org/abs/2510.00231)|null|
|**2025-09-26**|**You Can't Steal Nothing: Mitigating Prompt Leakages in LLMs via System Vectors**|Bochuan Cao et.al.|[2509.21884](http://arxiv.org/abs/2509.21884)|null|
|**2025-05-27**|**System Prompt Extraction Attacks and Defenses in Large Language Models**|Badhan Chandra Das et.al.|[2505.23817](http://arxiv.org/abs/2505.23817)|null|
|**2025-05-13**|**A Large-Scale Empirical Analysis of Custom GPTs' Vulnerabilities in the OpenAI Ecosystem**|Sunday Oyinlola Ogundoyin et.al.|[2505.08148](http://arxiv.org/abs/2505.08148)|null|
|**2025-08-08**|**LeakAgent: RL-based Red-teaming Agent for LLM Privacy Leakage**|Yuzhou Nie et.al.|[2412.05734](http://arxiv.org/abs/2412.05734)|null|
|**2024-01-20**|**Jailbreaking GPT-4V via Self-Adversarial Attacks with System Prompts**|Yuanwei Wu et.al.|[2311.09127](http://arxiv.org/abs/2311.09127)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

## Vector and Embedding Weaknesses / RAG Security (OWASP LLM08)

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**2026-11-15**|**Security of Deep Research Agents: Attack Surface, Defenses, Benchmarks, and Agenda Seeding against Research Planning**|Yang Luo et.al.|[2611.20045](http://arxiv.org/abs/2611.20045)|null|
|**2026-11-02**|**IAMRAGBENCH: Benchmarking Authorization Expansions in LLM-Generated AWS IAM Policies under RAG Poisoning**|Hasan Kaplan et.al.|[2611.03431](http://arxiv.org/abs/2611.03431)|null|
|**2026-10-29**|**Prevented is Not Protected: What Attack Success Rate Hides about RAG**|Chahana Dahal et.al.|[2610.40742](http://arxiv.org/abs/2610.40742)|null|
|**2026-10-24**|**Ranking Is Not Deciding: Benchmark Shortcuts and Operating-Point Collapse in Query-Time RAG Poisoning Defenses**|Pushkal Kumar et.al.|[2610.33849](http://arxiv.org/abs/2610.33849)|null|
|**2026-09-30**|**WARP: A Unified Benchmark for Invisible Image Watermarking -- Robustness and Protection Against Attacks**|Khaled Abud et.al.|[2609.40031](http://arxiv.org/abs/2609.40031)|null|
|**2026-09-21**|**DUMA-Bench: A Dual-Control Multi-Agent Benchmark for Evaluating LLM Agent Security**|Ivan Aleksandrov et.al.|[2609.24662](http://arxiv.org/abs/2609.24662)|null|
|**2026-09-05**|**The Corroboration Illusion: When More News Makes LLM Forecasts Less True**|Yuan Lu et.al.|[2609.22246](http://arxiv.org/abs/2609.22246)|null|
|**2026-09-11**|**Where to Defend? Layer-Wise Adversarial Training for Robust Transformer-Based Semantic Communications**|Maria Slim et.al.|[2609.13128](http://arxiv.org/abs/2609.13128)|null|
|**2026-08-07**|**When Context Bites: Detecting RAG Poisoning via Document-Level Attention Collapse**|Yingtao Ren et.al.|[2608.06947](http://arxiv.org/abs/2608.06947)|null|
|**2026-08-02**|**DenialRAG: Single-Document RAG Poisoning via Embedded Parametric Denial**|Abay Zhurekbay et.al.|[2608.02678](http://arxiv.org/abs/2608.02678)|null|
|**2026-07-31**|**Learning from Adversity: Semantic-Aware Mask Refinement through Adversarial Perturbation**|Beomyoung Kim et.al.|[2607.29059](http://arxiv.org/abs/2607.29059)|null|
|**2026-07-29**|**Linguistic Firewall: Geometry as Defense in Multi-Agent Systems Routing**|Dvir Alsheich et.al.|[2606.30555](http://arxiv.org/abs/2606.30555)|null|
|**2026-06-29**|**Defending Against Harmful Supervision Hidden in Benign Samples**|Bang An et.al.|[2606.30263](http://arxiv.org/abs/2606.30263)|null|
|**2026-11-19**|**Why Trust Your Agent? Empirical Security Gains from TRiSM-Guided Agentic Workflows in Healthcare**|Liam Kearns et.al.|[2606.28666](http://arxiv.org/abs/2606.28666)|null|
|**2026-06-23**|**Poisoned Playbooks: Demystifying Knowledge Poisoning Effects on AI Security Agents**|Juho Park et.al.|[2606.24402](http://arxiv.org/abs/2606.24402)|null|
|**2026-06-09**|**Influence Factors on RAG Poisoning**|Pedro Pereira et.al.|[2606.12469](http://arxiv.org/abs/2606.12469)|null|
|**2026-06-02**|**From Control Boundary to Insurance Claim: Reconstructing AI-Mediated Losses Through the CER Framework**|Alex Leung et.al.|[2606.03777](http://arxiv.org/abs/2606.03777)|null|
|**2026-05-26**|**Cordon-MAS: Defending RAG against Knowledge Poisoning via Information-Flow Control**|Zhe Yu et.al.|[2605.26754](http://arxiv.org/abs/2605.26754)|null|
|**2026-05-19**|**Inferring Sensitive Attributes from Knowledge Graph Embeddings: Attack and Defense Strategies**|Yasmine Hayder et.al.|[2605.19644](http://arxiv.org/abs/2605.19644)|null|
|**2026-03-10**|**Governance Architecture for Autonomous Agent Systems: Threats, Framework, and Engineering Practice**|Yuxu Ge et.al.|[2603.07191](http://arxiv.org/abs/2603.07191)|null|
|**2025-12-18**|**MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval**|Saksham Sahai Srivastava et.al.|[2512.16962](http://arxiv.org/abs/2512.16962)|null|
|**2026-06-19**|**When Compression Becomes an Attack Surface: Black-Box Attacks on Prompt-Compressed LLM Agents**|Zesen Liu et.al.|[2510.22963](http://arxiv.org/abs/2510.22963)|null|
|**2026-01-11**|**NeuroGenPoisoning: Neuron-Guided Attacks on Retrieval-Augmented Generation of LLM via Genetic Optimization of External Knowledge**|Hanyu Zhu et.al.|[2510.21144](http://arxiv.org/abs/2510.21144)|null|
|**2026-04-25**|**MEASER: Malware embedding attacks on open-source LLMs**|Ming Tan et.al.|[2510.10486](http://arxiv.org/abs/2510.10486)|null|
|**2026-01-11**|**RIPRAG: Hack a Black-box Retrieval-Augmented Generation Question-Answering System with Reinforcement Learning**|Meng Xi et.al.|[2510.10008](http://arxiv.org/abs/2510.10008)|null|
|**2026-06-25**|**Eyes-on-Me: Scalable RAG Poisoning through Transferable Attention-Steering Attractors**|Yen-Shan Chen et.al.|[2510.00586](http://arxiv.org/abs/2510.00586)|null|
|**2025-08-28**|**Fact or Facsimile? Evaluating the Factual Robustness of Modern Retrievers**|Haoyu Wu et.al.|[2508.20408](http://arxiv.org/abs/2508.20408)|null|
|**2025-09-08**|**Attacking LLMs and AI Agents: Advertisement Embedding Attacks Against Large Language Models**|Qiming Guo et.al.|[2508.17674](http://arxiv.org/abs/2508.17674)|null|
|**2025-11-26**|**Uncovering and Mitigating Destructive Multi-Embedding Attacks in Deepfake Proactive Forensics**|Lixin Jia et.al.|[2508.17247](http://arxiv.org/abs/2508.17247)|null|
|**2025-06-13**|**Bias Amplification in RAG: Poisoning Knowledge Retrieval to Steer LLMs**|Linlin Wang et.al.|[2506.11415](http://arxiv.org/abs/2506.11415)|null|
|**2025-09-04**|**LADSG: Label-Anonymized Distillation and Similar Gradient Substitution for Label Privacy in Vertical Federated Learning**|Zeyu Yan et.al.|[2506.06742](http://arxiv.org/abs/2506.06742)|null|
|**2025-05-28**|**Spa-VLM: Stealthy Poisoning Attacks on RAG-based VLM**|Lei Yu et.al.|[2505.23828](http://arxiv.org/abs/2505.23828)|null|
|**2025-02-02**|**Towards Robust Multimodal Large Language Models Against Jailbreak Attacks**|Ziyi Yin et.al.|[2502.00653](http://arxiv.org/abs/2502.00653)|null|
|**2025-10-14**|**GraphRAG under Fire**|Jiacheng Liang et.al.|[2501.14050](http://arxiv.org/abs/2501.14050)|null|
|**2025-08-29**|**RevPRAG: Revealing Poisoning Attacks in Retrieval-Augmented Generation through LLM Activation Analysis**|Xue Tan et.al.|[2411.18948](http://arxiv.org/abs/2411.18948)|null|
|**2024-10-21**|**Subword Embedding from Bytes Gains Privacy without Sacrificing Accuracy and Complexity**|Mengjiao Zhang et.al.|[2410.16410](http://arxiv.org/abs/2410.16410)|null|
|**2025-03-06**|**Adversarial Decoding: Generating Readable Documents for Adversarial Objectives**|Collin Zhang et.al.|[2410.02163](http://arxiv.org/abs/2410.02163)|null|
|**2024-07-16**|**Continuous Embedding Attacks via Clipped Inputs in Jailbreaking Large Language Models**|Zihao Xu et.al.|[2407.13796](http://arxiv.org/abs/2407.13796)|null|
|**2024-11-01**|**Efficient Adversarial Training in LLMs with Continuous Attacks**|Sophie Xhonneux et.al.|[2405.15589](http://arxiv.org/abs/2405.15589)|null|
|**2024-01-24**|**Embedding Attack Project (Work Report)**|Jiameng Pu et.al.|[2401.13854](http://arxiv.org/abs/2401.13854)|null|
|**2020-10-26**|**Robust and Verifiable Information Embedding Attacks to Deep Neural Networks via Error-Correcting Codes**|Jinyuan Jia et.al.|[2010.13751](http://arxiv.org/abs/2010.13751)|null|
|**2020-10-20**|**Adversarial Item Promotion: Vulnerabilities at the Core of Top-N Recommenders that Use Images to Address Cold Start**|Zhuoran Liu et.al.|[2006.01888](http://arxiv.org/abs/2006.01888)|null|
|**2019-11-07**|**Unsupervised Euclidean Distance Attack on Network Embedding**|Shanqing Yu et.al.|[1905.11015](http://arxiv.org/abs/1905.11015)|null|
|**2019-08-06**|**Do Not Return Similarity: Face Recovery with Distance**|Mingtian Tan et.al.|[1901.09769](http://arxiv.org/abs/1901.09769)|null|
|**2018-03-26**|**Rogue Signs: Deceiving Traffic Sign Recognition with Malicious Ads and Logos**|Chawin Sitawarin et.al.|[1801.02780](http://arxiv.org/abs/1801.02780)|null|
|**2017-04-11**|**A Robust Blind Watermarking Using Convolutional Neural Network**|Seung-Min Mun et.al.|[1704.03248](http://arxiv.org/abs/1704.03248)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

## Unbounded Consumption (OWASP LLM10)

|Publish Date|Title|Authors|PDF|Code|
|---|---|---|---|---|
|**2025-05-26**|**Crabs: Consuming Resource via Auto-generation for LLM-DoS Attack under Black-box Settings**|Yuanhe Zhang et.al.|[2412.13879](http://arxiv.org/abs/2412.13879)|null|

<p align=right>(<a href=#updated-on-20261123>back to top</a>)</p>

[contributors-shield]: https://img.shields.io/github/contributors/Vincentqyw/cv-arxiv-daily.svg?style=for-the-badge
[contributors-url]: https://github.com/Vincentqyw/cv-arxiv-daily/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/Vincentqyw/cv-arxiv-daily.svg?style=for-the-badge
[forks-url]: https://github.com/Vincentqyw/cv-arxiv-daily/network/members
[stars-shield]: https://img.shields.io/github/stars/Vincentqyw/cv-arxiv-daily.svg?style=for-the-badge
[stars-url]: https://github.com/Vincentqyw/cv-arxiv-daily/stargazers
[issues-shield]: https://img.shields.io/github/issues/Vincentqyw/cv-arxiv-daily.svg?style=for-the-badge
[issues-url]: https://github.com/Vincentqyw/cv-arxiv-daily/issues


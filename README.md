# Cyprien Oudart

Third-year computer engineering student at [EPITA](https://www.epita.fr/) (Paris, master's-level program, class of 2029). I work on **evaluating LLMs and the agents built on them**, and I have started working on **world models**.

Exchange semester at San Francisco State University (4.0/4.0 GPA) and a summer at UC Berkeley (CS 61A).

**Looking for:** a research internship as a visiting student, September 2027 to January 2028.

[Website](https://cyprienoudart.com) · [CV](https://cyprienoudart.com/Resume.pdf) · [cypoudart@gmail.com](mailto:cypoudart@gmail.com) · [LinkedIn](https://www.linkedin.com/in/cyprienoudart) · [Hugging Face](https://huggingface.co/cyprien124)

## Research

**Have We Asked Enough? Tracking Weighted Taxonomy Coverage in LLM Interviews**
Cyprien Oudart (first author), Amar Idinarene · under review at ACL Rolling Review (October 2026 cycle, targeting NAACL 2027)

An LLM that interviews you before acting has to decide when it knows enough. I reduce its three decisions (what to ask next, when to stop, what to report as still open) to one number: the weighted coverage of a taxonomy of what matters in the domain. **ALI**, the interviewer built on it, reaches 79% coverage against 57% for Claude Opus 4.8 on 150 prompts in three domains (+22.0 points, 95% CI [18.9, 25.0]). Ablating one variable at a time puts the gain in a single place: handing the model the weighted taxonomy adds 28.5 points on its own. An LLM judge scores every run; I validated it against 516 human labels (Cohen's κ = 0.75).

We wrote the paper without a lab. Code, benchmark and preprint go public after the review.

**Representation analysis of JEPA world models** · collaborative project, in progress

Does an action-conditioned JEPA learn a faithful map of its environment, and what does it throw away? I train small models on a simulated maze and read their latent space with PCA, UMAP, persistent homology and linear probes.

## Projects

| | |
|---|---|
| [**RadAssist**](https://github.com/JamesBrownVC/RadAssist) · [model](https://huggingface.co/cyprien124/radassist) | GRPO + LoRA fine-tune of Mistral 7B on a single 16 GB T4, rewarded by a five-criterion LLM judge. Turns free-text radiology reports into structured tumor-response data (RECIST 1.1) inside a LangGraph pipeline. The paper's clinical deployment. |
| [**Telos**](https://github.com/cyprienoudart/telos) | Agent that scopes a software project from one instruction, then builds it. Hackathon project (HackEurope 2026), later the paper's software-scoping deployment. |
| [**ChainPilot**](https://www.chainpilot.pro/) | Authorization layer for AI agents: users set their limits in plain language, and every action went through `POST /validate`, which let it run, held it for a human, or blocked it. |
| [**FlowInn**](https://flowinn-site.vercel.app/) | One app for an independent hotel's direct bookings and the whole guest stay, in the guest's language. I built the web app (Next.js, Supabase, Stripe) and the native SwiftUI iOS app. |
| [**OCR Word-Search Solver**](https://github.com/cyprienoudart/OCR-Word-Search-Solver) | EPITA team project in C, no ML library. I wrote the grid solver, the 784-128-62 character-recognition network, and a backpropagation trainer checked on XOR. |
| [**MathCam**](https://github.com/cyprienoudart/MathCam) | iOS math solver (SwiftUI + FastAPI) built on SymPy; a working branch compares it with a local Qwen2-Math 7B on a 32-problem benchmark. |
| [**InVisionSF**](https://github.com/Queng123/InVisionSF) | Apple Vision Pro app (SwiftUI, MapKit) that maps San Francisco events, with a 3D preview of each place. Team project at San Francisco State University. |

## Community

I founded and lead [**Google Developer Group EPITA**](https://github.com/GDG-EPITA), the student developer community of my school: workshops, talks and hackathons with partners such as Google, Mistral AI and Cerebras.

## Elsewhere

- **ChainPilot** (Nov 2025 to Apr 2026, stopped): co-founder and CTO. I built the policy engine that authorized payments made by AI agents, and the adversarial suite that checked it against its specification.

## GitHub stats

<p>
  <img src="https://github-readme-stats-cyprien.vercel.app/api?username=cyprienoudart&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true" alt="GitHub stats" height="165" />
  <img src="https://github-readme-stats-cyprien.vercel.app/api/top-langs?username=cyprienoudart&layout=compact&count_private=true&langs_count=8&hide=plpgsql,html&theme=tokyonight&hide_border=true" alt="Most used languages" height="165" />
</p>

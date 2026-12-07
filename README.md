## Yi Yu

NYU Stern, B.S. Business and Political Economy, class of 2029.

I work on **open problems in quantum information and mathematics**, and I build **AI products** that people can use today.
AI tools (Claude Code, Codex, Kimi and others) do much of the engineering and help with the research; each repository says how.

在纽约大学 Stern 读商业与政治经济。研究量子信息和数学里的开放问题，也做能直接用的 AI 产品。

[Portfolio](https://yingzhilu.cn/portfolio/) · [Papers on Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Yu%2C%20Yi%22%20AND%20metadata.creators.affiliations.name%3A%22New%20York%20University%22&f=access_status%3Aopen&sort=newest) · [ORCID](https://orcid.org/0009-0001-9192-1416)

<br>

### Research

Papers on [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Yu%2C%20Yi%22%20AND%20metadata.creators.affiliations.name%3A%22New%20York%20University%22&f=access_status%3Aopen&sort=newest), each with the code, certificates and checks needed to verify it. Every README says what is proved and what is not.

**Quantum information**

- [Open research notes 2026](https://github.com/yy5652-hash/open-research-notes-2026): 27 notes on entanglement, quantum channels, linear optics and magic, each with a DOI
- [Photon-distillation heralding conjectures](https://github.com/yy5652-hash/photon-distillation-heralding-conjectures): proof of Conjectures III.14 and III.15 of Saied, Marshall, Anand and Rieffel
- [Fourier photon distillation](https://github.com/yy5652-hash/fourier-photon-distillation): logarithmic crossover and optimal block size
- [Biphoton heralding law](https://github.com/yy5652-hash/biphoton-heralding-law): exact heralding law for flat two-photon states from single photons
- [Emitter CNOTs for seven-photon graph states](https://github.com/yy5652-hash/emitter-cnot-seven-photon-graph-states): four emitter–emitter CNOTs for two seven-photon graph states
- [Spin precession monotonicity](https://github.com/yy5652-hash/spin-precession-monotonicity): strict monotonicity of spin precession scores (Zaw–Scarani conjecture)
- [Stabilizer alignment on two qubits](https://github.com/yy5652-hash/stabilizer-alignment-two-qubits): two-qubit stabilizer alignment and additivity of boundary Rényi magic
- [Husimi majorisation for SU(3) and SO(n)](https://github.com/yy5652-hash/husimi-majorisation-su3-son): Lieb–Solovej majorisation for the SU(3) adjoint and SO(n) vector representations
- [RGB4 triangle-local interval](https://github.com/yy5652-hash/rgb4-triangle-local-interval): an exactly verified triangle-local model inside the conjectured nonlocal range
- [Replica transfer spectrum](https://github.com/yy5652-hash/replica-transfer-spectrum): proof of Conjecture 1 of Haag, Baccari and Styliaris (PRX Quantum 2023) for all replica numbers, and the third eigenvalue of the replica transfer matrix of random MPS ([Zenodo](https://doi.org/10.5281/zenodo.24891942))
- [MPS projectors at every support size](https://github.com/yy5652-hash/mps-projectors-all-k) and [weak filters for PEPS](https://github.com/yy5652-hash/peps-weak-filter-gaussian-approximation): local approximation of injective tensor-network projectors

**Number theory**

- [Chen's 1+2](https://github.com/yy5652-hash/chen-1plus2-grh): a proof for every even N ≥ 4 using the announced Lean proof of GRH, and a proof for log N ≥ 200 under GRH
- [chen200-lean](https://github.com/yy5652-hash/chen200-lean): Lean 4 proof that every even N with log N ≥ 200 is a prime plus a prime or a product of two distinct primes (uses the published Lean proof of GRH; rebuilt from source on 5 December 2026 with only the three standard axioms)
- [Chen primes under GRH](https://github.com/yy5652-hash/chen-primes-grh) and [in short intervals](https://github.com/yy5652-hash/chen-primes-shifts-grh): a Bertrand postulate for Chen primes; Chen primes in (n − n^0.985, n] for every n ≥ 2 ([Zenodo](https://doi.org/10.5281/zenodo.24901010)) and in (n, 1.01n] for every n ≥ 5584, uniform in the even shift ([Zenodo](https://doi.org/10.5281/zenodo.24898837))
- **[Yau's first eigenvalue, Carlotto–Schulz family](https://github.com/yy5652-hash/yau-lambda1-carlotto-schulz)**: computer-assisted proof of λ₁ = 2q − 1 for all q ≥ 2, conditional on Perdomo's criterion and profile identification ([Zenodo](https://doi.org/10.5281/zenodo.24910822))
- **[Lean finite checks](https://github.com/yy5652-hash/lean-finite-checks)**: Lean 4 kernel checks of the finite, computer-verified parts of six public results (Chen primes, circulant weighing matrices, the 8n/5 gap), with every external input stated as an explicit hypothesis
- **[Chen primes in short intervals](https://github.com/yy5652-hash/chen-primes-short-intervals)**: for large x, (x, x + x^0.969] contains Chen primes, improving Wu's exponent 0.971 ([Zenodo](https://doi.org/10.5281/zenodo.24910539))
- **[Explicit Chen theorem](https://github.com/yy5652-hash/chen-theorem-explicit)**: without GRH, every even N with log N ≥ 1.351·10⁹ is a prime plus a product of at most two primes — the first single-exponential threshold ([Zenodo](https://doi.org/10.5281/zenodo.24910549))
- **[Chen primes without GRH](https://github.com/yy5652-hash/chen-primes-unconditional)**: unconditionally, every (n, 2n] and every (n, 1.01n] with n ≥ exp(1.36·10⁹) contains a Chen prime ([Zenodo](https://doi.org/10.5281/zenodo.24907365))
- [Small quadratic residues under GRH](https://github.com/yy5652-hash/small-quadratic-residues-grh): small prime quadratic residues and non-residues, with programs and certificates

**Geometry**

- **[Chern's conjecture in dimension four](https://github.com/yy5652-hash/chern-conjecture-dimension-four)**: every closed minimal hypersurface of S⁵ with constant S is isoparametric; a proof that can be checked by hand, exact certificates as final confirmation, and the case S > 4 confirmed in Lean 4 ([Zenodo](https://doi.org/10.5281/zenodo.24865343))
- [Minimal hypersurfaces of the five-sphere](https://github.com/yy5652-hash/minimal-hypersurfaces-s5) with constant scalar curvature, and a [uniform gap](https://github.com/yy5652-hash/uniform-gap-minimal-hypersurfaces) for complete minimal hypersurfaces of spheres (S > 8n/5, improved to S > 200n/123 and S > 500n/307); with certificates and checkers

<br>

### Open problem platforms

- **[Tachyon Atlas 快子图谱](https://yy5652-hash.github.io/tachyon-atlas/)** ([code](https://github.com/yy5652-hash/tachyon-atlas)): open problems in physics, each with a stated check. A result counts when the check passes (Lean, certified computation, or named review), not when someone claims it.
- **[Math Conjecture Factory](https://yy5652-hash.github.io/math-conjecture-factory/)** ([code](https://github.com/yy5652-hash/math-conjecture-factory)): AI-assisted attempts at open math problems, reported as they are, including what failed.

<br>

### Products

| [映知录](https://yingzhilu.cn): one link in, one video understood | [Pramana](https://pramana.yingzhilu.cn): every sentence cites its source |
|---|---|
| <a href="https://yingzhilu.cn/s/cFQ9Ak69fOD1WyqDgdtKbxkPv-_fT7eC"><img src="assets/yingzhilu-note.jpg" alt="A 映知录 note with chapters and timestamps"></a> | <a href="https://pramana.yingzhilu.cn"><img src="assets/pramana-chat.jpg" alt="Pramana answering with page citations"></a> |

- **[Takeable](https://takeable.yingzhilu.cn/?lang=en)** ([code](https://github.com/yy5652-hash/takeable) · [film](https://youtu.be/2Od-VNBFFWQ)): your AI course advisor for NYU. It reviews your degree requirements, syllabi and professor ratings, then builds a weekly timetable in one click; free for everyone
- **[映知录 Yingzhilu](https://yingzhilu.cn)** ([about](https://github.com/yy5652-hash/yingzhilu)): paste a Bilibili or YouTube link, get chapters, a timestamped summary and answers from the video itself; web, WeChat mini-program, iOS and Android
- **[Pramana](https://pramana.yingzhilu.cn)** ([code](https://github.com/yy5652-hash/pramana) · [film](https://youtu.be/63be_42pV3k)): understand your course materials: every sentence cites its source down to the page, with explainer videos, practice and mock exams; for AP, IB and A-Level candidates and university students
- **[Penumbra](https://yy5652-hash.github.io/penumbra/)** ([code](https://github.com/yy5652-hash/penumbra)): calibrated day-ahead solar forecasts, scored in public next to Belgium's grid operator
- **[Syllabus → Term](https://pramana.yingzhilu.cn/term/)** ([code](https://github.com/yy5652-hash/syllabus-term)): reads a syllabus on your device and asks the cloud only when a check fails

**Private by design.** These run in your browser; nothing is uploaded.

- [FixOdds](https://yy5652-hash.github.io/fixodds/): the odds a repair will work, from 400,000+ recorded repair attempts
- [Bibproof](https://yy5652-hash.github.io/bibproof/): catches invented references and DOI mix-ups, and shows the evidence (it looks references up in public indexes)
- [Unflatten](https://yy5652-hash.github.io/unflatten/): turns printed worksheet scans into pages a screen reader can read and a keyboard can fill in
- [Second Look](https://yy5652-hash.github.io/second-look/): a second opinion on a suspicious message, offline
- [Cleanstream](https://yy5652-hash.github.io/cleanstream/): which bin, by your city's rules, with the official source

<br>

### Competitions and hackathons

- [Floorwalker](https://github.com/yy5652-hash/floorwalker): checks every refund an AI agent makes on PayPal against PayPal's records and your rules · *PayPal AI Hackathon*
- [Receipts](https://github.com/yy5652-hash/receipts): does the cited source really say that? · *Nebius × NVIDIA Global AI Hackathon*
- [Kilowhy](https://github.com/yy5652-hash/kilowhy): why your electricity bill changed, with a query behind every figure · *Open Agent Hackathon 2026*
- [ShelfCast](https://github.com/yy5652-hash/shelfcast): demand forecasts turned into orders, on AMD MI300X · *AMD Developer Hackathon*
- [Citation RAG on ROCm](https://github.com/yy5652-hash/citation-rag-rocm): offline question answering with exact citations · *AMD AI League*
- [ChipQC Guardian](https://github.com/yy5652-hash/chipqc-guardian-ai4s): a quality gate for organ-on-a-chip microscopy, AUROC 0.880 on unseen days · *AI4S Open Innovation*
- [Saat](https://github.com/yy5652-hash/saat): hourly clean-energy certificates on a testnet · *IEEE ClimateChain Hackathon 2026*
- [Relay Home](https://github.com/yy5652-hash/relay-home): a household agent that asks before it acts, with a self-hosted MCP server
- [House Programme](https://github.com/yy5652-hash/house-programme): a month of venue events from Qloo's taste graph · *Qloo Agentic Hackathon*
- [Nightwatch Foundry](https://github.com/yy5652-hash/nightwatch-foundry): four coding agents, four stages passed an independent verifier · *Dark Factory Hackathon*
- [GreenLane](https://gitlab.com/gitlab-ai-hackathon/transcend-october-2026/43061395/showcase): an AI release lane that runs only the CI jobs a change needs and repairs failed pipelines · *GitLab AI Hackathon*
- [Foldlings](https://yy5652-hash.github.io/foldlings/): hand-tracked origami puzzles in mixed reality, for Meta Quest
- [Dutch Book Bench](https://www.kaggle.com/benchmarks/yy5652/dutch-book-bench) ([write-up](https://dev.to/yy5652hash/i-tried-to-dutch-book-13-llm-forecasters-asked-one-question-at-a-time-every-one-of-them-paid-out-1flm)): can a bookie make a sure profit against an LLM forecaster?

Also: Kaggle competitions, ARC Prize, and red-teaming at Hack Apertus 2026.

<br>

### Open-source contributions

- [modelcontextprotocol/typescript-sdk#2999](https://github.com/modelcontextprotocol/typescript-sdk/pull/2999): documentation for the decline branch of `input_required`

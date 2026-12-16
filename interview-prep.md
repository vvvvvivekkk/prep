# Interview prep — Aleti Vivek Reddy

Updated: 16 Dec 2026 · For: TEEP lab interviews, Taiwan company internships (TSMC, ITRI, NVIDIA, MediaTek, startups), Master's interviews.

Read this together with [applications.md](applications.md) (who you applied to, which resume they saw) and the project briefs in [projects/](projects/).

---

## 1. Project status check (checked against GitHub, 16 Dec 2026)

Your code is up to date, but two things on your resume are behind it: **DRONE-MAP now has real results you are not using**, and **agri-sync is described as further along than it is**.

| Project | Last code change | What you can honestly claim now | Fix before interviews |
|---|---|---|---|
| [DRONE-MAP (SkyMap)](projects/drone-map.md) | 15 Dec 2026 | On 548 real VisDrone photos: mAP50 **0.33** with your method vs **0.22** synthetic-only; vehicles 0.77, people 0.52. Simulated deliveries succeed and re-plan around birds. | Add the numbers to the resume. Link the drone project to DRONE-MAP, not agri-sync. |
| [agri-sync](projects/agri-sync.md) | 13 Dec 2026 | Early scaffold: scene generator + training scripts. No renders, model or results yet. | Say "in progress", never "training". |
| [UAV (Tello)](projects/uav-tello-face-recognition.md) | 14 Dec 2026 | Live recognition on a flying DJI Tello; 99.4% accuracy on held-out face crops. | Add one line to the resume — it proves hands-on drone work. |
| [Legal AI](projects/legal-ai-prog.md) | 2 Dec 2026 | SAC chunking F1 0.417 vs 0.333; full verification chain blocked all 28 planted false claims; 0 wrong answers shown as verified in a 15-question test. | None. Lead with it for LLM roles. |
| [LLM Wiki V3](projects/llm-wiki-v3.md) (resume: "Knowledge Generation Engine") | 6 Jun 2026 | Phases 0–3 built; 20 GitHub stars (your most-starred repo). | Rename on resume to "LLM Wiki V3" and link the public repo. |
| [selfloom](projects/selfloom.md) | 4 Oct 2026 | v0.1 working: Rust MCP server + CLI, markdown + git + SQLite search. | Fine. Don't claim users. |
| [Weed detection](projects/weed-detection-for-crops.md) | 14 Oct 2026 | Pipeline built; no trained weights or numbers. | Keep off the resume until it has a result curve. |
| [Trajectory Eval CI Gate](projects/trajectory-eval-ci-gate.md) | 19 Nov 2026 | 182 passing tests; blocks a PR that makes an agent 15% worse. | Good extra for agent/LLM roles. |

**What mAP50 means (you will be asked):** mAP = "mean average precision", the standard score for object detectors, from 0 to 1. "50" means a predicted box counts as correct if it overlaps the true box by at least 50%. Higher is better.

**Promises already in your emails:** Semester 6 grade memo "will follow"; high-school grades for Chang Gung (Prof. Sahoo). Keep both ready as PDFs.

---

## 2. Your introduction

Memorise the beats, not the words. Say each version out loud 5 times with a timer.

### 30 seconds
"Hi, I'm Vivek. I'm a final-year B.Tech student in Artificial Intelligence at Anurag University in Hyderabad, and I'm currently on a semester exchange at National Chung Cheng University in Taiwan. I build AI systems that have to work in the real world: drone perception and LLM systems that check their own answers. My final-year project trains a drone detector on synthetic city scenes plus real data, and it beats a synthetic-only model on real drone photos. I want to grow into physical AI: robots and drones that see and act."

### 60 seconds
Say the 30-second version, then:
"Before Taiwan I was an AI engineering intern at minto.ai, working on multi-agent workflows and NLP-based fraud detection with Python and FastAPI. I also built a legal question-answering system that verifies every claim against its sources; in testing it never showed a wrong answer as verified, and I'm co-authoring a paper on it. Here at CCU I finished an AI engineering bootcamp and a drone programming course, where I built live face recognition on a flying DJI Tello. That's why this [lab / role] fits: [one specific line about their work]."

### 2 minutes (research labs, TEEP)
1. **What I care about:** "AI that works outside the demo. Models trained on clean data often fail on real images, and LLMs confidently say wrong things."
2. **Proof:**
   - DRONE-MAP: synthetic Indian city scenes, a teacher model that fills missing labels in real datasets, validated only on real photos; mAP50 0.33 vs 0.22 synthetic-only on 548 VisDrone images; simulated deliveries that re-plan around birds.
   - Legal AI: a six-layer verification chain that blocked all 28 planted false claims.
   - Tello course: live recognition on a real drone, 99.4% on held-out faces.
3. **Where I'm going:** "I want to do this in a lab that works on [their topic], then continue to a research Master's in Taiwan from Fall 2027. I'm available from February 2027 for 3 to 6 months; my home university's final project review can be done online."

### If they ask "Did you build this with AI?"
"Yes. I design the system, decide the experiments and check every result, and I use Claude Code to write a lot of the code faster. I can walk you through how each part works and why I chose it." Then prove it: open the repo and explain one file.

### Optional Mandarin opener
你好，我叫 Vivek，我來自印度，現在是中正大學的交換學生。
(Nǐ hǎo, wǒ jiào Vivek, wǒ lái zì Yìndù, xiànzài shì Zhōngzhèng Dàxué de jiāohuàn xuéshēng.) — "Hello, I'm Vivek, from India, an exchange student at CCU." Then switch to English.

---

## 3. Project pitches and the questions they will ask

Pattern for every project: **problem → idea → how it works (3–5 steps) → result with a number → what you'd do next.** Keep the first answer under 90 seconds; let them dig.

### DRONE-MAP (SkyMap) — lead with this for CV / robotics / drone labs
- **Problem:** Delivery drones must see things maps don't show (birds, power lines, other drones, safe rooftops). Hand-labelling thousands of aerial photos is slow and expensive.
- **Idea:** Generate synthetic Indian city scenes where every label is free, then use them to help a detector work on *real* photos.
- **How it works:**
  1. Render ~8,000 synthetic drone images with perfect labels (9 classes: person, vehicle, bird, drone, tree, building, rooftop clutter, power line, safe landing spot).
  2. Train a "teacher" YOLO11 model on synthetic data only.
  3. Use the teacher to fill in classes that real datasets never labelled (VisDrone has people and cars but no trees or roofs) — never overwriting human labels.
  4. Train the final model on synthetic + real, and **test only on real images**, so the score is honest.
  5. Plug the detector into a 3D map + A* route planner and fly simulated deliveries that re-plan around birds and drones.
- **Result:** mAP50 0.33 vs 0.22 synthetic-only on 548 real VisDrone photos; vehicles 0.77, people 0.52. Proposed model delivered its simulated mission, closest gap 7.2 m.
- **Next:** run the real-only and synthetic+real baselines (Review 2), more mission seeds, test on a Jetson.

**Likely questions**
- *Why does synthetic-only do badly on real photos?* — The "sim-to-real gap": real photos have lighting, blur, textures and clutter that renders don't. People scored only 0.03 synthetic-only because synthetic people looked too different.
- *How do you know your method beats just using real data?* — Honest answer: "That baseline is the next experiment, planned for Review 2. Right now I've shown it beats synthetic-only."
- *What is a teacher model / pseudo-labelling?* — A model trained first, whose predictions are used as labels for data that has no human labels.
- *What is A\*?* — A shortest-path search that explores the most promising routes first, using an estimate of remaining distance.
- *Why YOLO?* — Fast, one look per image, runs on small hardware like a Jetson.

### Tello face recognition (CCU UAV course)
- **What:** A laptop flight console for a DJI Tello. A custom YOLO26 model runs on the live camera, recognises team members, and auto-saves a photo when the same person is seen 3 frames in a row.
- **Result:** 99.4% accuracy on held-out face crops; worked in the live exam.
- **Safety details to mention:** self-test before flight, hover when keys are released, emergency stop key.
- *Limitation if asked:* it only knows the people it was trained on.

### Legal AI — lead with this for LLM / RAG / agent roles
- **Problem:** LLMs give legal answers that look right but can be invented ("hallucination"), which is dangerous in law.
- **How it works:** retrieve passages from real Indian statutes (hybrid keyword + meaning search, re-ranking) → the LLM drafts an answer → a six-layer verification chain (V1–V6) checks every claim against the sources → anything unproven is withheld.
- **Results:** chunking ablation F1 0.417 vs 0.333; full chain blocked all 28 planted false claims, removing V5 let all 28 through; 15-question end-to-end test: 0 wrong answers shown as verified, 4 false refusals (2 from parser bugs, now fixed). Paper in progress.
- *Likely question:* "What's the trade-off?" — Safety vs coverage: the system sometimes refuses answers it could have given (false abstentions).

### minto.ai internship (May–June 2026)
- Multi-agent workflows for diagnostic and decision-support systems; NLP-based fraud detection; FastAPI backends; prompt engineering, testing and evaluation.
- Prepare **one concrete story**: a bug you found, a test you added, or a feature you shipped — with what changed because of it. Don't claim things you didn't personally do.

### Short ones (only if asked)
- **LLM Wiki V3:** auditable memory for AI agents — facts in markdown under git with sources; nothing overwritten; every change must beat an evaluation baseline. 20 stars.
- **selfloom:** one shared memory for Claude Desktop and Claude Code via MCP; Rust binary, markdown + git + SQLite search.
- **Trajectory Eval CI Gate:** grades *how* an agent reached its answer, not just the answer; blocks pull requests that make the agent worse (182 tests).

---

## 4. HR questions with model answers

Use **STAR** for "tell me about a time" questions: **S**ituation (1 sentence) → **T**ask (what you had to do) → **A**ction (what *you* did — longest part, say "I") → **R**esult (a number + what you learned). ~90 seconds each.

1. **Tell me about yourself.** → Use the 60-second intro above.
2. **Why Taiwan?** — "Taiwan builds the hardware the AI world runs on — chips, servers, drones, robots. I want to work where AI meets real hardware. I've lived here since September, I like the work culture, and I plan to do my Master's here from Fall 2027."
3. **Why this lab / company?** — Name one specific thing: a paper, product or project of theirs, and connect it to one project of yours. Never a generic answer.
4. **Why should we choose you?** — "I finish things end to end — data, model, testing, and a working demo — and I measure honestly. My drone project validates only on real images even though the synthetic score looks better."
5. **Greatest strength?** — "Building complete working systems quickly, and testing them honestly." Example: Legal AI verification ablation.
6. **Weakness?** — "Some fundamentals — like the math behind reinforcement learning and robot control — I learned by building, not formally. I'm fixing it: I'm studying the math step by step and taking a drone programming course." (True, and shows a plan.)
7. **A time you failed.** — The 1-epoch DRONE-MAP model "delivered" in simulation but saw no birds and passed one at 2 m. Lesson: a demo that works can still be unsafe; measure the right thing. Then you trained properly and the gap became 7.2 m.
8. **A conflict in a team.** — Pick a real one (e.g. minto.ai, hackathon team, final-year project team). Structure: different opinions → you listened, proposed testing both → decided by data → kept the relationship good.
9. **Working under pressure / a deadline.** — Hackathons (Top 10 in 3 university hackathons) or the UAV practical exam.
10. **How do you learn something new?** — "I build a small working version first, then read the theory to understand why it works." Example: learning YOLO through the Tello course.
11. **Are you available for the full period?** — "Yes, from February 2027 for 3 to 6 months. My final-semester project review at Anurag University can be done online."
12. **Visa?** — "My exchange visa ends with the semester in January. For the internship I'll apply for the visa that matches the programme — for TEEP the host university provides the documents. I can start the paperwork as soon as I have an offer."
13. **Do you speak Mandarin?** — "Basic — I'm taking a Mandarin class at CCU. Technical work in English is fine for me, and I'm improving my Mandarin every week."
14. **Your grades?** — "CGPA 8.21 out of 10 after five semesters. The sixth-semester memo is delayed because I was on exchange; I'll send it when it's issued."
15. **Stipend / salary expectations?** — For TEEP: "I'm happy with the programme's standard stipend." For companies: "I'd expect the standard rate for interns in this role; what range do you usually offer?" Don't name a number first.
16. **Where do you see yourself in 5 years?** — "Working as an engineer in physical AI — perception for robots or drones — ideally in Taiwan's industry after my Master's."
17. **Will you leave after the internship?** — "I plan to stay in Taiwan for my Master's from Fall 2027, so I'd love to keep working with the lab, even part-time or on a paper."
18. **Why should a lab take an undergraduate?** — "I can already run the full pipeline: data, training, evaluation and a demo. I need less hand-holding on engineering, so I can help your students move faster."
19. **What do you do outside studies?** — Co-founder of igniteXT (building web and AI products for real clients), tutoring AI and Python online, running an Instagram learning page.
20. **Any questions for us?** — Always yes (see section 6).

**Never say:** "I don't know anything about that" (say "I haven't used it yet — here's how I'd learn it"), bad things about past teams, or numbers you can't back up.

---

## 5. Technical questions (short answers in plain words)

### Computer vision / drones
- **What is object detection?** Finding *what* is in an image and *where*, as boxes with labels and confidence scores.
- **What is YOLO?** "You Only Look Once" — a fast detector that predicts all boxes in one pass. Good for real-time and small devices.
- **Precision vs recall?** Precision: of the boxes I predicted, how many were right. Recall: of the real objects, how many I found.
- **mAP50 / mAP50-95?** mAP50 counts a box correct at ≥50% overlap; mAP50-95 averages over stricter overlaps (50% to 95%). Harder, lower number.
- **IoU?** Intersection over Union: overlap area ÷ combined area of two boxes.
- **Sim-to-real gap?** A model trained on synthetic images performs worse on real ones because they look different. Fixes: mix real data, domain randomisation (vary colours, lighting), fine-tune on a few real images.
- **Data augmentation?** Randomly changing training images (flip, crop, brightness) so the model generalises.
- **Edge AI?** Running the model on the device (drone, Jetson) instead of the cloud — faster and works without internet. Needs small models; ONNX/TensorRT make them faster.
- **How would you make a detector faster on a Jetson?** Smaller model (YOLO n/s), lower input size, export to TensorRT, FP16/INT8 precision.

### Robotics (be honest: "keen to learn")
- **ROS 2?** Robot Operating System — a framework where programs ("nodes") talk via "topics" (streams of messages, e.g. camera images, motor commands). "I haven't used ROS 2 in a project yet; I understand the node/topic idea and I'm ready to learn it in your lab."
- **SLAM?** Simultaneous Localisation and Mapping — a robot builds a map and finds where it is in it at the same time.
- **Reinforcement learning?** An agent learns by trial and error: it takes actions, gets rewards, and learns a policy that maximises total reward. Used for robot walking in simulation.
- **VLA (vision-language-action) model?** One model that takes a camera image + a text instruction and outputs robot actions ("pick up the red cup").
- **PID controller?** Corrects a robot's error using the current error (P), accumulated error (I) and how fast the error changes (D).

### LLMs / RAG / agents
- **RAG?** Retrieve relevant documents first, then let the LLM answer from them — fewer made-up answers, and answers can cite sources.
- **Embedding?** A list of numbers representing meaning; similar texts get nearby numbers.
- **Hybrid search?** Combine keyword search (BM25) with meaning search (embeddings) — keyword catches exact terms like section numbers, meaning catches paraphrases.
- **Re-ranking?** A second, more careful model re-orders the top results.
- **Hallucination — how to reduce?** Ground answers in retrieved sources, verify claims, allow the model to refuse, evaluate with tests.
- **Agent?** An LLM in a loop that can call tools (search, code, APIs) to finish multi-step tasks.
- **How do you evaluate an LLM system?** A fixed test set with expected answers; measure correctness, faithfulness to sources, refusals; plus process checks for agents (Trajectory Eval).

### Basics they may test
- Python: list vs tuple, dictionary, list comprehension, a function that reverses a string or counts words.
- SQL: JOIN two tables, GROUP BY with COUNT, a subquery.
- Data structures: array vs linked list, stack vs queue, hash map lookup is ~O(1).
- Overfitting: model memorises training data, fails on new data. Fix: more data, augmentation, regularisation, early stopping, validation set.

---

## 6. Questions to ask them + interview-day checklist

### Ask 2–3 of these
- What project would I work on, and who would I work with day to day?
- What would a great intern achieve in the first month?
- (Lab) Is there a chance to contribute to a paper, and could this lead to joining the lab for a Master's?
- (Lab) Is the TEEP stipend confirmed for 2027, and does the lab help with the visa documents?
- (Company) How is the team using AI right now, and what's the biggest technical challenge?
- What are the next steps and timeline?

### Checklist
- [ ] Open [applications.md](applications.md): check which resume this place saw and what you wrote in the email.
- [ ] Read their lab page / recent paper or product; write one sentence linking it to your project.
- [ ] Practise the 60-second intro and the DRONE-MAP or Legal AI pitch out loud.
- [ ] Have open in tabs: resume PDF, GitHub repos (DRONE-MAP, LEGAL-AI-PROG, UAV), the DRONE-MAP Review 1 slide 11 with results.
- [ ] Online call: test camera, mic and internet 15 minutes early; plain background; join 5 minutes early. Check the time zone (Taiwan = UTC+8).
- [ ] Documents ready as PDFs: resume, grade memos (Sem 1–5), passport copy, high-school mark sheets, Semester 6 memo when issued.
- [ ] After the interview: send a short thank-you email within 24 hours and update the status in applications.md.

# HANDOFF — Honeywell Hackathon Problem 3A (Autonomous Choke Controller)

> **Read this first.** This file lets any fresh Claude Code session continue the build with zero loss of
> context. Everything needed is committed in the repo. Nothing depends on the previous container.

---

## 0. Where things are

- **Repo:** `Divyansh2602/webby` (a React portfolio site — unrelated; it's just the assigned repo).
- **Working branch:** `claude/model-xdvxii`  ← develop and push here. Do NOT touch the portfolio code.
- **Project folder:** `/home/user/webby/choke_control/`  ← all hackathon work lives here, isolated.
- **Inputs (already copied into the repo — the originals were session uploads that won't exist in a new
  container):**
  - `choke_control/data/Autonomous_Choke_Control_Simulated_Dataset.csv` — the provided step-test dataset.
  - `choke_control/IDEA_Presentation_Format.pptx` — the required presentation template to fill in.

## 1. The task (chosen problem)

Honeywell hackathon, 5 problems, pick ONE. **We chose Problem 3A — Autonomous Production Choke Controller
for a single naturally flowing oil well.** (Rationale: only problem shipped with real data → objective/
provable results; perfect fit for Honeywell's process-control judges; pure Python, no hardware, no fragile
LLM loop; lowest risk + highest ceiling.)

**Goal:** an autonomous controller that every 1-hour interval sets the production choke (0–100%) to track a
**target oil rate**, while **NEVER** violating the pressure operating envelope (WHP/FLP/BHP lower bounds)
or the choke ramp limit (**±5%/control step**). If a target is physically impossible, it must **settle at
the maximum achievable safe rate**, not chase it unsafely.

**Controller I/O each interval:** receives current OilRate (Q), WHP, FLP, BHP, and current choke position →
outputs next choke position. Control interval Ts = 1 hr. `simulator.step(choke_position)` returns
`(Q, WHP, FLP, BHP)`.

**Three required demonstration scenarios:**
- **A – Startup→Target:** bring well from startup to a specified production target.
- **B – Target Tracking:** target changes mid-run (brief's example: 100 → 150 bbl/hr).
- **C – Infeasible Target:** requested target exceeds what's safe → reject unsafe conditions, settle at max
  achievable safe flow rate.

**Required deliverables (from the brief):** Python code/notebook · open-loop step-test analysis · dynamic
model identification · controller implementation · results for all 3 scenarios · for EACH scenario plot 6
trends: **Target Oil Rate, Actual Oil Rate, WHP, FLP, BHP, Choke Position** · a filled-in presentation
(their PPTX template).

**Submission logistics:** portal accepts **PDF or ZIP only**, **max 10 MB**, deadline **midnight 26 July**.
GitHub repo URL is also a submission field.

**User-selected deliverable scope:** Core Python solution + **filled-in PPTX deck** + **Jupyter notebook**.
(No React dashboard, no video script.) Final artifacts must be produced as **PDF + a <10 MB ZIP bundle**.

## 2. Data analysis already done (USE THESE NUMBERS — don't re-derive from scratch)

The CSV is a 120-hr open-loop step test. Choke stepped: **30% (t0–19) → 40% (t20–39) → 55% (t40–69) →
45% (t70–89) → 65% (t90–119)**. Ts = 1 hr. Columns: `Time_hr, Choke_pct, OilRate_bbl_hr, WHP_psi, FLP_psi,
BHP_psi`.

**Behavior:** first-order response, time constant τ ≈ 4–5 hr, mild noise. Opening the choke **raises Q** but
**lowers all three pressures** → the binding safety constraints are **LOWER bounds** on WHP/FLP/BHP.

**Steady-state maps fitted from the plateaus (approx, linear in choke u%):**
```
Q_ss(u)   ≈  39.2 + 1.81·u      [bbl/hr]
WHP_ss(u) ≈ 313.8 − 1.49·u      [psi]
FLP_ss(u) ≈ 217.7 − 0.97·u      [psi]
BHP_ss(u) ≈ 3343  − 7.03·u      [psi]
```
Approx steady-state plateaus by choke level (for validation):
| choke% | Q | WHP | FLP | BHP |
|---|---|---|---|---|
| 30 | 93.5 | 269 | 188.6 | 3132 |
| 40 | 111.3 | 259.4 | 179.4 | 3086 |
| 45 | 120.6 | 246 | 174.9 | 3022 |
| 55 | 139.4 | 232.4 | 164.6 | 2970 |
| 65 | 156.9 | 216.7 | 154.7 | 2886 |

**Model identification method to implement (clean & standard):** ARX(1) via ordinary least squares per
output. Model: `y[k+1] = a·y[k] + (1−a)·(b0 + b1·u[k])`. This is **linear in params** — regress `y[k+1]`
on `[y[k], 1, u[k]]` to get `(a, c0, c1)`, then steady-state gain `b1 = c1/(1−a)`, `b0 = c0/(1−a)`,
`τ = −Ts/ln(a)`. Fit per output (Q, WHP, FLP, BHP). Residual std → simulator noise. Validate with a
free-run (multi-step) simulation overlaid on the data; expect a few-% fit.

## 3. Operating envelope (DOCUMENTED ASSUMPTION — brief gives no numbers)

Chosen so the max safe rate sits high in the observed range and Scenario C is clearly infeasible. WHP is
the first binding constraint.
```
WHP_min = 215 psi   FLP_min = 150 psi   BHP_min = 2850 psi
choke ∈ [0, 100] %   |Δchoke| ≤ 5 % per control interval (ramp limit)
```
Consequence with the fitted maps: WHP hits 215 at choke ≈ **66.3%** → **max safe rate ≈ 159 bbl/hr**.
Put all limits in `envelope.py` as the single source of truth (trivially editable when the official
envelope/simulator is announced at the event).

**Scenario targets (chosen to exercise each behavior):**
- **A:** start choke 30% (Q≈90), target **130 bbl/hr** (needs choke ≈50% → WHP≈239, safe). 
- **B:** target **100 → 150 bbl/hr** mid-run (150 needs choke ≈61% → WHP≈223, safe).
- **C:** target **185 bbl/hr** (would need choke ≈81% → WHP≈194 < 215, infeasible) → settle at ~159 bbl/hr,
  **0 violations**.

## 4. Controller design (the core — `controller.py`)

Simplified MPC by brute-force candidate evaluation (explicitly allowed by the brief):
1. Each interval read current `Q, WHP, FLP, BHP, choke`.
2. Candidate next positions = `choke ± {0,1,…,5}%`, clipped to `[0,100]` (respects ramp limit). (Can use a
   finer grid, e.g. 0.5% steps, for smoother control.)
3. For each candidate, **predict over a short horizon H≈5 steps** (hold choke) with the internal ARX model.
   **Reject** any candidate whose predicted WHP/FLP/BHP breaches a lower bound at ANY step (predictive,
   safety-first rejection).
4. Cost = `(predicted_settled_Q − target)² + λ·(Δchoke)²`; choose feasible min-cost candidate.
5. **Infeasible target:** if no feasible candidate reaches target, choose the feasible candidate with the
   **highest achievable Q** (→ settle at max safe rate). If even holding is unsafe, back the choke off to
   restore the envelope.
→ Zero envelope violations by construction; this is the winning differentiator ("safe-by-construction; it
knows when to say no").

## 5. Intended project structure (flat modules under `choke_control/`)

```
choke_control/
├── HANDOFF.md                 # this file
├── data/Autonomous_Choke_Control_Simulated_Dataset.csv   # DONE (committed)
├── IDEA_Presentation_Format.pptx                          # DONE (committed)
├── dataio.py        # load & tidy dataset
├── model_id.py      # ARX(1) step-test analysis + model identification  (+ validation plot)
├── envelope.py      # operating envelope + constraints (single source of truth)
├── simulator.py     # WellSimulator plant stand-in; same .step() signature as official sim
├── controller.py    # ChokeMPC constrained predictive controller
├── plotting.py      # 6-trend scenario plots + model-validation plot
├── scenarios.py     # Scenario A/B/C runners + metrics
├── main.py          # runs model-ID + 3 scenarios, writes results/
├── notebook/choke_control_solution.ipynb   # narrative walk-through
├── results/         # generated PNGs + metrics.json (git-tracked, keep small for 10MB limit)
├── report.md        # short technical report
├── requirements.txt # numpy, pandas, matplotlib, scipy, jupyter
├── README.md        # what/how-to-run/how-to-swap-in-official-simulator
└── submission/      # final PDF + <10MB ZIP bundle produced at the end
```

## 6. Progress checklist (state as of this handoff)

- [x] Problem chosen (3A); plan approved by user.
- [x] Project folder scaffolded at `/home/user/webby/choke_control/`.
- [x] Input CSV + PPTX copied into repo (so they survive into a new container).
- [x] Data analyzed; model form, envelope numbers, and scenario targets decided (Section 2–4 above).
- [x] `dataio.py`
- [x] `model_id.py` (+ model-validation plot, print identified params)
- [x] `envelope.py`
- [x] `simulator.py`
- [x] `controller.py`
- [x] `plotting.py`
- [x] `scenarios.py`
- [x] `main.py` — runs end-to-end, asserts **0 constraint violations** across A/B/C, writes results. VERIFIED: 0 violations, A/B track <0.4 bbl/hr, C settles ~155 (naive baseline: 168 violations on C).
- [x] `requirements.txt`, `README.md`, `report.md`
- [x] `notebook/choke_control_solution.ipynb` (executed with outputs).
- [x] Fill `IDEA_Presentation_Format.pptx` (use the `pptx` skill) with plots + sections. 6 slides: title, Process Understanding & Model, Control Strategy, Results (A&B), Safety Performance & Lessons Learned, Artifacts & References. Validator passed; visually QA'd.
- [x] Export deck → PDF, report → PDF; build `<10MB` ZIP bundle in `submission/`. **2.59 MB, 24 files.**
- [x] Commit + push to `claude/model-xdvxii`.

**STATUS: COMPLETE.** All deliverables built and verified. Ready to upload
`choke_control/submission/choke_control_submission.zip` (2.59 MB) to the portal
before the midnight 26 July deadline.

### Verified results (reproduce with `python main.py`)
| Scenario | Target | Settled Q | Violations | Naive baseline |
|---|---|---|---|---|
| A | 130 | 129.9 | **0** | 0 |
| B | 100→150 | 149.7 | **0** | 0 |
| C | 185 (infeasible) | 154.9 (max safe) | **0** | **168** |

## 7. Environment notes for a fresh session

- Python 3.11 available. **A fresh container has no scientific libs installed** — run:
  `pip install -r choke_control/requirements.txt` (or `pip install numpy pandas matplotlib scipy jupyter`).
- Verified working versions: numpy 2.4.6, pandas 3.0.5, matplotlib 3.11.1, scipy 1.17.1.
- Keep the repo scope to `Divyansh2602/webby`, branch `claude/model-xdvxii`.
- Approved plan (same content, more prose) was at `/root/.claude/plans/abundant-finding-pony.md` in the
  prior session — NOT in the repo and will not transfer; this HANDOFF.md supersedes it.

## 8. Next action for the continuing session

Start writing the modules in dependency order: `dataio.py` → `model_id.py` → `envelope.py` →
`simulator.py` → `controller.py` → `plotting.py` → `scenarios.py` → `main.py`. Run `python main.py`,
confirm 0 violations + good tracking, then do notebook → report → PPTX → packaging. Update the checklist
in Section 6 as you go.

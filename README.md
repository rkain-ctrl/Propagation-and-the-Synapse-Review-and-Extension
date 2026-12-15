# Propagation and the Synapse: Step by Step

An interactive, animated review of action potential propagation, the synapse, and summation for high school Anatomy & Physiology (neuron physiology, Lesson 3.3). It's built to run on school iPads and to be posted as a link in an LMS like Schoology.

The whole tool is one self-contained file, `index.html`. It needs nothing installed and has no accounts or logins.

- **Summation** runs about 2.7× slower than real speed. A running sum box at the axon hillock shows each input being added (−70 + 8 E1 − 8 I1 … = V mV, above or below −55), and the graph marks when each input fires along with a moving time cursor.

## What's in it

| Tab | What students do |
|---|---|
| **1 Propagation** | One axon at a time, cut into numbered segments colored by state (resting, reaching threshold, firing, absolute or relative refractory). Under the drawing is the familiar AP graph, with a numbered dot showing where each segment is on it right now. Continuous propagation, why the AP can't go backward, myelin and nodes, then a race: 12 segments vs. 4 nodes over the same length of axon. |
| **2 Synapse** | Built around three themes, Release → Action → Removal, shown in a theme bar, colored zones and a three-part checklist. Electrical synapse (gap junctions), then a chemical synapse step by step: Ca²⁺ influx, exocytosis, diffusion, receptor binding, EPSP vs. IPSP, and NT removal by AChE and by reuptake. A meter shows the target cell's membrane potential. |
| **3 Summation** | Neuron B's dendrites receive EPSPs and IPSPs that shrink as they travel. A live graph of the axon hillock shows one EPSP, temporal and spatial summation, and inhibition cancelling excitation. The last step is a **sandbox**: students tap synapses to fire them and complete three challenges that tick off automatically. |
| **4 Review** | 25 multiple-choice questions plus an ordering question on the chemical synapse. Each answer is explained, with a "See it in the model" link. |
| **5 Extension** | Six cases: botulism, tetanus, multiple sclerosis, AChE inhibitors and reuptake blockers, **Mystery toxins** (tetrodotoxin, curare, black widow venom, with tap-the-diagram questions), and **Two waves of pain** (an interactive race of fast myelinated vs. slow unmyelinated pain fibers, with timing calculations). |

**Other features:**
- **Results card:** students type their initials (not full names) and period, then screenshot it. It shows their overall score and rates each topic Strength / Developing / Review this.
- **Thinking-level bar:** a 4-step progression based on SOLO taxonomy, with student-friendly names: Know the parts → Connect the parts → Explain the system → Apply to new cases. A student reaches a level with 70%+ on it and every level below. The card names the next level and links to the missed questions there.
- **Predict first:** optional, turned on in ⚙ settings. It asks a one-question prediction before key steps, which isn't scored.
- **Read aloud**, **swipe navigation**, **full screen** and **saved progress** (in each student's own browser).
- **Direct links:** `#propagation`, `#synapse`, `#summation`, `#review`, `#extension`.

## Posting it for students

1. In this repo, go to **Settings → Pages**.
2. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
3. After a minute, the page is live at `https://<your-username>.github.io/<repo-name>/`.
4. In Schoology, use **Add Materials → Add File/Link → Link**, paste the address, and set it to open in a new window.

Please use the GitHub Pages link with students, not a claude.ai link, since many students are under 18.

## Adapting it to your own course

Fork this repo (top right), or download `index.html`. Then upload `index.html` into a Claude chat with a request like:

> This is an interactive animation of action potential propagation and the synapse. Adjust the step captions, review questions, extension cases and results-card topics to match these learning targets and standards: **[paste yours]**. Keep the layout, animations, iPad formatting and results card. Give me the updated index.html.

**Where the content lives in `index.html`,** if you'd like to edit by hand:

| What | Look for |
|---|---|
| Step titles and captions, tab 1 (and the AP's position in each step, `pFront`) | `const PCL=[` |
| Step titles and captions, tab 2 | `const YCL=[` |
| Step titles and captions, tab 3 (and the timing of each synapse) | `const UCL=[` |
| Review questions | `const RQ=[` |
| Extension cases | `const EXT=[` |
| Results-card topics | `const TOPICS=[` |
| Predict-first questions | `const PR=` |

In each question, **the correct answer is written first** in its `o:` list. The page moves it to a balanced A–D position when it loads, so don't reorder the choices yourself. Each question is tagged with `tp:` (its results-card topic) and `sl:` (its SOLO level, 1–4).

**One thing to watch:** if you host two versions under the *same* GitHub account, they'll share saved progress on a student's device. If that happens, rename the storage keys `synapse-v1`, `synapse-card` and `synapse-pred` in one copy.

## Scope notes (as built)

- **Refractory periods** follow the class deck. Absolute: the Na⁺ channels are inactive from the +30 mV peak until the membrane is back to −70 mV. Relative: slow K⁺ channels leave the membrane hyperpolarized.
- **Threshold** is −55 mV at the axon hillock. EPSPs are about +8 mV and IPSPs about −8 mV in the model, so one EPSP isn't enough, two at once are, and two quick ones from one synapse fall just short.
- **Speeds** in the captions are approximate: about 1 m/s for thin unmyelinated axons, and up to about 100 m/s for thick myelinated ones. Two waves of pain uses 20 m/s and 1 m/s over 1.5 m.
- **Named NTs:** acetylcholine (ACh) throughout, and serotonin in the SSRI question. GABA and glycine are named only in the Key & tips notes.
- **Extension data** (figures and the toxin table) are simplified example data based on real findings, and labeled that way on the page.

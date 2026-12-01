---
title: "Does your trial have CRABS? Five fundamentals of fair design"
subtitle: "The BEACON Blog, post 2: the five design decisions that make or break an exercise oncology trial, and why no analysis can fix them later"
summary: "Control group, randomisation, allocation concealment, blinding and sample size: five fundamentals of fair trial design, each guarding against a different way of fooling ourselves. What they mean for exercise oncology, with a simulator and appraisal tasks."
authors:
  - admin
tags:
  - exercise oncology
  - trial design
  - randomisation
  - blinding
  - sample size
  - good clinical practice
categories:
  - BEACON
  - the BEACON Blog
date: 2026-12-27
lastmod: 2026-12-27
featured: false
draft: true
image:
  caption: "A stylised crab beside the words 'Trial CRABS: control group, randomisation, allocation concealment, blinding, sample size'. Original illustration by Edward N. Stanhope for the BEACON Blog."
  focal_point: ""
  preview_only: false
projects: []
---

<!-- The BEACON Blog, post 2. Requires markup.goldmark.renderer.unsafe: true in the site config so the HTML components and script render. -->

<style>
.beacon{--b-navy:#1F3A5F;--b-teal:#1D7A74;--b-amber:#C9821B;--b-good:#2E7D4F;--b-poor:#B23A3A;--b-bg:#F5F7FA;--b-line:#D9DEE5;--b-text:#1E2430;font-family:inherit;font-size:1.2em;color:var(--b-text);line-height:1.65;max-width:760px;margin:0 auto}
.beacon *{box-sizing:border-box}
.beacon .b-box{background:var(--b-bg);border:1px solid var(--b-line);border-left:6px solid var(--b-teal);border-radius:8px;padding:1rem 1.25rem;margin:1.75rem 0}
.beacon .b-label{display:inline-block;font-size:.85em;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:#fff;background:var(--b-teal);border-radius:4px;padding:.15rem .5rem;margin-bottom:.5rem}
.beacon .b-box h3{margin:.25rem 0 .75rem;font-size:1.25em;line-height:1.35;color:var(--b-navy)}
.beacon details{background:#fff;border:1px solid var(--b-line);border-radius:6px;margin:.5rem 0;padding:0}
.beacon summary{cursor:pointer;padding:.65rem .9rem;font-weight:600;font-size:1.05em;list-style-position:inside}
.beacon summary:focus-visible{outline:3px solid var(--b-amber);outline-offset:2px}
.beacon details[open] summary{border-bottom:1px solid var(--b-line)}
.beacon details > div{padding:.75rem .9rem}
.beacon .b-correct{color:var(--b-good);font-weight:700}
.beacon .b-incorrect{color:var(--b-poor);font-weight:700}
.beacon .b-takeaway{border-left-color:var(--b-amber)}
.beacon .b-takeaway .b-label{background:var(--b-amber)}
.beacon .b-takeaway p{font-size:1.25em;font-weight:600;margin:0;color:var(--b-navy)}
.beacon .b-compare{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
@media (max-width:600px){.beacon .b-compare{grid-template-columns:1fr}}
.beacon .b-card{background:#fff;border:1px solid var(--b-line);border-top:6px solid;border-radius:6px;padding:.9rem 1rem}
.beacon .b-card.good{border-top-color:var(--b-good)}
.beacon .b-card.poor{border-top-color:var(--b-poor)}
.beacon .b-card h4{margin:0 0 .5rem;font-size:1.1em}
.beacon .b-card.good h4{color:var(--b-good)}
.beacon .b-card.poor h4{color:var(--b-poor)}
.beacon .b-scenario{background:#fff;border:1px dashed var(--b-navy);border-radius:6px;padding:.75rem 1rem;margin-bottom:.75rem;font-style:italic}
.beacon .b-note{font-size:1em;color:#444;margin:.5rem 0 0}
.beacon figure{margin:1.75rem 0}
.beacon figure img,.beacon figure svg{width:100%;height:auto;display:block;border-radius:6px}
.beacon figure.b-fig1 svg{max-width:480px;margin:0 auto}
.beacon figure.b-fig1 figcaption{max-width:560px;margin:.5rem auto 0}
.beacon figcaption{font-size:1em;color:#444;margin-top:.5rem}
.beacon .b-refs{font-size:1em}
.beacon .b-refs li{margin-bottom:.4rem}
.beacon textarea{width:100%;min-height:90px;border:1px solid var(--b-line);border-radius:6px;padding:.5rem;font:inherit}
.beacon .b-methods{border-left-color:var(--b-navy)}
.beacon .b-methods .b-label{background:var(--b-navy)}
.beacon .b-methods dl{margin:0;display:grid;grid-template-columns:minmax(0,9em) minmax(0,1fr);gap:.5rem 1rem}
.beacon .b-methods dt{font-weight:700;color:var(--b-navy)}
.beacon .b-methods dd{margin:0}
@media (max-width:600px){.beacon .b-methods dl{grid-template-columns:minmax(0,1fr)}.beacon .b-methods dd{margin-bottom:.5rem}}
.beacon .cite{font-size:.95em;text-decoration:none;font-weight:700}
.beacon .caution{font-size:1em;color:#444;border-top:1px solid var(--b-line);padding-top:.75rem;margin-top:1.75rem}
/* Interactive figure: randomisation balance simulator (adapted from the improvement simulator) */
.beacon .b-sim{background:var(--b-bg);border:1px solid var(--b-line);border-left:6px solid var(--b-teal);border-radius:8px;padding:1rem 1.25rem;margin:1.75rem 0}
.beacon .b-sim h3{margin:.25rem 0 .25rem;font-size:1.25em;color:var(--b-navy)}
.sim-presets{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}
.sim-presets button,.sim-run button{font:inherit;font-size:1em;min-height:44px;padding:6px 14px;border:1px solid var(--b-teal);background:#fff;color:var(--b-teal);border-radius:22px;cursor:pointer}
.sim-presets button[aria-pressed=true]{background:var(--b-teal);color:#fff}
.sim-run{display:flex;flex-wrap:wrap;gap:8px;margin:0 0 14px}
.sim-run button{background:var(--b-navy);border-color:var(--b-navy);color:#fff}
.sim-presets button:focus-visible,.sim-run button:focus-visible,.sim-ctrl input:focus-visible{outline:3px solid var(--b-amber);outline-offset:2px}
.sim-ctrl{margin-bottom:14px}
.sim-ctrl label{display:grid;grid-template-columns:minmax(0,1fr) 2.6em;gap:2px 10px;align-items:center;font-size:1em;max-width:460px}
.sim-ctrl label span{grid-column:1/-1}
.sim-ctrl input{width:100%;min-height:32px;accent-color:var(--b-teal)}
.sim-ctrl output{font-weight:700;text-align:right;font-variant-numeric:tabular-nums}
.sw{display:inline-block;width:14px;height:14px;border-radius:3px;flex:none;vertical-align:-2px;margin-right:4px}
.s4{background:#1D7A74}.s3{background:#D9E1E8;border:1px solid #b8c3cd}
.sim-out{background:#fff;border:1px solid var(--b-line);border-radius:6px;padding:12px 14px}
.sim-row-t{font-weight:700;color:var(--b-navy);font-size:1em;margin:6px 0 6px!important}
.sim-key{font-size:.9em;color:#444;margin:0 0 8px!important}
.sim-row{display:grid;grid-template-columns:5.5em minmax(0,1fr) 5.2em;gap:10px;align-items:center;margin-bottom:8px;font-size:.95em}
@media(max-width:600px){.sim-row{grid-template-columns:4.6em minmax(0,1fr) 4.6em;gap:8px;font-size:.85em}}
.sim-track{height:30px;background:repeating-linear-gradient(90deg,#f3f5f8 0 calc(10% - 1px),#e3e8ee calc(10% - 1px) 10%);border-radius:4px;display:flex;overflow:hidden}
.sim-track i{display:block;height:100%;transition:width .3s ease}
@media(prefers-reduced-motion:reduce){.sim-track i{transition:none}}
.sim-lab{font-weight:700}
.sim-val{text-align:right;font-variant-numeric:tabular-nums}
.sim-read{margin:10px 0 0!important;padding-top:10px;border-top:1px solid var(--b-line);font-size:1.05em}
.sim-read strong{color:var(--b-teal)}
</style>

<div class="beacon">

When I teach trial design, I talk about crabs. Not the kind you find in rock pools, but methodological ones: problems that hide in a trial's design, go unnoticed while it runs and nip you when the results come in.

There are five of them, and they spell CRABS: **C**ontrol group, **R**andomisation, **A**llocation concealment, **B**linding and **S**ample size (Figure 1). Each guards against a different way that a trial can fool us. And each has to be dealt with before the first participant is recruited, because none of them can be fixed by clever analysis afterwards.

In 2025, the CHALLENGE trial randomised 889 people who had finished chemotherapy for colon cancer to a three-year structured exercise programme or to health-education materials, and found longer disease-free survival with exercise (hazard ratio 0.72, 95% CI 0.55 to 0.94) <a class="cite" href="#r1">[1]</a>. Decades of observational studies couldn't settle that question. A fair test, with its crabs caught, could.

<div class="b-box b-takeaway" role="note" aria-label="Key takeaway">
<span class="b-label">Key takeaway</span>
<p>Whether a trial can be trusted is mostly decided before the first participant is randomised: check for all five CRABS at the design stage, because no analysis can repair them later.</p>
</div>

<figure class="b-fig1">
<svg viewBox="0 0 560 380" role="img" aria-label="Five rows, one per letter of CRABS: control group, randomisation, allocation concealment, blinding and sample size, each with the problem it guards against">
<rect x="0" y="0" width="560" height="380" rx="10" fill="#F5F7FA"/>
<g font-family="Helvetica, Arial, sans-serif">
<circle cx="50" cy="48" r="26" fill="#1F3A5F"/><text x="50" y="57" fill="#fff" font-size="26" font-weight="700" text-anchor="middle">C</text>
<text x="92" y="42" fill="#1F3A5F" font-size="21" font-weight="700">Control group</text><text x="92" y="68" fill="#1E2430" font-size="18">Compared with what? Without it, any change is a guess</text>
<circle cx="50" cy="118" r="26" fill="#1D7A74"/><text x="50" y="127" fill="#fff" font-size="26" font-weight="700" text-anchor="middle">R</text>
<text x="92" y="112" fill="#1F3A5F" font-size="21" font-weight="700">Randomisation</text><text x="92" y="138" fill="#1E2430" font-size="18">Chance, not choice, forms the groups</text>
<circle cx="50" cy="188" r="26" fill="#1F3A5F"/><text x="50" y="197" fill="#fff" font-size="26" font-weight="700" text-anchor="middle">A</text>
<text x="92" y="182" fill="#1F3A5F" font-size="21" font-weight="700">Allocation concealment</text><text x="92" y="208" fill="#1E2430" font-size="18">No one can foresee the next allocation</text>
<circle cx="50" cy="258" r="26" fill="#1D7A74"/><text x="50" y="267" fill="#fff" font-size="26" font-weight="700" text-anchor="middle">B</text>
<text x="92" y="252" fill="#1F3A5F" font-size="21" font-weight="700">Blinding</text><text x="92" y="278" fill="#1E2430" font-size="18">Expectations don't shape care, measures or analysis</text>
<circle cx="50" cy="328" r="26" fill="#1F3A5F"/><text x="50" y="337" fill="#fff" font-size="26" font-weight="700" text-anchor="middle">S</text>
<text x="92" y="322" fill="#1F3A5F" font-size="21" font-weight="700">Sample size</text><text x="92" y="348" fill="#1E2430" font-size="18">Big enough that chance can't fool us</text>
</g>
</svg>
<figcaption><strong>Figure 1.</strong> The five trial CRABS and what each one protects. Original diagram by Edward N. Stanhope for the BEACON Blog.</figcaption>
</figure>

## C is for control group: compared with what?

Imagine people join a 12-week programme after chemotherapy and their fatigue scores improve by a third. Was it the exercise? Fatigue often eases on its own once treatment ends. People tend to enrol when symptoms are at their worst, so scores drift back towards average anyway (regression to the mean), and the attention of being in a study can change how people feel and what they report.

A concurrent control group experiences all of these too, so the difference between the groups isolates what the programme added.

<section class="b-box" aria-labelledby="stf1">
<span class="b-label">Spot the flaw</span>
<h3 id="stf1">Would you trust this headline?</h3>
<div class="b-scenario"><strong>“Local exercise programme halves fatigue in cancer survivors.”</strong> Twenty-four people joined a 12-week class after chemotherapy. Fatigue scores, collected by the class instructors, fell by 50%. Six participants who stopped attending were excluded from the analysis. The team concluded the programme should be offered to everyone after cancer treatment.</div>
<p>Which crabs can you spot? Think it through, then reveal each issue.</p>
<details><summary>Reveal issue 1</summary><div><strong>No control group (C).</strong> Natural recovery, regression to the mean and the effects of taking part all push scores the same way. Without a concurrent comparison, none of the 50% can be confidently attributed to exercise.</div></details>
<details><summary>Reveal issue 2</summary><div><strong>Unblinded, invested assessors (B).</strong> Instructors collected a subjective outcome from people they had coached for 12 weeks. Expectations on both sides can shift the scores. An independent assessor, and an objective outcome alongside the questionnaire, would reduce this risk.</div></details>
<details><summary>Reveal issue 3</summary><div><strong>Too small to tell (S), and drop-outs excluded.</strong> Twenty-four people give a very imprecise estimate. The six who stopped may have been those who felt worst, so analysing only completers flatters the result.</div></details>
<details><summary>Reveal issue 4</summary><div><strong>The conclusion outruns the evidence.</strong> A small, uncontrolled study can show that a programme is acceptable and feasible to deliver. It can't justify offering it to everyone. The proportionate conclusion is that a randomised trial is warranted.</div></details>
<p class="b-note">This scenario is illustrative and does not describe a real study.</p>
</section>

Exercise rarely has a true placebo, so the control might be usual care, an attention control (such as stretching), a delayed intervention or an active comparator. Each answers a different question. The more the control group does, the smaller the expected difference and the larger the sample needed.

Control participants also know they aren't getting the programme. Some start exercising anyway (contamination), shrinking the difference, and some drop out. In a systematic review of 40 exercise oncology RCTs, contamination was reported in 7.1% of studies that offered controls an intervention after the study, and in none of the five that offered something both during and after it <a class="cite" href="#r2">[2]</a>.

<section class="b-box" aria-labelledby="gp1">
<span class="b-label">Good practice / poor practice</span>
<h3 id="gp1">Designing the comparison group</h3>
<div class="b-compare">
<div class="b-card poor"><h4>✗ Poor practice</h4><p>Illustrative example: a "usual care" group that is offered nothing and has no physical activity measured. Contamination goes unknown, frustrated participants drop out, and the true effect is diluted or distorted.</p></div>
<div class="b-card good"><h4>✓ Good practice</h4><p>A delayed intervention or attention-matched comparison, chosen deliberately for the question. Activity is measured in both arms so contamination can be quantified, and drop-out and its reasons are reported by arm <a class="cite" href="#r2">[2]</a>.</p></div>
</div>
</section>

Is that ethical when exercise is known to be safe and helpful <a class="cite" href="#r3">[3]</a>? Genuine uncertainty remains about survival, timing, dose and many populations, and that uncertainty justifies the trial. A delayed or enhanced usual care control respects participants and keeps the comparison fair.

## R and A: let chance decide, and keep it secret

Randomisation means each participant's group is decided by chance. Its main purpose is to prevent bias, so that the groups being compared don't differ in any systematic way <a class="cite" href="#r4">[4]</a>. If a clinician chose who got the exercise programme, even with the best intentions, they might pick people who seemed fitter or more motivated, and the programme would look better than it is.

Chance has a catch, though. In small trials, simple randomisation can produce groups that differ in size, or in important characteristics, purely by luck <a class="cite" href="#r5">[5]</a>. Try it below: our imaginary trial has an important prognostic factor, whether participants are currently having chemotherapy.

<figure class="b-sim" data-rand aria-labelledby="sim-cap">
<div class="sim-head">
<span class="b-label">Try it</span>
<h3>How balanced are your groups?</h3>
<p class="b-note">Choose a trial size and a randomisation method, then randomise. Half of the people recruited are having chemotherapy. Watch how evenly chance shares them out.</p>
</div>
<div class="sim-presets" role="group" aria-label="Randomisation method">
<button type="button" data-m="simple" aria-pressed="true">Simple randomisation</button>
<button type="button" data-m="strat" aria-pressed="false">Stratified blocks</button>
</div>
<div class="sim-ctrl">
<label><span>Participants in the trial</span><input type="range" min="20" max="400" step="20" value="60" aria-label="Participants in the trial"><output>60</output></label>
</div>
<div class="sim-run">
<button type="button" data-once>Randomise once</button>
<button type="button" data-many>Run 1,000 trials</button>
</div>
<div class="sim-out">
<p class="sim-row-t">One randomised trial</p>
<p class="sim-key"><i class="sw s4"></i>Having chemotherapy &nbsp; <i class="sw s3"></i>Not having chemotherapy<br>Numbers show group size · % having chemotherapy</p>
<div class="sim-row"><span class="sim-lab">Exercise</span><div class="sim-track" data-bar="e"></div><span class="sim-val" data-v="e"></span></div>
<div class="sim-row"><span class="sim-lab">Control</span><div class="sim-track" data-bar="c"></div><span class="sim-val" data-v="c"></span></div>
<p class="sim-read" aria-live="polite" data-read></p>
</div>
<noscript><p class="b-note">This interactive figure needs JavaScript. In short: with simple randomisation and 60 participants, about 45% of trials would have a gap of 10 percentage points or more between groups in the proportion having chemotherapy, by chance alone. With 400 participants, about 5% would. Stratified block randomisation keeps the gap close to zero at any size.</p></noscript>
<figcaption id="sim-cap"><strong>Figure 2.</strong> Chance imbalance under simple and stratified block randomisation. The default of 60 participants reflects the median size of randomised trials in one review of physical activity and pain in people with cancer <a class="cite" href="#r6">[6]</a>; all other values are illustrative. Stratified blocks here use blocks of four within each stratum. Original interactive by Edward N. Stanhope for the BEACON Blog.</figcaption>
</figure>

At 60 participants, a 10-point gap in chemotherapy between groups turns up in nearly half of simulated trials. That isn't bias, and it isn't a sign that randomisation failed. But it can still muddy the comparison, particularly when the imbalanced factor affects the outcome.

The fix belongs at the design stage. Stratified randomisation, with blocks within each stratum, keeps groups balanced on a few important prognostic factors <a class="cite" href="#r5">[5]</a>. Stratifying for too many factors adds complexity for little gain, and small fixed blocks can let staff who know past allocations guess the next one <a class="cite" href="#r5">[5]</a>.

That brings us to the second crab. Allocation concealment means no one recruiting participants can know or predict the next allocation. Allocating by clinic day, alternating, or keeping the list in an open spreadsheet all let a recruiter steer people, consciously or not.

In a landmark study of 250 trials from 33 meta-analyses, odds ratios were exaggerated by 41% on average in trials with inadequate concealment <a class="cite" href="#r7">[7]</a>. In exercise trials the recruiter often delivers the programme too, so a secure central or web-based system with varied block sizes keeps chance in charge.

<section class="b-box b-methods" aria-labelledby="ml1">
<span class="b-label">Methods lens</span>
<h3 id="ml1">Generating the allocation sequence: chance, not choice</h3>
<dl>
<dt>The principle</dt><dd>Allocation should be decided by an unpredictable random process. Restricted methods such as blocking and stratification can balance group sizes and key prognostic factors, at the cost of some predictability.</dd>
<dt>Why it matters here</dt><dd>Many exercise oncology trials are small <a class="cite" href="#r6">[6]</a>, and prognostic factors such as treatment phase strongly affect outcomes like fatigue and fitness. Chance imbalance is a real risk, and so is guessing allocations in open-label trials.</dd>
<dt>Landmark evidence</dt><dd>Schulz and Grimes's 2002 <em>Lancet</em> paper explains why simple randomisation can give disparate groups in small trials, and when blocking and stratification help <a class="cite" href="#r5">[5]</a>.</dd>
<dt>GCP note</dt><dd>ICH E6(R3), in effect since July 2025, expects trial processes such as randomisation and blinding to be designed in from the start and proportionate to risk <a class="cite" href="#r8">[8]</a>. ICH E9 sets out the statistical principles behind randomisation and stratification <a class="cite" href="#r9">[9]</a>. Both were written for medicines, but their principles are the expected standard for exercise trials too.</dd>
</dl>
</section>

## B is for blinding: who knows, and does it matter?

You can't hide from someone that they are doing resistance training, and the staff delivering it will know too. So blinding in exercise trials is about being specific: who else can be kept unaware, and for which outcomes does it matter most?

Outcome assessors can usually be blinded, and so can the statistician until the analysis plan is fixed, so that knowing the allocation can't nudge a borderline measurement or an analysis choice.

Self-reported outcomes are harder. A participant who knows they had the programme, and expects it to help, is also the person filling in the questionnaire. In a systematic review of 71 randomised trials of exercise and pain in people with cancer, all pain measures were self-reported, and measurement of the outcome was a risk-of-bias concern in 53% of papers <a class="cite" href="#r10">[10]</a>.

<section class="b-box" aria-labelledby="ds1">
<span class="b-label">What would you do?</span>
<h3 id="ds1">Choosing the primary outcome for an open-label exercise trial</h3>
<div class="b-scenario">Illustrative example: a trial randomises people having chemotherapy for breast cancer to supervised exercise or usual care. Participants and exercise staff know the allocations. An assessor who doesn't know the allocations will run the 12-week assessments. Which primary outcome would you choose?</div>
<details><summary>Option 1: patient-reported fatigue on a validated questionnaire</summary><div><strong>What this means:</strong> fatigue matters greatly to people affected by cancer, so this is a strong, patient-centred choice. But the blinded assessor protects very little here, because the participant, who knows their group, is effectively the assessor. Expectation and reporting bias remain. You can reduce them with an attention control, neutral wording in study materials, and a blinded statistician working to a pre-specified analysis plan, then interpret the result with that limitation in mind <a class="cite" href="#r10">[10]</a>.</div></details>
<details><summary>Option 2: cardiorespiratory fitness (peak oxygen uptake) on a cycle test</summary><div><strong>What this means:</strong> the blinded assessor now protects far more, and the measure is more objective. Some bias remains, because a maximal test depends on effort, and motivation may differ between groups, so pre-specified criteria for a maximal test help. The trade-off is relevance: fitness is important, but it's a step removed from how people feel day to day. There is no perfect answer, only a choice to justify openly in the protocol.</div></details>
</section>

## S is for sample size: big enough to tell?

Picture two trials that both find 10% of the exercise group and 20% of the control group have an outcome event. One has 20 participants, the other 2,000. The effect is identical, but the small trial's confidence interval fits both a large benefit and no effect. (These two trials are illustrative.)

Small trials are common in our field. In one systematic review, the median randomised trial of physical activity and pain in people with cancer had 60 participants <a class="cite" href="#r6">[6]</a>. As Altman and Bland put it, a non-significant result usually shows an absence of evidence of a difference, not evidence of no difference <a class="cite" href="#r11">[11]</a>.

Small trials still have a job as pilot and feasibility studies. The CONSORT extension for these trials asks authors to report prespecified criteria for deciding whether and how to proceed <a class="cite" href="#r12">[12]</a>. For a definitive trial, the fix comes before recruitment: a sample size based on the smallest difference that matters to people affected by cancer, the expected variation and the expected drop-out.

## Evidence in action: how often do the crabs bite?

Plinsinga and colleagues assessed 74 papers from 71 randomised trials of exercise and pain in people with cancer, using the RoB 2 risk-of-bias tool <a class="cite" href="#r10">[10]</a>. Just over half (52%) were at high risk of bias, and only 11 (15%) at low risk. The domains of most concern were selection of the reported result (57%) and measurement of the outcome (53%) <a class="cite" href="#r10">[10]</a>.

This is one outcome in one review, but many of these concerns trace back to design decisions. More trials designed the same way wouldn't change the picture; better-designed ones would.

<section class="b-box" aria-labelledby="gp2">
<span class="b-label">Good practice / poor practice</span>
<h3 id="gp2">Describing how chance, not choice, formed the groups</h3>
<div class="b-compare">
<div class="b-card poor"><h4>✗ Poor practice</h4><p>Illustrative example: "Participants were randomised to exercise or usual care." Nothing says how the sequence was generated, who held it, or who was blinded. Readers can't tell whether the crabs were caught, and a risk-of-bias review has to rate it as uncertain at best.</p></div>
<div class="b-card good"><h4>✓ Good practice</h4><p>The PACT trial of exercise during breast cancer treatment reported concealed, computer-generated 1:1 randomisation, stratified by age, adjuvant treatment, use of a tissue expander and hospital. Participants couldn't be blinded, so outcomes were assessed by researchers not involved with them <a class="cite" href="#r13">[13]</a>. CONSORT 2025 asks every trial to report the concealment mechanism and who was blinded <a class="cite" href="#r14">[14]</a>.</p></div>
</div>
</section>

## Beyond the crabs: run it as fairly as you designed it

Catching the crabs gives a fair start. Keeping the trial fair takes three more habits.

**Analyse people in the groups they were randomised to.** Intention-to-treat analysis protects the balance randomisation created; an "adherers only" analysis can't. In a landmark survey of 1997 trials in four major journals, only 48% of reports mentioned intention to treat, and three-quarters of those had missing primary outcome data, generally handled inadequately <a class="cite" href="#r15">[15]</a>.

**Report what people actually did.** In a review of 107 exercise RCTs in cancers other than breast and prostate, only 32% applied progression, and only 7% fully reported adherence to the frequency, intensity, time and type (FITT) prescription <a class="cite" href="#r16">[16]</a>. The 16-item CERT checklist sets out what to report <a class="cite" href="#r17">[17]</a>.

**Treat safety as part of the fair test.** In a review of 129 controlled trials (12,044 participants) during systemic anticancer treatment, serious adverse events were more common with exercise in the 10 trials that reported them (risk ratio 1.87, 95% CI 1.47 to 2.39), with very low certainty <a class="cite" href="#r18">[18]</a>. That doesn't show exercise causes serious harm, only that we can't yet be confident either way. Define harms in the protocol and record them the same way in both arms, as ICH E6(R3) expects <a class="cite" href="#r8">[8]</a>.

Finally, know your question: whether exercise *can* work under ideal conditions (explanatory) or *does* work in routine care (pragmatic). PRECIS-2 helps teams place a trial on nine domains between the two <a class="cite" href="#r19">[19]</a>.

<section class="b-box" aria-labelledby="kc1">
<span class="b-label">Check your understanding</span>
<h3 id="kc1">Question 1. A trial uses a computer-generated random list, but the physiotherapist who recruits participants keeps it in a shared spreadsheet and can see the next allocation. Which crab is nipping?</h3>
<p class="b-note">Choose an answer to see the feedback.</p>
<details><summary>A. Randomisation: the sequence isn't random</summary><div><span class="b-incorrect">Not quite.</span> The sequence itself is random. The problem is what happens between the list and the participant.</div></details>
<details><summary>B. Allocation concealment: the next allocation can be foreseen</summary><div><span class="b-correct">Correct.</span> If the recruiter can see what's coming, they can influence who is enrolled next, consciously or not. A random sequence only protects against bias if it is concealed until each person is enrolled <a class="cite" href="#r4">[4]</a>.</div></details>
<details><summary>C. Blinding: the physiotherapist knows the groups</summary><div><span class="b-incorrect">Not quite.</span> Blinding is about who knows the allocation after it has been made. Here the problem arises before enrolment, so it is concealment.</div></details>
<h3>Question 2. A pilot trial of 30 people finds no statistically significant difference in fatigue between exercise and usual care. What is the most defensible conclusion?</h3>
<details><summary>A. Exercise doesn't help fatigue in this population</summary><div><span class="b-incorrect">Not quite.</span> A small trial can easily miss a real effect. A non-significant result is not evidence of no effect <a class="cite" href="#r11">[11]</a>.</div></details>
<details><summary>B. The trial was too small to tell, and wasn't designed to test effectiveness</summary><div><span class="b-correct">Correct.</span> This is an absence of evidence, not evidence of absence <a class="cite" href="#r11">[11]</a>. A pilot's job is to test whether a full trial is feasible, and its effect estimates are imprecise.</div></details>
<details><summary>C. The result should not be published</summary><div><span class="b-incorrect">Not quite.</span> Publishing it, with its feasibility findings and an honest account of its imprecision, helps the next trial get its design right.</div></details>
<h3>Question 3. In a 40-person randomised trial, more people in the exercise group are having chemotherapy, by chance. What should the team have done, or do now?</h3>
<details><summary>A. Move some participants between groups to rebalance them</summary><div><span class="b-incorrect">Not quite.</span> Reassigning people replaces chance with choice and undoes the protection randomisation gives.</div></details>
<details><summary>B. Leave out the extra chemotherapy participants from the analysis</summary><div><span class="b-incorrect">Not quite.</span> Excluding randomised participants breaks the comparison randomisation created, and can introduce bias of its own.</div></details>
<details><summary>C. Stratify by chemotherapy at the design stage, and pre-specify adjustment for it in the analysis plan</summary><div><span class="b-correct">Correct.</span> Chance imbalance is expected in small trials. Stratified randomisation prevents it on factors you know matter <a class="cite" href="#r5">[5]</a>, and a pre-specified adjusted analysis handles what remains <a class="cite" href="#r9">[9]</a>.</div></details>
</section>

## What this means in practice

- **If you design trials:** go through the five CRABS before you write the protocol. Choose a control that answers your question and measure activity in both arms, generate and conceal the sequence independently, stratify on a few key factors, blind everyone you can, and base the sample size on a difference that matters.
- **If you read or review trials:** look for each crab in the methods, then check the analysis, adherence and harms.
- **If you are a clinician or exercise professional:** a striking result from a small, open-label trial with self-reported outcomes is a promising signal, not settled evidence.
- **If you are affected by cancer:** when you see a headline about exercise, it's reasonable to ask "compared with what?". You can also help shape these decisions, from which outcomes matter most to what a fair comparison group would be.

<p class="caution">This post discusses research design and is not individual medical advice. If you are affected by cancer and thinking about starting a new exercise programme, talk to your care team first.</p>

**Funding and competing interests.** BEACON is unfunded. I am a researcher active in exercise oncology, and my views are shaped by my educational, clinical and research experience.

## References

1. <span id="r1"></span>Courneya KS, Vardy JL, O'Callaghan CJ, Gill S, Friedenreich CM, Wong RKS, et al. Structured exercise after adjuvant chemotherapy for colon cancer. *N Engl J Med*. 2025;393(1):13-25. [doi:10.1056/NEJMoa2502760](https://doi.org/10.1056/NEJMoa2502760) 🔒 Subscription
2. <span id="r2"></span>Steins Bisschop CN, Courneya KS, Velthuis MJ, Monninkhof EM, Jones LW, Friedenreich C, et al. Control group design, contamination and drop-out in exercise oncology trials: a systematic review. *PLoS One*. 2015;10(3):e0120996. [doi:10.1371/journal.pone.0120996](https://doi.org/10.1371/journal.pone.0120996) 🔓 Open access
3. <span id="r3"></span>Campbell KL, Winters-Stone KM, Wiskemann J, May AM, Schwartz AL, Courneya KS, et al. Exercise guidelines for cancer survivors: consensus statement from international multidisciplinary roundtable. *Med Sci Sports Exerc*. 2019;51(11):2375-90. [doi:10.1249/MSS.0000000000002116](https://doi.org/10.1249/MSS.0000000000002116) 🔓 Free author manuscript: [PMC8576825](https://pmc.ncbi.nlm.nih.gov/articles/PMC8576825)
4. <span id="r4"></span>Altman DG, Bland JM. Treatment allocation in controlled trials: why randomise? *BMJ*. 1999;318(7192):1209. [doi:10.1136/bmj.318.7192.1209](https://doi.org/10.1136/bmj.318.7192.1209) 🔓 Free full text: [PMC1115595](https://pmc.ncbi.nlm.nih.gov/articles/PMC1115595)
5. <span id="r5"></span>Schulz KF, Grimes DA. Generation of allocation sequences in randomised trials: chance, not choice. *Lancet*. 2002;359(9305):515-9. [doi:10.1016/S0140-6736(02)07683-3](https://doi.org/10.1016/S0140-6736(02)07683-3) 🔒 Subscription (landmark paper)
6. <span id="r6"></span>Peters M, Butson G, Mizrahi D, Denehy L, Lynch BM, Swain CTV. Physical activity and pain in people with cancer: a systematic review and meta-analysis. *Support Care Cancer*. 2024;32(3):145. [doi:10.1007/s00520-024-08343-3](https://doi.org/10.1007/s00520-024-08343-3) 🔓 Open access: [PMC10847204](https://pmc.ncbi.nlm.nih.gov/articles/PMC10847204)
7. <span id="r7"></span>Schulz KF, Chalmers I, Hayes RJ, Altman DG. Empirical evidence of bias: dimensions of methodological quality associated with estimates of treatment effects in controlled trials. *JAMA*. 1995;273(5):408-12. [doi:10.1001/jama.1995.03520290060030](https://doi.org/10.1001/jama.1995.03520290060030) 🔒 Subscription (landmark paper)
8. <span id="r8"></span>International Council for Harmonisation. ICH E6(R3) Guideline for good clinical practice: principles and Annex 1. Effective 23 July 2025. [European Medicines Agency](https://www.ema.europa.eu/en/scientific-guidelines/ich-e6-good-clinical-practice) 🔓 Open access
9. <span id="r9"></span>International Council for Harmonisation. ICH E9 Statistical principles for clinical trials (CPMP/ICH/363/96). Effective 1 September 1998. [European Medicines Agency](https://www.ema.europa.eu/en/ich-e9-statistical-principles-clinical-trials-scientific-guideline) 🔓 Open access
10. <span id="r10"></span>Plinsinga ML, Singh B, Rose GL, Clifford B, Bailey TG, Spence RR, et al. The effect of exercise on pain in people with cancer: a systematic review with meta-analysis. *Sports Med*. 2023;53(9):1737-52. [doi:10.1007/s40279-023-01862-9](https://doi.org/10.1007/s40279-023-01862-9) 🔓 Open access: [PMC10432370](https://pmc.ncbi.nlm.nih.gov/articles/PMC10432370)
11. <span id="r11"></span>Altman DG, Bland JM. Absence of evidence is not evidence of absence. *BMJ*. 1995;311(7003):485. [doi:10.1136/bmj.311.7003.485](https://doi.org/10.1136/bmj.311.7003.485) 🔓 Free full text: [PMC2550545](https://pmc.ncbi.nlm.nih.gov/articles/PMC2550545)
12. <span id="r12"></span>Eldridge SM, Chan CL, Campbell MJ, Bond CM, Hopewell S, Thabane L, et al. CONSORT 2010 statement: extension to randomised pilot and feasibility trials. *BMJ*. 2016;355:i5239. [doi:10.1136/bmj.i5239](https://doi.org/10.1136/bmj.i5239) 🔓 Open access
13. <span id="r13"></span>Travier N, Velthuis MJ, Steins Bisschop CN, van den Buijs B, Monninkhof EM, Backx F, et al. Effects of an 18-week exercise programme started early during breast cancer treatment: a randomised controlled trial. *BMC Med*. 2015;13:121. [doi:10.1186/s12916-015-0362-z](https://doi.org/10.1186/s12916-015-0362-z) 🔓 Open access
14. <span id="r14"></span>Hopewell S, Chan AW, Collins GS, Hróbjartsson A, Moher D, Schulz KF, et al. CONSORT 2025 statement: updated guideline for reporting randomised trials. *PLoS Med*. 2025;22(4):e1004587. [doi:10.1371/journal.pmed.1004587](https://doi.org/10.1371/journal.pmed.1004587) 🔓 Open access: [PMC11996237](https://pmc.ncbi.nlm.nih.gov/articles/PMC11996237)
15. <span id="r15"></span>Hollis S, Campbell F. What is meant by intention to treat analysis? Survey of published randomised controlled trials. *BMJ*. 1999;319(7211):670-4. [doi:10.1136/bmj.319.7211.670](https://doi.org/10.1136/bmj.319.7211.670) 🔓 Free full text: [PMC28218](https://pmc.ncbi.nlm.nih.gov/articles/PMC28218) (landmark paper)
16. <span id="r16"></span>Bland KA, Neil-Sztramko SE, Zadravec K, Medysky ME, Kong J, Winters-Stone KM, et al. Attention to principles of exercise training: an updated systematic review of randomized controlled trials in cancers other than breast and prostate. *BMC Cancer*. 2021;21:1179. [doi:10.1186/s12885-021-08701-y](https://doi.org/10.1186/s12885-021-08701-y) 🔓 Open access
17. <span id="r17"></span>Slade SC, Dionne CE, Underwood M, Buchbinder R. Consensus on Exercise Reporting Template (CERT): explanation and elaboration statement. *Br J Sports Med*. 2016;50(23):1428-37. [doi:10.1136/bjsports-2016-096651](https://doi.org/10.1136/bjsports-2016-096651) 🔓 Open access
18. <span id="r18"></span>Thomsen SN, Lahart IM, Thomsen LM, Fridh MK, Larsen A, Mau-Sørensen M, et al. Harms of exercise training in patients with cancer undergoing systemic treatment: a systematic review and meta-analysis of published and unpublished controlled trials. *EClinicalMedicine*. 2023;59:101937. [doi:10.1016/j.eclinm.2023.101937](https://doi.org/10.1016/j.eclinm.2023.101937) 🔓 Open access
19. <span id="r19"></span>Loudon K, Treweek S, Sullivan F, Donnan P, Thorpe KE, Zwarenstein M. The PRECIS-2 tool: designing trials that are fit for purpose. *BMJ*. 2015;350:h2147. [doi:10.1136/bmj.h2147](https://doi.org/10.1136/bmj.h2147) 🔓 Open access

🔓 Open access · 🔒 Subscription. Open versions are linked where available.

## Further reading

- [CONSORT 2025 statement](https://doi.org/10.1371/journal.pmed.1004587): the current checklist for reporting randomised trials, including randomisation, concealment and blinding
- [Altman and Bland, "Treatment allocation in controlled trials: why randomise?"](https://pmc.ncbi.nlm.nih.gov/articles/PMC1115595): a one-page classic, free to read
- [PRECIS-2](https://www.precis-2.org/): the online tool for planning where your trial sits between explanatory and pragmatic
- [EQUATOR Network](https://www.equator-network.org/): reporting guidelines for every stage of research, including SPIRIT, CERT and TIDieR

</div>

<script>
{
document.querySelectorAll('[data-rand]').forEach(sim => {
const range=sim.querySelector('input[type=range]'), out=range.nextElementSibling, mbtns=[...sim.querySelectorAll('[data-m]')];
let method='simple';
const shuffle=a=>{for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const trial=n=>{
const chemo=Array.from({length:n},()=>Math.random()<0.5);
const arm=new Array(n);
if(method==='simple'){for(let i=0;i<n;i++)arm[i]=Math.random()<0.5}
else{const q={true:[],false:[]};for(let i=0;i<n;i++){const s=String(chemo[i]);if(!q[s].length)q[s]=shuffle([1,1,0,0]);arm[i]=q[s].pop()===1}}
let ne=0,ce=0,nc=0,cc=0;
for(let i=0;i<n;i++){if(arm[i]){ne++;if(chemo[i])ce++}else{nc++;if(chemo[i])cc++}}
const pe=ne?ce/ne*100:0, pc=nc?cc/nc*100:0;
return {ne,ce,nc,cc,pe,pc,gap:(ne&&nc)?Math.abs(pe-pc):100};
};
const bar=(k,n,c,N)=>{sim.querySelector(`[data-bar="${k}"]`).innerHTML=`<i class="s4" style="width:${c/N*100}%"></i><i class="s3" style="width:${(n-c)/N*100}%"></i>`;sim.querySelector(`[data-v="${k}"]`).textContent=`${n} · ${Math.round(n?c/n*100:0)}%`};
const once=()=>{
const N=+range.value; out.textContent=N; const r=trial(N);
const scale=Math.max(r.ne,r.nc,1)*1.1;
bar('e',r.ne,r.ce,scale); bar('c',r.nc,r.cc,scale);
sim.querySelector('[data-read]').innerHTML=`Groups of <strong>${r.ne}</strong> and <strong>${r.nc}</strong>. ${Math.round(r.pe)}% versus ${Math.round(r.pc)}% are having chemotherapy: a gap of <strong>${Math.round(r.gap)} percentage points</strong>${method==='simple'?', by chance alone':''}.`;
};
const many=()=>{
const N=+range.value; out.textContent=N; let big=0;
for(let t=0;t<1000;t++){if(trial(N).gap>=10)big++}
sim.querySelector('[data-read]').innerHTML=`Across 1,000 simulated trials of ${N} people using ${method==='simple'?'simple randomisation':'stratified blocks'}, <strong>${big}</strong> (${(big/10).toFixed(1)}%) had a gap of 10 percentage points or more in the proportion having chemotherapy.`;
};
range.addEventListener('input',()=>{out.textContent=range.value});
range.addEventListener('change',once);
mbtns.forEach(b=>b.addEventListener('click',()=>{method=b.dataset.m;mbtns.forEach(o=>o.setAttribute('aria-pressed',String(o===b)));once()}));
sim.querySelector('[data-once]').addEventListener('click',once);
sim.querySelector('[data-many]').addEventListener('click',many);
once();
});
}
</script>

---
title: "Does your trial have methodological CRABS?"
subtitle: "Control groups, randomisation, allocation concealment, blinding and sample size"
summary: "Control group, randomisation, allocation concealment, blinding and sample size: five methodological CRABS, each guarding against a different way of fooling ourselves. What they mean for exercise oncology, with a simulator and appraisal tasks."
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
draft: false
image:
  caption: "A lighthouse beam shines across the words 'the BEACON Blog: Does your trial have methodological CRABS? Control group, Randomisation, Allocation concealment, Blinding, Sample size', with a crab on the shore. Original illustration by Edward N. Stanhope for the BEACON Blog."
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
.beacon .b-caveat{border-left-color:#8FA3B8;background:#fff}
.beacon .b-caveat .b-label{background:#5B6B7C}
.beacon .b-caveat p{margin:0}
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
.beacon figure.b-fig1 img{max-width:640px;margin:0 auto}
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
.ctl-q{margin:0 0 8px!important}
.ctl-list{list-style:none;padding:0;margin:0 0 12px}
.ctl-list li{margin:2px 0;padding-left:1.6em;position:relative;font-size:.95em}
.ctl-list li::before{position:absolute;left:0;font-weight:700}
.ctl-list li.y::before{content:"✓";color:var(--b-good)}
.ctl-list li.p::before{content:"~";color:var(--b-amber)}
.ctl-list li.n::before{content:"✗";color:var(--b-poor)}
.ctl-row{grid-template-columns:7.5em minmax(0,1fr) 5.2em}
@media(max-width:600px){.ctl-row{grid-template-columns:5.8em minmax(0,1fr) 4.6em}}
.beacon .sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
.sim-presets button strong{margin-right:.15em}
.cr-panel{padding:2px 0}
.cr-count{margin:0 0 8px!important;font-size:1.05em;color:var(--b-navy)}
.cr-dots{display:flex;gap:10px;margin:0 0 10px}
.cr-dot{display:block;width:26px;height:26px;border-radius:50%;border:2.5px solid var(--b-teal);background:#fff}
.cr-dot.on{background:var(--b-teal)}
.cr-what,.cr-ex{margin:0 0 6px!important;font-size:.95em}
</style>

<div class="beacon">

Nobody wants to discover they have crabs. In trials, though, the methodological kind are exactly what you want, and finding out too late that they're missing is far more uncomfortable.

There are five of them, and they spell CRABS: **C**ontrol group, **R**andomisation, **A**llocation concealment, **B**linding and **S**ample size (Figure 1). Each guards against a different source of bias or error that can mislead a trial's findings. And each has to be built in before the first participant is recruited, because no sophisticated analysis can correct for it afterwards.

In the REACT trial, 277 people who had finished chemotherapy were randomised to high-intensity or lower-intensity exercise, or to a wait-list control <a class="cite" href="#r1">[1]</a>. An independent research assistant generated the stratified sequence, which was concealed from clinical and research staff, fitness was tested by blinded assessors, and recruitment almost exactly matched the 280 the sample size calculation required <a class="cite" href="#r1">[1]</a>. So that's what having crabs looks like, and for once it's something to be proud of.


<figure class="b-fig1">
<img src="figure1-crabs.png" alt="Lighthouse beam lighting a crab above five panels: control group, randomisation, allocation concealment, blinding, sample size" width="1200" height="613" loading="lazy">
<figcaption><strong>Figure 1.</strong> The five methodological CRABS. <strong>C</strong>: compared with what? <strong>R</strong>: chance, not choice, forms the groups. <strong>A</strong>: no one can foresee the next allocation. <strong>B</strong>: expectations don't shape care, measurement or analysis. <strong>S</strong>: big enough that chance can't fool us. Image by Edward N. Stanhope for the BEACON Blog.</figcaption>
</figure>

<div class="b-box b-takeaway" role="note" aria-label="Key takeaway">
<span class="b-label">Key takeaway</span>
<p>Whether a trial can be trusted is mostly decided before the first participant is randomised. Each CRAB protects against a different threat, so consider each one carefully at the design stage, because once the data are in, no analysis can fully correct for their absence.</p>
</div>

## C is for control group, or compared with what?

Imagine a group of people with cancer who join a 12-week exercise trial after chemotherapy and whose fatigue scores improve by a third. It is natural for people to want to credit the exercise, but fatigue, among other symptoms, often eases on its own once treatment ends. Timing also plays a part, because people may be most interested in joining a trial when their symptoms are at their worst, so their scores are likely to drift back towards average anyway, a phenomenon known as regression to the mean. Even the attention that comes with taking part in a trial can change how people feel and what they report.

This is why a concurrent control group is necessary. Without one, there is no way to separate the effect of the programme from everything else that changes over the same weeks <a class="cite" href="#r2">[2]</a>. A control group recruited at the same time, from the same population and measured in the same way experiences natural recovery, regression to the mean and the effects of taking part just as the exercise group does. The difference between the groups is then our best estimate of what the programme itself added, which comparisons with past patients or published norms can't give us.

However, choosing the right comparison matters too. In a drug trial, the comparison is often a placebo, an identical-looking inert treatment that lets everyone stay blinded <a class="cite" href="#r2">[2]</a>. Exercise rarely has a true placebo, because people always know whether they are exercising. So the control group might receive usual care, an attention control (such as stretching), a delayed intervention or an active comparator.

Each answers a different question, so the choice should be carefully considered and deliberate. The more the control group receives in contact, attention or activity of its own, the more of the programme's general benefits it shares, and the smaller the difference left to detect. In one meta-analysis, the average effect of exercise on fatigue was smaller against controls matched for time, attention or education than against usual care or wait-list controls <a class="cite" href="#r3">[3]</a>. A smaller expected difference needs a larger trial, as Figure 2 shows.

<figure class="b-sim" data-ctl aria-labelledby="ctl-cap">
<div class="sim-head">
<span class="b-label">Try it</span>
<h3>What does your control group cost?</h3>
<p class="b-note">Choose a control group. See what it accounts for, how big a difference you might then expect, and how many participants you would need to detect it.</p>
</div>
<div class="sim-presets" role="group" aria-label="Type of control group">
<button type="button" data-c="0" aria-pressed="false">No control group</button>
<button type="button" data-c="1" aria-pressed="true">Usual care</button>
<button type="button" data-c="2" aria-pressed="false">Delayed intervention</button>
<button type="button" data-c="3" aria-pressed="false">Attention control</button>
<button type="button" data-c="4" aria-pressed="false">Placebo</button>
<button type="button" data-c="5" aria-pressed="false">Active comparator</button>
</div>
<div class="sim-out">
<p class="sim-row-t" data-ctl-title></p>
<p class="ctl-q" data-ctl-q></p>
<ul class="ctl-list" data-ctl-list aria-label="Influences the control group accounts for"></ul>
<div class="sim-row ctl-row"><span class="sim-lab">Expected difference</span><div class="sim-track"><i data-ctl-bar="d" style="background:var(--b-teal)"></i></div><span class="sim-val" data-ctl-v="d"></span></div>
<div class="sim-row ctl-row"><span class="sim-lab">Participants needed</span><div class="sim-track"><i data-ctl-bar="n" style="background:var(--b-navy)"></i></div><span class="sim-val" data-ctl-v="n"></span></div>
<p class="sim-read" aria-live="polite" data-ctl-read></p>
</div>
<noscript><p class="b-note">This interactive figure needs JavaScript. In short, using average effects on cancer-related fatigue, a trial against usual care or a delayed intervention (0.32) needs about 308 participants in total, against an attention control (0.22) about 650, and against an active comparator (0.18) about 970, for 80% power at a two-sided 5% significance level. There is no reliable estimate for a true exercise placebo. With no control group, the programme's effect cannot be separated from natural recovery, regression to the mean or the effects of taking part.</p></noscript>
<figcaption id="ctl-cap"><strong>Figure 2.</strong> How the choice of control group changes the question, the expected difference between groups and the sample size. Control types follow ICH E10, including its placebo, no-treatment, active and external controls <a class="cite" href="#r2">[2]</a>. Expected differences are standardised effects on cancer-related fatigue. The usual care, delayed intervention and attention control values are average effects from a meta-analysis of exercise trials <a class="cite" href="#r3">[3]</a>. The active comparator value is the difference between supervised and unsupervised exercise in an individual patient data meta-analysis, an indirect comparison <a class="cite" href="#r4">[4]</a>. These are illustrative of a typical fatigue trial, so a real calculation should use its own outcome, population and smallest difference that matters to people with cancer. Sample sizes are totals for 80% power at a two-sided 5% significance level, using the normal approximation for comparing two means. Original interactive by Edward N. Stanhope for the BEACON Blog.</figcaption>
</figure>


People with cancer may also be aware that they have been assigned to the control group, and some start exercising anyway, known as contamination, which narrows the difference between groups further. Offering the control group something of value can reduce this risk. A systematic review of 40 exercise oncology randomised trials found contamination in 7.1% of trials that offered the control group the exercise programme or exercise advice once the trial ended, and in none of the five trials that also offered something during the trial, such as education sessions or telephone contact <a class="cite" href="#r5">[5]</a>. Others in the control group may be disappointed and drop out, which reduces the sample size and can leave the remaining groups less comparable than randomisation made them, although drop-out was also lower when controls were offered something during and after the trial <a class="cite" href="#r5">[5]</a>.

<div class="b-box b-caveat" role="note" aria-label="More on control groups">
<span class="b-label">More on control groups</span>
<p>A future post on the BEACON Blog will explore control groups in greater depth, including how to choose between usual care, wait-list, attention and active comparators, and how to limit contamination.</p>
</div>

## R and A: let chance decide, and keep it secret

In a randomised trial, chance decides which group each participant joins, not the researcher, the clinician or the participant themselves. This matters because it prevents bias, so that the groups being compared don't differ in any systematic way at the start of the trial <a class="cite" href="#r6">[6]</a>. Even with the best intentions, a researcher or clinician choosing who receives the exercise intervention might pick people who seem fitter or more motivated, and participants choosing for themselves might sort themselves the same way, because those most motivated to be active are more likely to choose the exercise intervention. Either way, the intervention would then look better than it really is.

Simple randomisation can produce groups that differ in size, or in important characteristics, purely by chance, especially in small trials <a class="cite" href="#r7">[7]</a>. There is no fixed cut-off. One classic statistical analysis found that a meaningful difference in group sizes becomes extremely unlikely once a trial has 200 or more participants, and advised checking the risk in smaller trials <a class="cite" href="#r8">[8]</a>. With a median of 60 participants, many exercise oncology trials sit well below that <a class="cite" href="#r9">[9]</a>.

Take a hypothetical trial in which an important prognostic factor is whether people with cancer are currently having chemotherapy.

<div class="b-box b-caveat" role="note" aria-label="Definition">
<span class="b-label">Definition</span>
<p><strong>Prognostic factor.</strong> A characteristic that influences how participants are likely to fare, whichever group they join.</p>
</div>

With 60 participants, simple randomisation leaves a gap of 10 percentage points or more in chemotherapy between the groups in nearly half of simulated trials. This chance imbalance isn't bias and doesn't mean randomisation has failed, but because chemotherapy can affect outcomes such as fatigue and fitness, some of the difference between groups may then reflect chemotherapy rather than the exercise intervention.

Chance imbalance can be planned for at the design stage. Restricted methods such as stratified block randomisation, which runs small blocks within each level of an important factor, keep the groups balanced on a few key prognostic factors <a class="cite" href="#r10">[10]</a>. Choosing only a handful of factors keeps the scheme simple, and varying the block size stops staff who know past allocations from guessing the next one <a class="cite" href="#r10">[10]</a>. Figure 3 lets you compare this with simple randomisation.

<figure class="b-sim" data-rand aria-labelledby="sim-cap">
<div class="sim-head">
<span class="b-label">Try it</span>
<h3>How balanced are your groups?</h3>
<p class="b-note">Choose a trial size and a randomisation method, then randomise. Half of the people recruited are having chemotherapy. Watch how evenly chance shares them out.</p>
</div>
<div class="sim-presets" role="group" aria-label="Randomisation method">
<button type="button" data-m="simple" aria-pressed="true">Simple randomisation</button>
<button type="button" data-m="stratblock" aria-pressed="false">Stratified blocks</button>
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
<noscript><p class="b-note">This interactive figure needs JavaScript. In short, with simple randomisation and 60 participants, about 45% of trials would have a gap of 10 percentage points or more between groups in the proportion having chemotherapy, by chance alone. With 400 participants, about 5% would. Stratified block randomisation keeps the gap close to zero at any size.</p></noscript>
<figcaption id="sim-cap"><strong>Figure 3.</strong> Chance imbalance under simple and stratified block randomisation. The default of 60 participants reflects the median size of randomised trials in one review of physical activity and pain in people with cancer <a class="cite" href="#r9">[9]</a>; all other values are illustrative. Stratified blocks here use blocks of four within each level of chemotherapy. The block size is kept fixed for clarity, although real trials often vary it. Original interactive by Edward N. Stanhope for the BEACON Blog.</figcaption>
</figure>


Any randomisation strategy only works if the allocation sequence also stays concealed. Allocation concealment means no one recruiting participants can know or predict the next allocation. Allocating by clinic day, alternating, or keeping the list in an open spreadsheet all let a recruiter steer people, consciously or not, toward a particular arm. Concealment happens before anyone is allocated, so unlike blinding, it is possible even when the programme itself can't be hidden.

In a landmark study of 250 trials from 33 meta-analyses, odds ratios were exaggerated by 41% on average in trials with inadequate concealment <a class="cite" href="#r11">[11]</a>. In some exercise trials, the person who recruits participants may also deliver the exercise intervention, so a secure central or web-based randomisation system, ideally with varied block sizes, helps keep each allocation hidden until the participant is enrolled.

<section class="b-box b-methods" aria-labelledby="ml1">
<span class="b-label">Methods lens</span>
<h3 id="ml1">Generating the allocation sequence: chance, not choice</h3>
<dl>
<dt>The principle</dt><dd>Allocation should be decided by an unpredictable random process. Restricted methods such as blocking and stratification can balance group sizes and key prognostic factors, at the cost of some predictability.</dd>
<dt>Why it matters here</dt><dd>Many exercise oncology trials are small <a class="cite" href="#r9">[9]</a>, and prognostic factors such as treatment phase strongly affect outcomes. Chance imbalance is a real risk, and so is guessing allocations in open-label trials.</dd>
<dt>Landmark evidence</dt><dd>Schulz and Grimes's 2002 <em>Lancet</em> paper explains why simple randomisation can give disparate groups in small trials, and when blocking and stratification help <a class="cite" href="#r10">[10]</a>.</dd>
<dt>GCP note</dt><dd>ICH E6(R3), in effect since July 2025, expects trial processes such as randomisation and blinding to be designed in from the start and proportionate to risk <a class="cite" href="#r12">[12]</a>. ICH E9 sets out the statistical principles behind randomisation and stratification <a class="cite" href="#r13">[13]</a>. Both were written for medicines, but their principles are the expected standard for exercise trials too.</dd>
</dl>
</section>

<div class="b-box b-caveat" role="note" aria-label="More on randomisation and allocation concealment">
<span class="b-label">More on randomisation and allocation concealment</span>
<p>Future posts on the BEACON Blog will explore randomisation and allocation concealment in greater depth, including simple, block, stratified, stratified block and minimisation methods, and practical ways to keep each allocation hidden until a participant is enrolled.</p>
</div>

## B is for blinding: who knows, and does it matter?

You can't hide from someone that they are exercising, and the staff delivering the exercise intervention will know too. So blinding in exercise trials is about being specific about who else can be kept unaware of treatment allocation, and for which outcomes it matters most.

Even when participants and exercise staff know the allocation, others in the trial can usually be kept blind to it. Outcome assessors who work separately from the exercise team, data managers and the trial statistician can all be blinded. When full blinding isn't possible, ICH E9 recommends that assessments are made by staff who aren't involved in delivering the intervention and who remain unaware of the allocation <a class="cite" href="#r13">[13]</a>.

A few simple steps make this work in practice. Participants can be asked not to mention their group at assessments, the data can be analysed with coded group labels, and the statistical analysis plan can be finalised before the blind is broken <a class="cite" href="#r13">[13]</a>. This matters because knowing the allocation can influence how a borderline measurement is recorded or how the data are analysed, and a systematic review of trials that used both blinded and non-blinded assessors found that non-blinded assessors exaggerated effect sizes on subjective measurement scales by 68% on average, although the estimate was imprecise <a class="cite" href="#r14">[14]</a>.

It helps to separate two kinds of outcome. Subjective outcomes, sometimes called soft endpoints, such as fatigue, pain and quality of life, rely on someone's judgement, usually the participant's own. Objective outcomes, or hard endpoints, such as hospital admissions or survival, depend far less on anyone's judgement, and performance tests such as peak oxygen uptake or strength sit in between, because they are measured objectively but still depend on effort.

Subjective outcomes often capture what matters most to people with cancer, and they have an important place in exercise trials. They are, though, more susceptible to bias, particularly when self-reported, because a participant who knows they had the exercise intervention, and expects it to help, is also the person filling in the questionnaire. In a systematic review of 71 randomised trials of exercise and pain in people with cancer, all pain measures were self-reported, and measurement of the outcome was a risk-of-bias concern in 53% of papers <a class="cite" href="#r15">[15]</a>. This is why blinding matters most for subjective outcomes.

<section class="b-box" aria-labelledby="ds1">
<span class="b-label">What would you do?</span>
<h3 id="ds1">Choosing the primary outcome for an open-label exercise trial</h3>
<div class="b-scenario">Illustrative example. A trial randomises people having chemotherapy for breast cancer to supervised exercise or usual care. Participants and exercise staff know the allocations, and an assessor who doesn't know them will run the 12-week assessments. Would you choose a subjective or an objective primary outcome?</div>
<details><summary>Option 1, a subjective outcome. Patient-reported fatigue on a validated questionnaire</summary><div><strong>What this means.</strong> Fatigue matters greatly to people with cancer, so this is a strong, patient-centred choice. But the blinded assessor protects very little here, because the participant, who knows their group, is effectively the assessor, so expectation and reporting bias remain. An attention control, neutral wording in trial materials and a blinded statistician working to a pre-specified analysis plan can reduce them. Interpret the result with that limitation in mind.</div></details>
<details><summary>Option 2, an objective outcome. Peak oxygen uptake on a cycle test</summary><div><strong>What this means.</strong> The blinded assessor now protects far more, because the result depends less on anyone's judgement. Some bias remains, because a maximal test depends on effort and motivation may differ between groups, so pre-specified criteria for a maximal test help. The trade-off is relevance, as fitness is important but a step removed from how people feel day to day. There is no perfect answer, only a choice to justify openly in the protocol.</div></details>
</section>

<div class="b-box b-caveat" role="note" aria-label="More on blinding">
<span class="b-label">More on blinding</span>
<p>A future post on the BEACON Blog will explore blinding in greater depth, including who can be blinded in exercise trials, practical ways to protect the blind, and how to choose and interpret subjective and objective outcomes.</p>
</div>

## S is for sample size: big enough to tell?

Picture two illustrative trials of exercise during chemotherapy, each recording how many participants need a reduction in their chemotherapy dose. Both find this happens to 10% of the exercise group and 20% of the control group. One trial has 60 participants, and the other has 600.

The effect is identical, but the smaller trial's 95% confidence interval runs from a 28-point reduction to an 8-point increase, while the larger trial's runs from 16 to 4 points of reduction. Only the larger trial rules out no effect. If the smaller trial were reported as finding no difference, it would be worth remembering that **a non-significant result usually shows an absence of evidence of a difference, not evidence of no difference** <a class="cite" href="#r16">[16]</a>.

Small trials have a clear role as pilot and feasibility trials, and the CONSORT extension for these trials asks authors to report prespecified criteria for deciding whether and how to proceed <a class="cite" href="#r17">[17]</a>. One might argue, though, that exercise oncology now has plenty of pilot and feasibility work, and what it needs most are larger, well-designed confirmatory trials on outcomes that matter to people with cancer.

For a definitive trial, the sample size should be set before recruitment. The calculation rests on a target difference that at least one key stakeholder group, ideally including people with cancer, would consider important, together with the expected variation in the outcome and the chosen significance level and power, usually 5% and 80% or 90% <a class="cite" href="#r18">[18]</a>. An allowance for missing outcome data or drop-out is then built in, and it is prudent to check how sensitive the number is to these assumptions <a class="cite" href="#r18">[18]</a>. The approach and assumptions should be set out in the protocol and reported in full in the results paper <a class="cite" href="#r18">[18]</a>.

<div class="b-box b-caveat" role="note" aria-label="More on sample size">
<span class="b-label">More on sample size</span>
<p>A future post on the BEACON Blog will explore sample size in greater depth, including how to choose the smallest difference that matters, allow for drop-out, and use pilot and feasibility trials well.</p>
</div>

Now put your CRABS to the test.

<section class="b-box" aria-labelledby="stf1">
<span class="b-label">Spot the flaw</span>
<h3 id="stf1">Would you trust this headline?</h3>
<div class="b-scenario"><strong>“Local exercise programme halves fatigue in cancer survivors.”</strong> Twenty-four people joined a 12-week class after chemotherapy. Fatigue scores, collected by the class instructors, fell by 50%. Six participants who stopped attending were left out of the analysis. The team concluded the programme should be offered to everyone after cancer treatment.</div>
<p>Which CRABS are missing? Think it through, then reveal each issue.</p>
<details><summary>Reveal issue 1</summary><div><strong>C, control group.</strong> There is no concurrent comparison. Natural recovery, regression to the mean and the effects of taking part all push scores the same way. Without a concurrent comparison, none of the 50% can be confidently attributed to exercise.</div></details>
<details><summary>Reveal issue 2</summary><div><strong>B, blinding.</strong> The assessors were unblinded and invested in the result. Instructors collected a subjective outcome from people they had coached for 12 weeks. Expectations on both sides can shift the scores. An independent assessor, and an objective outcome alongside the questionnaire, would reduce this risk.</div></details>
<details><summary>Reveal issue 3</summary><div><strong>S, sample size.</strong> The trial is too small to tell, and drop-outs were excluded. Twenty-four people give a very imprecise estimate. The six who stopped may have been those who felt worst, so analysing only completers flatters the result.</div></details>
<details><summary>Reveal issue 4</summary><div><strong>C and S together.</strong> The conclusion goes further than the evidence. A small trial without a control group can show that a programme is acceptable and feasible to deliver. That is valuable, and the natural next step is a randomised trial to test whether it works.</div></details>
<p class="b-note">This scenario is illustrative and does not describe a real trial.</p>
</section>

## Evidence in action: which CRABS make it into the report?

So how do the CRABS look in real trials? I picked six published randomised trials of exercise for people with breast cancer, all measuring cardiorespiratory fitness and all free to read <a class="cite" href="#r19">[19]</a><a class="cite" href="#r20">[20]</a><a class="cite" href="#r21">[21]</a><a class="cite" href="#r22">[22]</a><a class="cite" href="#r23">[23]</a><a class="cite" href="#r24">[24]</a>, and went looking for each CRABS item in their reports. It's worth remembering that this tells us what was reported, which isn't always the same as what was done.

Every trial had a concurrent control group, and five of the six explained how their random sequence was generated and how they worked out their sample size. Allocation concealment and assessor blinding were reported less often, by three and two trials respectively, even though fitness tests are well suited to blinded assessors. Use Figure 4 to see how each item fared.

<figure class="b-sim" data-crabs aria-labelledby="cr-cap">
<span class="b-label">Try it</span>
<h3>Which CRABS made it into the report?</h3>
<p class="b-note">Choose one of the CRABS to see how many of the six trials reported it.</p>
<div class="sim-presets" role="group" aria-label="Choose a CRAB">
<button type="button" data-k="c" aria-pressed="true"><strong>C</strong> Control</button><button type="button" data-k="r" aria-pressed="false"><strong>R</strong> Randomisation</button><button type="button" data-k="a" aria-pressed="false"><strong>A</strong> Allocation concealment</button><button type="button" data-k="b" aria-pressed="false"><strong>B</strong> Blinding</button><button type="button" data-k="s" aria-pressed="false"><strong>S</strong> Sample size</button>
</div>
<div class="sim-out" aria-live="polite">
<div class="cr-panel" data-p="c"><p class="cr-count"><strong>C</strong> · Concurrent control group: <strong>6 of 6</strong> trials</p><div class="cr-dots" role="img" aria-label="6 of 6 trials"><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i></div><p class="cr-what"><strong>How each trial was scored.</strong> A trial counted if it compared exercise with a group recruited and followed over the same period, such as usual care or habitual activity.</p><p class="cr-ex"><strong>Clear reporting looked like this.</strong> One trial also offered the supervised programme to the control group once the trial ended, which can make a usual-activity control more acceptable to take part in <a class="cite" href="#r22">[22]</a>.</p></div>
<div class="cr-panel" data-p="r"><p class="cr-count"><strong>R</strong> · Random sequence generation: <strong>5 of 6</strong> trials</p><div class="cr-dots" role="img" aria-label="5 of 6 trials"><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot"></i></div><p class="cr-what"><strong>How each trial was scored.</strong> A trial counted if its results paper said how the random sequence was produced, for example by computer, not just that participants were "randomised". Links to RoB 2 Domain 1, bias arising from the randomisation process <a class="cite" href="#r25">[25]</a>.</p><p class="cr-ex"><strong>Clear reporting looked like this.</strong> One trial used a computer-generated sequence, stratified by age group and endocrine therapy <a class="cite" href="#r22">[22]</a>.</p></div>
<div class="cr-panel" data-p="a"><p class="cr-count"><strong>A</strong> · Allocation concealment: <strong>3 of 6</strong> trials</p><div class="cr-dots" role="img" aria-label="3 of 6 trials"><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot"></i><i class="cr-dot"></i><i class="cr-dot"></i></div><p class="cr-what"><strong>How each trial was scored.</strong> A trial counted if its results paper said how the sequence was kept hidden until each participant was enrolled and assigned. Links to RoB 2 Domain 1.</p><p class="cr-ex"><strong>Clear reporting looked like this.</strong> In one trial, a person independent of the research team generated the codes, which were kept in sequentially numbered, sealed envelopes <a class="cite" href="#r23">[23]</a>.</p></div>
<div class="cr-panel" data-p="b"><p class="cr-count"><strong>B</strong> · Blinded outcome assessors: <strong>2 of 6</strong> trials</p><div class="cr-dots" role="img" aria-label="2 of 6 trials"><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot"></i><i class="cr-dot"></i><i class="cr-dot"></i><i class="cr-dot"></i></div><p class="cr-what"><strong>How each trial was scored.</strong> A trial counted if its results paper said that the people running the fitness tests were unaware of each participant's group. Links to RoB 2 Domain 4, bias in measurement of the outcome.</p><p class="cr-ex"><strong>Clear reporting looked like this.</strong> One trial reported that the exercise physiologists conducting the baseline and 12-week assessments were blinded <a class="cite" href="#r19">[19]</a>. Another stated openly that its assessors were not masked, which is far more useful to readers than saying nothing <a class="cite" href="#r20">[20]</a>.</p></div>
<div class="cr-panel" data-p="s"><p class="cr-count"><strong>S</strong> · Sample size: <strong>5 of 6</strong> trials</p><div class="cr-dots" role="img" aria-label="5 of 6 trials"><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot on"></i><i class="cr-dot"></i></div><p class="cr-what"><strong>How each trial was scored.</strong> A trial counted if its results paper explained how the target sample size was determined, including the assumed effect, power and significance level.</p><p class="cr-ex"><strong>Clear reporting looked like this.</strong> One trial calculated that 65 participants per group were needed and aimed to recruit 80 per group to allow for 20% attrition <a class="cite" href="#r20">[20]</a>.</p></div>
</div>
<figcaption id="cr-cap"><strong>Figure 4.</strong> CRABS reporting check in six open-access randomised trials of exercise in people with breast cancer that measured cardiorespiratory fitness <a class="cite" href="#r19">[19]</a><a class="cite" href="#r20">[20]</a><a class="cite" href="#r21">[21]</a><a class="cite" href="#r22">[22]</a><a class="cite" href="#r23">[23]</a><a class="cite" href="#r24">[24]</a>, assessed for this post from the published reports. Original interactive by Edward N. Stanhope for the BEACON Blog.</figcaption>
</figure>

The pattern is a familiar one, and wider reviews point the same way. Across 71 trials of exercise and pain in people with cancer, just over half were at high risk of bias, with measurement of the outcome among the main concerns <a class="cite" href="#r15">[15]</a>.

<section class="b-box" aria-labelledby="gp2">
<span class="b-label">Good practice / poor practice</span>
<h3 id="gp2">Describing how chance, not choice, formed the groups</h3>
<div class="b-compare">
<div class="b-card poor"><h4>✗ Poor practice</h4><p>Illustrative example: "Participants were randomised to exercise or usual care." Nothing says how the sequence was generated, who held it, or who was blinded. Readers can't tell whether the CRABS were in place, and a risk-of-bias review has to rate it as uncertain at best.</p></div>
<div class="b-card good"><h4>✓ Good practice</h4><p>The PACT trial of exercise during breast cancer treatment reported concealed, computer-generated 1:1 randomisation, stratified by age, adjuvant treatment, use of a tissue expander and hospital. Participants couldn't be blinded, so outcomes were assessed by researchers not involved with them <a class="cite" href="#r26">[26]</a>. CONSORT 2025 asks every trial to report the concealment mechanism and who was blinded <a class="cite" href="#r27">[27]</a>.</p></div>
</div>
</section>

<section class="b-box" aria-labelledby="kc1">
<span class="b-label">Check your understanding</span>
<h3 id="kc1">Question 1. A trial uses a computer-generated random list, but the physiotherapist who recruits participants keeps it in a shared spreadsheet and can see the next allocation. Which of the CRABS is missing?</h3>
<p class="b-note">Choose an answer to see the feedback.</p>
<details><summary>A. Randomisation: the sequence isn't random</summary><div><span class="b-incorrect">Not quite.</span> The sequence itself is random. The problem is what happens between the list and the participant.</div></details>
<details><summary>B. Allocation concealment: the next allocation can be foreseen</summary><div><span class="b-correct">Correct.</span> If the recruiter can see what's coming, they can influence who is enrolled next, consciously or not. A random sequence only protects against bias if it is concealed until each person is enrolled <a class="cite" href="#r6">[6]</a>.</div></details>
<details><summary>C. Blinding: the physiotherapist knows the groups</summary><div><span class="b-incorrect">Not quite.</span> Blinding is about who knows the allocation after it has been made. Here the problem arises before enrolment, so it is concealment.</div></details>
<h3>Question 2. A pilot trial of 30 people finds no statistically significant difference in fatigue between exercise and usual care. What is the most defensible conclusion?</h3>
<details><summary>A. Exercise doesn't help fatigue in this population</summary><div><span class="b-incorrect">Not quite.</span> A small trial can easily miss a real effect. A non-significant result is not evidence of no effect <a class="cite" href="#r16">[16]</a>.</div></details>
<details><summary>B. The trial was too small to tell, and wasn't designed to test effectiveness</summary><div><span class="b-correct">Correct.</span> This is an absence of evidence, not evidence of absence <a class="cite" href="#r16">[16]</a>. A pilot's job is to test whether a full trial is feasible, and its effect estimates are imprecise.</div></details>
<details><summary>C. The result should not be published</summary><div><span class="b-incorrect">Not quite.</span> Publishing it, with its feasibility findings and an honest account of its imprecision, helps the next trial get its design right.</div></details>
<h3>Question 3. In a 40-person randomised trial, more people in the exercise group are having chemotherapy, by chance. What should the team have done, or do now?</h3>
<details><summary>A. Move some participants between groups to rebalance them</summary><div><span class="b-incorrect">Not quite.</span> Reassigning people replaces chance with choice and undoes the protection randomisation gives.</div></details>
<details><summary>B. Leave out the extra chemotherapy participants from the analysis</summary><div><span class="b-incorrect">Not quite.</span> Excluding randomised participants breaks the comparison randomisation created, and can introduce bias of its own.</div></details>
<details><summary>C. Stratify by chemotherapy at the design stage, and pre-specify adjustment for it in the analysis plan</summary><div><span class="b-correct">Correct.</span> Chance imbalance is expected in small trials. Stratified block randomisation prevents it on factors you know matter <a class="cite" href="#r10">[10]</a>, and a pre-specified adjusted analysis handles what remains <a class="cite" href="#r13">[13]</a>.</div></details>
</section>

## What this means in practice

- **If you design trials:** go through the five CRABS before you write the trial protocol. Choose a control that answers your question and measure activity in both arms, generate and conceal the sequence independently, stratify on a few key prognostic factors, blind everyone you can, and base the sample size on a difference that matters.
- **If you read or review trials:** look for each of the CRABS in the methods, then check the analysis, adherence and harms.
- **If you are a clinician or exercise professional:** treat a striking result from a small, open-label trial with self-reported outcomes as a promising signal rather than settled evidence, and interpret it with caution until larger, well-designed trials confirm it.
- **If you are affected by cancer:** when you see a headline about exercise, it's reasonable to ask "compared with what?". You can also help shape these decisions, from which outcomes matter most to what a fair comparison group might look like.

## References

1. <span id="r1"></span>Kampshoff CS, Chinapaw MJM, Brug J, Twisk JWR, Schep G, Nijziel MR, et al. Randomized controlled trial of the effects of high intensity and low-to-moderate intensity exercise on physical fitness and fatigue in cancer survivors: results of the Resistance and Endurance exercise After ChemoTherapy (REACT) study. *BMC Med*. 2015;13:275. [doi:10.1186/s12916-015-0513-2](https://doi.org/10.1186/s12916-015-0513-2) 🔓 Open access
2. <span id="r2"></span>International Council for Harmonisation. ICH E10 Choice of control group and related issues in clinical trials (CPMP/ICH/364/96). Step 4, July 2000; effective 1 January 2001. [European Medicines Agency](https://www.ema.europa.eu/en/ich-e10-choice-control-group-clinical-trials) 🔓 Open access
3. <span id="r3"></span>Mustian KM, Alfano CM, Heckler C, Kleckner AS, Kleckner IR, Leach CR, et al. Comparison of pharmaceutical, psychological, and exercise treatments for cancer-related fatigue: a meta-analysis. *JAMA Oncol*. 2017;3(7):961-8. [doi:10.1001/jamaoncol.2016.6914](https://doi.org/10.1001/jamaoncol.2016.6914) 🔒 Subscription
4. <span id="r4"></span>van Vulpen JK, Sweegers MG, Peeters PHM, Courneya KS, Newton RU, Aaronson NK, et al. Moderators of exercise effects on cancer-related fatigue: a meta-analysis of individual patient data. *Med Sci Sports Exerc*. 2020;52(2):303-14. [doi:10.1249/MSS.0000000000002154](https://doi.org/10.1249/MSS.0000000000002154) 🔓 Open access (author manuscript): [PMC6962544](https://pmc.ncbi.nlm.nih.gov/articles/PMC6962544)
5. <span id="r5"></span>Steins Bisschop CN, Courneya KS, Velthuis MJ, Monninkhof EM, Jones LW, Friedenreich C, et al. Control group design, contamination and drop-out in exercise oncology trials: a systematic review. *PLoS One*. 2015;10(3):e0120996. [doi:10.1371/journal.pone.0120996](https://doi.org/10.1371/journal.pone.0120996) 🔓 Open access
6. <span id="r6"></span>Altman DG, Bland JM. Treatment allocation in controlled trials: why randomise? *BMJ*. 1999;318(7192):1209. [doi:10.1136/bmj.318.7192.1209](https://doi.org/10.1136/bmj.318.7192.1209) 🔓 Open access: [PMC1115595](https://pmc.ncbi.nlm.nih.gov/articles/PMC1115595)
7. <span id="r7"></span>Altman DG, Bland JM. How to randomise. *BMJ*. 1999;319(7211):703-4. [doi:10.1136/bmj.319.7211.703](https://doi.org/10.1136/bmj.319.7211.703) 🔓 Open access: [PMC1116549](https://pmc.ncbi.nlm.nih.gov/articles/PMC1116549)
8. <span id="r8"></span>Lachin JM. Properties of simple randomization in clinical trials. *Control Clin Trials*. 1988;9(4):312-26. [doi:10.1016/0197-2456(88)90046-3](https://doi.org/10.1016/0197-2456(88)90046-3) 🔒 Subscription
9. <span id="r9"></span>Peters M, Butson G, Mizrahi D, Denehy L, Lynch BM, Swain CTV. Physical activity and pain in people with cancer: a systematic review and meta-analysis. *Support Care Cancer*. 2024;32(3):145. [doi:10.1007/s00520-024-08343-3](https://doi.org/10.1007/s00520-024-08343-3) 🔓 Open access: [PMC10847204](https://pmc.ncbi.nlm.nih.gov/articles/PMC10847204)
10. <span id="r10"></span>Schulz KF, Grimes DA. Generation of allocation sequences in randomised trials: chance, not choice. *Lancet*. 2002;359(9305):515-9. [doi:10.1016/S0140-6736(02)07683-3](https://doi.org/10.1016/S0140-6736(02)07683-3) 🔒 Subscription
11. <span id="r11"></span>Schulz KF, Chalmers I, Hayes RJ, Altman DG. Empirical evidence of bias: dimensions of methodological quality associated with estimates of treatment effects in controlled trials. *JAMA*. 1995;273(5):408-12. [doi:10.1001/jama.1995.03520290060030](https://doi.org/10.1001/jama.1995.03520290060030) 🔒 Subscription
12. <span id="r12"></span>International Council for Harmonisation. ICH E6(R3) Guideline for good clinical practice: principles and Annex 1. Effective 23 July 2025. [European Medicines Agency](https://www.ema.europa.eu/en/scientific-guidelines/ich-e6-good-clinical-practice) 🔓 Open access
13. <span id="r13"></span>International Council for Harmonisation. ICH E9 Statistical principles for clinical trials (CPMP/ICH/363/96). Effective 1 September 1998. [European Medicines Agency](https://www.ema.europa.eu/en/ich-e9-statistical-principles-clinical-trials-scientific-guideline) 🔓 Open access
14. <span id="r14"></span>Hróbjartsson A, Thomsen ASS, Emanuelsson F, Tendal B, Hilden J, Boutron I, et al. Observer bias in randomized clinical trials with measurement scale outcomes: a systematic review of trials with both blinded and nonblinded assessors. *CMAJ*. 2013;185(4):E201-11. [doi:10.1503/cmaj.120744](https://doi.org/10.1503/cmaj.120744) 🔓 Open access: [PMC3589328](https://pmc.ncbi.nlm.nih.gov/articles/PMC3589328)
15. <span id="r15"></span>Plinsinga ML, Singh B, Rose GL, Clifford B, Bailey TG, Spence RR, et al. The effect of exercise on pain in people with cancer: a systematic review with meta-analysis. *Sports Med*. 2023;53(9):1737-52. [doi:10.1007/s40279-023-01862-9](https://doi.org/10.1007/s40279-023-01862-9) 🔓 Open access: [PMC10432370](https://pmc.ncbi.nlm.nih.gov/articles/PMC10432370)
16. <span id="r16"></span>Altman DG, Bland JM. Absence of evidence is not evidence of absence. *BMJ*. 1995;311(7003):485. [doi:10.1136/bmj.311.7003.485](https://doi.org/10.1136/bmj.311.7003.485) 🔓 Open access: [PMC2550545](https://pmc.ncbi.nlm.nih.gov/articles/PMC2550545)
17. <span id="r17"></span>Eldridge SM, Chan CL, Campbell MJ, Bond CM, Hopewell S, Thabane L, et al. CONSORT 2010 statement: extension to randomised pilot and feasibility trials. *BMJ*. 2016;355:i5239. [doi:10.1136/bmj.i5239](https://doi.org/10.1136/bmj.i5239) 🔓 Open access
18. <span id="r18"></span>Cook JA, Julious SA, Sones W, Hampson LV, Hewitt C, Berlin JA, et al. DELTA2 guidance on choosing the target difference and undertaking and reporting the sample size calculation for a randomised controlled trial. *BMJ*. 2018;363:k3750. [doi:10.1136/bmj.k3750](https://doi.org/10.1136/bmj.k3750) 🔓 Open access
19. <span id="r19"></span>Hornsby WE, Douglas PS, West MJ, Kenjale AA, Lane AR, Schwitzer ER, et al. Safety and efficacy of aerobic training in operable breast cancer patients receiving neoadjuvant chemotherapy: a phase II randomized trial. *Acta Oncol*. 2014;53(1):65-74. [doi:10.3109/0284186X.2013.781673](https://doi.org/10.3109/0284186X.2013.781673) 🔓 Open access
20. <span id="r20"></span>Mijwel S, Backman M, Bolam KA, Olofsson E, Norrbom J, Bergh J, et al. Highly favorable physiological responses to concurrent resistance and high-intensity interval training during chemotherapy: the OptiTrain breast cancer trial. *Breast Cancer Res Treat*. 2018;169(1):93-103. [doi:10.1007/s10549-018-4663-8](https://doi.org/10.1007/s10549-018-4663-8) 🔓 Open access: [PMC5882634](https://pmc.ncbi.nlm.nih.gov/articles/PMC5882634)
21. <span id="r21"></span>Hooshmand Moghadam B, Golestani F, Bagheri R, Cheraghloo N, Eskandari M, Wong A, et al. The effects of high-intensity interval training vs. moderate-intensity continuous training on inflammatory markers, body composition, and physical fitness in overweight/obese survivors of breast cancer: a randomized controlled clinical trial. *Cancers (Basel)*. 2021;13(17):4386. [doi:10.3390/cancers13174386](https://doi.org/10.3390/cancers13174386) 🔓 Open access
22. <span id="r22"></span>Koevoets EW, Schagen SB, de Ruiter MB, Geerlings MI, Witlox L, van der Wall E, et al. Effect of physical exercise on cognitive function after chemotherapy in patients with breast cancer: a randomized controlled trial (PAM study). *Breast Cancer Res*. 2022;24:36. [doi:10.1186/s13058-022-01530-2](https://doi.org/10.1186/s13058-022-01530-2) 🔓 Open access
23. <span id="r23"></span>Isanejad A, Nazari S, Gharib B, Ghanbari Motlagh A. Comparison of the effects of high-intensity interval and moderate-intensity continuous training on inflammatory markers, cardiorespiratory fitness, and quality of life in breast cancer patients. *J Sport Health Sci*. 2023;12(6):674-89. [doi:10.1016/j.jshs.2023.07.001](https://doi.org/10.1016/j.jshs.2023.07.001) 🔓 Open access: [PMC10658315](https://pmc.ncbi.nlm.nih.gov/articles/PMC10658315)
24. <span id="r24"></span>Díaz-Balboa E, Peña-Gil C, Rodríguez-Romero B, Cuesta-Vargas AI, Lado-Baleato O, Martínez-Monzonís A, et al. Exercise-based cardio-oncology rehabilitation for cardiotoxicity prevention during breast cancer chemotherapy: the ONCORE randomized controlled trial. *Prog Cardiovasc Dis*. 2024;85:74-81. [doi:10.1016/j.pcad.2024.02.002](https://doi.org/10.1016/j.pcad.2024.02.002) 🔓 Open access
25. <span id="r25"></span>Sterne JAC, Savović J, Page MJ, Elbers RG, Blencowe NS, Boutron I, et al. RoB 2: a revised tool for assessing risk of bias in randomised trials. *BMJ*. 2019;366:l4898. [doi:10.1136/bmj.l4898](https://doi.org/10.1136/bmj.l4898) 🔓 Open access: [White Rose Research Online](https://eprints.whiterose.ac.uk/150579/1/bmj.l4898.full.pdf)
26. <span id="r26"></span>Travier N, Velthuis MJ, Steins Bisschop CN, van den Buijs B, Monninkhof EM, Backx F, et al. Effects of an 18-week exercise programme started early during breast cancer treatment: a randomised controlled trial. *BMC Med*. 2015;13:121. [doi:10.1186/s12916-015-0362-z](https://doi.org/10.1186/s12916-015-0362-z) 🔓 Open access
27. <span id="r27"></span>Hopewell S, Chan AW, Collins GS, Hróbjartsson A, Moher D, Schulz KF, et al. CONSORT 2025 statement: updated guideline for reporting randomised trials. *PLoS Med*. 2025;22(4):e1004587. [doi:10.1371/journal.pmed.1004587](https://doi.org/10.1371/journal.pmed.1004587) 🔓 Open access: [PMC11996237](https://pmc.ncbi.nlm.nih.gov/articles/PMC11996237)

🔓 Open access · 🔒 Subscription. Open versions are linked where available.

## Further reading

- [EQUATOR Network](https://www.equator-network.org/): reporting guidelines for every stage of research, including CONSORT and SPIRIT
- [SPIRIT 2025 statement](https://doi.org/10.1136/bmj-2024-081477): the updated guideline for what a randomised trial protocol should include, from the control group to the sample size calculation 🔓
- [RoB 2 from Cochrane](https://methods.cochrane.org/bias/resources/rob-2): the risk-of-bias tool for randomised trials, with links to the full tool and guidance 🔓
- [ICH E10](https://www.ema.europa.eu/en/ich-e10-choice-control-group-clinical-trials): the international guideline on choosing a control group 🔓

<p class="caution">This post discusses research design and is not individual medical advice. If you are affected by cancer and thinking about starting a new exercise programme, talk to your care team first.</p>

**Funding and competing interests.** BEACON is unfunded. I am a researcher active in exercise oncology, and my views are shaped by my educational, clinical and research experience.

</div>

<script>
{
document.querySelectorAll('[data-ctl]').forEach(f=>{
const I=['Natural recovery and regression to the mean','Attention and social contact','Participants\' expectations','The benefit of an existing alternative'];
const C=[
{t:'No control group',q:'Question answered: did people change? Not whether the programme caused it.',k:'nnnn',d:null,r:'Without a concurrent comparison, the before-and-after change mixes the programme with natural recovery, regression to the mean and the effects of taking part. ICH E10 treats external comparisons as usable only in unusual circumstances.'},
{t:'Usual care',q:'Question answered: does adding the programme to usual care help?',k:'ynnn',d:.32,r:'Exercise trials against usual care or wait-list controls reduced fatigue by 0.32 on average in one meta-analysis. ICH E10 calls this a no-treatment concurrent control. Attention and expectations still favour the exercise group, and controls may start exercising anyway.'},
{t:'Delayed intervention',q:'Question answered: does the programme help, compared with waiting for it?',k:'ynnn',d:.32,r:'The same meta-analysis pooled wait-list with usual care controls, so the expected difference is similar. Offering the programme later can help recruitment and retention, but the long-term comparison is lost once the control group starts.'},
{t:'Attention control (such as stretching)',q:'Question answered: does exercise help beyond the attention that comes with it?',k:'yypn',d:.22,r:'Against controls matched for time, attention or education, the average effect of exercise on fatigue in the same meta-analysis was 0.22. Matching contact takes some of the non-specific benefit out of the difference, so the trial grows. The control activity must not itself work like the programme.'},
{t:'Placebo',q:'Question answered: does the programme work beyond everything else, expectations included?',k:'yyyn',d:null,dv:'No data',nv:'n/a',r:'ICH E10 describes an identical-looking inert treatment, usually double-blind. A true exercise placebo is rarely possible, so there is no reliable estimate of the difference to expect. Sham programmes are approximations, and participants may still guess their group.'},
{t:'Active comparator',q:'Question answered: is this programme better than an established alternative, such as supervised compared with home-based exercise?',k:'yypy',d:.18,r:'In an individual patient data meta-analysis, supervised exercise reduced fatigue by 0.18 more than unsupervised exercise, an indirect comparison across trials. Both groups receive something that works, so the trial must be large. A trial aiming to show the new programme is no worse needs a pre-specified margin and its own sample size calculation.'}];
const z=1.959964+0.841621, need=d=>2*Math.ceil(2*z*z/(d*d));
const btn=[...f.querySelectorAll('[data-c]')], q=s=>f.querySelector(s);
const show=i=>{const c=C[i];btn.forEach((b,j)=>b.setAttribute('aria-pressed',j===i));
q('[data-ctl-title]').textContent=c.t;q('[data-ctl-q]').textContent=c.q;
q('[data-ctl-list]').innerHTML=I.map((x,j)=>{const k=c.k[j];return '<li class="'+k+'"><span class="sr-only">'+(k==='y'?'Accounted for: ':k==='p'?'Partly accounted for: ':'Not accounted for: ')+'</span>'+x+'</li>'}).join('');
const bd=q('[data-ctl-bar="d"]'),bn=q('[data-ctl-bar="n"]');
if(c.d===null){bd.style.width='0%';bn.style.width='0%';q('[data-ctl-v="d"]').textContent=c.dv||'Unknown';q('[data-ctl-v="n"]').textContent=c.nv||'n/a';q('[data-ctl-read]').innerHTML=c.r;return}
const n=need(c.d), nd=Math.ceil(n/0.8);
bd.style.width=(c.d/0.6*100)+'%';bn.style.width=Math.min(100,n/1000*100)+'%';
q('[data-ctl-v="d"]').textContent=c.d.toFixed(2);q('[data-ctl-v="n"]').textContent=n.toLocaleString('en-GB');
q('[data-ctl-read]').innerHTML='<strong>'+n.toLocaleString('en-GB')+' participants</strong> ('+nd.toLocaleString('en-GB')+' allowing for 20% drop-out). '+c.r;};
btn.forEach((b,i)=>b.addEventListener('click',()=>show(i)));show(1);
});
}
</script>
<script>
{
document.querySelectorAll('[data-rand]').forEach(sim => {
const range=sim.querySelector('input[type=range]'), out=range.nextElementSibling, mbtns=[...sim.querySelectorAll('[data-m]')];
let method='simple';
const names={simple:'simple randomisation',block:'block randomisation',strat:'stratified randomisation without blocks',stratblock:'stratified block randomisation',minim:'minimisation'};
const shuffle=a=>{for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const trial=n=>{
const chemo=Array.from({length:n},()=>Math.random()<0.5);
const arm=new Array(n),rnd=new Array(n);
if(method==='simple'||method==='strat'){for(let i=0;i<n;i++)arm[i]=Math.random()<0.5}
else if(method==='block'){let q=[];for(let i=0;i<n;i++){if(!q.length)q=shuffle([1,1,0,0]);arm[i]=q.pop()===1}}
else if(method==='stratblock'){const q={true:[],false:[]};for(let i=0;i<n;i++){const s=String(chemo[i]);if(!q[s].length)q[s]=shuffle([1,1,0,0]);arm[i]=q[s].pop()===1}}
else{const k={true:[0,0],false:[0,0]};for(let i=0;i<n;i++){const c=k[String(chemo[i])];let a;if(c[0]===c[1])a=Math.random()<0.5;else{const best=c[1]<c[0];a=Math.random()<0.8?best:!best;if(a!==best)rnd[i]=1}arm[i]=a;c[a?1:0]++}}
let ne=0,ce=0,nc=0,cc=0;
for(let i=0;i<n;i++){if(arm[i]){ne++;if(chemo[i])ce++}else{nc++;if(chemo[i])cc++}}
const pe=ne?ce/ne*100:0, pc=nc?cc/nc*100:0;
return {ne,ce,nc,cc,pe,pc,gap:(ne&&nc)?Math.abs(pe-pc):100,size:Math.abs(ne-nc)/n,chemo,arm,rnd};
};
const bar=(k,n,c,N)=>{sim.querySelector(`[data-bar="${k}"]`).innerHTML=`<i class="s4" style="width:${c/N*100}%"></i><i class="s3" style="width:${(n-c)/N*100}%"></i>`;sim.querySelector(`[data-v="${k}"]`).textContent=`${n} · ${Math.round(n?c/n*100:0)}%`};
const tok=(r,i,end)=>`<span class="rs-t ${r.chemo[i]?'ch':'no'}${end?' end':''}" title="Participant ${i+1}">${r.arm[i]?'E':'C'}${r.rnd[i]?'*':''}</span>`;
const strip=r=>{const M=Math.min(16,r.arm.length),el=sim.querySelector('[data-strip]');let h='';
if(method==='strat'||method==='stratblock'){[[true,'Having chemotherapy list'],[false,'Not having chemotherapy list']].forEach(([v,lab])=>{const ids=[];for(let i=0;i<M;i++)if(r.chemo[i]===v)ids.push(i);h+=`<div class="rs-row"><span class="rs-lab">${lab}</span>${ids.map((i,j)=>tok(r,i,method==='stratblock'&&j%4===3)).join('')}</div>`})}
else{let row='';for(let i=0;i<M;i++)row+=tok(r,i,method==='block'&&i%4===3);h=`<div class="rs-row">${row}</div>`}
const notes={simple:'Each allocation is an independent coin toss.',block:'Gaps mark blocks of four, each with two E and two C.',strat:'Each list is randomised separately, but by simple coin tosses.',stratblock:'Each list runs its own blocks of four.',minim:'Each person joins the group that best balances chemotherapy so far. An asterisk marks the occasional random choice against it.'};
el.innerHTML=h+`<p class="rs-note">${notes[method]}</p>`;
sim.querySelectorAll('[data-info]').forEach(d=>{d.hidden=d.dataset.info!==method});};
const once=()=>{
const N=+range.value; out.textContent=N; const r=trial(N);
const scale=Math.max(r.ne,r.nc,1)*1.1;
bar('e',r.ne,r.ce,scale); bar('c',r.nc,r.cc,scale);
sim.querySelector('[data-read]').innerHTML=`Groups of <strong>${r.ne}</strong> and <strong>${r.nc}</strong>. ${Math.round(r.pe)}% versus ${Math.round(r.pc)}% are having chemotherapy, a gap of <strong>${Math.round(r.gap)} percentage points</strong>${(method==='simple'||method==='strat')?', by chance alone':''}.`;
};
const many=()=>{
const N=+range.value; out.textContent=N; let big=0;
let uneq=0;for(let t=0;t<1000;t++){const r=trial(N);if(r.gap>=10)big++;if(r.size>=0.1)uneq++}
sim.querySelector('[data-read]').innerHTML=`Across 1,000 simulated trials of ${N} people using ${names[method]}, <strong>${big}</strong> (${(big/10).toFixed(1)}%) had a gap of 10 percentage points or more in the proportion having chemotherapy, and <strong>${uneq}</strong> (${(uneq/10).toFixed(1)}%) had group sizes that differed by 10% of the trial or more.`;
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
<script>
{
document.querySelectorAll('[data-crabs]').forEach(f=>{
const b=[...f.querySelectorAll('[data-k]')],p=[...f.querySelectorAll('[data-p]')];
const show=k=>{b.forEach(x=>x.setAttribute('aria-pressed',String(x.dataset.k===k)));p.forEach(x=>{x.hidden=x.dataset.p!==k})};
b.forEach(x=>x.addEventListener('click',()=>show(x.dataset.k)));
show('c');
});
}
</script>

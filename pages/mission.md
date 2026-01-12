---
layout: default
title: Our Mission
permalink: /mission/
---

<link rel="stylesheet" href="/assets/css/mission.css">
<section class="mission-section" style="display:flex; flex-direction:row; align-items:center; justify-content:space-between; gap:4rem; padding:6rem 4rem; height:auto;">
   <div class="mission-text" style="flex:1;">
      <h1 style="font-size:3rem; font-weight:800; margin-bottom:1rem; color:white;">Our Mission</h1>
      <p>
         The cost of software failures is a huge burden to the worldwide economy. Consequently, software testing contributes to a large proportion of software development effort and cost. Flaky tests are a particular strain on software testing because they intermittently pass and fail without changes to tests or project code with often non-obvious causes. When flaky tests proliferate, developers may loose faith in their test suites, potentially exposing end-users to the consequences of software failures. Flaky tests are a common occurrence in industry, even for large companies with considerable resources to tackle them. Test FLARE is an EPSRC-funded project that will develop and empirically evaluate techniques capable of automatically reproducing flaky behaviour. It will also provide developers with automated, human-readable explanations that help them further understand the reasons for the flaky behaviour.
      </p>
   </div>
   <div class="mission-img" style="flex:1; display:flex; justify-content:center;">
      <img src="/assets/images/mission-img.png" alt="Mission Visual" style="width:100%; max-width:auto; border-radius:18px; box-shadow:0 10px 30px rgba(0,0,0,0.5);">
   </div>
</section>
<div class="objectives-section-banner">Our Core Objectives</div>
<div class="grid-wrapper" data-fix="true">
   <section class="grid" style="padding: 0 2rem;">
      <div class="card">
         <h3>Reproduce Environment Flakiness</h3>
         <p>
            We will formulate a search-based approach to identify the conditions in the execution environment (e.g. CPU speed, disk speed, etc.) that triggers flaky behaviour in a given test. We will do this by developing techniques that make automatic, non-functional changes to test/production code that accurately and efficiently mimic environmental effects during its execution.
         </p>
      </div>
      <div class="card">
         <h3>Automate Reproduction of Flaky Behaviour</h3>
         <p>
            We will define the search space of environmental conditions to explore. One important challenge will be the development of a fitness function that is capable of providing good guidance since not all instances of test flakiness are feasible to control.
         </p>
      </div>
      <div class="card">
         <h3>Explain Flakiness to Developers</h3>
         <p>
            We will develop techniques to provide human-understandable explanations for different types of flaky behaviour to developers so that they have the information needed to repair/remove flakiness from test suites, and prevent its recurrence in future.
         </p>
      </div>
   </section>
</div>

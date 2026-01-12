---
layout: default
title: Published Research
permalink: /research/
---

<link rel="stylesheet" href="/assets/css/research.css">
<h1>Published Research</h1>
<div class="research-container">
   <div class="research-header">
      <div class="research-header-inner">
         <div class="research-tabs">
            <button class="research-tab active" data-target="tab-testflare">Test FLARE Research</button>
            <button class="research-tab" data-target="tab-team">Additional Research by Our Team</button>
         </div>
         <select id="year-filter-global" class="year-filter">
            <option value="all">All years</option>
            <option value="2026">2026</option>
            <option value="2025">2025</option>
            <option value="2024">2024</option>
            <option value="2023">2023</option>
            <option value="2022">2022</option>
            <option value="2021">2021</option>
            <option value="2020">2020</option>
         </select>
      </div>
   </div>
</div>
<div id="tab-testflare" class="research-panel research-section">
   <div class="research-card" data-year="2026">
      <span class="year-badge">2026</span>
      <h3>Test Flimsiness: Characterizing Flakiness Induced by Mutation to the Code Under Test</h3>
      <div class="research-meta">Parry, Kapfhammer, Hilton, McMinn · ICSE</div>
      <h4 style="color: #38bdf8">About </h4>
      <p>Flaky tests—those that fail non-deterministically—are a major hurdle in software engineering. This paper introduces test FLIMsiness: flakiness induced specifically by code mutations. This is a study of 28 Python projects. It reveals that flimsiness exists in 54% of cases. By mutating the code under test, this research uncovered significantly more flaky tests than standard rerunning strategies (a median of 740 vs. 163), suggesting that mutation is a powerful, overlooked tool for exposing hidden non-determinism.</p>
      <div class="research-actions">
         <a class="pdf-link" href="https://o-parry.github.io/papers/2026a.pdf" target="_blank">PDF →</a>
      </div>
   </div>
   <div class="research-card" data-year="2025">
      <span class="year-badge">2025</span>
      <h3>Systemic Flakiness: An Empirical Analysis of Co-Occurring Flaky Test Failures</h3>
      <div class="research-meta">Parry, Kapfhammer, Hilton, McMinn · EASE</div>
      <h4 style="color: #38bdf8">About</h4>
      <p>This paper introduces the concept of systemic flakiness—the phenomenon where flaky tests fail in clusters due to shared root causes rather than in isolation.
         By analyzing 24 Java projects, the researchers found that 75% of flaky tests belong to a cluster, with an average of 13.5 tests per group. This challenges the long-held assumption that flaky tests are independent events. The study identifies networking issues and unstable external dependencies as the primary drivers of these clusters.
         To help developers save time and costs, the paper proposes a machine learning approach using static test distance measures to identify these clusters efficiently, allowing teams to fix multiple flaky tests simultaneously by addressing a single root cause.
      </p>
      <div class="research-actions">
         <a class="pdf-link" href="https://o-parry.github.io/papers/2025b.pdf" target="_blank">PDF →</a>
      </div>
   </div>
   <div class="research-card" data-year="2024">
      <span class="year-badge">2024</span>
      <h3>Do Automatic Test Generation Tools Generate Flaky Tests?</h3>
      <div class="research-meta">Gruber et al. · ICSE</div>
      <h4 style="color: #38bdf8">About</h4>
      <p>
         While most research focuses on manual tests, this paper investigates flakiness in automated test generation (EvoSuite and Pynguin). Analyzing 6,356 projects, the study find that generated tests are as flaky as developer-written ones but fail for different reasons, such as internal randomness and runtime optimizations. We demonstrate that suppression mechanisms can reduce this flakiness by 71.7%.
      </p>
      <div class="research-actions">
         <a class="pdf-link" href="https://o-parry.github.io/papers/2024a.pdf" target="_blank">PDF →</a>
      </div>
   </div>
</div>
<div id="tab-team" class="research-panel research-section" hidden>
   <div class="research-card" data-year="2023">
      <span class="year-badge">2023</span>
      <h3>Empirically Evaluating Flaky Test Detection Techniques Combining Test Case Rerunning and Machine Learning Models</h3>
      <div class="research-meta">Parry et al. · Empirical Software Engineering</div>
      <h4 style="color: #38bdf8">About</h4>
      <p>
         Developers usually choose between slow, accurate rerunning or fast, approximate machine learning for flaky test detection.This paper introduces CANNIER, a hybrid approach that reduces the time cost of rerunning-based detection by an order of magnitude. Evaluating nearly 90,000 test cases, the study demonstrate that CANNIER maintains high detection accuracy while significantly outperforming pure ML models.
      </p>
      <div class="research-actions">
         <a class="pdf-link" href="https://o-parry.github.io/papers/2023a.pdf" target="_blank">PDF →</a>
      </div>
   </div>
   <div class="research-card" data-year="2022">
      <span class="year-badge">2022</span>
      <h3>What Do Developer-Repaired Flaky Tests Tell Us About the Effectiveness of Automated Flaky Test Detection?</h3>
      <div class="research-meta">Parry et al. · AST</div>
      <h4 style="color: #38bdf8">About</h4>
      <p>This study questions the effectiveness of automated rerunning, the industry standard baseline for detecting flakiness. By analyzing 75 real-world developer commits that repaired flakiness, we found that rerunning only detected the issue in 40% of cases. This suggests a major gap between automated detection and the actual flaky tests that developers prioritize for repair.</p>
      <div class="research-actions">
         <a class="pdf-link" href="https://o-parry.github.io/papers/2022a.pdf" target="_blank">PDF →</a>
      </div>
   </div>
   <div class="research-card" data-year="2022">
      <span class="year-badge">2022</span>
      <h3>Surveying the Developer Experience of Flaky Tests</h3>
      <div class="research-meta">Parry et al. · ICSE-SEIP</div>
      <h4 style="color: #38bdf8">About</h4>
      <p>
         This survey bridge the gap between academic research and industry experience through a multi-source study of 170 developers and 38 StackOverflow threads. Key findings reveal that developers view setup and teardown issues as the primary cause of flakiness and that frequent exposure to flaky tests leads to a dangerous "normalization of deviance," where developers begin to ignore genuine test failures.
      </p>
      <div class="research-actions">
         <a class="pdf-link" href="https://o-parry.github.io/papers/2022b.pdf" target="_blank">PDF →</a>
      </div>
   </div>
   <div class="research-card" data-year="2022">
      <span class="year-badge">2022</span>
      <h3>Evaluating Features for Machine Learning Detection of Order- and Non-Order-Dependent Flaky Tests</h3>
      <div class="research-meta">Parry et al. · ICST</div>
      <h4 style="color: #38bdf8">About</h4>
      <p>Machine learning offers a fast alternative to expensive flaky test detection, but its potential is often limited by poor data encoding. This research introduce FLAKE16, a new feature set designed to detect both standard and Order-Dependent (OD) flaky tests. Evaluating 26 Python projects, FLAKE16 outperformed existing feature sets by increasing detection accuracy (F1 score) for non-order-dependent tests by 13% and order-dependent tests by 17%.</p>
      <div class="research-actions">
         <a class="pdf-link" href="https://o-parry.github.io/papers/2022c.pdf" target="_blank">PDF →</a>
      </div>
   </div>
   <div class="research-card" data-year="2021">
      <span class="year-badge">2021</span>
      <h3>A Survey of Flaky Tests</h3>
      <div class="research-meta">Parry et al. · TOSEM</div>
      <h4 style="color: #38bdf8">About</h4>
      <p>This study provides a comprehensive overview of the flaky test landscape by systematically analyzing 76 core research papers. The paper categorize the current body of knowledge into four pillars: root causes, costs and consequences, detection strategies, and repair approaches. This survey serves as a foundational resource for practitioners and researchers to understand how flakiness threatens the validity of modern software testing.</p>
      <div class="research-actions">
         <a class="pdf-link" href="https://o-parry.github.io/papers/2021a.pdf" target="_blank">PDF →</a>
      </div>
   </div>
   <div class="research-card" data-year="2020">
      <span class="year-badge">2020</span>
      <h3>Flake It ’Till You Make It: Using Automated Repair to Induce and Fix Latent Test Flakiness</h3>
      <div class="research-meta">Parry et al. · APR</div>
      <h4 style="color: #38bdf8">About</h4>
      <p>The most efficient time to fix a flaky test is at the moment of creation, yet many tests possess "Latent Flakiness", non-determinism that exists but has not yet manifested. The paper argues that ignoring latent flakiness leads to higher long-term costs and degraded test suites. This study explores how automated program repair (APR) techniques can be used to proactively surface and fix these hidden issues before they disrupt the development pipeline.
      </p>
      <div class="research-actions">
         <a class="pdf-link" href="https://o-parry.github.io/papers/2020a.pdf" target="_blank">PDF →</a>
      </div>
   </div>
</div>

<script>
  document.addEventListener('DOMContentLoaded', () => {
    const tabs = document.querySelectorAll('.research-tab');
    const panels = {
      'tab-testflare': document.getElementById('tab-testflare'),
      'tab-team': document.getElementById('tab-team')
    };
    const yearFilter = document.getElementById('year-filter-global');

    function activateTab(id) {
      tabs.forEach(t => t.classList.toggle('active', t.dataset.target === id));
      Object.entries(panels).forEach(([pid, panel]) => panel.hidden = pid !== id);
      applyYearFilter();
    }

    tabs.forEach(tab => tab.addEventListener('click', () => activateTab(tab.dataset.target)));

    function applyYearFilter() {
      const year = yearFilter.value;
      const activePanel = Object.values(panels).find(p => !p.hidden);
      if (!activePanel) return;
      activePanel.querySelectorAll('.research-card').forEach(card => {
        const show = year === 'all' || card.dataset.year === year;
        card.style.display = show ? '' : 'none';
      });
    }

    yearFilter.addEventListener('change', applyYearFilter);

    activateTab('tab-testflare');
  });
</script>

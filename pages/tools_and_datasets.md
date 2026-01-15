---
layout: default
title: Team
permalink: /tools_and_datasets
---

<link rel="stylesheet" href="/assets/css/tools_and_dataset.css">
<h1>Tools & Dataset</h1>
<div class="tools-container">
   <div class="research-header">
      <div class="research-header-inner">
         <div class="research-tabs">
            <button class="research-tab active" data-target="tools-panel">Tools</button>
            <button class="research-tab" data-target="datasets-panel">Datasets</button>
         </div>
      </div>
   </div>
   <div class="tools-list">
      <div id="tools-panel" class="tools-panel">
         <div class="tool-card">
            <h2>Pytest-flakefighters</h2>
            <div class="tool-meta">Pytest Plugin · Available as an open-source Python package · Flaky Test Detection & Classification</div>
            <p>
               <strong>Pytest-flakefighters</strong> is a pytest plugin implementing flaky test failure detection and classification. The plugin is composed of a collection of heuristics that work together to determine whether a test failure is genuine or flaky.
            </p>
            <p>
               These heuristics come in two flavours: those that execute <em>live after each test</em>, and those that run <em>after the entire test suite</em> completes. All heuristics extend the <code>FlakeFighter</code> base class and implement the <code>flaky_failure</code> method, which returns <code>true</code> when a failure is deemed flaky.
            </p>
            <div class="tool-actions">
               <a class="tool-link" href="https://github.com/test-flare/pytest-flakefighters" target="_blank">View on GitHub</a>
               <a class="tool-link" href="https://pypi.org/project/pytest-flakefighters/" target="_blank">Install via PyPI</a>
            </div>
         </div>
      </div>
      <div id="datasets-panel" class="tools-panel" hidden>
         <div class="tool-card">
            <h2>Replication Dataset: Test Flimsiness (ICSE 2026)</h2>
            <div class="tool-meta">Replication Package · Dataset</div>
            <p>
               This replication package accompanies the Test FLARE research paper <em>“Test Flimsiness: Characterizing Flakiness Induced by Mutation to the Code Under Test”</em> (ICSE 2026).
            </p>
            <p>
               The dataset contains all experimental artefacts required to reproduce the study, supporting transparency, repeatability, and further investigation into mutation-induced flaky test behaviour.
            </p>
            <div class="tool-actions">
               <a class="tool-link" href="https://orda.shef.ac.uk/articles/dataset/Dataset_for_ICSE_2026_Paper_Test_Flimsiness_Characterizing_Flakiness_Induced_by_Mutation_to_the_Code_Under_Test_/30417847?file=58959484" target="_blank">Access Dataset</a>
            </div>
         </div>
      </div>
   </div>
</div>

<script>
  document.addEventListener('DOMContentLoaded', () => {
    const tabs = document.querySelectorAll('.research-tab');
    const panels = document.querySelectorAll('.tools-panel');

    tabs.forEach(tab => {
      tab.addEventListener('click', () => {
        const target = tab.dataset.target;

        tabs.forEach(t => t.classList.toggle('active', t === tab));
        panels.forEach(p => p.hidden = p.id !== target);
      });
    });
  });
</script>

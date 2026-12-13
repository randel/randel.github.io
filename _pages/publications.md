---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
redirect_from:
  - /publications/
---

<link rel="stylesheet" href="{{ '/assets/css/home.css' | relative_url }}">
<link rel="stylesheet" href="{{ '/assets/css/research.css' | relative_url }}">

<div class="pub-legend">
  Selected papers, grouped by research area and the NIH grant that supports it.
  <strong>Bold</strong> = J. Wang. <u>Underlined</u> = student. * = corresponding author.
  For the complete list, see <a href="https://scholar.google.com/citations?user=q9paCroAAAAJ">Google Scholar</a>
  or my <a href="{{ '/files/Wang_CV.pdf' | relative_url }}">CV</a>.
</div>

<div class="research">

  <!-- R01AG099232: spatial proteogenomics -->
  <section class="grant grant-spatial" aria-labelledby="grant-r01ag099232">
    <p class="grant-id">NIH R01AG099232</p>
    <h2 class="grant-title" id="grant-r01ag099232">Statistical methods for spatial proteogenomics data in Alzheimer's disease</h2>

    {% assign spinfer_fig = site.static_files | where: "path", "/images/research/r01ag099232-spinfer-fig1.png" | first %}
    {% unless spinfer_fig %}{% assign spinfer_fig = site.static_files | where: "path", "/images/research/r01ag099232-spinfer-fig1.jpg" | first %}{% endunless %}
    {% if spinfer_fig %}
    <figure class="grant-figure fig-wide">
      <a class="fig-scroll" href="{{ spinfer_fig.path | relative_url }}" aria-label="Open the full-size SPInfer overview figure">
        <img src="{{ spinfer_fig.path | relative_url }}" width="2400" height="1414" loading="lazy"
             alt="Overview of SPInfer: expert-annotated immunofluorescence images of human prefrontal cortex, benchmarking and fine-tuning of Cellpose-SAM, and downstream analyses of cell fractions, Alzheimer's disease pathology, cell typing, and cell morphology.">
      </a>
      <figcaption>Overview of SPInfer, reproduced from Fig. 1 of the preprint below (CC BY 4.0).</figcaption>
    </figure>
    {% else %}
    <p class="fig-pending">
      The SPInfer overview is shown in
      <a href="https://doi.org/10.64898/2026.10.22.761199">Fig. 1 of the preprint</a>.
    </p>
    {% endif %}

    <p class="grant-summary">
      Spatial proteogenomics measures genes and proteins in intact brain tissue while keeping
      their locations. We develop methods to identify individual cells in large image collections,
      map how cells are arranged and interact with their neighbors, and compare these patterns
      between people with Alzheimer's disease and controls. Our SPInfer workflow fine-tunes a
      segmentation foundation model with expert annotations of human prefrontal cortex. It more
      than doubled cell segmentation accuracy and linked higher fractions of OLIG2-positive cells
      to greater tangle and plaque burden.
    </p>

    <ul class="pub-list">
      <li>
        <span class="m-name">SPInfer</span>
        <span class="m-cite"><u>You L</u>, Durbin JL, Meng G, Stallaert W, Li G, Uttam S, Feng H, Glausier JR*, <strong>Wang J</strong>*.
          Overcoming segmentation bottleneck in brain tissue for spatial proteomic inference at population scale.
          <cite>bioRxiv</cite>. 2026.
          <span class="m-links"><a href="https://doi.org/10.64898/2026.10.22.761199">doi:10.64898/2026.10.22.761199</a></span></span>
      </li>
    </ul>
  </section>

  <!-- R01AG080590: cellular deconvolution -->
  <section class="grant grant-deconv" aria-labelledby="grant-r01ag080590">
    <p class="grant-id">NIH R01AG080590</p>
    <h2 class="grant-title" id="grant-r01ag080590">Statistical methods for population-level cell-type-specific analyses of tissue omics data for Alzheimer's disease</h2>

    <figure class="grant-figure fig-wide">
      <a class="fig-scroll" href="{{ '/images/research/r01ag080590-deconvolution.png' | relative_url }}" aria-label="Open the full-size deconvolution pipeline figure">
        <img src="{{ '/images/research/r01ag080590-deconvolution.png' | relative_url }}" width="2400" height="564" loading="lazy"
             alt="Pipeline from a single-cell reference and bulk tissue omics to cell-type fractions (EnsDeconv, HiDecon, scMD, BLEND, EMixed), then to cell-type-specific omics (MIND, bMIND), and then to cell-type-specific eQTL, differential expression, and network analyses.">
      </a>
    </figure>

    <p class="grant-summary">
      Population studies often measure bulk tissue, which mixes signals from many cell types.
      Using single-cell references, we estimate the cell-type fractions in each sample and then
      each person's cell-type-specific expression. These estimates support cell-type-specific
      eQTL, differential expression, and network analyses.
    </p>

    <h3 class="method-group">Cell-type fractions</h3>
    <ul class="pub-list">
      <li>
        <span class="m-name">BLEND</span>
        <span class="m-cite"><u>Huang P</u>*, <u>Cai M</u>, McKennan C, <strong>Wang J</strong>*.
          BLEND: probabilistic cellular deconvolution with individualized single-cell reference integration.
          <cite>Genome Biology</cite>. 2025;26(1):328.
          <span class="m-links"><a href="https://doi.org/10.1186/s13059-025-03765-6">doi:10.1186/s13059-025-03765-6</a></span></span>
      </li>
      <li>
        <span class="m-name">EMixed</span>
        <span class="m-cite"><u>Cai M</u>, <u>Zhao K</u>, <u>Huang P</u>, Celed&oacute;n JC, McKennan C, Chen W, <strong>Wang J</strong>*.
          EMixed: probabilistic multi-omics cellular deconvolution of bulk omics data.
          <cite>Journal of Data Science</cite>. 2025;23(4):592-606.
          <span class="m-links"><a href="https://doi.org/10.6339/25-JDS1170">doi:10.6339/25-JDS1170</a></span></span>
      </li>
      <li>
        <span class="m-name">HiDecon</span>
        <span class="m-cite"><u>Huang P</u>, <u>Cai M</u>, Lu X, McKennan C, <strong>Wang J</strong>*.
          Accurate estimation of rare cell type fractions from tissue omics data via hierarchical deconvolution.
          <cite>Annals of Applied Statistics</cite>. 2024;18(2):1178-1194.
          <span class="m-links"><a href="https://doi.org/10.1214/23-AOAS1829">doi:10.1214/23-AOAS1829</a></span>
          <span class="m-note">Research Poster Award, ICSA Applied Statistics Symposium, 2023; Student Research Award, New England Statistics Symposium, 2023.</span></span>
      </li>
      <li>
        <span class="m-name">scMD</span>
        <span class="m-cite"><u>Cai M</u>, Zhou J, McKennan C, <strong>Wang J</strong>*.
          scMD facilitates cell type deconvolution using single-cell DNA methylation references.
          <cite>Communications Biology</cite>. 2024;7(1):1.
          <span class="m-links"><a href="https://doi.org/10.1038/s42003-023-05690-5">doi:10.1038/s42003-023-05690-5</a></span>
          <span class="m-note">Editors' Highlights.</span></span>
      </li>
      <li>
        <span class="m-name">EnsDeconv</span>
        <span class="m-cite"><u>Cai M</u>, <u>Yue M</u>, Chen T, Liu J, Forno E, Lu X, Billiar T, Celed&oacute;n JC, McKennan C, Chen W, <strong>Wang J</strong>*.
          Robust and accurate estimation of cellular fraction from tissue omics data via ensemble deconvolution.
          <cite>Bioinformatics</cite>. 2022;38(11):3004-3010.
          <span class="m-links"><a href="https://doi.org/10.1093/bioinformatics/btac279">doi:10.1093/bioinformatics/btac279</a></span></span>
      </li>
    </ul>

    <h3 class="method-group">Cell-type-specific expression</h3>
    <ul class="pub-list">
      <li>
        <span class="m-name">bMIND</span>
        <span class="m-cite"><strong>Wang J</strong>*, Roeder K*, Devlin B*.
          Bayesian estimation of cell type-specific gene expression with prior derived from single-cell data.
          <cite>Genome Research</cite>. 2021;31(10):1807-1818.
          <span class="m-links"><a href="https://doi.org/10.1101/gr.268722.120">doi:10.1101/gr.268722.120</a></span></span>
      </li>
      <li>
        <span class="m-name">MIND</span>
        <span class="m-cite"><strong>Wang J</strong>, Devlin B, Roeder K.
          Using multiple measurements of tissue to estimate subject- and cell-type-specific gene expression.
          <cite>Bioinformatics</cite>. 2020;36(3):782-788.
          <span class="m-links"><a href="https://doi.org/10.1093/bioinformatics/btz619">doi:10.1093/bioinformatics/btz619</a></span></span>
      </li>
    </ul>
  </section>

  <!-- R21AG087057: heterogeneous mediation -->
  <section class="grant grant-mediation" aria-labelledby="grant-r21ag087057">
    <p class="grant-id">NIH R21AG087057</p>
    <h2 class="grant-title" id="grant-r21ag087057">Heterogeneous genetic effects and mediation in Alzheimer's disease</h2>

    <figure class="grant-figure fig-compact">
      <a href="{{ '/images/research/r21ag087057-mediation.png' | relative_url }}" aria-label="Open the full-size mediation diagram">
        <img src="{{ '/images/research/r21ag087057-mediation.png' | relative_url }}" width="1800" height="774" loading="lazy"
             alt="Mediation diagram in which APOE genotype affects late-life cognition directly and indirectly through Alzheimer's disease pathology, with age, gender, and other moderators acting on each path.">
      </a>
    </figure>

    <p class="grant-summary">
      Genetic risk, such as APOE genotype, can affect late-life cognition directly or through
      Alzheimer's disease pathology. These effects may differ by age, gender, and other
      characteristics. We develop causal mediation methods that estimate how the direct and
      indirect effects vary across people.
    </p>

    <ul class="pub-list">
      <li>
        <span class="m-name">HMBART</span>
        <span class="m-cite"><u>Liu C</u>, Qin X*, Talisa VB, <strong>Wang J</strong>*.
          Heterogeneous causal mediation analysis using Bayesian additive regression trees.
          <cite>Biometrics</cite>. 2026;82(2):ujag079.
          <span class="m-links"><a href="https://doi.org/10.1093/biomtc/ujag079">doi:10.1093/biomtc/ujag079</a></span>
          <span class="m-note">Student Paper Award, Health Policy Statistics Section, American Statistical Association, 2025.</span></span>
      </li>
    </ul>
  </section>

</div>

<style>
.project-item{
  margin: 26px 0 45px 0;
  padding: 24px;
  background: #ffffff;
  border: 1px solid #e5e5e5;
  border-radius: 10px;
  box-shadow: 0 4px 14px rgba(0,0,0,.05);
}

/* Group headings */
.project-group{
  margin: 18px 0 8px 0;
  font-size: 1.25rem;
  font-weight: 900;
}
.project-group-note{
  margin: 0 0 12px 0;
  opacity: .85;
}

/* Single separator between the two big categories */
.project-divider{
  border: none;
  border-top: 1px solid rgba(255,255,255,.12);
  margin: 22px 0 22px 0;
}

/* Project title (orange). If you don't want it clickable, remove <a> in HTML. */
.project-title{
  font-size: 1.35rem;
  font-weight: 800;
  margin: 0 0 6px 0;
  color: orange;
}
.project-title a{
  text-decoration: none;
  color: orange;
}
.project-title a:hover{
  color: orange;
  text-decoration: underline;
}

/* Summary */
.project-summary{
  margin: 0 0 10px 0;
  line-height: 1.55;
}

/* Figure */
.project-figure{ margin: 0 0 10px 0; }
.project-figure img{
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  border-radius: 10px;
}

/* Meta lines */
.project-meta{
  margin: 0 0 6px 0;
  line-height: 1.45;
  text-align: left !important;
}

/* Label style: bold ONLY */
.project-label{
  font-weight: 800;
  font-style: normal;
}

/* Publication rows */
.pub-list{
  margin-top: 4px;
  text-align: left !important;
}
.pub-row{
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  margin: 3px 0;
  line-height: 1.38;
}

/* IMPORTANT: avoid conflict with theme's .pub-title by using proj-pub-title */
.proj-pub-title{
  flex: 1 1 auto;
  min-width: 0;
}
.proj-pub-title a{ text-decoration: none; }
.proj-pub-title a:hover{ text-decoration: underline; }

/* Journal badge: boxed, no special color */
.pub-badge{
  display: inline-block;
  flex: 0 0 auto;
  margin-left: auto;
  padding: 3px 10px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 800;
  line-height: 1.2;

  color: inherit;
  border: 1px solid rgba(255,255,255,.35);
  background: transparent;

  white-space: nowrap;
  min-width: 0;
  text-align: right;
}

/* Related code: underlined, but NOT blue */
.code-item{
  margin-right: 14px;
  white-space: nowrap;
}
.code-item a,
.code-item a:visited{
  color: inherit;
  text-decoration: underline;
}
.code-item a:hover{
  color: inherit;
  text-decoration: underline;
}

@media (max-width: 600px) {
  .project-item { padding: 18px; }
  .code-item { white-space: normal; overflow-wrap: anywhere; }
}
</style>


<!-- ===================== -->
<!-- Group 1: Applications -->
<!-- ===================== -->

<!-- Project 1 -->
<div class="project-item">
  <div class="project-title">
   Statistics and Generative AI for Health
  </div>

  <p class="project-summary">
    We develop statistical and generative AI methods for complex health and biomedical data, including electronic health records and longitudinal biomedical trajectories, with an emphasis on modeling heterogeneity and missingness, synthesizing realistic data, and enabling reliable prediction and inference.
  </p>

  <div class="project-figure">
    <img src="assets/img/ehr.jpg" alt="Project figure">
  </div>

  <div class="project-meta">
    <span class="project-label">Representative publications:</span>

    <div class="pub-list">
      
      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://projecteuclid.org/journals/annals-of-statistics/volume-54/issue-6/Smooth-flow-matching-for-synthesizing-functional-data/10.1214/26-AOS2661.short">Smooth Flow Matching for Synthesizing Functional Data</a>
        </span>
        <span class="pub-badge">AOS</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1080/01621459.2026.2625441">Functional-SVD for Heterogeneous Trajectories: Case Studies in Health</a>
        </span>
        <span class="pub-badge">JASA</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1016/j.jbi.2025.104933">Integrated Analysis for Electronic Health Records with Structured and Sporadic Missingness</a>
        </span>
        <span class="pub-badge">JBI</span>
      </div>
      
       <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://academic.oup.com/biostatistics/article-abstract/27/1/kxag044/9269746?redirectedFrom=fulltext">Associating High-Dimensional Longitudinal Datasets through an Efficient Cross-Covariance Decomposition</a>
        </span>
        <span class="pub-badge">Biostatistics</span>
      </div>
      
      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://arxiv.org/abs/2606.29105">Panel Flow Matching: A Generative Approach to Learning Distributions of Longitudinal Data</a>
        </span>
        <span class="pub-badge">Preprint</span>
      </div>
      
      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://arxiv.org/abs/2610.24233">Censored Flow Matching for Synthetic Time-to-Event Generation</a>
        </span>
        <span class="pub-badge">Preprint</span>
      </div>
      
    </div>
  </div>

  <p class="project-meta">
    <span class="project-label">Related code:</span>

    <span class="code-item">
      <a href="https://github.com/Jianbin-Tan/Smooth-Flow-Matching">Smooth Flow Matching</a>
    </span>

    <span class="code-item">
      <a href="https://github.com/Jianbin-Tan/Functional-Singular-Value-Decompostion">Functional Singular Value Decomposition</a>
    </span>

    <span class="code-item">
      <a href="https://github.com/Tan-jianbin/Macomss">Matrix Completion with Structured and Sporadic Missingness</a>
    </span>
    
    <span class="code-item">
      <a href="https://github.com/Tan-jianbin/Functional-Aggregated-Cross-covariance-Decomposition-FACD">Functional Aggregated Cross-Covariance Decomposition</a>
    </span>
  </p>
</div>

<!-- Project 2 (Group 1) -->
<div class="project-item">
  <div class="project-title">
    Statistics for Epidemiology and Public Health
  </div>

  <p class="project-summary">
    We develop statistical methods for dynamic epidemiologic and public health data, with an emphasis on causal inference, disease transmission modeling, and longitudinal association discovery, to evaluate interventions, understand population-level health dynamics, and support evidence-based public health decisions.
  </p>

  <div class="project-figure">
    <img src="assets/img/epi.jpg" alt="Project figure">
  </div>

  <div class="project-meta">
    <span class="project-label">Representative publications:</span>

    <div class="pub-list">
      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1080/01621459.2021.1897015">The Effects of Stringent and Mild Interventions for Coronavirus Pandemic</a>
        </span>
        <span class="pub-badge">JASA</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1017/S0950268822001467">Transmission Roles of Symptomatic and Asymptomatic COVID-19 Cases: A Modelling Study</a>
        </span>
        <span class="pub-badge">I&amp;E</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1214/24-AOAS1989">Functional Clustering for Longitudinal Associations between Social Determinants of Health and Stroke Mortality in the U.S.</a>
        </span>
        <span class="pub-badge">AOAS</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1111/biom.13814">Age-Related Model for Estimating the Symptomatic and Asymptomatic Transmissibility of COVID-19 Patients</a>
        </span>
        <span class="pub-badge">BIOM</span>
      </div>
    </div>
  </div>

  <p class="project-meta">
    <span class="project-label">Related code:</span>

    <span class="code-item">
      <a href="https://github.com/tingT0929/The-Effects-of-Stringent-and-Mild-Interventions">Causal Inference for Epidemic Interventions</a>
    </span>

    <span class="code-item">
      <a href="https://github.com/fl81224/Functional-Clustering-of-Longitudinal-Associations?tab=readme-ov-file">Functional Clustering of Longitudinal Associations</a>
    </span>

    <span class="code-item">
      <a href="https://github.com/Jianbin-Tan/Age-related-Model-for-COVID-19-Epidemic">Age-Stratified Epidemic Model</a>
    </span>
  </p>
</div>

<!-- 
<div class="project-item">
  <div class="project-title">
    <a href="">Environmental Modelling</a>
  </div>

  <p class="project-summary">
    This project develops statistical methods for environmental daily curves (commonly modeled as functional time series), which exhibit multi-way dependencies due to complicated environmental measurement processes. We focus on frequency-domain approaches for dependence-aware inference, enabling tasks such as prediction, graph/network inference, and data integration in environmental applications.
  </p>

  <div class="project-figure">
    <img src="assets/img/PM25.jpg" alt="Project figure">
  </div>

  <div class="project-meta">
    <span class="project-label">Representative publications:</span>

    <div class="pub-list">
      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://www.tandfonline.com/doi/full/10.1080/01621459.2024.2302198">Graphical Principal Component Analysis of Multivariate Functional Time Series</a>
        </span>
        <span class="pub-badge">JASA</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://arxiv.org/abs/2408.02343">A Unified Principal Components Analysis of Functional Time Series</a>
        </span>
        <span class="pub-badge">Preprint</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1002/sta4.70140">A Frequency-Domain Approach for Integrating Multiple Functional Time Series</a>
        </span>
        <span class="pub-badge">STAT</span>
      </div>
    </div>
  </div>

  <p class="project-meta">
    <span class="project-label">Related code:</span>

    <span class="code-item">
      <a href="https://github.com/Jianbin-Tan/GFPCA">Graphical Functional Principal Component Analysis</a>
    </span>
  </p>
</div>

<hr class="project-divider">
-->


<!-- Project 1 (Group 2) -->
<div class="project-item">
  <div class="project-title">
    Structure-Aware Methods for Complex Data
  </div>

  <div class="project-summary">
  <p>
    From a methodological perspective, my research centers on developing flexible, theoretically grounded, and structure-aware methods tailored to functional, longitudinal, and dynamic data, as well as other data with temporal or spatial structure.
  </p>

  <p>
    I focus on leveraging statistical principles and  mathematical structures intrinsic to complex data to uncover dependence patterns, causal relationships, and latent mechanisms, particularly when the data are noisy, dependent, incompletely observed, or high-dimensional. 
    My contributions span dimension reduction, generative modeling, association discovery, causal inference, operator learning, and differential-equation-based learning.
  </p>
</div>
  
  <div class="project-figure">
    <img src="assets/img/functional-curves.jpg" alt="Ensemble of smooth functional curves">
  </div>

  <div class="project-meta">
    <span class="project-label">Representative publications:</span>

    <div class="pub-list">
    
      
      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://projecteuclid.org/journals/annals-of-statistics/volume-54/issue-6/Smooth-flow-matching-for-synthesizing-functional-data/10.1214/26-AOS2661.short">Smooth Flow Matching for Synthesizing Functional Data</a>
        </span>
        <span class="pub-badge">AOS</span>
      </div>
      

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1080/01621459.2026.2625441">Functional-SVD for Heterogeneous Trajectories: Case Studies in Health</a>
        </span>
        <span class="pub-badge">JASA</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://www.tandfonline.com/doi/full/10.1080/01621459.2024.2302198">Graphical Principal Component Analysis of Multivariate Functional Time Series</a>
        </span>
        <span class="pub-badge">JASA</span>
      </div>

       <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1093/jrsssb/qkae031">Green’s Matching: an Efficient Approach to Parameter Estimation in Complex Dynamic Systems</a>
        </span>
        <span class="pub-badge">JRSSB</span>
      </div>
      
      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://academic.oup.com/biostatistics/article-abstract/27/1/kxag044/9269746?redirectedFrom=fulltext">Associating High-Dimensional Longitudinal Datasets through an Efficient Cross-Covariance Decomposition</a>
        </span>
        <span class="pub-badge">Biostatistics</span>
      </div>
      
             <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://arxiv.org/abs/2606.29105">Panel Flow Matching: A Generative Approach to Learning Distributions of Longitudinal Data</a>
        </span>
        <span class="pub-badge">Preprint</span>
      </div>
      
       <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://arxiv.org/abs/2610.24233">Censored Flow Matching for Synthetic Time-to-Event Generation</a>
        </span>
        <span class="pub-badge">Preprint</span>
      </div>

    </div>
  </div>

  <p class="project-meta">
    <span class="project-label">Related code:</span>

    <span class="code-item">
      <a href="https://github.com/Jianbin-Tan/Smooth-Flow-Matching">Smooth Flow Matching</a>
    </span>

    <span class="code-item">
      <a href="https://github.com/Jianbin-Tan/Functional-Singular-Value-Decompostion">Functional Singular Value Decomposition</a>
    </span>
    
     <span class="code-item">
      <a href="https://github.com/Jianbin-Tan/GFPCA">Graphical Functional Principal Component Analysis</a>
    </span>
    
    <span class="code-item">
      <a href="https://github.com/Tan-jianbin/Statistical-Inference-in-General-order-Dynamic-Systems">Green's Matching</a>
    </span>
    
    <span class="code-item">
      <a href="https://github.com/Tan-jianbin/Functional-Aggregated-Cross-covariance-Decomposition-FACD">Functional Aggregated Cross-Covariance Decomposition</a>
    </span>

  </p>
</div>

<!-- Project 2 (Group 2) -->
<!-- 
<div class="project-item">
  <div class="project-title">
    <a href="">Statistical Learning of Differential Equations</a>
  </div>

  <p class="project-summary">
    This research focuses on developing statistical methods for differential equation inference, including parameter estimation and vector field inference,
    as well as differential-equation–based generative modeling and other related tasks.
  </p>
  
  <div class="project-figure">
    <img src="assets/img/ode.jpg" alt="Project figure">
  </div>

  <div class="project-meta">
    <span class="project-label">Representative publications:</span>

    <div class="pub-list">
      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1093/jrsssb/qkae031">Green’s Matching: an Efficient Approach to Parameter Estimation in Complex Dynamic Systems</a>
        </span>
        <span class="pub-badge">JRSSB</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://arxiv.org/abs/2508.13831">Smooth Flow Matching for Synthesizing Functional Data</a>
        </span>
        <span class="pub-badge">Preprint</span>
      </div>
      
       <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://doi.org/10.1111/biom.13814">Age-Related Model for Estimating the Symptomatic and Asymptomatic Transmissibility of COVID-19 Patients</a>
        </span>
        <span class="pub-badge">BIOM</span>
      </div>

      <div class="pub-row">
        <span class="proj-pub-title">
          <a href="https://arxiv.org/abs/2507.20072">Sparse Equation Matching: a Derivative-Free Learning for General-Order Dynamical Systems</a>
        </span>
        <span class="pub-badge">Preprint</span>
      </div>

  
    </div>
  </div>

  <p class="project-meta">
    <span class="project-label">Related code:</span>

    <span class="code-item">
      <a href="https://github.com/Tan-jianbin/Statistical-Inference-in-General-order-Dynamic-Systems">Green's Matching</a>
    </span>

    <span class="code-item">
      <a href="https://github.com/Jianbin-Tan/Smooth-Flow-Matching">Smooth Flow Matching</a>
    </span>

    <span class="code-item">
      <a href="https://github.com/Jianbin-Tan/Age-related-Model-for-COVID-19-Epidemic">Age-Stratified Epidemic Model</a>
    </span>
  </p>
</div>
-->

---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
author: "Sounak Paul"
redirect_from:
  - /resume
---

{% include base_path %}

Sounak Paul
===========

* Phone: +1 (919) 337-8389
* Website: https://paulsounak96.github.io | LinkedIn: linkedin.com/in/paulsounak96 | GitHub: github.com/paulsounak96

Education
=========
* Ph.D in Statistics, University of Chicago (Oct 2019 -- Aug 2024), GPA: 3.92/4.00
* MSc in Mathematics, University of Alberta (Sep 2017 -- Aug 2019), GPA: 4.00/4.00
* Bachelor of Mathematics (B.Math), Indian Statistical Institute (Aug 2014 -- May 2017), First Division with Distinction (Class Rank: 2)

Skills
======
* Research areas: Applied statistics and statistical learning, probabilistic ML and uncertainty quantification, optimization, time-series forecasting, deep learning, computer vision (2D/3D), generative AI
* Languages: Python, SQL, C/C++, Bash, R, Go, SAS
* Frameworks and libraries: PyTorch, Tensorflow, scikit-learn, XGBoost, OpenCV
* Tools and platforms: AWS Sagemaker, Snowflake, MLFlow, Docker, Kubernetes, GitHub Actions

Experience
==========
* Data Scientist (PhD-level position), Welltower, Dallas, TX (July 2026 -- Present)
  * Built end-to-end AWS SageMaker pipelines for senior housing revenue, operating expense, and labor forecasting, developing probabilistic models using Quantile Random Forests, boosting methods, and cascading prediction approaches. Owned data engineering through validation, model registration, and batch/real-time inference; advanced the operating-performance pipeline to UAT and the labor model toward deployment.
  * Expanded operating-performance model training coverage from 631 to 836 properties while reducing revenue WAPE by 23% and operating-expense WAPE by 29% versus legacy models. These improvements represented an estimated $440K--$730K annualized reduction in dollar-equivalent forecast error per property.
  * Developed labor forecasting models spanning 851 properties across 42 operators, reducing WAPE from 20.3% to 10.7% (47% relative reduction) and systematic bias from -15.3% to +0.2%. Average daily labor-hours prediction error fell from 58.3 to 30.7 hours, equivalent to an estimated $220K-$320K annualized reduction in labor-cost forecast error per property.
* Research Statistician Developer, SAS Institute Inc., Cary, NC (Aug 2024 -- June 2026)
  * Developed a hybrid quantum--classical optimization framework with D-Wave, formulating automatic forecasting model selection across 10,000+ time series as a QUBO problem. Implemented scalable subproblem decomposition for instances beyond the practical reach of exact mixed-integer optimization and integrated D-Wave Leap hybrid solvers into SAS Viya, reducing model-selection time by approximately 60% versus simulated annealing at equivalent solution quality.
  * Co-developed a patent-pending agentic code-triage system integrating LLM-based workflows (RAG and MCP) with static and dynamic program analysis to identify performance bottlenecks, security vulnerabilities, and code inefficiencies. Implementing recommended optimizations reduced runtime by approximately 93% on targeted workloads.
  * Developed generative-AI and scientific-computing components in Python, C, Go, and SAS for SAS Viya Copilot, collaborating with customers, technical support, and QA to deliver production features across four Viya long-term-support release cycles.
* Forecasting R&D Intern, SAS Institute Inc. (Remote) (Jun -- Aug 2022 and 2023)
  * Developed a multi-objective black-box optimization method using genetic algorithms to jointly tune seasonal and subset specifications of general ARIMA models and the Box--Cox transformation parameter.
  * Achieved up to 40% improvement in out-of-sample RMSE over auto-ARIMA and SAS Diagnose; the work contributed to a granted U.S. patent and a research paper under review.

Selected Research Projects
==========================
{% for post in site.portfolio reversed %}
{% include archive-single.html %}
{% endfor %}

Publications and patents
=========================
{% for post in site.publications reversed %}
{% include archive-single-cv.html %}
{% endfor %}

Awards and Achievements
=======================
* Dr. Josephine M. Mitchell Scholarship, University of Alberta | 2018
* Pundit RD Sharma Memorial Graduate Award, University of Alberta | 2017
* University of Alberta Master's Scholarship, University of Alberta | 2017
* Visiting Student Research Program Fellowship, TIFR Bombay & TIFR CAM | 2016
* KVPY Scholarship, IISc Bangalore and Dept. of Science and Technology, India | 2013
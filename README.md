# Machine Learning – Computer labs

```
lab1/       Lab 1 (k-NN, linear/logistic regression)
lab2/       Lab 2 (regularization, decision trees, PCA)
lab3/       Lab 3 (kernel methods, SVMs, neural networks)
lab_block2/ Lab block 2 (ensemble methods, mixture models, generative models)
renv/       Shared R environment for all labs (renv.lock at the root)
```

Each lab folder has the same layout:

```
data/       Datasets for that lab
docs/       Lab instructions (and any course-provided code)
report/     labN_report.Rmd – all code and answers; knits to the PDF report
```

Start R at the repository root (so `.Rprofile` activates renv) and knit a
report with, e.g., `rmarkdown::render("lab1/report/lab1_report.Rmd")`.
All code is printed automatically in the appendix at the end of each PDF.

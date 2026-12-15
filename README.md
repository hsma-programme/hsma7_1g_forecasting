# HSMA-7 Module 1G: Forecasting

## Information for students

### Link to materials

**You can view the slides for this module at: <https://hsma-programme.github.io/hsma7_1g_forecasting/>**

### GitHub codespaces

If you are having trouble completing the exercises on your own machine, you can work on them via GitHub codespaces in the browser.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://github.com/codespaces/new?hide_repo_select=true&repo=1488562788&skip_quickstart=true&ref=main)

When you open codespaces, it will install Python 3.14 and the packages required for the exercises. You can confirm this has set-up correctly by running `python --version` and `pip list` from terminal and checking the list of installed packages.

![](slides/template/banner_hq.png)

<br>

## Viewing the slides locally

The slides environment is defined in `slides/requirements.txt`. You can set up the environment using mamba:

```
mamba create --name hsma7_1g_forecasting python=3.14.10
mamba activate hsma7_1g_forecasting
pip install -r slides/requirements.txt
```

Then run:

```
quarto preview slides/slides.qmd
```

<br>

## Solutions

Solutions for the exercises are on Dropbox (`Planet_HSMA/HSMA_7/solutions/1G_forecasting`). After the session, these should be uploaded to this GitHub repository.

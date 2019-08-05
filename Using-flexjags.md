
What you'll find here:

* [What is  **flexjags**?](#what-is-flexjags)
* [Installing **flexjags**](#installing-flexjags)
* [Running **flexjags**](#running-flexjags)
* [Using **flexjags**](#using-flexjags)
* [Creating example packs for **flexjags**](#creating-example-packs-for-flexjags)

# What is **flexjags**?

![the interface](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/chains.png)


**flexjags** is an R package that uses [rmarkdown](https://rmarkdown.rstudio.com), [shiny](https://shiny.rstudio.com), and [JAGS](http://mcmc-jags.sourceforge.net) (with [rjags](https://cran.r-project.org/web/packages/rjags/index.html)) to provide a simple interface to BUGS sampling. It is meant for teaching Bayesian inference; in particular, it is meant to be used in classroom and lab situations where it is important to be able to change and try code with minimal effort.

Main benefits:

* Graphical user interface requires minimal/no R
* Sampling can be done with the press of a button, allowing on-the-fly demonstrations
* Provides the basic, simple plots necessary for understanding MCMC results
* "Example packs" can be created with all necessary files for a course/lab

First, a warning: **flexjags** is meant for running locally on a computer on which you have permission to run arbitrary R code. Allowing **flexjags** to be accessed on a server and allowing others to run arbitrary R code (as **flexjags** allows) is a security risk.

# Installing **flexjags**

If you've installed the R package [`devtools`](https://cran.r-project.org/web/packages/devtools/index.html), you can install **flexjags** directly from GitHub.

```
devtools::install_github("richarddmorey/EssexSummerSchoolBayes",
    subdir = "shiny_demo/flexjags/flexjags", 
    dependencies = TRUE)
```

# Running **flexjags**

The `run_flexjags()` command will run **flexjags** with the default example pack.

```
flexjags::run_flexjags()
```

The interface should look something like this:

![flexjags](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/desc.png)

Alternatively, if you've created or obtained a directory containing example packs, you can specify the folder containing them using the `pack_dir` argument and **flexjags** will load them into its menu:

```
flexjags::run_flexjags( pack_dir = PACK_DIR )
```

# Using **flexjags**

## Sidebar

![the interface](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/sidebar.png)


Select an example pack from the example pack menu to load that pack. All necessary JAGS and R code for that example will be loaded under the corresponding tabs.

To initiate sampling, click the "▶ Sample" button in the sidebar. The samples will be drawn when needed; that is, when you click a tab that shows information about samples.

The sidebar contains the basic settings related to the sampling process:

* *Iterations*: Total number of MCMC samples to draw
* *Update*: The number of MCMC iterations between updates to the progress indicator
* *Eliminate data columns*: Ensure that variable names that are passed to JAGS as data are not returned as samples. This should usually be ON, but one might turn it OFF to see posterior predictive samples for missing data.
* *Variable(s)* to plot: Select a variable here to show the chain, etc. Selecting multiple variables will cause those variables to be displayed in the univariate and bivariate plot tabs.
* *Render output*: One can create output and plots in the data and post-sampling R code. If this setting is ON, then the plots will be rendered and displayed.


## Description

Contains the description of the example pack.

![description tab](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/desc.png)


## Chains

Shows the basic plots of the MCMC samples for the selected variable (or the first variable if more than one are selected). 

* Top: Time series plot of the samples, with *N<sub>eff</sub>*, the [effective sample size](https://www.rdocumentation.org/packages/coda/versions/0.19-1/topics/effectiveSize), displayed at the top right.
* Bottom left: The kernel density estimate, with 2.5% of the area in each tail coloured in red.
* Bottom right: The [autocorrelation function plot](https://www.rdocumentation.org/packages/stats/versions/3.5.1/topics/acf), showing the correlation between samples at various lags.

![chains tab](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/chains.png)


## Univariate

Shows posterior means and central credible intervals for all selected parameters. Thick lines are 50% intervals; thin lines are 95% intervals. Plots are created using [`bayesplot::mcmc_intervals`](https://cran.r-project.org/web/packages/bayesplot/vignettes/plotting-mcmc-draws.html#posterior-uncertainty-intervals).

![univariate tab](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/univariate.png)


## Bivariate

Shows univariate and bivariate posterior densities for all selected parameters. Plots are created using [`bayesplot::mcmc_pairs`](https://cran.r-project.org/web/packages/bayesplot/vignettes/plotting-mcmc-draws.html#bivariate-plots).

![bivariate tab](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/bivariate.png)


## Summaries

Posterior means, standard deviations, quantiles, etc. as calculated using the [`coda::summary.mcmc`](https://www.rdocumentation.org/packages/coda/versions/0.19-1/topics/summary.mcmc) function.

![summaries tab](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/summaries.png)


## JAGS code

A text box containing the complete JAGS code used for sampling. This code can be edited, and the edited code will be used when the "▶ Sample" button is next clicked.

![jags code tab](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/jags_code.png)


## JAGS inits

A text box containing R code for defining an object called `inits` that contains the initialization information for JAGS. This object will be passed to `rjags::jags.model`. See the [help for `rjags::jags.model`](https://www.rdocumentation.org/packages/rjags/versions/4-6/topics/jags.model) for more details. 

![jags inits tab](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/jags_inits.png)


## Data

A text box containing R code for defining the data that will be passed to JAGS. This code will be run, and objects defined in this code will then be passed to `rjags::jags.model`. 

If "Render output" is selected, then the code will be run as an rmarkdown report and the results, including any output or plots, will be shown in the right panel. See the [knitr spin](https://yihui.name/knitr/demo/stitch/) syntax for how to use comments to specify plot sizes and text.

**The code in this block is evaluated as is.** For this reason, **flexjags** should only be run on one's own computer, and not used on a server where execution of arbitrary code might be a security risk.

![data tab](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/data.png)



## Post-sampling

A text box containing R code for to be run after sampling is completed. Samples will be in an mcmc object called `samples`. The post-sampling code is run in the same environment as the code defining the data, so any data objects will also be available post-sampling.

If "Render output" is selected, then the code will be run as an rmarkdown report and the results, including any output or plots, will be shown in the right panel. See the [knitr spin](https://yihui.name/knitr/demo/stitch/) syntax for how to use comments to specify plot sizes and text.

 **The code in this block is evaluated as is.** For this reason, **flexjags** should only be run on one's own computer, and not used on a server where execution of arbitrary code might be a security risk.

![post-sampling tab](https://github.com/richarddmorey/EssexSummerSchoolBayes/raw/master/shiny_demo/flexjags/img/post.png)



# Creating example packs for **flexjags**

If you are teaching a course or running a lab about Bayesian inference, it can be helpful to have all your examples in one place. An "example pack" is just a folder containing the files that will be loaded into **flexjags** for the example, and any auxiliary files that are needed (e.g., data files). 

When R code is run for the example, it will be run in a working directory that contains all the files in the example pack directory.

For examples, see the default example packs here: [**flexjags** example packs](https://github.com/richarddmorey/EssexSummerSchoolBayes/tree/master/shiny_demo/flexjags/flexjags/inst/Rmd/example_packs) 

## Required files

Each example pack requires at least three files:

* `desc.md`: A markdown file containing a description of the example pack
* `model.jags`: A text file containing the JAGS model code (for the JAGS code tab)
* `data.R`: A text file containing the code that will define the data (for the Data tab)

## Optional files

You can also specify several optional files:

* `config.yml`: A YAML configuration file overriding the default settings 
* `init.R`: A text file containing the code that will define the initialization object (for the JAGS inits tab)
* `post.R`: A text file containing the code that will be run after sampling (for the Post-sampling tab)

### Contents of `config.yml`

Your optional `config.yml` might look something like this:

```
default:
  title: "Jackman Math Ach"
  iterations: [ 4000, 1000, 8000 ]
  update: [ 500, 100, 1000 ]
  default_var: "alpha[1]"
```

* `title` (character): A title for the example pack, to be shown in the menu. By default, the folder name is taken as the title
* `iterations` (integer array): MCMC iterations to take. The first element of the array is the default setting 
* `update` (integer array): MCMC iterations between progress updates. The first element of the array is the default setting
* `eliminate_data` (logical):  Whether to eliminate variables defined in the data from the JAGS output
* `render_output` (logical): Whether to render and display data and post sampling output and plots
* `default_var` (character): The name of the default variable to display after the first set of samples are taken

The defaults can be found in the [package `config.yml`](https://github.com/richarddmorey/EssexSummerSchoolBayes/blob/master/shiny_demo/flexjags/flexjags/inst/Rmd/config.yml).

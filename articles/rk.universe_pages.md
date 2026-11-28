# Plugin Ecosystem

## rk.universe ![rk.universe logo](figura/RK_PG.png)

[![R-universe
status](https://alfcano.r-universe.dev/badges/rk.universe)](https://alfcano.r-universe.dev)
[![pkgdown](https://github.com/alfcano/rk.universe/actions/workflows/pkgdown.yaml/badge.svg)](https://alfcano.github.io/rk.universe/)

**`rk.universe`** is a comprehensive collection of **+73 plugins and
add-ons** developed by Alfonso Cano. It is designed to massively expand
the statistical, analytical, and graphical capabilities of **RKWard**
through intuitive, interactive GUI interfaces.

With `rk.universe`, you can perform complex data manipulation,
geospatial visualization, and professional report generation **without
writing a single line of R code**.

------------------------------------------------------------------------

### 📦 The +73-Plugin Ecosystem

Our universe contains +73 specialized plugins tailored for different
analytical needs. Instead of memorizing R functions, you can access
these tools directly from the RKWard drop-down menus.

Here is a glimpse of what is included in the collection:

#### 🌍 Geospatial & Mapping

- **Interactive Maps:** Easily plot spatial data, shapefiles, and
  choropleth maps.
- **Spatial Analysis:** Calculate distances, centroids, and spatial
  joins via UI.
- **Coordinate Systems:** Transform and project CRSs seamlessly.

#### 📊 Advanced Statistics

- **Hypothesis Testing:** Comprehensive UI for T-tests, ANOVA, and
  non-parametric tests.
- **Regression Models:** Linear, logistic, and advanced modeling with
  diagnostic plots.
- **Multivariate Analysis:** PCA, Factor Analysis, and clustering
  algorithms made easy.

#### 🛠 Data Manipulation & Cleaning

- **Data Transformation:** Filter, mutate, and summarize datasets using
  visual menus (powered by `dplyr` under the hood).
- **Missing Data:** Imputation tools and NA handling.
- **Reshaping:** Pivot data from wide to long formats effortlessly.

#### 📝 No-Code Report Generation

- **Automated Markdown:** Export your GUI results directly into
  RMarkdown or HTML reports.
- **Publication-Ready Tables:** Generate beautifully formatted summary
  tables instantly.

#### 🧠 Complete list of what is included

| n | Name | Version | Description |
|:---|:---|:---|:---|
| 1 | rk.aiken.v | 0.02.9 | An RKWard plugin to calculate Aiken’s coefficients for content validity (V) and homogeneity (H). |
| 2 | rk.apyramid | 0.1.3 | Provides a graphical interface for the {apyramid} package within RKWard. It allows users to create publication-quality population pyramids from both standard data frames and complex survey design objects (svydesign) with minimal effort. |
| 3 | rk.bayesian | 0.0.2 | It is an external plug-in for RKWard that introduces a full suite of Bayesian statistical tests powered by the `BayesFactor` package. It is designed to provide “Jamovi-like” output, including Bayes Factors, posterior effect size estimates, descriptive statistics, and visualization plots. |
| 4 | rk.business.mining | 0.0.1 | Bridges the gap between complex machine learning algorithms and practical Business Analytics. Designed with modern data science workflows in mind (aligning with leading business analytics textbooks), this plugin provides a seamless, point-and-click interface to partition data, train Decision Trees, run K-NN or Naive Bayes classifiers, and evaluate business KPIs (like Accuracy, Sensitivity, and AUC via ROC curves)—all without writing a single line of R code. |
| 5 | rk.cartographr | 0.1.2 | An RKWard plugin package for creating beautiful maps using the cartographr R package. This plugin provides a graphical user interface (GUI) to fetch data from OpenStreetMap and generate customizable map plots directly within RKWard. |
| 6 | rk.case.if | 0.0.1 | It is an advanced RKWard GUI plugin suite designed to handle the most common and frustrating data wrangling tasks: conditional recoding and repairing broken dates. |
| 7 | rk.class.lists | 0.0.2 | This package provides a suite of RKWard plugins designed to simplify the manipulation of R object classes and data structures. It offers a graphical interface for coercing objects (e.g., converting a matrix to a data frame), changing vector types (e.g., numeric to factor), and performing complex list operations (creating, appending, and extracting elements). |
| 8 | rk.codebook | 0.0.2 | rk.codebook generates professional HTML data dictionaries directly within RKWard. It bridges the gap between RKWard’s internal variable labels and standard R reporting tools (powered by sjPlot), allowing you to create instant “Codebooks” for your datasets. |
| 9 | rk.correspondence | 0.0.1 | rk.correspondence brings modern, visually appealing multivariate statistics to the RKWard GUI. Powered by the industry-standard FactoMineR and factoextra packages, this plugin provides an intuitive, “R Commander-style” interface to compute and visualize Simple and Multiple Correspondence Analysis without writing a single line of code. |
| 10 | rk.cSplit | 0.01.10 | An RKWard plugin to split concatenated columns into a long or wide format using the cSplit() function from the ‘splitstackshape’ package. |
| 11 | rk.ctables | 0.0.2 | rk.ctables is an RKWard plugin that brings the power of SPSS-style “Custom Tables” (CTABLES) to R. Powered by the [expss](https://gdemin.github.io/expss/) package, it allows you to build complex hierarchical tables using a simple drag-and-drop interface, bridging the gap for users migrating from SPSS to R |
| 12 | rk.data.table | 0.0.1 | Provides a seamless, point-and-click interface for high-performance data manipulation. By leveraging the legendary data.table package, this plugin allows users to filter, aggregate, reshape, and merge datasets containing millions of rows in fractions of a second—all without writing a single line of R code. It is the ultimate tool for handling massive microdata (like censuses or hospital records) on standard computers without running out of RAM. |
| 13 | rk.data.wrangling | 0.1.7 | rk.data.wrangling brings modern, “tidy” data manipulation tools to the RKWard GUI. It provides a user-friendly interface for the powerful dplyr package, allowing users to perform complex batch operations—transformations, recoding, and scoring—on multiple variables simultaneously without writing complex code. |
| 14 | rk.dates | 0.0.3 | This package provides a single, powerful RKWard plugin designed to convert various numeric and character representations of dates and times into R’s standard POSIXct (date-time) format. It simplifies the often-tricky process of handling date/time data imported from other statistical software or sources. |
| 15 | rk.ddi.import | 0.0.5 | An RKWard plugin designed to streamline the workflow of processing raw survey data. It reads Data Documentation Initiative (DDI) compliant XML files—commonly distributed by statistical agencies like INEGI (Mexico), DANE (Colombia), and others—and automatically applies variable descriptions and value labels to your R data frames. |
| 16 | rk.doe | 0.0.1 | An RKWard plugin for generating Full Factorial, Fractional Factorial, and Response Surface designs using ‘DoE.base, FrF2.’. Design Generation: Create Full Factorial, Fractional Factorial, and Response Surface designs and specialized ANOVA and interaction plots for experimental designs. |
| 17 | rk.dplyr | 0.1.4 | An RKWard plugin for data table combination and manipulation using the ‘dplyr’ library. |
| 18 | rk.efa | 0.0.4 | An RKWard GUI plugin for Exploratory Factor Analysis (EFA), Polychoric correlations, and visualizing Factor models |
| 19 | rk.effect.sizes | 0.0.1 | rk.effect.sizes provides a seamless, point-and-click graphical interface inside RKWard to calculate effect sizes for various statistical experimental designs. Acting as a unified GUI wrapper for powerful statistical R packages like effsize, rstatix, sjstats, and rcompanion, this plugin allows users to compute essential metrics like Cohen’s d, Eta Squared, and Kendall’s W without writing a single line of code. |
| 20 | rk.exporter | 0.0.5 | rk.exporter brings seamless, automated batch exporting capabilities to the RKWard GUI. Stop wasting hours manually exporting plots one by one or copy-pasting tables into Microsoft Office Powered by purrr, flextable, and officer, this plugin suite allows you to take a List of ggplot2 objects or flextables and instantly export them as hundreds of individual high-res files, or compile them directly into professional, multi-page Word documents, PDFs, or PowerPoint presentations. |
| 21 | rk.fastdummies | 0.0.3 | Extends RKWard’s data wrangling capabilities by providing a graphical interface for the {fastDummies} package. It allows users to quickly create dummy variables (one-hot encoding) from character or factor variables. Uniquely, this plugin supports both standard data.frame objects and complex survey designs (svydesign), ensuring that your weighted data structure remains intact during transformation. |
| 22 | rk.flextable | 0.0.5 | RKWard plugin that provides a graphical interface for the powerful flextable package. It allows users to easily create, format, and export professional tables for scientific publications and reports directly from the RKWard GUI, without writing complex R code. |
| 23 | rk.forcats | 0.1.8 | An RKWard plugin package for factor manipulation using the ‘forcats’ library. |
| 24 | rk.forecast | 0.0.3 | Bridges the gap between advanced econometric tools and practical Business Analytics. Designed with modern forecasting workflows in mind (aligning with leading business analytics textbooks), this plugin provides a seamless, point-and-click interface to generate time series predictions, evaluate business KPIs (like MAPE and RMSE), and plot publication-ready graphics using ggplot2—all without writing a single line of R code. |
| 25 | rk.gganimate | 0.0.6 | rk.gganimate is an advanced RKWard GUI plugin suite that brings the power of gganimate, ggplot2, and srvyr into a point-and-click interface. Designed for data storytelling, it allows researchers to easily aggregate complex survey data (or standard data frames) and render stunning, publication-ready animated GIFs—including Gapminder-style bubble charts, dynamic line charts, and viral Bar Chart Races. |
| 26 | rk.ggsurvey | 0.1.12 | A plugin package analyze complex survey designs with custom plugins and the ‘ggsurvey’ package. |
| 27 | rk.googlesheets4 | 0.0.2 | This package provides a suite of RKWard plugins that create a graphical user interface for the popular `googlesheets4` R package. It is designed to bridge the gap between desktop RKWard sessions and cloud-based Google Sheets, allowing for authentication, reading, writing, and management of sheets without needing to memorize API functions. |
| 28 | rk.grateful | 0.0.2 | rk.grateful is an RKWard GUI plugin designed to facilitate the citation of R packages used in your project. A must-have for researchers and data scientists promoting reproducible science! |
| 29 | rk.gsub.sub | 0.0.7 | RKWard GUI for sub() and gsub() to find and replace patterns in character vectors. |
| 30 | rk.gtsummary | 0.2.1 | An RKWard plugin to generate summary tables using the ‘gtsummary’ package, supporting both standard data.frames (tbl_summary) and survey design objects (tbl_svysummary). |
| 31 | rk.haven | 0.0.1 | GUI importer for SPSS, Stata, and SAS datasets using the haven package. Manages encodings, value labels, and RKWard metadata synchronization. |
| 32 | rk.interactive.bi | 0.0.1 | rk.interactive.bi provides a seamless, point-and-click graphical interface inside RKWard to create interactive, cross-filtered dashboards without needing a Shiny server. Acting as a unified GUI wrapper for powerful web-rendering R packages like crosstalk, plotly, DT, kpiwidget, and bslib, this plugin allows users to build modular visual analytics and export them as standalone HTML files. |
| 33 | rk.ipumsr | 0.0.2 | rk.ipumsr provides a seamless, point-and-click graphical interface inside RKWard to automatically fetch, pool, and label survey data from the IPUMS Current Population Survey (CPS) using the official ipumsr API. It eliminates the need to manually navigate the IPUMS website, download .dat files, or write complex extraction code. |
| 34 | rk.janitor | 0.0.2 | This package provides a suite of RKWard plugins that create a graphical user interface for the **[janitor](https://github.com/sfirke/janitor)** R package. It implements a “Inspect -\> Clean -\> Validate” workflow, allowing users to sanitize dataframes, manage duplicates, and create publication-ready frequency tables without writing code. |
| 35 | rk.lavaan | 0.0.1 | It is an RKWard plugin that provides a graphical interface for lavaan (Latent Variable Analysis), the gold standard for Structural Equation Modeling in R. It allows researchers to specify models using standard syntax, fit them using various estimators, and visualize the results using semPlot package. |
| 36 | rk.lookup | 0.0.1 | An RKWard plugin for looking up values using the ‘lookup’ package. Features a single interface for both Vector-based lookup and Excel-style Vlookup. |
| 37 | rk.lubridate | 0.0.5 | This package provides a suite of RKWard plugins that create a graphical user interface for the lubridate R package. It simplifies working with dates and times by providing tools for parsing, formatting, arithmetic, and interval analysis without memorizing format codes or function names. |
| 38 | rk.map.globalities | 0.0.3 | Is a specialized spatial data downloader for RKWard. While its sibling plugin (rk.map.localities) focuses on high-resolution municipalities, this plugin focuses on the Big Picture: Continents, Subregions, and the World. |
| 39 | rk.map.localities | 0.0.3 | Is a comprehensive spatial data manager for RKWard. While its core feature is connecting to the high-resolution GADM database (via geodata) to download Admin Level 2 boundaries (Municipalities, Counties), version 0.0.2 expands its capabilities to include importing, exporting, and merging spatial objects. |
| 40 | rk.mult.resp | 0.0.4 | This package provides a suite of RKWard plugins for analyzing Multiple Response Sets (also known as “Check-all-that-apply” questions). Powered by the expss package, it brings SPSS-style tables and logic to RKWard, allowing you to define, tabulate, and cross-tabulate complex survey data (including survey weights) without writing code. |
| 41 | rk.names.labels | 0.0.6 | A plugin package to clean and create names and labels of variables of a data.frame or manipulate names in a list in the Rkward GUI. |
| 42 | rk.network.graphs | 0.0.1 | brings powerful network analysis and visualization to the RKWard GUI. Built on top of the robust igraph, IRanges, and rgexf packages, this plugin suite bridges the gap between qualitative coding software (like QualCoder), raw adjacency matrices, and professional network visualization tools (like Gephi). |
| 43 | rk.pivot.reshape | 0.01.10 | An RKWard plugin to reshape data by pivoting it longer or wider using functions from the ‘tidyr’ package. |
| 44 | rk.psych | 0.0.1 | Is a RKWard plug-in that consolidates frequentist statistical tests, assumption checks, effect sizes, and visualizations into single “All-in-One” dialogs. |
| 45 | rk.qcc | 0.0.1 | It is an RKWard plugin that provides a graphical interface for the [qcc](https://cran.r-project.org/package=qcc) package. It enables industrial engineers and data analysts to create standard Statistical Process Control (SPC) charts and perform Capability Analysis without writing R code. |
| 46 | rk.quarto | 0.0.6 | RKWard Plugin Suite for Quarto Document generation. |
| 47 | rk.questionr | 0.6.2 | A plugin package to analyze complex survey designs with custom plugins and the ‘questionr’ package. |
| 48 | rk.rmd | 0.0.2 | rk.rmd brings a visual, intuitive boilerplate generator for R Markdown directly to the RKWard GUI. Stop struggling with complex YAML syntax, LaTeX preamble configurations, or trying to remember how to properly link authors to multiple institutions in APA format. |
| 49 | rk.rnaturalearth | 0.1.5 | Is a user-friendly wrapper for the rnaturalearth, sf, and ggspatial packages within RKWard. It allows users to generate high-quality administrative Choropleth maps (heat maps based on regions) without needing complex GIS knowledge or shapefile management. |
| 50 | rk.rstatix | 0.0.2 | Brings the power of “Tidy” statistics to the RKWard graphical interface. By leveraging the popular rstatix package, this plugin bypasses the messy text outputs of base R, providing researchers with clean, pipe-friendly, and publication-ready HTML tables. It focuses on filling critical methodological gaps in standard statistical software, such as handling unequal variances, adjusting for covariates, and diagnosing extreme outliers. |
| 51 | rk.shiny.plugins | 1.2.0 | rk.shiny.plugins, bundles several interactive data visualization and analysis tools (Shiny apps and HTML widgets) into a single, easy-to-install RKWard extension. The entire development process is encapsulated within the R script, making it reproducible, easy to maintain, and simple to extend with new plugins |
| 52 | rk.six.sigma | 0.0.1 | It is designed to bridge the gap between open-source R statistics and commercial quality control software like Minitab or Bluesky Statistics. It provides a user-friendly GUI for performing Measurement System Analysis (MSA) and Process Capability studies, leveraging the power of the `SixSigma`, `irr`, and `MASS` packages. |
| 53 | rk.storytelling.data | 0.3.0 | Brings the principles of Cole Nussbaumer Knaflic’s *“Storytelling with Data” (SWD)* to the RKWard GUI. It provides a specialized collection of `ggplot2` wrappers designed to reduce cognitive load |
| 54 | rk.storytelling.survey | 0.1.2 | Applies the principles of Cole Nussbaumer Knaflic’s “Storytelling with Data” (SWD) to complex survey data. By integrating the power of the survey and lemon packages, it provides a specialized collection of RKWard plugins designed to communicate weighted results (Means and Totals) with clarity, precision, and professional aesthetics. |
| 55 | rk.stringr | 0.1.1 | An RKWard plugin for string manipulation using the ‘stringr’ library. |
| 56 | rk.subset.tidy | 0.0.2 | An RKWard GUI plugin for subsetting cases and variables using dplyr (filter, slice, select, arrange). |
| 57 | rk.survey.design | 0.8.3 | A plugin package to create and analyze complex survey designs using the ‘survey’ package. |
| 58 | rk.survey.wrangling | 0.1.5 | rk.survey.wrangling extends RKWard’s capabilities to handle complex survey designs (svydesign objects). It leverages the {srvyr} package to apply modern, “tidy” manipulation verbs (like mutate, group_by, and across) to survey data while automatically preserving sampling weights, stratification, and variance estimation parameters. |
| 59 | rk.survival | 0.0.1 | Modern Survival Analysis for RKWard upgrades the survival analysis capabilities of RKWard by integrating the powerful survival and survminer It allows users to perform rigorous survival analysis and generate publication-quality, `ggplot2`-based visualizations (Kaplan-Meier curves, Forest plots, and Diagnostic plots) via a simple GUI. |
| 60 | rk.svyplot | 0.0.2 | This package provides an RKWard GUI front-end for the base graphics plotting functions included in the powerful survey package. It allows users to create survey-weighted plots, which can be more representative than standard plots, without writing R code. |
| 61 | rk.text.mining | 0.0.3 | rk.text.mining brings a complete, user-friendly text mining pipeline to the RKWard GUI. Powered by the industry-standard tm (Text Mining) and SnowballC packages, this plugin suite allows researchers to import text documents, clean corpora, extract term frequencies, and discover word associations without writing a single line of complex R code |
| 62 | rk.tidycensus | 0.0.2 | rk.tidycensus provides a seamless, point-and-click graphical interface inside RKWard to download microdata, socio-economic indicators, and spatial geometries from the US Census Bureau. Acting as a GUI wrapper for the powerful tidycensus R package by Kyle Walker, this plugin allows users to fetch, clean, and map census data without writing a single line of code. |
| 63 | rk.tidyr | 0.0.4 | This package provides a suite of RKWard plugins that create a graphical user interface for data manipulation using the powerful `tidyr`, `dplyr`, and `tibble` libraries. It is designed to help users reshape data, handle missing values, and manage nested data structures—core tasks for achieving “Tidy Data”—without writing complex code manually. |
| 64 | rk.tinyplot | 0.0.2 | Provides a seamless, point-and-click interface for creating elegant and efficient visualizations directly within RKWard. This plugin leverages the lightweight and versatile tinyplot package, allowing users to generate common plots like density charts, histograms, and boxplots for both one-dimensional and two-dimensional data without writing any R code. |
| 65 | rk.tinytable | 0.0.1 | Provides a seamless, point-and-click interface for creating, styling, and exporting beautiful, publication-ready tables directly within RKWard. This plugin leverages the highly versatile tinytable package, allowing users to generate complex cross-tabulations or format raw data into stunning tables with zero R code. |
| 66 | rk.traminer | 0.0.5 | rk.traminer brings the power of Sequence Analysis (Life-course trajectories) to the RKWard GUI. It provides a highly optimized, user-friendly interface for the gold-standard TraMineR package. By integrating ggseqplot and patchwork, it completely modernizes the visual output, allowing researchers in sociology, demography, and economics to easily construct state sequence objects and render stunning, publication-ready dashboards and complexity analysis. |
| 67 | rk.transpose.df | 0.01.5 | An RKWard plugin to transpose a data frame, turning rows into columns and columns into rows. |
| 68 | rk.ts.models | 0.0.1 | rk.ts.models is the core modeling engine of the RKWard Time Series & Forecasting suite (seamlessly building upon rk.ts.prep and rk.forecast). Designed for analysts migrating from SPSS Forecasting or practicing modern econometric workflows, this plugin offers an intuitive, point-and-click interface for Expert Modeling (Auto-ARIMA vs. ETS + Ensembles), Outlier Detection, Dynamic Regression (xreg), Model Reuse, and Multivariate Causal Analysis (VAR & Granger Causality)—without writing a single line of R code. |
| 69 | rk.ts.prep | 0.0.1 | It is the foundational first block of the RKWard Time Series & Forecasting suite (designed to seamlessly complement rk.forecast). Before fitting ARIMA or Exponential Smoothing models, real-world business data often suffers from missing gaps, unverified seasonality, or non-stationarity. This plugin provides a clean point-and-click workflow to clean, impute, decompose, and statistically diagnose time series—all without writing a single line of R code. |
| 70 | rk.ts.pro | 0.0.1 | Advanced Time Series & Forecasting for RKWard: Prophet (Multiple Seasonality & Holidays), TBATS, Batch & Hierarchical Reconciliation (tsibble/fable), and Backtesting (Cross-Validation). |
| 71 | rk.tuning | 0.0.1 | Bridges the gap between state-of-the-art machine learning engineering and practical Business Analytics. Designed with modern data science workflows in mind, this plugin provides a point-and-click interface to build strict, leak-proof predictive pipelines. Implement feature engineering, cross-validation, grid search tuning, and final model evaluation—all without writing a single line of R code. |
| 72 | rk.weibull | 0.0.2 | Is an external plug-in for RKWard that brings industrial-grade Reliability Engineering tools to the RKWard environment. It interfaces with the open-source `WeibullR` package to perform Life Data Analysis (Weibull Analysis) and Warranty Prediction, serving as a free alternative to software like ReliaSoft Weibull or Minitab’s Reliability module. |
| 73 | rk.word.cloud | 0.0.1 | rk.word.cloud provides a seamless, point-and-click graphical interface inside RKWard to create visually stunning word clouds from text mining data. Acting as a unified GUI wrapper for the ggwordcloud, tm, and ggplot2 packages, this plugin allows users to effortlessly turn a raw text Corpus into a publication-ready graphic without writing any R code. |

Plugin Ecosystem {.table}

------------------------------------------------------------------------

### 🚀 Installation

You can easily install the complete `rk.universe` collection directly
from Alfonso Cano’s R-universe repository. Run the following code in
your R console:

``` r

# Enable the repository
options(repos = c(
  alfcano = "https://alfcano.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

# Install the package
install.packages("rk.universe")
```

------------------------------------------------------------------------

![Google](https://ssl.gstatic.com/images/branding/googlelogo/2x/googlelogo_color_74x24dp.png)

# Sign in

to continue to YouTube

Email or phone

[Forgot
email?](https://accounts.google.com/signin/usernamerecovery?continue=https://www.youtube.com/signin?action_handle_signin%3Dtrue%26app%3Ddesktop%26hl%3Den%26next%3D%252Fsignin_passive%26feature%3Dpassive&dsh=S-383510986:1795893564843826&flowEntry=ServiceLogin&flowName=WebLiteSignIn&hl=en&service=youtube)

Not your computer? Use a private browsing window to sign in. [Learn more
about using Guest
mode](https://support.google.com/accounts?p=signin_privatebrowsing&hl=en)

Next

[Create
account](https://accounts.google.com/lifecycle/flows/signup?continue=https://www.youtube.com/signin?action_handle_signin%3Dtrue%26app%3Ddesktop%26hl%3Den%26next%3D%252Fsignin_passive%26feature%3Dpassive&dsh=S-383510986:1795893564843826&flowEntry=SignUp&flowName=GlifWebSignIn&hl=en&nogm=1&service=youtube)

AfrikaansazərbaycanbosanskicatalàČeštinaCymraegDanskDeutscheestiEnglish
(United Kingdom)English (United States)Español (España)Español
(Latinoamérica)euskaraFilipinoFrançais (Canada)Français
(France)GaeilgegalegoHrvatskiIndonesiaisiZuluíslenskaItalianoKiswahililatviešulietuviųmagyarMelayuNederlandsnorsko‘zbekpolskiPortuguês
(Brasil)Português (Portugal)românăshqipSlovenčinaslovenščinasrpski
(latinica)SuomiSvenskaTiếng
ViệtTürkçeΕλληνικάбеларускаябългарскикыргызчақазақ
тілімакедонскимонголРусскийсрпски
(ћирилица)Українськаქართულიհայերեն‫עברית‬‎‫اردو‬‎‫العربية‬‎‫فارسی‬‎አማርኛनेपालीमराठीहिन्दीঅসমীয়াবাংলাਪੰਜਾਬੀગુજરાતીଓଡ଼ିଆதமிழ்తెలుగుಕನ್ನಡമലയാളംසිංහලไทยລາວမြန်မာខ្មែរ한국어中文（香港）日本語简体中文繁體中文

- [Help](https://support.google.com/accounts?hl=en&p=account_iph)
- [Privacy](https://accounts.google.com/TOS?loc=US&hl=en&privacy=true)
- [Terms](https://accounts.google.com/TOS?loc=US&hl=en)

![](data:image/svg+xml;base64,PHN2ZyBpZD0ibWVudS1pY29uIiBjbGFzcz0iZXh0ZXJuYWwtaWNvbiIgcHJlc2VydmVhc3BlY3RyYXRpbz0ieE1pZFlNaWQgbWVldCI+PGcgaWQ9Im1lbnUiIGNsYXNzPSJ5dC1pY29ucy1leHQiIHZpZXdib3g9IjAgMCAyNCAyNCI+PHBhdGggZD0iTTIxLDZIM1Y1aDE4VjZ6IE0yMSwxMUgzdjFoMThWMTF6IE0yMSwxN0gzdjFoMThWMTd6IiAvPjwvZz48L3N2Zz4=)

[![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGlkPSJ5dC1yaW5nbzItc3ZnIiB3aWR0aD0iOTMiIGhlaWdodD0iMjAiIHZpZXdib3g9IjAgMCA5MyAyMCI+PGc+PHBhdGggZD0iTTE0LjQ4NDggMjBDMTQuNDg0OCAyMCAyMy41Njk1IDIwIDI1LjgyMjkgMTkuNEMyNy4wOTE3IDE5LjA2IDI4LjA0NTkgMTguMDggMjguMzgwOCAxNi44N0MyOSAxNC42NSAyOSA5Ljk4IDI5IDkuOThDMjkgOS45OCAyOSA1LjM0IDI4LjM4MDggMy4xNEMyOC4wNDU5IDEuOSAyNy4wOTE3IDAuOTQgMjUuODIyOSAwLjYxQzIzLjU2OTUgMCAxNC40ODQ4IDAgMTQuNDg0OCAwQzE0LjQ4NDggMCA1LjQyMDM3IDAgMy4xNzcxMSAwLjYxQzEuOTI4NiAwLjk0IDAuOTU0MTQ4IDEuOSAwLjU5ODg4IDMuMTRDMCA1LjM0IDAgOS45OCAwIDkuOThDMCA5Ljk4IDAgMTQuNjUgMC41OTg4OCAxNi44N0MwLjk1NDE0OCAxOC4wOCAxLjkyODYgMTkuMDYgMy4xNzcxMSAxOS40QzUuNDIwMzcgMjAgMTQuNDg0OCAyMCAxNC40ODQ4IDIwWiIgZmlsbD0iI0ZGMDAzMyIgLz48cGF0aCBkPSJNMTkgMTBMMTEuNSA1Ljc1VjE0LjI1TDE5IDEwWiIgZmlsbD0id2hpdGUiIC8+PC9nPjxnIGlkPSJ5b3V0dWJlLXBhdGhzIj48cGF0aCBkPSJNMzcuMTM4NCAxOC44OTk5VjEzLjQzOTlMNDAuNjA4NCAyLjA5OTk0SDM4LjAxODRMMzYuNjk4NCA3LjI0OTk0QzM2LjM5ODQgOC40Mjk5NCAzNi4xMjg0IDkuNjU5OTQgMzUuOTI4NCAxMC43OTk5SDM1Ljc2ODRDMzUuNjU4NCA5Ljc5OTk0IDM1LjMzODQgOC40ODk5NCAzNS4wMTg0IDcuMjI5OTRMMzMuNzM4NCAyLjA5OTk0SDMxLjE0ODRMMzQuNTY4NCAxMy40Mzk5VjE4Ljg5OTlIMzcuMTM4NFoiIC8+PHBhdGggZD0iTTQ0LjEwMDMgNi4yOTk5NEM0MS4wNzAzIDYuMjk5OTQgNDAuMDMwMyA4LjA0OTk0IDQwLjAzMDMgMTEuODE5OVYxMy42MDk5QzQwLjAzMDMgMTYuOTg5OSA0MC42ODAzIDE5LjEwOTkgNDQuMDQwMyAxOS4xMDk5QzQ3LjM1MDMgMTkuMTA5OSA0OC4wNjAzIDE3LjA4OTkgNDguMDYwMyAxMy42MDk5VjExLjgxOTlDNDguMDYwMyA4LjQ0OTk0IDQ3LjM4MDMgNi4yOTk5NCA0NC4xMDAzIDYuMjk5OTRaTTQ1LjM5MDMgMTQuNzE5OUM0NS4zOTAzIDE2LjM1OTkgNDUuMTAwMyAxNy4zODk5IDQ0LjA1MDMgMTcuMzg5OUM0My4wMjAzIDE3LjM4OTkgNDIuNzMwMyAxNi4zNDk5IDQyLjczMDMgMTQuNzE5OVYxMC42Nzk5QzQyLjczMDMgOS4yNzk5NCA0Mi45MzAzIDguMDI5OTQgNDQuMDUwMyA4LjAyOTk0QzQ1LjIzMDMgOC4wMjk5NCA0NS4zOTAzIDkuMzQ5OTQgNDUuMzkwMyAxMC42Nzk5VjE0LjcxOTlaIiAvPjxwYXRoIGQ9Ik01Mi4yNzEzIDE5LjA4OTlDNTMuNzMxMyAxOS4wODk5IDU0LjY0MTMgMTguNDc5OSA1NS4zOTEzIDE3LjM3OTlINTUuNTAxM0w1NS42MTEzIDE4Ljg5OTlINTcuNjAxMlY2LjUzOTk0SDU0Ljk2MTNWMTYuNDY5OUM1NC42ODEyIDE2Ljk1OTkgNTQuMDMxMiAxNy4zMTk5IDUzLjQyMTIgMTcuMzE5OUM1Mi42NTEyIDE3LjMxOTkgNTIuNDExMyAxNi43MDk5IDUyLjQxMTMgMTUuNjg5OVY2LjUzOTk0SDQ5Ljc4MTJWMTUuODA5OUM0OS43ODEyIDE3LjgxOTkgNTAuMzYxMyAxOS4wODk5IDUyLjI3MTMgMTkuMDg5OVoiIC8+PHBhdGggZD0iTTYyLjgyNjEgMTguODk5OVY0LjE0OTk0SDY1Ljg2NjFWMi4wOTk5NEg1Ny4xNzYxVjQuMTQ5OTRINjAuMjE2MVYxOC44OTk5SDYyLjgyNjFaIiAvPjxwYXRoIGQ9Ik02Ny44NzI4IDE5LjA4OTlDNjkuMzMyOCAxOS4wODk5IDcwLjI0MjggMTguNDc5OSA3MC45OTI4IDE3LjM3OTlINzEuMTAyOEw3MS4yMTI4IDE4Ljg5OTlINzMuMjAyOFY2LjUzOTk0SDcwLjU2MjhWMTYuNDY5OUM3MC4yODI4IDE2Ljk1OTkgNjkuNjMyOCAxNy4zMTk5IDY5LjAyMjggMTcuMzE5OUM2OC4yNTI4IDE3LjMxOTkgNjguMDEyOCAxNi43MDk5IDY4LjAxMjggMTUuNjg5OVY2LjUzOTk0SDY1LjM4MjhWMTUuODA5OUM2NS4zODI4IDE3LjgxOTkgNjUuOTYyOCAxOS4wODk5IDY3Ljg3MjggMTkuMDg5OVoiIC8+PHBhdGggZD0iTTgwLjY3NDQgNi4yNjk5NEM3OS4zOTQ0IDYuMjY5OTQgNzguNDc0NCA2LjgyOTk0IDc3Ljg2NDQgNy43Mzk5NEg3Ny43MzQ0Qzc3LjgxNDQgNi41Mzk5NCA3Ny44NzQ0IDUuNTE5OTQgNzcuODc0NCA0LjcwOTk0VjEuNDM5OTRINzUuMzI0NEw3NS4zMTQ0IDEyLjE3OTlMNzUuMzI0NCAxOC44OTk5SDc3LjU0NDRMNzcuNzM0NCAxNy42OTk5SDc3LjgwNDRDNzguMzk0NCAxOC41MDk5IDc5LjMwNDQgMTkuMDE5OSA4MC41MTQ0IDE5LjAxOTlDODIuNTI0NCAxOS4wMTk5IDgzLjM4NDQgMTcuMjg5OSA4My4zODQ0IDEzLjYwOTlWMTEuNjk5OUM4My4zODQ0IDguMjU5OTQgODIuOTk0NCA2LjI2OTk0IDgwLjY3NDQgNi4yNjk5NFpNODAuNzY0NCAxMy42MDk5QzgwLjc2NDQgMTUuOTA5OSA4MC40MjQ0IDE3LjI3OTkgNzkuMzU0NCAxNy4yNzk5Qzc4Ljg1NDQgMTcuMjc5OSA3OC4xNjQ0IDE3LjAzOTkgNzcuODU0NCAxNi41ODk5VjkuMjM5OTRDNzguMTI0NCA4LjUzOTk0IDc4LjcyNDQgOC4wMjk5NCA3OS4zOTQ0IDguMDI5OTRDODAuNDc0NCA4LjAyOTk0IDgwLjc2NDQgOS4zMzk5NCA4MC43NjQ0IDExLjcyOTlWMTMuNjA5OVoiIC8+PHBhdGggZD0iTTkyLjY1MTcgMTEuNDk5OUM5Mi42NTE3IDguNTE5OTQgOTIuMzUxNyA2LjMwOTk0IDg4LjkyMTcgNi4zMDk5NEM4NS42OTE3IDYuMzA5OTQgODQuOTcxNyA4LjQ1OTk0IDg0Ljk3MTcgMTEuNjE5OVYxMy43ODk5Qzg0Ljk3MTcgMTYuODY5OSA4NS42MzE3IDE5LjEwOTkgODguODQxNyAxOS4xMDk5QzkxLjM4MTcgMTkuMTA5OSA5Mi42OTE3IDE3LjgzOTkgOTIuNTQxNyAxNS4zNzk5TDkwLjI5MTcgMTUuMjU5OUM5MC4yNjE3IDE2Ljc3OTkgODkuOTExNyAxNy4zOTk5IDg4LjkwMTcgMTcuMzk5OUM4Ny42MzE3IDE3LjM5OTkgODcuNTcxNyAxNi4xODk5IDg3LjU3MTcgMTQuMzg5OVYxMy41NDk5SDkyLjY1MTdWMTEuNDk5OVpNODguODYxNyA3Ljk2OTk0QzkwLjA4MTcgNy45Njk5NCA5MC4xNzE3IDkuMTE5OTQgOTAuMTcxNyAxMS4wNjk5VjEyLjA3OTlIODcuNTcxN1YxMS4wNjk5Qzg3LjU3MTcgOS4xMzk5NCA4Ny42NTE3IDcuOTY5OTQgODguODYxNyA3Ljk2OTk0WiIgLz48L2c+PC9zdmc+)](/ "YouTube")[![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGlkPSJ5dC1yaW5nbzItcmVkLXN2ZyIgY2xhc3M9ImV4dGVybmFsLWljb24iIHdpZHRoPSIxMDEiIGhlaWdodD0iMjAiIHZpZXdib3g9IjAgMCAxMDEgMjAiPjxnPjxwYXRoIGQ9Ik0xNC40ODQ4IDIwQzE0LjQ4NDggMjAgMjMuNTY5NSAyMCAyNS44MjI5IDE5LjRDMjcuMDkxNyAxOS4wNiAyOC4wNDU5IDE4LjA4IDI4LjM4MDggMTYuODdDMjkgMTQuNjUgMjkgOS45OCAyOSA5Ljk4QzI5IDkuOTggMjkgNS4zNCAyOC4zODA4IDMuMTRDMjguMDQ1OSAxLjkgMjcuMDkxNyAwLjk0IDI1LjgyMjkgMC42MUMyMy41Njk1IDAgMTQuNDg0OCAwIDE0LjQ4NDggMEMxNC40ODQ4IDAgNS40MjAzNyAwIDMuMTc3MTEgMC42MUMxLjkyODYgMC45NCAwLjk1NDE0OCAxLjkgMC41OTg4OCAzLjE0QzAgNS4zNCAwIDkuOTggMCA5Ljk4QzAgOS45OCAwIDE0LjY1IDAuNTk4ODggMTYuODdDMC45NTQxNDggMTguMDggMS45Mjg2IDE5LjA2IDMuMTc3MTEgMTkuNEM1LjQyMDM3IDIwIDE0LjQ4NDggMjAgMTQuNDg0OCAyMFoiIGZpbGw9IiNGRjAwMzMiIC8+PHBhdGggZD0iTTE5IDEwTDExLjUgNS43NVYxNC4yNUwxOSAxMFoiIGZpbGw9IndoaXRlIiAvPjwvZz48ZyBpZD0ieW91dHViZS1wYXRocyI+PHBhdGggZD0iTTMyLjE4MTkgMi4xMDAxNlYxOC45MDAySDM0Ljc2MTlWMTIuOTEwMkgzNS40NTE5QzM4LjgwMTkgMTIuOTEwMiA0MC41NjE5IDExLjExMDIgNDAuNTYxOSA3LjU3MDE2VjYuODgwMTZDNDAuNTYxOSAzLjMxMDE2IDM5LjAwMTkgMi4xMDAxNiAzNS43MjE5IDIuMTAwMTZIMzIuMTgxOVpNMzcuODYxOSA3LjYzMDE2QzM3Ljg2MTkgMTAuMDAwMiAzNy4xNDE5IDExLjA4MDIgMzUuNDAxOSAxMS4wODAySDM0Ljc2MTlWMy45NTAxNkgzNS40NTE5QzM3LjQyMTkgMy45NTAxNiAzNy44NjE5IDQuNzYwMTYgMzcuODYxOSA3LjEzMDE2VjcuNjMwMTZaIiAvPjxwYXRoIGQ9Ik00MS45ODIgMTguOTAwMkg0NC41MzJWMTAuMDkwMkM0NC45NTIgOS4zNzAxNiA0NS45OTIgOS4wNTAxNiA0Ny4zMDIgOS4zMjAxNkw0Ny40NjIgNi4zMzAxNkM0Ny4yOTIgNi4zMTAxNiA0Ny4xNDIgNi4yOTAxNiA0Ny4wMDIgNi4yOTAxNkM0NS44MDIgNi4yOTAxNiA0NC44MzIgNy4yMDAxNiA0NC4zNDIgOC44NjAxNkg0NC4xNjJMNDMuOTUyIDYuNTQwMTZINDEuOTgyVjE4LjkwMDJaIiAvPjxwYXRoIGQ9Ik01NS43NDYxIDExLjUwMDJDNTUuNzQ2MSA4LjUyMDE2IDU1LjQ0NjEgNi4zMTAxNiA1Mi4wMTYxIDYuMzEwMTZDNDguNzg2MSA2LjMxMDE2IDQ4LjA2NjEgOC40NjAxNiA0OC4wNjYxIDExLjYyMDJWMTMuNzkwMkM0OC4wNjYxIDE2Ljg3MDIgNDguNzI2MSAxOS4xMTAyIDUxLjkzNjEgMTkuMTEwMkM1NC40NzYxIDE5LjExMDIgNTUuNzg2MSAxNy44NDAyIDU1LjYzNjEgMTUuMzgwMkw1My4zODYxIDE1LjI2MDJDNTMuMzU2MSAxNi43ODAyIDUzLjAwNjEgMTcuNDAwMiA1MS45OTYxIDE3LjQwMDJDNTAuNzI2MSAxNy40MDAyIDUwLjY2NjEgMTYuMTkwMiA1MC42NjYxIDE0LjM5MDJWMTMuNTUwMkg1NS43NDYxVjExLjUwMDJaTTUxLjk1NjEgNy45NzAxNkM1My4xNzYxIDcuOTcwMTYgNTMuMjY2MSA5LjEyMDE2IDUzLjI2NjEgMTEuMDcwMlYxMi4wODAySDUwLjY2NjFWMTEuMDcwMkM1MC42NjYxIDkuMTQwMTYgNTAuNzQ2MSA3Ljk3MDE2IDUxLjk1NjEgNy45NzAxNloiIC8+PHBhdGggZD0iTTYwLjE5NDUgMTguOTAwMlY4LjkyMDE2QzYwLjU3NDUgOC4zOTAxNiA2MS4xOTQ1IDguMDcwMTYgNjEuNzk0NSA4LjA3MDE2QzYyLjU2NDUgOC4wNzAxNiA2Mi44NDQ1IDguNjEwMTYgNjIuODQ0NSA5LjY5MDE2VjE4LjkwMDJINjUuNTA0NUw2NS40ODQ1IDguOTMwMTZDNjUuODU0NSA4LjM3MDE2IDY2LjQ4NDUgOC4wNDAxNiA2Ny4xMDQ1IDguMDQwMTZDNjcuNzc0NSA4LjA0MDE2IDY4LjE0NDUgOC42MTAxNiA2OC4xNDQ1IDkuNjkwMTZWMTguOTAwMkg3MC44MDQ1VjkuNDkwMTZDNzAuODA0NSA3LjI4MDE2IDcwLjAxNDUgNi4yNzAxNiA2OC4zNDQ1IDYuMjcwMTZDNjcuMTg0NSA2LjI3MDE2IDY2LjE5NDUgNi42OTAxNiA2NS4yODQ1IDcuNjcwMTZDNjQuOTA0NSA2Ljc2MDE2IDY0LjE1NDUgNi4yNzAxNiA2My4wODQ1IDYuMjcwMTZDNjEuODc0NSA2LjI3MDE2IDYwLjczNDUgNi43OTAxNiA1OS45MzQ1IDcuNzYwMTZINTkuNzg0NUw1OS41OTQ1IDYuNTQwMTZINTcuNTQ0NVYxOC45MDAySDYwLjE5NDVaIiAvPjxwYXRoIGQ9Ik03NC4wODU4IDQuOTcwMTZDNzQuOTg1OCA0Ljk3MDE2IDc1LjQwNTggNC42NzAxNiA3NS40MDU4IDMuNDMwMTZDNzUuNDA1OCAyLjI3MDE2IDc0Ljk1NTggMS45MTAxNiA3NC4wODU4IDEuOTEwMTZDNzMuMjA1OCAxLjkxMDE2IDcyLjc3NTggMi4yMzAxNiA3Mi43NzU4IDMuNDMwMTZDNzIuNzc1OCA0LjY3MDE2IDczLjE4NTggNC45NzAxNiA3NC4wODU4IDQuOTcwMTZaTTcyLjg2NTggMTguOTAwMkg3NS4zOTU4VjYuNTQwMTZINzIuODY1OFYxOC45MDAyWiIgLz48cGF0aCBkPSJNNzkuOTUxNiAxOS4wOTAyQzgxLjQxMTYgMTkuMDkwMiA4Mi4zMjE2IDE4LjQ4MDIgODMuMDcxNiAxNy4zODAySDgzLjE4MTZMODMuMjkxNiAxOC45MDAySDg1LjI4MTZWNi41NDAxNkg4Mi42NDE2VjE2LjQ3MDJDODIuMzYxNiAxNi45NjAyIDgxLjcxMTYgMTcuMzIwMiA4MS4xMDE2IDE3LjMyMDJDODAuMzMxNiAxNy4zMjAyIDgwLjA5MTYgMTYuNzEwMiA4MC4wOTE2IDE1LjY5MDJWNi41NDAxNkg3Ny40NjE2VjE1LjgxMDJDNzcuNDYxNiAxNy44MjAyIDc4LjA0MTYgMTkuMDkwMiA3OS45NTE2IDE5LjA5MDJaIiAvPjxwYXRoIGQ9Ik05MC4wMDMxIDE4LjkwMDJWOC45MjAxNkM5MC4zODMxIDguMzkwMTYgOTEuMDAzMSA4LjA3MDE2IDkxLjYwMzEgOC4wNzAxNkM5Mi4zNzMxIDguMDcwMTYgOTIuNjUzMSA4LjYxMDE2IDkyLjY1MzEgOS42OTAxNlYxOC45MDAySDk1LjMxMzFMOTUuMjkzMSA4LjkzMDE2Qzk1LjY2MzEgOC4zNzAxNiA5Ni4yOTMxIDguMDQwMTYgOTYuOTEzMSA4LjA0MDE2Qzk3LjU4MzEgOC4wNDAxNiA5Ny45NTMxIDguNjEwMTYgOTcuOTUzMSA5LjY5MDE2VjE4LjkwMDJIMTAwLjYxM1Y5LjQ5MDE2QzEwMC42MTMgNy4yODAxNiA5OS44MjMxIDYuMjcwMTYgOTguMTUzMSA2LjI3MDE2Qzk2Ljk5MzEgNi4yNzAxNiA5Ni4wMDMxIDYuNjkwMTYgOTUuMDkzMSA3LjY3MDE2Qzk0LjcxMzEgNi43NjAxNiA5My45NjMxIDYuMjcwMTYgOTIuODkzMSA2LjI3MDE2QzkxLjY4MzEgNi4yNzAxNiA5MC41NDMxIDYuNzkwMTYgODkuNzQzMSA3Ljc2MDE2SDg5LjU5MzFMODkuNDAzMSA2LjU0MDE2SDg3LjM1MzFWMTguOTAwMkg5MC4wMDMxWiIgLz48L2c+PC9zdmc+)](/ "YouTube")

[About](https://www.youtube.com/about/)[Press](https://www.youtube.com/about/press/)[Copyright](https://www.youtube.com/about/copyright/)[Contact
us](/t/contact_us/)[Creators](https://www.youtube.com/creators/)[Advertise](https://www.youtube.com/ads/)[Developers](https://developers.google.com/youtube)[Terms](/t/terms)[Privacy](/t/privacy)[Policy
& Safety](https://www.youtube.com/about/policies/)[How YouTube
works](https://www.youtube.com/howyoutubeworks?utm_campaign=ytgen&utm_source=ythp&utm_medium=LeftNav&utm_content=txt&u=https%3A%2F%2Fwww.youtube.com%2Fhowyoutubeworks%3Futm_source%3Dythp%26utm_medium%3DLeftNav%26utm_campaign%3Dytgen)[Test
new features](/new)[NFL Sunday
Ticket](https://tv.youtube.com/learn/nflsundayticket)

© 2026 Google LLC

### 💻 How to Use (RKWard Interface)

Once installed, the +73 plugins will automatically integrate into your
**RKWard** environment. To start using them:

1.  Open **RKWard**.
2.  Navigate to the top menu bar.
3.  You will see new menus for *Data*, *Analysis*, *Plots*, and *Maps*.
4.  Click on any tool, fill out the interactive dialog boxes, and click
    **Submit**.

RKWard will automatically generate and run the R code for you!

------------------------------------------------------------------------

### 📖 Documentation & Tutorials

For a complete reference of all +73 plugins, step-by-step tutorials, and
screenshots of the interactive menus, please visit our official
documentation website:

👉 **<https://alfcano.r-universe.dev/builds>**

------------------------------------------------------------------------

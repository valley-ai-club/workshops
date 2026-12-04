# Workshop 3: Python, R & datasets

**Fri, Dec 4, 2026 · SF Valley AI Club**

You'll learn what makes a table tidy, and how to load a messy one. Then you'll explore 336,776 flights that left New York City in 2013, using `filter()`, `select()`, `summarise()` and `group_by()`. Last, you'll make charts of 234 cars. You can follow along in R or in Python.

**Start here:** Open the [slides](https://valleyaiclub.org/slides/workshop-3.html). Use the arrow keys to move through them. When a slide has R and Python tabs, click the language you're using.

## Type along

You don't need to install anything today. Pick one:

- **Have a Google account?** Use [Google Colab](https://colab.research.google.com). For R, choose **Runtime > Change runtime type > R**. Press **Shift + Enter** to run a cell.
- **No Google account?** Use R at [webr.r-wasm.org/latest](https://webr.r-wasm.org/latest/). Type in the box at the top left, select the lines, and click **Run**.

For R, run these lines once. If Colab restarts, run them again.

```r
install.packages(c("tidyverse", "nycflights13"))
library(tidyverse)
library(nycflights13)
```

For Python in Colab, run this line once:

```python
!pip install nycflights13 "setuptools<81"
```

Type the code yourself, and skip Colab's AI suggestions.

## Homework: install R and RStudio

R runs the code. RStudio is the app where you write it. Install R first, then RStudio.

1. Install R (version 4.5.2 or later) from [cran.rstudio.com](https://cran.rstudio.com).
2. Install RStudio Desktop from [docs.posit.co/ide/user/download.html](https://docs.posit.co/ide/user/download.html). Get RStudio, not Positron.
3. In RStudio's Console, type each line and press Enter. You should see a chart of the cars.

   ```r
   install.packages("tidyverse")
   library(tidyverse)
   ggplot(data = mpg) +
     geom_point(mapping = aes(x = displ, y = hwy))
   ```

4. Add your chart to your webpage.

The slides show the install steps for Mac and Windows. If your computer asks for a password, ask a parent. Stuck? Take a photo of the error message and bring it next time.

Have a Chromebook or a school laptop, or RStudio won't install? Use [Posit Cloud](https://posit.cloud), which is RStudio in your web browser. It's free, for ages 13 and up. Or keep practicing R in Colab or webR.

## Files in this folder

| File | What it's for |
| --- | --- |
| [slides.html](slides.html) | Today's slides, to view offline. On GitHub, click **Download raw file**, then open the file in your browser. |
| [slides.qmd](slides.qmd) | The Quarto file that makes the slides. It has all the code. |
| [students.txt](students.txt) | A small, messy table for practice. The names are made up. |
| [data/tasks.csv](data/tasks.csv), [data/jobs.csv](data/jobs.csv) | The data behind the dream-job app. |
| [data/reseda-air.csv](data/reseda-air.csv) | Ozone in Reseda, Los Angeles, for each day of 2025. |
| [images/](images/) | The pictures on the slides. |

Missed a workshop? Start with [Workshop 1](../01-github-and-website/), then [Workshop 2](../02-profile-and-website/).

## Credits

- The slides are adapted from Hua Zhou's course notes. Copyright (c) 2025 ucla-biostat-203b, [MIT License](https://github.com/ucla-biostat-203b/2026winter/blob/main/LICENSE).
- The data science diagram and the tidy data figure are from [R for Data Science](https://r4ds.had.co.nz) by Hadley Wickham and Garrett Grolemund, [CC BY-NC-ND 3.0 US](https://creativecommons.org/licenses/by-nc-nd/3.0/us/).
- The figure on "Study 2: learning to code" is Figure 1 from Shen and Tamkin, [How AI Impacts Skill Formation](https://arxiv.org/abs/2601.20245) (arXiv, 2026), [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). It's shown unchanged.
- **How much AI helps** (`tasks.csv`, `jobs.csv`): [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex), labor market impacts (March 2026), CC BY. Anthropic makes Claude, and these numbers come from how people use Claude.
- **Job tasks and school** (`tasks.csv`, `jobs.csv`): This folder includes information from the O\*NET 30.0 Database by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license. O\*NET® is a trademark of USDOL/ETA. The Valley AI Club has modified all or some of this information: we joined it with other data and shortened it. USDOL/ETA has not approved, endorsed, or tested these modifications.
- **Pay** (`jobs.csv`): U.S. Bureau of Labor Statistics, from the Anthropic Economic Index (February 2025 release).
- **Ozone** (`reseda-air.csv`): U.S. EPA [AirData](https://www.epa.gov/outdoor-air-quality-data).

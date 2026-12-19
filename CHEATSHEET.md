# R-4-HASS Cheatsheet

**Quick reference for every function, term, and concept introduced in
the Blockseminar — ordered by day and by the sequence in which they
appear in the workbooks.**

Keep this open in a second window while you work. Search with
`Ctrl/Cmd + F`.

---

## Day 1 — Foundations

### §1. RStudio, projects, packages

- **R project** — self-contained working directory tied to a `.Rproj`
  file; sets the working directory automatically
- **`install.packages("pkg")`** [base] — install one or more R packages
  from CRAN
- **`library(pkg)`** [base] — load an installed package into the
  session
- **`library(tidyverse)`** [tidyverse] — load eight packages at once
  (dplyr, ggplot2, readr, tidyr, stringr, forcats, purrr, tibble)
- **`library(here)`** [here] — load the `here` package for robust
  paths
- **`library(readxl)`** [readxl] — load Excel-reading functions
- **`library(flextable)`** [flextable] — load table-formatting
  functions
- **`here::here()`** [here] — return the project root directory
- **`here::here("data", "file.csv")`** [here] — build a path from the
  project root
- **`::` operator** [base] — explicit `package::function` call
- **`#`** — code comment (text after `#` is ignored)
- **Ctrl/Cmd + Enter** — run the current line in RStudio

### §2. Git & GitHub

- **Git** — local tool that tracks changes to files
- **GitHub** — website hosting Git repositories online
- **Repository (repo)** — a Git-tracked folder with its history
- **Commit** — a snapshot of your project at a point in time with a
  message
- **Push** — send commits to GitHub
- **Pull** — fetch commits from GitHub
- **PAT (Personal Access Token)** — secure password replacement for
  Git authentication; copy immediately when generated
- **`git --version`** — check Git is installed
- **`git config --global user.name "..."`** — set your Git user name
- **`git config --global user.email "..."`** — set your Git email
- **`git init`** — turn the current folder into a Git repository
- **`git add .`** — stage all changed files for the next commit
- **`git commit -m "message"`** — create a commit with a message
- **`git branch -M main`** — rename the current branch to `main`
- **`git remote add origin URL`** — link to a remote repository
- **`git push -u origin main`** — push the `main` branch to the
  remote; `-u` sets upstream for future pushes
- **RStudio Git tab** — graphical interface for stage/commit/push in
  RStudio

### §3. Data in R — types and import

- **Vector** — sequence of values, all the same type
- **`c(...)`** [base] — concatenate values into a vector
- **Factor** — vector where each value is one of a fixed set of
  levels (for categorical data)
- **`factor()`** [base] — convert a vector into a factor
- **`levels()`** [base] — return the levels of a factor
- **Data frame** — table where each column is a vector of the same
  length
- **Tibble** — tidyverse version of a data frame; better print output
- **`tibble::tibble(...)`** [tibble] — build a tibble by hand
- **`str(x)`** [base] — show the structure of an object
- **`dplyr::glimpse(x)`** [dplyr] — compact view of a tibble's columns
- **`summary(x)`** [base] — summary statistics per column
- **`head(x, n)`** [base] — first `n` rows
- **`dim(x)`** [base] — rows and columns of a data frame
- **`range(x)`** [base] — min and max
- **`mean(x, na.rm = TRUE)`** [base] — arithmetic mean, ignoring NA
- **`$`** [base] — access one column of a data frame (`df$column`)
- **`readxl::read_excel(path)`** [readxl] — import an Excel file
- **`base::readRDS(path)`** [base] — read a single R object from an
  `.rda`/`.rds` file (saved with `saveRDS()`)
- **`readLines(path, n = 3)`** [base] — read the first N lines of a
  text file as a character vector
- **`read.delim(path, sep = "\t")`** [base] — read a tab-delimited
  text file
- **`readr::read_delim(path, delim = ";")`** [readr] — tidyverse
  version with explicit delimiter
- **`readr::write_csv(x, path)`** [readr] — write a tibble to CSV
- **`dir.create(path, showWarnings = FALSE)`** [base] — create a
  folder if it does not already exist
- **`dplyr::mutate(df, col = factor(col))`** [dplyr] — add/change a
  column
- **`dplyr::across(cols, fn)`** [dplyr] — apply a function to several
  columns at once

### §3.5 Loading many files at once

- **`list.files(path, pattern, full.names)`** [base] — list files in a
  folder; filter with regex `pattern`; `full.names = TRUE` returns
  paths
- **`writeLines(text, path)`** [base] — write a character vector to a
  text file
- **`purrr::map(x, fn)`** [purrr] — apply a function to each element
  of a list/vector; returns a list
- **`purrr::map_chr(x, fn)`** [purrr] — same but returns a character
  vector
- **`~ fn(.x)`** [purrr] — anonymous function syntax; `.x` is each
  element in turn
- **`basename(path)`** [base] — strip folder from a path, keep
  filename
- **`tools::file_path_sans_ext(file)`** [tools] — remove file
  extension

### §4. Data manipulation with dplyr

- **`|>`** — native pipe operator (R ≥ 4.1); passes left-hand result
  as first argument to the right-hand function
- **`dplyr::filter(df, condition)`** [dplyr] — keep rows matching a
  condition
- **`dplyr::select(df, col1, col2)`** [dplyr] — keep specified columns
- **`dplyr::mutate(df, new = expr)`** [dplyr] — add or change columns
- **`dplyr::arrange(df, col)`** [dplyr] — sort by column
- **`dplyr::desc(col)`** [dplyr] — descending-order modifier for
  `arrange`
- **`dplyr::summarise(df, stat = fn(col))`** [dplyr] — collapse rows
  into summary statistics
- **`dplyr::group_by(df, col)`** [dplyr] — group rows for subsequent
  `summarise` or `mutate`
- **`dplyr::n()`** [dplyr] — count rows in current group
- **`dplyr::case_when(cond ~ val, ...)`** [dplyr] — multi-way
  conditional assignment

### §5. First ggplot2

- **Grammar of graphics** — plots built from data + aesthetics +
  geoms + scales + themes
- **`ggplot(data, aes(x, y))`** [ggplot2] — initialise a plot; `aes()`
  maps data columns to visual properties
- **`+`** [ggplot2] — add layers to a plot (NOT the pipe `|>`)
- **`geom_bar()`** [ggplot2] — bar chart of counts
- **`geom_point()`** [ggplot2] — scatter plot
- **`geom_smooth(method = "lm")`** [ggplot2] — fitted line with
  confidence band
- **`geom_boxplot()`** [ggplot2] — boxplot
- **`labs(title, x, y, caption)`** [ggplot2] — set labels and titles
- **`theme_bw()` / `theme_minimal()`** [ggplot2] — overall plot theme
- **`theme(axis.text.x = element_text(angle = 45))`** [ggplot2] —
  rotate axis labels
- **`ggsave(filename, plot, width, height, dpi)`** [ggplot2] — save a
  plot to disk; format inferred from extension
- **`coord_flip()`** [ggplot2] — swap x and y axes

---

## Day 2 — Text analytics

### §1. String processing

- **String** — sequence of characters in double quotes: `"hello"`
- **Vectorised** — applies to each element of a vector automatically
- **`str_length(x)`** [stringr] — number of characters per string
- **`str_to_lower(x)` / `str_to_upper(x)`** [stringr] — case
  conversion
- **`str_to_title(x)`** [stringr] — Title Case
- **`str_trim(x)`** [stringr] — remove leading/trailing whitespace
- **`str_squish(x)`** [stringr] — trim + collapse internal whitespace
- **`str_split(x, " ")`** [stringr] — split each string by a separator
- **`unlist(list)`** [base] — collapse a list into a vector
- **`str_detect(x, pattern)`** [stringr] — TRUE/FALSE per element
- **`str_extract(x, pattern)`** [stringr] — first match per element
- **`str_extract_all(x, pattern)`** [stringr] — all matches per
  element (returns list)
- **`str_replace_all(x, pattern, replacement)`** [stringr] — replace
  all matches
- **`str_count(x, pattern)`** [stringr] — count matches per element
- **`str_split_fixed(x, pattern, n)`** [stringr] — split with fixed
  result width; returns matrix
- **`stringr::word(x, n)`** [stringr] — extract the n-th word

### §2. Regular expressions

- **Regex** — pattern describing a set of strings
- **`[abc]`** — character class: matches a, b, or c
- **`[a-z]`** — range: any lowercase letter
- **`[^a-z]`** — negated: NOT lowercase
- **`\\d`** — digit (R string requires double backslash)
- **`\\w`** — word character (letters, digits, underscore)
- **`\\s`** — whitespace
- **`\\D` / `\\W` / `\\S`** — negations of the above
- **`*`** — zero or more
- **`+`** — one or more
- **`?`** — zero or one
- **`{n}`** / **`{n,m}`** — exactly n / between n and m
- **`^`** — start of string
- **`$`** — end of string
- **`\\b`** — word boundary
- **`(...)`** — capture group
- **`(a|b)`** — alternation (a OR b)
- **`\\1`, `\\2`** — backreferences to capture groups in replacement
- **[regex101.com](https://regex101.com/)** — interactive regex
  tester (use ECMAScript flavour)

### §3. The quanteda workflow

- **Corpus** — collection of documents with metadata
- **Tokens** — tokenised text (list of character vectors)
- **DFM (document-feature matrix)** — documents × word frequencies
- **`corpus(text)`** [quanteda] — build a corpus from text
- **`tokens(x, remove_punct, remove_numbers)`** [quanteda] — tokenise
- **`dfm(x)`** [quanteda] — build document-feature matrix
- **`ndoc(x)`** [quanteda] — count documents in a corpus
- **`paste(x, collapse = " ")`** [base] — join strings
- **`tolower(x)`** [base] — lowercase

### §4. Concordancing / KWIC

- **KWIC** — Key Word In Context; target word with left/right context
- **`kwic(tokens, pattern, window)`** [quanteda] — concordance
  lines
- **`pattern = phrase("...")`** [quanteda] — search for multi-word
  phrases
- **`valuetype = "regex"`** [quanteda] — treat pattern as full regex
- **`valuetype = "glob"`** [quanteda] — default; `*` and `?` wildcards
- **`as.data.frame(kwic)`** — convert KWIC result to data frame for
  sorting

### §5. Word frequency

- **Zipf's law** — a few words account for most tokens
- **Stopwords** — high-frequency function words (`the`, `and`, `of`)
- **`textstat_frequency(dfm)`** [quanteda.textstats] — frequency table
  from a DFM
- **`tokens_remove(x, stopwords("english"))`** [quanteda] — drop
  stopwords
- **`stopwords("english")`** [quanteda] — English stopword list
- **Dispersion** — distribution of a word across sections, not just
  total count
- **`reorder(x, y)`** [stats] — reorder a factor by another variable
  (for sorted bar charts)

### §6. Collocation and network graphs

- **Collocation** — words that co-occur more than chance
- **FCM (feature co-occurrence matrix)** — word × word co-occurrence
- **`fcm(dfm, tri = FALSE)`** [quanteda] — build FCM
- **`tokenize_sentences(text)`** [tokenizers] — split text into
  sentences
- **`dfm_select(dfm, pattern = c(...))`** [quanteda] — subset DFM to
  selected features
- **`textplot_network(fcm, min_freq, edge_alpha)`** [quanteda.textplots]
  — network graph of co-occurrences
- **`as.matrix(fcm["word", ])[1, ]`** — extract one row as a named
  numeric vector

### §7. Part-of-speech tagging

- **POS tag** — grammatical category label (NOUN, VERB, ADJ, …)
- **Universal Dependencies** — cross-linguistic annotation scheme
- **udpipe** — package wrapping pre-trained NLP models for 60+
  languages
- **`udpipe::udpipe_download_model(language = "english-ewt")`**
  [udpipe] — download language model (~60 MB)
- **`udpipe::udpipe_load_model(file)`** [udpipe] — load a downloaded
  model
- **`udpipe::udpipe_annotate(model, x = text)`** [udpipe] — annotate
  text with POS tags
- **`token`** — surface form (word as it appears)
- **`lemma`** — base form (e.g. "going" → "go")
- **`upos`** — Universal POS tag (NOUN, VERB, …)
- **`xpos`** — language-specific tag (NN, VBD, …)
- **`dplyr::lead(x)`** [dplyr] — get next value in a column (for
  looking at the next token)
- **Nominal vs verbal style** — ratio of NOUN to VERB tags as a
  stylistic signature

---

## Day 3 — Statistics and modelling

### §1. Refresher — descriptive statistics and regression

- **`mean()` / `median()` / `sd()` / `var()`** [base] — central
  tendency and spread
- **`cor(x, y)`** [base] — Pearson correlation
- **`lm(y ~ x, data = df)`** [base] — linear regression
- **`summary(model)`** [base] — model summary with coefficients
- **`broom::tidy(model)`** [broom] — model coefficients as a tibble
- **`broom::glance(model)`** [broom] — one-row model summary
- **`broom::augment(model)`** [broom] — add fitted values and
  residuals to the data

### §2. Mixed-effects models

- **Fixed effect** — a predictor whose levels are of direct interest
- **Random effect** — a grouping variable whose levels are
  interchangeable (participant, item)
- **Random intercept** — each group starts at a different baseline
- **Random slope** — each group has a different effect of a predictor
- **`library(lme4)` / `library(lmerTest)`** [lme4] — mixed-effects
  package + p-values
- **`lmer(y ~ x + (1 | group), data)`** [lmerTest] — linear
  mixed-effects with random intercept by group
- **`lmer(y ~ x + (x | group), data)`** [lmerTest] — plus random
  slope
- **`glmer(y ~ x + (1 | group), family = binomial)`** [lme4] —
  generalised mixed-effects (logistic regression)
- **`anova(m1, m2)`** [stats] — compare two nested models
- **`MuMIn::r.squaredGLMM(model)`** [MuMIn] — marginal and conditional
  R² for mixed-effects models
- **`sjPlot::tab_model(model)`** [sjPlot] — formatted regression
  table
- **`performance::check_model(model)`** [performance] — diagnostic
  panel (QQ plot, homogeneity, linearity, random effects)
- **`sleepstudy`** [lme4] — built-in dataset: reaction time by day of
  sleep deprivation per subject

### §3. Conditional inference trees

- **CIT** — non-parametric recursive partitioning based on
  significance tests
- **`library(partykit)`** [partykit] — conditional inference trees
- **`ctree(y ~ x1 + x2, data)`** [partykit] — fit a conditional
  inference tree
- **`plot(tree)`** [partykit] — plot the tree
- **`library(ggparty)`** [ggparty] — ggplot-based tree plotting
- **`ggparty(tree) + geom_edge() + geom_edge_label() +
  geom_node_label(line_list = list(...))`** [ggparty] — publication-
  quality tree plot
- **`dplyr::across(where(is.character), as.factor)`** [dplyr] —
  convert all character columns to factor (CIT needs factor inputs)

---

## Day 4 — Reproducible publishing

### §1. Quarto basics

- **Quarto** — next-generation R Markdown; supports R, Python, Julia,
  Observable
- **`.qmd`** — Quarto source file
- **YAML header** — document metadata at the top between `---` lines
- **Code chunk** — R code between ` ```{r} ` and ` ``` ` fences
- **Chunk options** — set per chunk with `#|` lines at the top
- **`#| echo: true`** — show the code in the output
- **`#| eval: false`** — do not run the code
- **`#| include: false`** — run but do not show code or output
- **`#| warning: false` / `#| message: false`** — suppress warnings
  and messages
- **`#| fig-cap: "..."`** — figure caption
- **`#| label: fig-name`** — label for cross-referencing

### §2. YAML header keys

- **`title:`** — document title
- **`author:`** — author name
- **`date:`** — date string
- **`format: html`** — render to HTML
- **`format: pdf`** — render to PDF (requires TeX)
- **`format: docx`** — render to Word
- **`format: revealjs`** — render to reveal.js slides
- **`toc: true`** — include table of contents
- **`toc-depth: 3`** — depth of TOC
- **`code-tools: true`** — show code tools button
- **`code-fold: true`** — collapsible code chunks

### §3. Rendering and publishing

- **`quarto render file.qmd`** [shell] — render a single file
- **`quarto render`** [shell] — render the whole project
- **`quarto preview file.qmd`** [shell] — live preview while editing
- **`_quarto.yml`** — project configuration file
- **GitHub Pages** — free static site hosting from a GitHub repo
- **`docs/` folder** — conventional output folder served by GitHub
  Pages
- **Settings → Pages → Source: main branch, /docs folder** — enable
  GitHub Pages on a repo

### §4. Common Markdown

- **`# Heading 1` / `## Heading 2`** — headings
- **`**bold**`** — bold text
- **`*italic*`** — italic text
- **`` `code` ``** — inline code
- **`[text](url)`** — hyperlink
- **`![alt](image.png)`** — image
- **`- item`** — bullet list
- **`1. item`** — numbered list
- **`> quote`** — blockquote
- **`| col1 | col2 |`** — table (with separator row of dashes
  underneath)

---

## Shared across the course

### Operators and syntax

- **`<-`** — assignment (R convention; `=` also works)
- **`|>`** — native pipe (R ≥ 4.1)
- **`%>%`** — magrittr pipe (older but still common; loaded by
  tidyverse)
- **`::`** — explicit namespace (`package::function`)
- **`$`** — list / data frame element access
- **`[[ ]]`** — list element by position or name
- **`[ ]`** — subset (rows, cols, elements)
- **`c(...)`** — combine into vector
- **`NA`** — missing value
- **`na.rm = TRUE`** — drop NAs in a summary function
- **`TRUE` / `FALSE`** — booleans (also `T` / `F`, but avoid)
- **`NULL`** — empty / absent object

### Workflow conventions

- **Project root** — the folder with your `.Rproj` file
- **`data/`** — raw data files
- **`scripts/`** — your R scripts (`day1.R`, etc.)
- **`figures/`** — saved plots
- **`output/`** — derived files (CSVs you created, etc.)
- **`models/`** — downloaded or saved model files (udpipe, etc.)

### Where to search when stuck

1. The relevant book chapter at
   <https://martinschweinberger.github.io/R-4-HASS/>
2. `?function_name` in R (built-in help)
3. The matching LADAL tutorial at <https://ladal.edu.au/>
4. Stack Overflow with the `[r]` tag
5. Raise your hand in class

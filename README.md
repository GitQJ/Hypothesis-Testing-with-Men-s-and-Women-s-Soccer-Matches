# Hypothesis-Testing-with-Men-s-and-Women-s-Soccer-Matches
Performed a hypothesis test to determine if more goals are scored in women's soccer matches than men's

## Do Women Score More? Hypothesis Testing on Men's vs Women's FIFA World Cup Goals | Python, SciPy, Mann-Whitney U

Tested whether more goals are scored per match in women's FIFA World Cup games than in men's, using a statistically valid one-sided test at a 10% significance level. The test rejected the null hypothesis (p = 0.0051): women's matches averaged more goals.

# CONTEXT
A sports journalist scenario: a hunch that women's matches have more goals needed statistical backing before becoming an article. I limited the data to official World Cup matches since 2002 (qualifiers excluded) so the comparison stays like-for-like.

# MY ROLE
I handled the exploration, filtering, test selection, testing and interpretation.

# WHAT I DID
• Explored two match-result files and filtered to FIFA World Cup matches after 2002-01-01 (44353 men's and 4884 women's matches]
• Created total goals per match (home plus away) as the metric
• Checked sample sizes (both over 30) and tested normality with histograms and Shapiro-Wilk, which rejected normality for both groups (p < 0.001)
• Chose the Wilcoxon-Mann-Whitney test over a t-test because goal counts are discrete and skewed
• Ran a one-sided test (women greater than men) in SciPy and cross-checked the result with Pingouin
• Compared the p-value with the significance level and recorded the decision

# RESULTS
• p-value 0.0051, below the 0.10 level, so reject the null hypothesis
• Mean goals per match for each group, e.g. women 3.70 vs men 2.92
• Matches treated as independent, as specified in the brief

# TECH STACK
Python, pandas, SciPy, Pingouin, seaborn, Matplotlib

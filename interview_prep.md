# Interview Preparation

Examples come from my capstone: 96,478 delivered orders from the Olist
Brazilian e-commerce dataset, analysed with Python, SQLite and Looker Studio.

## Technical questions

### 1. What is a LEFT JOIN?
A LEFT JOIN returns every row from the left table, plus the matching rows from
the right table. Where there is no match, the right-hand columns are NULL. An
INNER JOIN would drop the unmatched left rows.
*Example:* in my dashboard export I used `orders LEFT JOIN reviews`, so orders
with no review still counted in revenue and order totals instead of vanishing.

### 2. How do you handle missing data?
First I ask why it is missing, because that decides the treatment. Then I
choose between keeping and flagging it, imputing it, or dropping it, and I log
the decision.
*Examples:* 2,965 orders had no delivery date, mostly because they were
cancelled or still shipping, so the gaps were legitimate and I kept the rows.
610 products had no category, so I labelled them "unknown" instead of deleting
their sales. In my rainfall project I replaced two invalid values with the mean
of the valid months (68 mm) and noted it as an approximation.

### 3. Mean versus median?
The mean is pulled by extreme values. The median is the middle value and is
robust to them, so it is better for skewed data.
*Example:* item prices in my data are right-skewed. The median is R$74.90 and
the 75th percentile R$134.17, but the maximum is R$6,735, so the mean would
overstate a typical item. I report medians for prices and delivery times.

### 4. What does a p-value mean?
It is the probability of seeing a result at least as extreme as mine if the null
hypothesis were true. It is not the probability that the null is true, and it
does not measure how big or important an effect is.
*Example:* late orders scored 2.57 stars against 4.29 for on-time orders
(Mann-Whitney U, p < 0.001). With about 96,000 orders even tiny gaps are
significant, so I also reported the effect size (rank-biserial r = -0.55, large).

### 5. How would you investigate a sudden drop in sales?
1. Confirm it is real: check for data or tracking problems and missing dates.
2. Define it: which metric fell (orders, average order value, revenue), when it
   started, and how large it is.
3. Compare with seasonality and the same period last year.
4. Segment it by region, category, channel and new versus returning customers
   to find where the drop is concentrated.
5. Check causes: price changes, stock-outs, a promotion ending, delivery delays,
   outages.
6. Test the leading hypothesis, recommend an action and set up monitoring.
*Example:* revenue in my data peaked in November 2017 and then went flat. I
would first check whether that peak was Black Friday seasonality before calling
it a decline.

## Behavioural questions (STAR)

### A. Tell me about a time you worked under a tight deadline and hit a problem.
**Situation:** In the final week of my capstone, my laptop had no Python
installed, library installs failed with permission errors, and six of my seven
data files could not be read.
**Task:** Get the full analysis pipeline running in time to deliver a
reproducible project.
**Action:** I installed Python, used a user-level install to get past the
permission error, and wrote a short loop with `os.listdir` to check each file.
It showed six "CSV files" were actually folders. I wrote a small script that
replaced each folder with the real file inside it, then confirmed the row counts
(99,441 orders) before moving on.
**Result:** All seven tables loaded and the pipeline ran end to end. I went on to
clean, query and analyse about 548,000 rows, build the dashboard and write the
reports. I learned to check what a file actually is before assuming the code is
wrong.

### B. Tell me about a time you had to decide with incomplete information.
**Situation:** My data audit found 814 reused review IDs and 547 orders with
more than one review, and the dataset had no documentation explaining why.
**Task:** Decide how to handle them before testing whether late deliveries lower
review scores, so each order counted once.
**Action:** I checked that no rows repeated the same review and order pair, so
they were not true duplicates. I kept the latest review per order, recorded the
551 rows removed in my cleaning log, and listed the choice as a limitation.
**Result:** The test ran on one review per order and showed a large effect
(2.57 against 4.29 stars). Because the decision was logged, a reviewer could see
it and challenge it.

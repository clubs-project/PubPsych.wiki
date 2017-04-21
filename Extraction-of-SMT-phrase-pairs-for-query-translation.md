### Ongoing Methodology

1. Training of an SMT system on the lemmatised CLuBS parallel corpus (en-es, en-de, en-fr)
- Problem: Different sizes and nature (abstracts vs. titles)

2. MERT training and filtering the phrase table (top1 translation option per phrase) according to its final score

3. More filtering: remove low-probability phrase-pairs
- A suggested by Moses 'recommended use is "2:0.0001"' at threshold-filter.perl

4. Remove phrases containing numbers
- Only numbers or including numbers?

5. "Pivot techniques" to build the multilingual phrase-table
- Here with the clean version or before 1? after 2?


### Proposed Experiments

1. Which "pivot technique" is better for phrase-tables?
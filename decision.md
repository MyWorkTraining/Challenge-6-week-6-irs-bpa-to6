# Decision: how many passages ask sends
Choice: 5
Why: Run k5 raised hit_rate from 0.86 (k3) to 1.0 by bringing question 102's expected passage into the top 5, while abstain_share stayed 1.0 in both runs, so 5 passages found more right passages without making the assistant answer questions the documents do not answer.
Runs compared:
- k3: hit_rate 0.86, abstain_share 1.0, marked_right_share 1.0
- k5: hit_rate 1.0, abstain_share 1.0, marked_right_share none
Written: 2026-12-18T15:08:29Z

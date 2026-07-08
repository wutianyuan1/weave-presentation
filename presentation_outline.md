# Weave Presentation Outline

Target format: OSDI '26 paper presentation, 15 minutes of talk plus 5 minutes Q&A.

1. **Title** - Paper title, full author list, affiliations, and HKUST/UIUC/Alibaba logos.
2. **RL Post-Training: Three Dependent Phases** - Use three columns to introduce rollout as serving-like inference, training as compute-heavy policy update, and parameter sync as the on-policy barrier; then show the loop that connects them.
3. **Deployment Shift: From Co-Located to Disaggregated** - Explain why HybridFlow/veRL-style co-location wastes expensive H800s on rollout, then use Table 1's H20/H800 performance and cost numbers to motivate disaggregated rollout/training pools.
4. **Problem: Two Deployment Choices, Two Sources of Waste** - Contrast co-located compute GPUs with disaggregated rollout/training clusters, emphasizing 7:3 rollout/training timing and idle bubbles.
5. **Key Insight: Fill Idle Bubbles with Other Jobs** - Use the paper's introduction figure to show that bubbles are unavoidable for one job but can be filled by staggered phases from other RL jobs.
6. **Weave's Key Insight: Co-Execution Groups** - Present the cluster-level view and define the group abstraction.
7. **System Architecture** - Show how global scheduling, group scheduling, runtime hooks, and cross-cluster sync fit together.
8. **Inter-Group Scheduler** - Explain placement search, SLO checks, memory checks, and minimum marginal provisioning cost.
9. **What Makes a Good Group?** - Explain under-utilized, full, and overloaded groups using the group status figure.
10. **Intra-Group Scheduler** - Explain round-robin meta-iterations and why this simple policy is enough inside a group.
11. **Handling Long-Tail Rollouts** - Explain long-tail migration and how it frees GPUs before the final stragglers finish.
12. **Making Fine-Grained Switching Practical** - Explain warm starts and why cold starts would erase co-scheduling gains.
13. **Avoiding a New Bubble: Model Synchronization** - Explain topology-aware synchronization from training to rollout clusters.
14. **Evaluation** - Report production-scale trace replay and headline cost/SLO results.
15. **What To Remember** - Three takeaways that connect motivation, design, and systems mechanisms.
16. **Q&A** - Closing slide with the paper link.

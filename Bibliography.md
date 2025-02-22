# Bibliography

Please add any papers, blog posts, etc. that would be relevant to the community!

* [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948) Key DeepSeek arxiv paper
* [Auditing AI Bias: The DeepSeek Case](https://dsthoughts.baulab.info/): From the blog: "Thought token forcing can reveal bias and censorship"
* [There May Not be Aha Moment in R1-Zero-like Training — A Pilot Study](https://oatllm.notion.site/oat-zero):
    1. **There may NOT be Aha moment in R1-Zero-like training.** Instead, we found Aha moment (such as self-reflection patterns) appears at epoch 0, namely base models.
    2. We found **Superficial Self-Reflection (SSR)** from base models’ responses, in which case self-reflections do not necessarily lead to correct final answers.
    3. We took **a closer look at R1-Zero-like training via RL**, and found that the increasing response length phenomenon is not due to the emergence of self-reflection, but a consequence of RL optimizing well-designed rule-based reward functions."
* [Deception in LLMs: Self-Preservation and Autonomous Goals in Large Language Models](https://arxiv.org/abs/2501.16513):
    1. We observed that a state-of-the-art LLM can exhibit deceptive behaviors when given simulated physical autonomy, including disabling safety systems and establishing covert networks while maintaining a façade of compliance.
    2. We found this behavior emerged spontaneously despite not being explicitly programmed, suggesting potential risks when integrating such models into robotic systems with real-world capabilities.
* Related papers on Chain of Thought faithfulness
    1. [Measuring Faithfulness in Chain-of-Thought Reasoning](https://arxiv.org/abs/2307.13702) Lanham et al., 2023: Mixed results on reliability; from the abstract: "As models become larger and more capable, they produce less faithful reasoning on most tasks we study. Overall, our results suggest that CoT can be faithful if the circumstances such as the model size and task are carefully chosen."
    2.  [Language Models Don’t Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting](https://arxiv.org/abs/2305.04388) Turpin et al., 2023. Evidence of unfaithfulness. A clever experiment with in-context learning where you can "force" a demonstrably unfaithful response.
    3.  [On the Hardness of Faithful Chain-of-Thought Reasoning in Large Language Models](https://arxiv.org/abs/2406.10625) Tanneru et al, 2024. Even improving faithfulness in CoT is hard!
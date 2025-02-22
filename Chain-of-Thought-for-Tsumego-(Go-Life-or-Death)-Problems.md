Tsumego are Go puzzles where there is generally a single correct move or short move sequence. Furthermore, understanding why the correct move is correct would be of interest in general for interpretable analysis of Go games and positions - e.g. for teaching purposes. So the question then is, can you use chain of thought learned via RL to make an LLM not just pick a correct move but also explain it? Also, this is structurally very different than the sorts of math and programming challenges generally used, so we might ask whether the kinds of CoT learned this way will have different properties, occur at different parameter counts, etc.

First: does existing CoT just do this? Well, if you ask DeepSeek-R1 to solve a tsumego problem it takes quite a long time - largely spent trying to transcode the board position into different representations (going row by row, trying to count groups, liberties, etc) but at a high degree of inaccuracy. In the end, it may spend 5-6 minutes on CoT inference and still pick the wrong move in very simple problems that a novice Go player can solve in seconds. So while there appears to be Go-adjacent content that it has trained on, the CoT policy that has been learned generalizes poorly. 

What happens if you start closer to a pretrained model without CoT and then refine from there? I only had one (personal) GPU to dedicate to this micro-experiment so I followed the methodology of [this blog post](https://www.philschmid.de/mini-deepseek-r1) which uses Qwen-2.5-3b-Instruct on a game combining several numbers with different math operators in order to produce a target number. In that post, they observe that this model is large enough and the problem sufficient to learn a CoT policy. 

I tried this using 460 tsumego problems taken from the [Smargo](https://github.com/Sun-Yize/smargo) datasets (80 problems), and from the '200 Basic Go Problems' and 'Go Puzzles at a Glance' books at [101books](https://101books.github.io/), then trained via GRPO for a week on the format:

(Color) to play: (board position in color-column-row triplets)
<think>CoT...</think>
<answer>color-column-row of the correct move</answer>

While this does learn to e.g. recognize the format enough to correctly identify which player is to play, and get either the correct column or row half of the time, what I observe is that rather than developing a lengthening CoT (as seen with DeepSeek), instead it tends to shorten the CoT over time, which also becomes less relevant - even using chess terminology or referring to nonsensical concepts - and just more or less guesses the target move. Despite this, the reward function does go up over the course of training. 

This seems similar to results observed for failures to learn Chain of Thought in smaller models.

Since we don't successfully induce learning a chain of thought, it's inconclusive with respect to questions of interpretability, so this is just a smaller observation at this stage. However, there are some interesting aspects here perhaps worth thinking about.

Possible conclusions:
- The 'magic number' of parameters needed to induce successful utilization of chains of thought is different depending on the task.
- The ability to learn CoT depends on the degree to which the model is already able to solve problems at the start of training.
- The ability to learn CoT depends on what sort of distribution of primitives and text fragments is available in the problem space used for training, e.g. it ends up conflating chess and Go and gets stuck trying to solve Go problems with vague chess strategic reasoning (test with supervised pretraining on hand-generated explanations?)
- 460 problems just wasn't enough/training time just wasn't enough/hyperparameter sensitivity 'it'd work if only...'

Broader thoughts:
- Is there a continuum between direct guessing and utilizing the chain of thought to solve a problem? E.g. in this case, it outputs some nonsense then guesses. In the case of other models, it appears to utilize the CoT in an essential way in order to come to an answer (evidenced by the peak performance being higher when CoT is allowed). But could we ever see a model that outputs some sort of reasonable explanation, but then totally ignores it and guesses - the performance of the model on individual questions would be uncorrelated with whether its explanation was reasonable for those questions, or perhaps just test if the performance doesn't drop when CoT is masked?

# Conversation area

**Martin**: Thank you for this write-up! It's interesting how there seem to be two issues here: parsing the notation, and solving the actual Go puzzle. I wonder if there's a tension, where CoT is less necessary for parsing than solving? One question I have is whether there are very small puzzles where parsing is somehow easier (maybe fewer chances for mistakes) or whether in general there's a way to tease out the difference between the parse/solve tasks? One thing I take from your write-up is the question of classifying tasks as "reasoning-intensive" vs. not, and maybe this is a source of crisp examples. If you want to pursue any of this in public, consider adding project to the [ARBOR Discussions page](https://github.com/ARBORproject/arborproject.github.io/discussions).
# Research notes: fine-tuning vs. post-training (SFT, DPO, RL)

Date: 2026-10-25

**Purpose:** Factual source for the `post-training/` explainer. Every bullet ends with its
source. Paper facts were checked against the full arXiv PDF text (latest version at fetch
time), not just abstracts. Vendor facts were fetched from the vendor's own pages on
2026-10-25 and are time-sensitive; the article dates them "as of October 2026".

**Access notes:** `openai.com/index/learning-to-reason-with-llms/` returned HTTP 403 to
WebFetch; its o1 RL-scaling sentence is cited from search results quoting the post.

---

## Definitions: what the papers call these things

- Llama 3 footnote: "We use the term 'post-training' to refer to any model training that
  happens outside of pre-training." Section 4 opens: "We produce the aligned Llama 3 models
  by applying several rounds of post-training, or aligning the model with human feedback ...
  on top of a pre-trained checkpoint."
  Source: https://arxiv.org/abs/2407.21783 (Grattafiori et al., 2024, v3)
- Tulu 3: "Post-training - the collection of techniques including instruction tuning,
  reinforcement learning from human feedback, and other types of finetuning - has become a
  crucial step in building frontier language models." Abstract opens: "Language model
  post-training is applied to refine behaviors and unlock new skills."
  Source: https://arxiv.org/abs/2411.15124 (Lambert et al., 2024, v5)
- Tulu 3: "Early work in language model post-training followed a standard recipe pioneered
  by models like InstructGPT, consisting of instruction-tuning followed by preference
  finetuning (PreFT) ... Since then, the sophistication and complexity of post-training
  approaches have continued to increase, moving towards multiple rounds of training, human
  data plus synthetic data, and multiple training algorithms and objectives."
  Source: https://arxiv.org/abs/2411.15124
- InstructGPT abstract calls both steps fine-tuning: demonstrations are used "to fine-tune
  GPT-3 using supervised learning", and rankings are used "to further fine-tune this
  supervised model using reinforcement learning from human feedback." It concludes
  "fine-tuning with human feedback is a promising direction for aligning language models".
  Source: https://arxiv.org/abs/2203.02155 (Ouyang et al., 2022)
- DPO abstract also says "fine-tune": existing methods "fine-tune the unsupervised LM to
  align with these preferences, often with reinforcement learning from human feedback";
  "DPO can fine-tune LMs to align with human preferences as well as or better than existing
  methods." Source: https://arxiv.org/abs/2305.18290 (Rafailov et al., 2023)
- "Fine-tuning" as the older pretrain-then-adapt word: ULMFiT is titled "Universal Language
  Model Fine-tuning for Text Classification" (Howard & Ruder, January 2018).
  Source: https://arxiv.org/abs/1801.06146
- Instruction tuning defined as "finetuning language models on a collection of datasets
  described via instructions" (FLAN, 137B model). Source: https://arxiv.org/abs/2109.01652
  (Wei et al., 2021)
- Mid-training: OLMo 2 describes "late-stage curriculum training (i.e. specialized data
  during the annealing phase of pretraining)" with the Dolmino Mix 1124, then post-training
  with Tulu 3 best practices and RLVR. Source: https://arxiv.org/abs/2501.00656

## SFT

- InstructGPT SFT dataset: about 13k training prompts (API + labeler-written); RM dataset
  33k prompts; PPO dataset 31k prompts (API only). Source: https://arxiv.org/abs/2203.02155 §3.2
- InstructGPT SFT: "We fine-tune GPT-3 on our labeler demonstrations using supervised
  learning. We trained for 16 epochs"; SFT models "overfit on validation loss after 1 epoch"
  but more epochs helped RM score and human preference. Source: https://arxiv.org/abs/2203.02155 §3.5
- LIMA: a 65B LLaMa fine-tuned on "only 1,000 carefully curated prompts and responses,
  without any reinforcement learning or human preference modeling." Hypothesis: "alignment
  can be a simple process where the model learns the style or format for interacting with
  users, to expose the knowledge and capabilities that were already acquired during
  pretraining." Source: https://arxiv.org/abs/2305.11206 (Zhou et al., 2023)
- Tulu 3 SFT used 939,344 prompts (Table 7 "# Prompts used in SFT"); total prompt pool
  23,327,961. Source: https://arxiv.org/abs/2411.15124 Table 7
- Llama 3 SFT loss: "we finetune the pre-trained language model using a standard cross
  entropy loss on the target tokens (while masking loss on prompt tokens)." Iterative
  rounds: "we apply the above methods in six rounds. In each cycle, we collect new
  preference annotations and SFT data, sampling synthetic data from the latest models."
  Source: https://arxiv.org/abs/2407.21783 §4.1.3, §4.1.6
- Distillation is SFT: DeepSeek-R1 distilled models were made by fine-tuning smaller
  models (Qwen2.5-Math-1.5B/7B, Qwen2.5-14B/32B, Llama-3.1-8B, Llama-3.3-70B-Instruct)
  "for 2-3 epochs using the 800k data" generated with R1.
  Source: https://arxiv.org/abs/2501.12948 Supplementary B.4.3, Table 6
- DeepSeek-R1 second RL stage: "a combination of reward signals": rule-based rewards for
  reasoning data, "For general data, we utilize reward models".
  Source: https://arxiv.org/abs/2501.12948 §3.2.2
- InstructGPT labeler agreement: "training labelers agree with each-other 72.6 ± 1.5% of
  the time". RM initialized "from the SFT model with the final unembedding layer removed".
  Source: https://arxiv.org/abs/2203.02155 §3.4, §3.5
- Llama 3 rejection sampling: "for each prompt collected during human annotation ... we
  sample K (typically between 10 and 30) outputs from the latest chat model policy ... and
  use our reward model to select the best candidate"; the selected responses become SFT
  data. Source: https://arxiv.org/abs/2407.21783 §4.2

## Preference tuning: RLHF (reward model + PPO) and DPO

- InstructGPT three steps: (1) collect demonstrations, train a supervised policy; (2) collect
  comparisons, train a reward model; (3) "Optimize a policy against the reward model using
  PPO." Steps 2-3 can be iterated. Source: https://arxiv.org/abs/2203.02155 §3.1
- InstructGPT RM loss: loss(θ) = -1/C(K,2) E[log σ(r(x,y_w) - r(x,y_l))]; labelers rank
  K = 4 to 9 responses per prompt; 6B RMs only (175B RM training "could be unstable").
  Source: https://arxiv.org/abs/2203.02155 §3.5 eq. 1
- InstructGPT RL objective: E[r(x,y) - β log(π_RL(y|x)/π_SFT(y|x))] + γ E_pretrain[log π_RL(x)];
  "we add a per-token KL penalty from the SFT model at each token to mitigate
  over-optimization of the reward model." The environment is "a bandit environment which
  presents a random customer prompt and expects a response". Source: https://arxiv.org/abs/2203.02155 eq. 2
- InstructGPT headline: "outputs from the 1.3B parameter InstructGPT model are preferred to
  outputs from the 175B GPT-3, despite having 100x fewer parameters." Also introduces the
  "alignment tax" (regressions on public NLP datasets), reduced by mixing in pretraining
  gradients (PPO-ptx). Source: https://arxiv.org/abs/2203.02155
- DPO abstract: "RLHF is a complex and often unstable procedure, first fitting a reward model
  ... and then fine-tuning the large unsupervised LM using reinforcement learning to maximize
  this estimated reward without drifting too far from the original model." DPO solves "the
  standard RLHF problem with only a simple classification loss", "eliminating the need for
  sampling from the LM during fine-tuning". Source: https://arxiv.org/abs/2305.18290
- DPO loss (eq. 7): L_DPO = -E[log σ(β log(π_θ(y_w|x)/π_ref(y_w|x)) - β log(π_θ(y_l|x)/π_ref(y_l|x)))].
  Implicit reward r = β log(π_θ/π_ref). Gradient weight is σ(r_l - r_w), i.e. larger when
  the model currently ranks the pair wrongly. Source: https://arxiv.org/abs/2305.18290 §4
- Tulu 3 preference stage: DPO (length-normalized) on on-policy + off-policy synthetic
  preference data; final mixes "more than 270k data points for the 8B model and more than
  330k instances for the 70B model". Source: https://arxiv.org/abs/2411.15124 §5
- Llama 3: "Each round of post-training involves supervised finetuning (SFT) followed by
  Direct Preference Optimization (DPO)"; "we apply the above methods in six rounds"; a
  reward model trained on human preference data drives rejection sampling.
  Source: https://arxiv.org/abs/2407.21783 §4
- OpenAI DPO API: `beta` "between 0 and 2" controls how strictly the new model keeps its
  previous behavior vs aligning with the preferences (higher = more conservative). OpenAI
  recommends SFT on preferred responses before DPO.
  Source: https://developers.openai.com/api/docs/guides/direct-preference-optimization

## RL with verifiable or graded rewards

- Tulu 3 RLVR: "trains the model on verifiable rewards instead of a reward model"; reward
  v(x,y) = α if correct else 0, α = 10; objective max E[v(x,y) - β KL(π_θ || π_ref)];
  optimized with PPO. RLVR prompts: GSM8K 7,473 + MATH 7,500 + IF verifiable 14,973 =
  29,946. Source: https://arxiv.org/abs/2411.15124 §6, Table 22
- Tulu 3 four stages: data curation, SFT, preference tuning (DPO), RLVR, built on Llama 3.1
  base models. Source: https://arxiv.org/abs/2411.15124 §2.3
- DeepSeek-R1-Zero: RL applied directly to DeepSeek-V3 base; AIME 2024 average pass@1
  "jumping from an initial 15.6% to 77.9%" (v2, Jan 2026). Rule-based rewards: "accuracy
  rewards and format rewards". Source: https://arxiv.org/abs/2501.12948 §2
- DeepSeek-R1 pipeline: "thousands of cold-start data" (SFT) -> RL -> "rejection sampling and
  SFT once more" (reasoning + non-reasoning data) -> "a secondary RL stage" for helpfulness
  and harmlessness. R1-Zero problems motivating it: "poor readability, and language mixing".
  Source: https://arxiv.org/abs/2501.12948 §3
- GRPO: "For each question q, GRPO samples a group of outputs {o1, ..., oG}"; advantage
  A_i = (r_i - mean(r)) / std(r); "GRPO foregoes the value model, instead estimating the
  advantages from group scores"; clipped ratio objective with a KL term to a reference
  policy. GRPO originates in DeepSeekMath (Shao et al., 2024).
  Source: https://arxiv.org/abs/2501.12948 §2.1, Fig. 3; https://arxiv.org/abs/2402.03300
- Tulu 3 notes over-optimization: an appendix shows RLVR on IFEval can over-optimize
  "against the verifiable reward function and does not output meaningful content".
  Source: https://arxiv.org/abs/2411.15124 Appendix B.4
- SFT vs RL generalization: "SFT Memorizes, RL Generalizes" (Chu et al., 2025) finds
  outcome-reward RL generalizes to unseen rule and visual variants while SFT tends to
  memorize; SFT is still needed first to stabilize output format.
  Source: https://arxiv.org/abs/2501.17161
- OpenAI o1 (Sept 2024): "performance of o1 consistently improves with more reinforcement
  learning (train-time compute) and with more time spent thinking (test-time compute)."
  Source: https://openai.com/index/learning-to-reason-with-llms/ (403 to fetch; quoted via
  search results)

## Full fine-tuning vs LoRA

- LoRA "freezes the pre-trained model weights and injects trainable rank decomposition
  matrices into each layer"; vs GPT-3 175B full fine-tuning, "LoRA can reduce the number of
  trainable parameters by 10,000 times and the GPU memory requirement by 3 times";
  checkpoint "from 350GB to 35MB"; no added inference latency.
  Source: https://arxiv.org/abs/2106.09685 (Hu et al., 2021)
- "LoRA Without Regret" (Thinking Machines, Sept 29, 2025): for small-to-medium
  instruction-tuning and reasoning datasets LoRA "performs the same as full fine-tuning";
  "For datasets that exceed LoRA capacity, LoRA underperforms FullFT"; attention-only LoRA
  underperforms; "LoRA fully matches the learning performance of FullFT when running policy
  gradient algorithms", even at rank 1. Reason: supervised learning gives O(number of
  tokens) bits per episode, policy gradient O(1) bits per episode.
  Source: https://thinkingmachines.ai/blog/lora/

## Who post-trains now (time-sensitive, fetched 2026-10-25)

- Harvey Tenet (Aug 20, 2026): "Harvey Tenet is a Kimi K3 base that we post-trained
  together with Fireworks research for long-horizon legal work." Post-trained "via
  asynchronous reinforcement learning (RL) in realistic legal work settings"; each
  environment has a task, a client matter with documents, and "An expert rubric that
  outlines the substantive points a high-quality work product must contain"; "Each rollout
  is graded via LLM-as-a-judge over the task's rubric." Data: "a combined corpus of
  synthetic data, publicly-available legal data, and human expert data"; "We did not use
  any customer data". Results (self-reported): almost twice as many held-out LAB tasks as
  base Kimi K3; about 20% more on LAB Contracts. No SFT stage described for Tenet.
  Source: https://www.harvey.ai/blog/post-training-update-harvey-tenet
- Fireworks write-up (Aug 26, 2026): Tenet post-trained "from a Kimi K3 base" with async RL
  on the Fireworks Training API; LAB all-pass 19.7% vs 10.8% for base Kimi K3; rollouts run
  "past 50 turns and 100,000 generated tokens".
  Source: https://fireworks.ai/blog/post-training-kimi-k3-with-harvey-for-long-horizon-legal-work
- Fireworks offerings: "Fireworks offers two ways to train": Managed Training ("Standard
  jobs with a platform-managed loop": SFT, DPO/ORPO) and the Training API ("Programmable
  loops"); "RL runs on the Training API only"; managed RFT "paused and does not accept new
  jobs". Source: https://docs.fireworks.ai/fine-tuning
- Fireworks on SFT vs RFT: "In supervised fine-tuning you provide labeled examples of good
  outputs." "In RFT you provide prompts and an evaluator (reward function) that scores model
  outputs from 0 to 1." "RFT fits when the task is verifiable (you can judge output
  quality), you lack golden completions, or the task needs multi-step reasoning."
  Source: https://docs.fireworks.ai/fine-tuning/how-rft-works
- Prime Intellect Lab (May 7, 2026): "our training platform for self-improving agents";
  Hosted Training "runs large-scale reinforcement learning in your environments"; "every AI
  company should be able to own its model-to-product optimization loop"; tagline "Be your
  own Lab". Source: https://www.primeintellect.ai/blog/lab-is-open
- Prime Intellect docs (current): Hosted Training offers "Full-parameter RL and SFT"; "The
  earlier shared multi-tenant LoRA service has been retired"; Environments Hub is "a
  community registry where you can browse and deploy open-source environments"; verifiers
  "Provides building blocks for datasets, rubrics, tools, sandboxes, and multi-turn
  interactions". Source: https://docs.primeintellect.ai/hosted-training/what-is-lab
- Tinker (Thinking Machines): "A cloud training API that gives you full control over your
  data, algorithms, and models"; "Model-agnostic LoRA training from 1B to 1T+ parameters";
  methods "SFT, RL (GRPO, PPO), DPO, distillation". Source: https://tinker-docs.thinkingmachines.ai
- OpenAI: "OpenAI is winding down the fine-tuning platform." "The platform is no longer
  accessible to new users." "Eligible existing customers can create training jobs until
  January 6, 2027, unless the base model shuts down earlier." Methods documented: SFT, DPO,
  RFT, vision fine-tuning.
  Source: https://developers.openai.com/api/docs/guides/direct-preference-optimization

## Gaps

- No source states when "post-training" overtook "fine-tuning" as the labs' preferred term;
  the article does not claim a date.
- Harvey and Fireworks do not say whether Kimi K3 "base" means a pretrained-only checkpoint
  or a released instruct model; the article says "starting from Moonshot's open-weight
  Kimi K3" and does not assert which.
- Figures are illustrative simulations of the documented mechanisms, not real training runs.

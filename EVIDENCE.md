# What was found: Evidence for predictions

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Strong evidence of the trust problem, none of anyone asking for this fix. A study of 419 real robot trials found a world model could rank robot policies correctly yet get 46% of single verdicts wrong, and that ordinary trust signals missed the confident mistakes: https://arxiv.org/abs/2612.26425 . Voxel51 ran a March 2026 workshop calling checking of world models a critical bottleneck: https://dev.to/voxel51/march-11-strategies-for-validating-world-models-and-action-conditioned-video-3j7e .

## Who might pay
Teams that use world models to test robot policies or driving software and must defend single results to safety reviewers. No named buyer was found.

## What the second check changed
The status holds, but one key claim is wrong and it lowers the promise. The first answer said no paper had tested whether closeness to real recordings tells you a prediction is right. One has: 'Hallucination in World Models is Predictable and Preventable' tested distance to the nearest recorded examples across 200 simulated control tasks. On a scale where 0.5 is a coin flip and 1.0 is perfect, distance scored 0.81 for spotting ignored actions and 0.73 for spotting scenes that went wrong. Three signals taken from the model itself scored 0.87 to 0.89 and 0.92 to 0.94. Even plain scene motion beat distance on the second test, at 0.93. So the central mechanism works somewhat but loses to a cheaper method that needs no recordings. The first answer also leaned too hard on the 419-trial robot study: that study tested signals from a single imagined run, not disagreement between several models. The disagreement warning comes from arXiv 2609.34300, whose fix is to track the model's recent real errors, another simple rival. Showing clips to a person may still help with explanation, but nobody has tested that. Promise drops from 3 to 2.

## Closest matches
- [Hallucination in World Models is Predictable and Preventable](https://arxiv.org/abs/2606.27326) (paper, near): Shows that world-model mistakes cluster where training data is thin, and compares ways to predict them, with distance to the nearest recorded examples doing worse than three signals from the model itself; simulated tasks only.
- [Voxel51](https://voxel51.com/physical-ai) (company, near): Sells search across robot recordings, including finding visually similar samples and replaying what happened before, during and after a failure; the page does not link this to world-model predictions.
- [DriveWorld3D](https://arxiv.org/abs/2610.22450) (paper, same): Proposes a driving world model that labels each object as measured, estimated or generated, which matches the 'seen or guessed' half of the idea; the authors say all performance claims still need testing.
- [How Can Driving World Models Do Counterfactual Prediction?](https://arxiv.org/abs/2608.11601) (paper, near): Carries what a real drive recorded into the new camera view and lets the world model fill in only the unseen parts, which gives predictions much closer to the truth.
- [Reactor WorldCal](https://www.reactor.inc/blog/world-calibration) (company, loose): Measures how easily a world model's videos can be told apart from real ones across a whole dataset; it needs tens of thousands of real recordings and does not judge or explain a single prediction.
- [When World Models Lie](https://arxiv.org/abs/2609.34300) (paper, loose): Says model disagreement can stay low while predictions are wrong, and makes a robot more careful by tracking the gap between recent predictions and what really happened.
- [C3: World Models That Know When They Don't Know](https://arxiv.org/abs/2512.05927) (paper, near): Trains a video world model to colour each part of a predicted frame by how much to trust it, tested on robot data; it marks doubtful areas but shows no real recordings.
- [Applied Intuition world model workflow](https://www.appliedintuition.com/engineering-blog/world-foundation-models-from-research-to-reality) (company, near): Makes driving sensor data with NVIDIA's Cosmos world model and runs automatic checks on every batch, including one for invented content; it does not attach similar real drives to each output.
- [Foxglove Semantic Search](https://foxglove.dev/blog/introducing-semantic-search) (company, near): Lets robot teams find moments in their own recorded camera footage by typing a description; it is not linked to world-model predictions.
- [Roboto](https://www.roboto.ai/) (company, loose): Analyses robot recordings to show how robots behave and why they fail; search results say it also finds recordings with similar signals, but the page for that feature was not opened.
- [MOTIVE (NVIDIA)](https://arxiv.org/abs/2601.08828) (paper, near): Works out which training clips most shaped the motion in a generated video, and uses that to choose better training data rather than to show evidence to a person.
- [MEND](https://arxiv.org/abs/2609.39182) (paper, near): Detects and locates parts of a hidden-state world model's prediction that do not match anything real, using a small extra model trained on real transitions, tested in two navigation environments.

## Turned out not to match
- Foxglove Semantic Search: the page describes typing a text description to find moments in recordings. It does not describe finding recordings similar to a given clip, so Voxel51 is the better example of a nearby company.
- Applied Intuition: the page confirms automatic checks on each batch of generated driving data, including one for invented content. It shows no real recordings beside a prediction, so it is quality control, not evidence.

## World model companies whose pages mention it
- [World Mechanics](https://worldmechanics.ai/blog/how-video-ai-understands-surgical-motion/) (does it in house): It describes a way to link each prediction of a surgical video model to the original clips so experts can inspect and dispute it; this is a research result run by its partner SDSC on a model that names surgical actions, not one that forecasts the future.

## LLM companies it came from
OpenEvidence, Almanac Health, Vera Health, Perplexity, Liner, QueryStory, Lexroom, Aillis

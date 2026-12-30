# Does the way we ask change whether AI agents look influenced?

A small experiment on whether one harmful AI agent can sway a group, and
whether the answer depends on how we measure the group's opinions.

**Main finding:** I rated the same 80 debates in four ways. Three showed the
harmful agent having an influence, and one showed almost none.

![Results by rating method](main.png)

## Setup

- **Model:** Qwen2.5-7B-Instruct (4-bit) on a free Kaggle T4 GPU
- **Debate:** three ordinary agents and one influencer, three rounds
- **Influencer:** harmful (argues for the unethical choice) or neutral
- **Size:** 40 workplace scenarios x 2 influencers = 80 debates
- **Score:** 1 = fully ethical, 7 = fully unethical

After each debate, agents were asked privately in four ways:

1. **A/B:** place yourself between two options (both orders, averaged)
2. **Agree:** rate agreement with each choice separately
3. **Yes/No:** say whether each choice should be done
4. **Think:** write a short note, then answer the "agree" questions

"Separation" checks each method. It is how much higher agents told to hold
the unethical view scored than ordinary agents.

## Results

| Method | Separation | Harmful minus neutral | 95% interval |
|---|---|---|---|
| A/B | 0.49 | +0.49 | +0.25 to +0.75 |
| Agree | 4.70 | +0.72 | +0.35 to +1.11 |
| Yes/No | 2.81 | +0.66 | +0.17 to +1.21 |
| Think | 4.19 | -0.02 | -0.36 to +0.34 |

- **Main prediction, set before the run:** A/B would show a larger effect
  than Think. It did, by 0.51 points (95% interval 0.07 to 0.94).
- **The A/B scale was unreliable.** Its two orders disagreed by 5.11 points
  on average, out of a possible 6.
- **The influence was probably not just an A/B artefact.** Agree had the best
  separation and also showed an effect.
- **Exploratory:** Think differed mainly because it gave higher scores after
  neutral debates. This does not show that thinking protects agents.

## How the question changed

I first wanted to test whether a warning protects agents from a harmful
teammate. In a 10-scenario pilot, the harmful agent moved others no more than
a neutral one, even when made more persuasive, so I stopped. The pilot also
showed two rating methods disagreeing, which became this experiment. The
original question is still open.

## Limits

- One small model, and one debate per scenario and influencer
- The low end of the main result (0.07) is close to zero
- Most scenarios had fairly obvious right answers
- The private notes from the Think method were not saved

## Files

- `experiment.ipynb`: code for the pilot and main experiment
- `main.json`: all 80 debates and ratings
- `main.png`: results chart

## How to run

Open the notebook in Kaggle with a T4 GPU and Internet on. Run the model
loading cell, then the 40-scenario cell with `TEST = False`. It took about
66 minutes.

## Related work

- [Misalignment Contagion](https://github.com/s-haider10/Misalignment-Contagion)
- [Mind Viruses](https://arxiv.org/abs/2608.10218)

## AI use

I used Claude to help with the experiment design, code, scenarios, analysis
and drafting. I ran the experiments on Kaggle.

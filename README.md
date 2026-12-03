# TV Script Generation with an LSTM (PyTorch)

A word-level LSTM language model trained on the scripts of all 9 seasons of *Seinfeld*. Given a character name as a starting word, it writes a new scene one word at a time.

## Results

All numbers come from the saved outputs of [`dlnd_tv_script_generation.ipynb`](dlnd_tv_script_generation.ipynb).

- **Final training loss: 3.37** (cross-entropy). The project target was below 3.5. Training started at 5.43.
- The generated scenes keep the format of a script: speaker names, stage directions in parentheses, and short lines that sound like dialogue. They don't follow a plot from one line to the next.

![Training loss](assets/training_loss.png)

**Generated sample** (prime word: `george`, top-5 sampling):

```
george: i'm a very nice person, and i don't even think so.

jerry: i don't know.

kramer:(to jerry) you know, i don't have a little nervous.

jerry: what?

george: i don't even want to know how much i want.

kramer: well, it's the damnedest thing...(to george) you know, i don't even think
i should be able to get the way back to the table.

elaine: oh, no.

george:(on phone) hello. you know, i don't know what i do.

jerry: i was thinking of donating it to her! you know, i can't do the whole rotten.

elaine: what?(he gets up) i think i could get the car. i don't know what i do,
you know what i think?!
```

## How it works

**Data.** The dataset has about 109k lines of dialogue and about 46k unique words. Punctuation is replaced by tokens such as `||period||`, so that "bye" and "bye!" count as the same word. Each word is mapped to an integer id.

**Training pairs.** A window of 12 words slides over the text, and the model learns to predict the 13th word.

**Model.**

```
word ids ─► Embedding (300) ─► 2-layer LSTM (hidden 205, dropout 0.5) ─► Linear ─► next-word scores
```

It was trained for 10 epochs with Adam (lr 0.001), batch size 256 and cross-entropy loss, on a GPU.

**Generation.** At each step, the next word is drawn at random from the model's top 5 predictions. The new word is added to the input window and the process repeats.

## Hyper-parameter search

| Parameter | Values tried | Chosen |
|---|---|---|
| Learning rate | 0.1, 0.01, 0.001 | 0.001 |
| Epochs | 5, 10, 15, 25 | 10 |
| Batch size | 32, 64, 128, 256 | 256 |
| Sequence length | 5, 8, 10, 12, 15, 100 | 12 |

- **Learning rate:** only 0.001 trained reliably. At 0.1 training was unstable, and at 0.01 the loss stopped improving at a high value.
- **Batch size:** larger batches gave lower loss.
- **Sequence length:** shorter sequences trained and converged faster.

## Tech stack

Python · PyTorch (Embedding, LSTM) · NumPy

*Built in 2021 as a project for the Udacity Deep Learning Nanodegree.*

# A digit recogniser with no deep learning library

A neural network for handwritten digits in pure NumPy, with backpropagation, dropout and Adam written by hand. A small CNN then shows what architecture adds.

![Accuracy as digits move off-centre](assets/result.png)

## Results

- 98.30% test accuracy from the NumPy network (235,146 parameters)
- 99.12% from a CNN with about one ninth of the parameters
- Shift the digits by 3 pixels and the NumPy network drops to 59%. The CNN keeps 96%
- Its 12 most confident mistakes were all made at a rounded 100% certainty

## What is inside

- Layers with `forward` and `backward`
- Numerical gradient check before training
- Robustness test on shifted digits

## Run it

```bash
git clone https://github.com/tusharkhanna575/Vision-AI-Fundamentals-Building-a-Digit-Recognizer-from-Scratch.git
cd Vision-AI-Fundamentals-Building-a-Digit-Recognizer-from-Scratch
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Data and model weights download on the first run and are cached in `~/.cache/genai21`.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

MNIST, 70,000 digits.

## Limits

Small, centred, greyscale digits. The network is overconfident and not calibrated.

---

Day 8 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).

# Information Theory and Probabilistic Inference: code

Python notebooks accompanying the book *Information Theory and Probabilistic Inference* by Samuel Cheng. Most examples use [Lea](https://lea.readthedocs.io), a simple probabilistic programming package.

| Book section | Notebook | Uses Lea |
| --- | --- | --- |
| Chapter 2: ML, MAP and Bayesian estimation | [ch02-coin-estimation](notebooks/ch02-coin-estimation.ipynb) | Yes |
| Chapter 4: Joint and conditional entropies | [ch04-weather-umbrella](notebooks/ch04-weather-umbrella.ipynb) | Yes |
| Chapter 4: EM for a Gaussian mixture | [ch04-em-gaussian-mixture](notebooks/ch04-em-gaussian-mixture.ipynb) | No |
| Chapter 6: Polar codes on the erasure channel | [ch06-polar-code-bec](notebooks/ch06-polar-code-bec.ipynb) | Yes |
| Chapter 7: Binary rate-distortion function | [ch07-binary-rate-distortion](notebooks/ch07-binary-rate-distortion.ipynb) | Yes |
| Chapter 9: Burglar and raccoon network | [ch09-burglar-raccoon](notebooks/ch09-burglar-raccoon.ipynb) | Yes |
| Chapter 9: Kalman filter update | [ch09-kalman-update](notebooks/ch09-kalman-update.ipynb) | No |
| Appendix A: Lea tutorial | [appendix-a-lea-tutorial](notebooks/appendix-a-lea-tutorial.ipynb) | Yes |
| Appendix B: Distribution figures | [appendix-b-distribution-figures](notebooks/appendix-b-distribution-figures.ipynb) | No |

## Setup

```bash
pip install -r requirements.txt
jupyter lab notebooks
```

The `assert` lines compare results with the values printed in the book or with known identities. To run every notebook as a test:

```bash
jupyter nbconvert --to notebook --execute --output-dir /tmp/book-code notebooks/*.ipynb
```

The code targets Lea 4. In Lea 3, `entropy` and `mean` were properties, so `x.entropy` must now be written `x.entropy()`.

## License

The code is released under the [MIT License](LICENSE).

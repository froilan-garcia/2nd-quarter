# Notes for the report (not in the Rmd)

## Part 4.1: choice of classifiers

We chose kNN and DT because they use the pixels in very different ways (distances between whole images vs. single-pixel thresholds), so we expect them to react differently to noise. QDA was not an option: each class has about 600 training images and $p = 784$, so the class covariance matrices would be singular.

## Part 4.2: history of the data split (removed from the Rmd)

Initially, we partitioned the 60,000 MNIST observations into 70% training ($n_\text{train} = 42,000$), 15% validation ($n_\text{val} = 9,000$), and 15% test ($n_\text{test} = 9,000$) sets. At first, we tried to tune both classifiers across all three noise levels using denser hyperparameter grids; however, this was very computationally expensive. 

For large datasets, adopting a 10/10/80 split across the entire study with a single validation set and $3$ representative hyperparameter configurations per classifier solves this bottleneck: with 6,000 training observations ($\approx 600$ per digit class) we can capture nonlinear digit geometry, 6,000 validation images provide low-variance hyperparameter tuning without the overhead of $K$-fold cross-validation, and 48,000 test images yield highly precise out-of-sample error estimates.

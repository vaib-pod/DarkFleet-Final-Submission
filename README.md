# Reproducing `cand_TO1_testonly_pairs_onN1b.csv`

Run `TO1_reproduce.ipynb` (Python 3, standard library only, seconds). It rebuilds the CSV and asserts it is byte-identical (SHA-256 in `inputs/TARGET_SHA256.txt`) to the submitted file.

- `TO1_reproduce.ipynb`: method write-up (pair-feature correction), reference pair-search code, and the rebuild
- `inputs/`: base submission, sample submission, the 103-row change table, target hash
- `outputs/`: rebuilt CSV and the executed notebook
- `TO1_inputs_outputs.zip`: all of the above in one archive

The notebook replays the saved change table onto the base submission. The retraining that produced the table is documented in the notebook, not re-run.

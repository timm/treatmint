# treatmint

Tables, trees, naive Bayes, kNN, optimizers and ten skills, in plain
Python (3.10+, no dependencies).

    pip install treatmint

    from treatmint.tree import *

Each module's tests run from the command line:

    python -m treatmint.core_eg -all
    python -m treatmint.tree -leafbins

Tests and examples read data sets from
[moot](https://github.com/timm/moot), expected at `~/gits/moot`.

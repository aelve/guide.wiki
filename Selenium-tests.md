## Running tests

### With Stack

To run the full testsuite, do `stack test`. You'll need Selenium server running.

[TODO: describe how to get Selenium running]

### From GHCi

The tests are in the `tests/` folder; you can load `tests/WebSpec.hs` and then execute `tests`. If you want to run only a subset of tests, use `run` (e.g. `run categoryTests` runs category tests).

If you get errors about unloaded packages when trying to load tests into REPL in Emacs, do `M-x haskell-session-change-target guide:tests`.
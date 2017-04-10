...a means to automate parallel execution of backtests with a genetic optimizer. This is available here:

https://github.com/jameschch/LeanOptimization

If you wish to enable parallel logging, you will need to modify your lean build as per this commit (otherwise, you will need to disable logging):

https://github.com/jameschch/Lean/commit/0115dabd16b0d6e88794b20f7415d76702349c6

If you're familiar with running algorithms in Lean, the optimizer should be fairly familiar. I would suggest you run the example algorithm first and then change the configuration to suit your needs:

https://github.com/jameschch/LeanOptimization/blob/master/Optimization/optimization.json

The supported config settings are documented here:

https://github.com/jameschch/LeanOptimization/blob/master/Optimization/OptimizerConfiguration.cs

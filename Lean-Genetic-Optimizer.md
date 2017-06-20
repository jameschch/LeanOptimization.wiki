...a means to automate parallel execution of backtests with a genetic optimizer. This is available here:

https://github.com/jameschch/LeanOptimization

It is no longer necessary to modify your lean build. You need simply to configure the optimizer and target configuration settings in your algorithms.

If you're familiar with running algorithms in Lean, the optimizer should be fairly familiar. I would suggest you run the example algorithm first and then change the configuration to suit your needs:

https://github.com/jameschch/LeanOptimization/blob/master/Optimization/optimization.json

The supported config settings are documented here:

https://github.com/jameschch/LeanOptimization/blob/master/Optimization/OptimizerConfiguration.cs

Whereas the main Optimization tool will execute an optimization sequence of generations for a single time period, the Optimization.Batcher allows optimization against multiple sequential time periods.
The following table lists the old parameters/new parameters conversion:

OLD SECTION | OLD NAME | COMMENT | NEW SECTION | NEW NAME | COMMENT
-- | -- | -- | -- | -- | --
rao-parameters | sensitivity-fallback-overcost | DEPRECATED |   |   |  
rao-parameters | bjective-function |   | rao-objective-function | type |  
rao-parameters | forbid-cost-increase |   | rao-objective-function | forbid-cost-increase |  
search-tree-rao-parameters | preventive-rao-stop-criterion |   | rao-objective-function | preventive-stop-criterion |  
search-tree-rao-parameters | curative-rao-stop-criterion |   | rao-objective-function | curative-stop-criterion |  
search-tree-rao-parameters | curative-rao-min-obj-improvement |   | rao-objective-function | curative-min-obj-improvement |  
rao-parameters | max-number-of-iterations |   | rao-range-actions-optimization | max-mip-iterations |  
rao-parameters | pst-penalty-cost |   | rao-range-actions-optimization | pst-penalty-cost |  
rao-parameters | pst-sensitivity-threshold |   | rao-range-actions-optimization | pst-sensitivity-threshold |  
rao-parameters | pst-optimization-approximation |   | rao-range-actions-optimization | pst-model |  
rao-parameters | hvdc-penalty-cost |   | rao-range-actions-optimization | hvdc-penalty-cost |  
rao-parameters | hvdc-sensitivity-threshold |   | rao-range-actions-optimization | hvdc-sensitivity-threshold |  
rao-parameters | injection-ra-penalty-cost |   | rao-range-actions-optimization | injection-ra-penalty-cost |  
rao-parameters | injection-ra-sensitivity-threshold |   | rao-range-actions-optimization | injection-ra-sensitivity-threshold |  
rao-parameters | optimization-solver |   | rao-linear-optimization-solver | solver |  
rao-parameters | relative-mip-gap |   | rao-linear-optimization-solver | relative-mip-gap |  
rao-parameters | solver-specific-parameters |   | rao-linear-optimization-solver | solver-specific-parameters |  
search-tree-rao-parameters | maximum-search-depth |   | rao-topological-actions-optimization | max-search-tree-depth |  
search-tree-rao-parameters | network-action-combinations | NOW AVAILABLE | rao-topological-actions-optimization | predefined-combinations | e.g : ["{na1}+{na2}", "{na3}+{na4}+{na5}" ]
search-tree-rao-parameters | relative-network-action-minimum-impact-threshold |   | rao-topological-actions-optimization | relative-minimum-impact-threshold |  
search-tree-rao-parameters | absolute-network-action-minimum-impact-threshold |   | rao-topological-actions-optimization | absolute-minimum-impact-threshold |  
search-tree-rao-parameters | skip-network-actions-far-from-most-limiting-element |   | rao-topological-actions-optimization | skip-actions-far-from-most-limiting-element |  
search-tree-rao-parameters | max-number-of-boundaries-for-skipping-network-actions |   | rao-topological-actions-optimization | max-number-of-boundaries-for-skipping-actions |  
search-tree-rao-parameters | second-preventive-optimization-condition |   | rao-second-preventive-rao | execution-condition |  
search-tree-rao-parameters | global-opt-in-second-preventive |   | rao-second-preventive-rao | re-optimize-curative-range-actions |  
search-tree-rao-parameters | second-preventive-hint-from-first-preventive |   | rao-second-preventive-rao | hint-from-first-preventive-rao |  
search-tree-rao-parameters | max-curative-ra |   | rao-ra-usage-limits-per-contingency | max-curative-ra |  
search-tree-rao-parameters | max-curative-tso |   | rao-ra-usage-limits-per-contingency | max-curative-tso |  
search-tree-rao-parameters | max-curative-topo-per-tso | NOW AVAILABLE | rao-ra-usage-limits-per-contingency | max-curative-topo-per-tso | e.g :  ["{TSO_1}:1", "{TSO_2}:2"]
search-tree-rao-parameters | max-curative-pst-per-tso | NOW AVAILABLE | rao-ra-usage-limits-per-contingency | max-curative-pst-per-tso | e.g :  ["{TSO_1}:1", "{TSO_2}:2"]
search-tree-rao-parameters | max-curative-ra-per-tso | NOW AVAILABLE | rao-ra-usage-limits-per-contingency | max-curative-ra-per-tso | e.g :  ["{TSO_1}:1", "{TSO_2}:2"]
search-tree-rao-parameters | curative-rao-optimize-operators-not-sharing-cras | BREAKING CHANGE : boolean reversed | rao-not-optimized-cnecs | do-not-optimize-curative-cnecs-for-tsos-without-cras |  
search-tree-rao-parameters | unoptimized-cnecs-in-series-with-psts | NOW AVAILABLE | rao-not-optimized-cnecs | do-not-optimize-cnec-secured-by-its-pst | e.g : [ "{cnecId1}:{pstId1}", "{cnecId2}:{pstId2}" ]
rao-parameters | load-flow-provider |   | rao-rao-load-flow-and-sensitivity-computation | load-flow-provider |  
rao-parameters | sensitivity-provider |   | rao-load-flow-and-sensitivity-computation | sensitivity-provider |  
  |   |   | rao-load-flow-and-sensitivity-computation | sensitivity-failure-overcost | NEW PARAMETER : represents the virtual cost associated to a contingency sensitivity computation failure
  |   |   |   |   |  
load-flow-default-parameters | … |   | load-flow-default-parameters | … |  
rao-parameters | perimeters-in-parallel |   | rao-multi-threading | contingency-scenarios-in-parallel |  
search-tree-rao-parameters | preventive-leaves-in-parallel |   | rao-multi-threading | preventive-leaves-in-parallel |  
search-tree-rao-parameters | curative-leaves-in-parallel |   | rao-multi-threading | curative-leaves-in-parallel |  
rao-parameters | rao-with-loop-flow-limitation | DEPRECATED : to activate, fill in rao-loop-flow-parameters extension |   |   |  
rao-parameters | loop-flow-acceptable-augmentation |   | rao-loop-flow-parameters | acceptable-increase |  
rao-parameters | loop-flow-approximation |   | rao-loop-flow-parameters | approximation |  
rao-parameters | loop-flow-constraint-adjustment-coefficient |   | rao-loop-flow-parameters | constraint-adjustment-coefficient |  
rao-parameters | loop-flow-violation-cost |   | rao-loop-flow-parameters | violation-cost |  
rao-parameters | Loop-flow-countries |   | rao-loop-flow-parameters | countries |  
rao-parameters | rao-with-mnec-limitation | DEPRECATED : to activate, fill in rao-mnec-parameters extension |   |   |  
rao-parameters | mnec-acceptable-margin-diminution |   | rao-mnec-parameters | acceptable-margin-decrease |  
rao-parameters | mnec-violation-cost |   | rao-mnec-parameters | violation-cost |  
rao-parameters | mnec-constraint-adjustment-coefficient |   | rao-mnec-parameters | constraint-adjustment-coefficient |  
rao-parameters | relative-margin-ptdf-boundaries |   | rao-relative-margins-parameters | ptdf-boundaries | [ "{FR}-{BE}", "{FR}-{DE}" ]
rao-parameters | ptdf-sum-lower-bound |   | rao-relative-margins-parameters | ptdf-sum-lower-bound |  
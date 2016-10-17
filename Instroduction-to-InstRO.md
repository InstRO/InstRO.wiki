#InstRO: A component based framework for performance instrumentation
## Abstract
_Performance analysis_ is an essential aspect of optimizing the viability, efficiency and scalability of high performance computing (HPC) applications.
Performance analysis is defined as the exploration of the target application to identify scalability and efficiency limiting artifacts, called bottlenecks.
A frequently used source of information for such performance analyses are so called performance measurements, i.e. observations of the target's runtime behavior.
Three dominant inspection techniques are used to facilitate such performance measurements: sampling, pre-link instrumentation and binary instrumentation.
As with all measurements, these techniques cause measurement perturbation, called overhead. 
Depending on how much and in what detail the measurements occur, this overhead can easily surpass the runtime of the original application, even by orders of magnitude.
Therefore, users must strike a balance and often compromise between the inevitable overhead and the data coverage.
This requires the flexibility to adjust what is measured and how often it is measured, which state-of-the-art sampling and binary instrumentation based tools offer.
However, current pre-link instrumentation tools, such as, for example, popular GNU and Intel compilers, lack in this regard.
As each of these techniques is required, depending on the circumstances and the current analysis question, an improved pre-link instrumentation capability is needed. 

To this end, we designed **InstRO**, a component-based toolbox for performance instrumentation offering a much needed solution in regards to flexibility and control.
InstRO is designed in conceptually two layers, serving different needs: The primary _analyst layer_ and the supporting _tooling layer_.
The analyst layer offers a high level instrumentation specification mechanism based on selection and instrumentation components, called _passes_.
Each pass provides specific instrumentation actions, such as selection of specific constructs according to some property, or injection of measurement code.
By orchestrating these components to an instrumentation graph, the analyst can customize the instrumentation according to the analysis question and target application at hand.
In cases where the predefined components are insufficient, the analyst can fall back on the tooling layer, which offers analyses and interfaces necessary to customize existing or develop new passes. 
The available analyses, such as the call-graph or the control-flow-graph, are tailored to the instrumentation needs and offer abstraction of the complex compiler technology used.
Additional code transformation and instrumentation abstractions enable easy interfacing with different analysis tools.

The current InstRO prototype is either based on the ROSE source-to-source framework or on the CLANG compiler framework.

## Index

## Related work, publications and literature

##Licence
![](https://github.com/InstRO/InstRO/wiki/InstRO/test.png)
[[https://github.com/InstRO/InstRO/wiki/InstRO/Test.png|alt=octocat]]
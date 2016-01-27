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

We use our two InstRO prototypes, either based on the ROSE source-to-source framework or on the CLANG compiler framework, to showcase the flexibility and possibilities offered by our design with four instances of performance questions of relevance.

First, we present a novel call-context tracking technique, called call-path differentiation (CPD), that allows in many cases considerably cheaper call-context tracking than with existing methods.
We apply this technique in sampling, where we replace unwinding with CPD based instrumentation, providing a performance benefit in many instances when compared to existing sampling tools.
In half of all test-cases, we achieved lower overheads than a state-of-the-art sampling tool at sampling rates of 1000 Hz.

Second, we extend instrumentation to cover other constructs besides the established functions, adding control constructs, such as loops, to the instrumentation process.
We limit the measurement overhead by applying a simple heuristic cost-model enabling us to measure applications with a fixed amount for the overhead, which current methods can not.
This enables measurement of key driving loop-structures and functions of the SPEC MPI 104.MILC benchmark with less than 3% overhead.

In the third example, we apply the InstRO technology to overview-measurements, i.e. the initial measurement without prior information in order to capture performance information for as many constructs as possible, without generating too much overhead.
Existing full instrumentation fails here with overheads exceeding orders of magnitude for our three test-cases.
Using InstRO to customize a novel call-graph based selection scheme, we were able to achieve usable overview measurements with less than 10% overhead.

The fourth example showcases current work in progress, where we apply the transformation capability of InstRO to isolate call-context specific to performance measurement.
This approach can even be applied to the frequently used MPI library interposition measurement approach.

In summary, these individual examples show that the InstRO design and prototypes enable new instrumentation schemes.
Altogether, we believe that the instrumentation philosophy we present in this thesis will provide HPC analysts with another powerful tool that empowers them for extensive and productive performance exploration of sophisticated and substantial HPC codes.
# Glossary

New concepts are appended as research notes are published.


<!-- publication:2026-10-02 -->

## 2026-10-02

Source note: [2026-10-02](articles/2026-10-02-trading-applications-data-protocols-safe-boundaries.md).

### FIX

Financial Information eXchange, a messaging protocol used to communicate financial information and instructions. It provides conventions for encoding messages, but implementations can differ by protocol version and venue-specific requirements, so support for FIX alone does not guarantee drop-in compatibility.

### Tag

A numeric field identifier in a FIX message, paired with a value in `tag=value` form. Tags identify items such as message type or instrument. Applications should use a clear internal mapping and validate required fields against the relevant protocol and venue rules.

### SOH

Start of Header, the ASCII control byte `0x01` used to separate FIX fields. A printable character such as a vertical bar may represent SOH in documentation, but must not replace the actual byte in a transmitted message.

### BodyLength

The value in FIX tag 9, giving the byte length of the message body: the bytes after the delimiter ending tag 9 and before the start of tag 10. It must be calculated from the serialized byte sequence, including field delimiters.

### Checksum

The value in FIX tag 10, calculated from the message bytes preceding that tag according to the protocol’s checksum rule. It is a transmission-format check, not proof that the message is valid for a venue or that an order is safe or accepted.

### Session

An established exchange of messages between identified sender and target systems. A session includes connection and lifecycle behavior such as logon and logout; exact authentication, recovery, and required message fields depend on the counterparty’s specification.

### Venue adapter

A software boundary that translates internal application concepts into a particular broker’s or trading venue’s interface. It isolates differences in fields, supported order types, and connection conventions from strategy and domain logic.

### Syntactic validity

Conformance to a message’s structural rules, such as field encoding and required formatting. A syntactically valid request may still be semantically inappropriate, unauthorized, unsupported, or outside risk limits.

### Ragged row

A CSV data record whose number of fields differs from the number of header columns. In this utility, such rows are reported by file line number and excluded from per-column statistics because their values cannot be safely aligned to the header.

### Finite numeric value

A value successfully parsed as a number that is neither positive infinity, negative infinity, nor NaN. The CSV profiler includes finite numeric values in counts and summaries, while excluding nonfinite values from those calculations.


<!-- publication:2026-10-05 -->

## 2026-10-05

Source note: [2026-10-05](articles/2026-10-05-flexible-json-reliable-data-workflows.md).

### JSON

JavaScript Object Notation, a text format for representing values such as objects, arrays, strings, numbers, booleans, and null. Its flexibility makes it useful for exchanging data, but records in one file may have different keys or nested shapes, so successful parsing does not guarantee consistent meaning.

### Semi-structured data

Data that has some organization, such as named fields or nested objects, without requiring every record to follow one fixed table schema. JSON and HTML-derived records are common examples. Consumers usually need to inspect and normalize the structure before treating values as consistent analytical variables.

### Data validation

Checks that data and configuration meet declared expectations, such as required fields, types, permitted ranges, or a valid graph shape. Validation can detect specified problems, but it cannot establish that the expectations are scientifically appropriate or that untested data properties are correct.

### Dependency graph

A representation of tasks as nodes and prerequisite relationships as directed edges. An edge from task A to task B means B requires A to finish first. Making these relationships explicit helps teams review execution order and spot missing or contradictory prerequisites.

### Directed acyclic graph (DAG)

A directed graph with no directed path that loops back to its starting node. A DAG admits at least one topological ordering, making it useful for workflows where tasks have prerequisites but no iterative cycles.

### Topological order

A sequence of a graph’s nodes in which each node appears after all of its prerequisites. Such an order exists for a directed acyclic graph and may not be unique. The order satisfies declared constraints but does not by itself optimize runtime or validate the tasks.

### Cycle

A directed path that returns to its starting node. In a dependency graph, a cycle means that tasks in the loop cannot all be scheduled in a one-pass prerequisite order. It may indicate an erroneous dependency or an iterative process that needs a different workflow model.

### Kahn’s algorithm

A topological-sorting method that repeatedly removes nodes with no remaining prerequisites and releases their dependents. If nodes remain when no more nodes are ready, the graph contains a cycle or nodes blocked downstream from one.

### Deterministic ordering

A rule that produces the same sequence from the same graph and implementation choices. Choosing the lexicographically smallest currently ready node makes this utility’s output repeatable, but does not make task results deterministic if inputs or computations vary.

### Workflow orchestration

The coordination of tasks and their dependencies, often including when tasks run and how failures are handled. A topological ordering provides a possible sequence for an acyclic workflow, while production orchestration may additionally require scheduling, retries, monitoring, and provenance.


<!-- publication:2026-10-08 -->

## 2026-10-08

Source note: [2026-10-08](articles/2026-10-08-machine-signals-manufacturing-decisions.md).

### Smart manufacturing

A manufacturing approach that connects production operations with data and complementary technologies to improve visibility, coordination, and decision-making. It can include IoT, analytics, automation, cloud services, and enterprise-system integration, rather than referring to one specific machine or platform.

### Digital thread

An integrated view that links information across manufacturing processes and stages of a product's life cycle, such as design, production, use, service, repair, and decommissioning. Useful links require consistent identity and context across systems; sensor installation alone does not guarantee a functioning thread.

### Overall Equipment Effectiveness (OEE)

A metric expressed as the product of availability, performance, and quality. Its value depends on clearly defined time boundaries, speed baselines, and quality denominators. It describes performance under those definitions but does not, by itself, explain causes or prove an intervention worked.

### Operational Technology (OT)

Technology used to monitor or control physical industrial processes. Examples include programmable logic controllers, SCADA, and CNC systems. OT environments can have different availability, network, and security requirements from business-focused IT systems.

### Information Technology (IT)

Technology commonly used to process, store, and exchange organizational information. In manufacturing integrations, IT may consume or contextualize data from OT, but the two environments should not be treated as interchangeable in their operational and security needs.

### Discrete manufacturing

Production of distinct, countable products or parts, such as furniture, machine components, or phones. Individual units or lots may be tracked through production and later life-cycle stages when identifiers and connected records are available.

### Process manufacturing

Production that transforms ingredients or raw materials using recipes and physical or chemical processes. Because inputs and outputs may not be individually countable like discrete items, useful records may focus on batches, recipes, quantities, and process conditions.

### Manufacturing Execution System (MES)

Software that monitors, tracks, controls, or synchronizes production execution, including tasks and schedules. MES capabilities can overlap with broader smart-manufacturing systems, so integration or replacement work should first clarify existing system responsibilities.

### SCADA

Supervisory Control and Data Acquisition systems monitor and control industrial processes, often providing operators with real-time or near-real-time visualization and control interfaces. SCADA may contribute to a wider smart-manufacturing environment but is not equivalent to every capability in that environment.

### Industry 5.0

A human-centric framing of industrial development that emphasizes collaboration between people and machines, sustainability, responsibility, and attention to societal needs. It broadens the goals beyond optimization and efficiency alone.


<!-- publication:2026-10-09 -->

## 2026-10-09

Source note: [2026-10-09](articles/2026-10-09-raw-records-useful-visual-story.md).

### Data visualization

A purposeful visual representation of data, such as a chart, map, or graph, intended to help people inspect or communicate information. A visualization can reveal patterns, trends, and outliers, but its usefulness depends on the underlying data and the choices made in constructing and interpreting the display.

### DUSSSS

A six-part visualization framework named in the chapter: Data, User, Strategy, Structure, Style, and Story. It prompts a designer or engineering team to consider evidence, audience, purpose, organization, appearance, and intended takeaway as connected decisions rather than treating chart styling as the whole task.

### Nominal data

Categorical data whose labels have no inherent ordering, such as service names or colors. Assigning numeric codes to nominal categories does not make them quantities. Charts and calculations should preserve the distinction between category identity and measured magnitude.

### Ordinal data

Categorical data with a meaningful order, such as low, medium, and high. The ordering is informative, but the gaps between levels are not necessarily equal. Treating ordinal codes as measurements with equal intervals requires additional justification.

### Data strategy

Planning for how data are captured, extracted, cleaned, integrated, and maintained for a visualization or analysis. It includes considering source quality and update behavior, so the displayed information is fit for the question and does not imply more freshness or completeness than the pipeline provides.

### Structure

The organization of the data and the presentation, including what appears, in what order, at what level of detail, and how often it refreshes. A clear structure helps users navigate information and understand the relationship between the displayed evidence and the question being asked.

### Outlier

An observation that differs noticeably from others in a dataset or context. An outlier may signal a real unusual event, a measurement problem, or a data-processing issue. Its appearance on a chart is a reason to investigate, not automatic proof that it should be removed.

### JSON Lines

A text format in which each nonblank line contains a separate JSON value, commonly one record per line. Because records can be read independently, JSON Lines is practical for streamed exports and pipeline handoffs. A particular consumer may impose further requirements, such as requiring every record to be an object.

### Field type consistency

The degree to which a named field appears with the same decoded data type across records. A field that alternates between a number and a string may complicate downstream processing. An observed type count is a diagnostic, not a declaration of which type is correct.

### Missing-field count

A count of valid object records that do not contain a particular field. It differs from a field whose value is explicitly null: the field is present in the latter case. Missingness can affect analysis and should be understood before summaries or visualizations are interpreted.


<!-- publication:2026-10-13 -->

## 2026-10-13

Source note: [2026-10-13](articles/2026-10-13-clusters-are-evidence-not-answers.md).

### Clustering

An unsupervised learning approach that assigns observations to groups according to a chosen representation and similarity rule. The resulting groups depend on decisions such as feature selection, scaling, distance, algorithm, and cluster count, so they are not automatically intrinsic or scientifically verified categories.

### Feature scaling

A transformation that changes the numerical scale of a feature, often by centering it and dividing by its standard deviation. Scaling can prevent large-unit measurements from dominating distance calculations, but it also changes the relative influence of features and should reflect the analysis goal.

### Euclidean distance

The straight-line distance between observations represented as numeric vectors. It combines squared differences across features, making it sensitive to feature units and scale. It is common in methods such as K-means, but its appropriateness depends on the measurement context.

### Linkage

A rule for defining the distance between two groups during hierarchical clustering. Single, complete, and average linkage use different summaries of pairwise distances, so the same observations can produce different trees under different linkage choices.

### K-means

A partitioning algorithm that assigns observations to a specified number of groups and seeks to minimize the sum of squared distances from points to their assigned group means. Its result can depend on initial assignments, the chosen value of K, feature scaling, and outliers.

### Local optimum

A solution that cannot be improved by the algorithm's local updates, even though a better solution may exist elsewhere in the search space. K-means can converge to different local optima from different initial assignments, which motivates running multiple starts.

### Principal components analysis (PCA)

A method that constructs orthogonal directions capturing successive amounts of variation in numeric data. Its directions depend on the variables' scales unless the variables are standardized. A plot using only a few components is a projection and may omit structure in remaining dimensions.

### Robustness check

An analysis that examines whether a pattern persists under reasonable changes, such as alternative scaling, linkage, initialization, or data subsets. Stability increases confidence that a finding is not tied to one narrow setup, but does not by itself prove that the pattern is meaningful.

### Independent validation

Assessment of a hypothesis or proposed pattern using data not used to develop it. Independent evidence helps distinguish a promising exploratory observation from a result that depends on the original sample or analysis choices.

### SHA-256

A cryptographic hash function that maps input bytes to a fixed-length digest. A file inventory can use the digest to compare content across copies or runs. A digest does not identify authorship, certify safety, or establish the correctness of a file's contents.


<!-- publication:2026-10-14 -->

## 2026-10-14

Source note: [2026-10-14](articles/2026-10-14-responsibilities-to-reliable-tools.md).

### CRC cards

A lightweight design aid in which each card represents a component and records its responsibilities and collaborators. The technique encourages designers to assign actions to suitable actors before implementation, while keeping component duties and dependencies small enough to reason about.

### Responsibility

A defined piece of work or obligation assigned to a component. Clear responsibilities help readers locate behavior, identify suitable tests, and notice when one component has accumulated unrelated duties.

### Collaborator

Another component that a component interacts with to carry out its responsibilities. Naming collaborators makes dependencies visible and can reveal unnecessary coupling or unclear ownership.

### Action/actor cycle

A design process that starts by identifying an action, then selects the component best suited to perform it. Repeating this process assigns required work to components and exposes responsibilities that lack a clear owner.

### UML

Unified Modeling Language, a standard visual notation used to express software designs, including object-oriented structures. UML diagrams can help communicate organization, but they do not by themselves specify every runtime behavior or validate an implementation.

### Pseudocode

A language-independent description of an algorithm's steps. It can make ordering, branching, and policies visible before implementation details such as syntax or library choices are introduced.

### Named constant

A meaningful identifier associated with a fixed value, used instead of repeatedly embedding an unexplained literal. Named constants can make code easier to understand and change, provided their names accurately describe the values.

### Severity label

A log token that communicates an event's category or urgency, such as `INFO`, `WARN`, or `ERROR`. A counter recognizes only labels defined by its rules, so the resulting totals depend on the application's logging format.

### Regular expression

A compact pattern language for describing text to search for. Its syntax and matching behavior depend on the implementation and options in use; an expression that matches a line does not necessarily identify a unique event or explain its cause.

### Descriptive summary

A compact account of observed data, such as a count of lines or labels. It describes what the chosen procedure found in the supplied input, but alone does not establish causation, statistical significance, or completeness.


<!-- publication:2026-10-15 -->

## 2026-10-15

Source note: [2026-10-15](articles/2026-10-15-from-spring-physics-to-reliable-simulation.md).

### Ordinary differential equation

An equation relating an unknown function of one independent variable to its derivatives. In the spring model, the stretch depends on time, and its first and second time derivatives describe velocity and acceleration.

### State variable

A quantity that represents the system at a given time and is advanced by a computational model. The spring stretch and its velocity together determine the next state in a time-stepping simulation.

### Damping

A force or effect that removes energy from motion. In the passage's model, damping is proportional to the stretch velocity and opposes the motion under the specified sign convention.

### Finite difference

A numerical approximation to a derivative formed from function values at discrete points. Finite-difference formulas let a program approximate continuous motion by advancing values on a time grid.

### Time step

The interval between successive simulation times, commonly written as $\Delta t$. Smaller steps provide more frequent computed values, but require more work and do not by themselves guarantee accuracy or stability.

### Explicit Euler method

A time-stepping method that advances a state using derivative information evaluated at the current time. It is simple to implement and useful for demonstrations, but can be inaccurate or unstable for unsuitable step sizes or systems.

### JSON object

A JSON value consisting of named fields and associated values, represented with braces. The audited utility counts only successfully parsed objects as valid records; other JSON values are reported as non-object lines.

### Type consistency

A property of a data field whose values follow an expected type convention across records. jsonl-audit reports observed type counts, but does not decide which types are acceptable or enforce a schema.

### Descriptive diagnostic

A summary of observed data properties, such as counts or categories, that does not establish cause, significance, or correctness against an external standard. Audit output should guide further validation rather than substitute for it.


<!-- publication:2026-10-16 -->

## 2026-10-16

Source note: [2026-10-16](articles/2026-10-16-trustworthy-market-data-public-apis.md).

### Public API

A service interface that an external application can call under defined access and usage rules. For market data, its documentation determines request parameters, authentication, response shape, limits, and permitted use. Public availability does not mean unlimited access or unrestricted redistribution.

### HTTP status

A response code that communicates the result of an HTTP request at the protocol level. A success status does not guarantee that a provider returned the requested market observation, because application-level errors or quota messages can appear in the response body.

### Serde

A Rust framework for serializing and deserializing data structures. With suitable derives and attributes, it can map JSON fields to Rust types, including keys that do not match Rust naming conventions. Successful deserialization checks shape and type compatibility, not market-data meaning.

### Asynchronous I/O

A programming approach that allows a task waiting on network input or output to yield execution so other work can proceed. Rust applications commonly use an async runtime such as Tokio with an HTTP client. It improves coordination of waiting work, but does not make a remote service faster or guarantee a response.

### Rate limit

A provider-imposed constraint on how frequently or how many requests a client may make. Limits may be per time window, account, endpoint, or plan, and may include burst or daily caps. The current provider policy and returned throttling signals should guide scheduling.

### Backoff

A retry strategy that waits before making another attempt after a recoverable failure, often increasing the delay across repeated failures. Backoff can reduce repeated pressure during outages or throttling. It must be bounded and cannot override a provider’s request limits.

### Deterministic manifest

A structured inventory whose ordering and representation remain stable for the same eligible files and contents. Stable output makes comparisons and review easier. Determinism does not imply that the scanned directory was an atomic snapshot if files changed during traversal.

### Artifact

A file or other output produced or retained by a software, data, or research workflow, such as a build package, normalized dataset, or report. Recording paths, sizes, and hashes can support artifact comparison, but does not replace provenance records or quality checks.


<!-- publication:2026-10-19 -->

## 2026-10-19

Source note: [2026-10-19](articles/2026-10-19-synchronous-machine-transient-phenomena.md).

### Subtransient reactance

A synchronous-machine reactance used to represent the earliest response after a sudden disturbance. In the simplified physical picture, induced currents in damper and excitation windings momentarily maintain their coupled fluxes, leaving stator current to affect them through leakage paths.

### Transient reactance

A reactance used for the interval after the subtransient effects have diminished but before the machine reaches steady state. The associated approximation retains the excitation-winding flux response while representing the damper-winding contribution differently.

### Damper winding

A rotor winding or conducting structure that supports induced currents when machine flux changes. Those currents oppose rapid changes in coupled flux and influence the initial, subtransient response.

### Steady-state emf adjustment

A fictitious internal emf defined so a selected reactance, such as a subtransient reactance, can reproduce a specified steady operating point. It is an algebraic consistency device, not evidence of a physical step change in excitation.

### Zero sequence

A symmetrical-component set in which the three phase quantities are equal in magnitude and phase. In the cited machine model, its voltage relation includes stator resistance and a leakage-related inductance.

### Negative sequence

A balanced set of three-phase quantities rotating opposite to the positive-sequence direction. Relative to a synchronously rotating rotor frame, its components vary at twice the supply frequency.

### Saliency

A difference between a synchronous machine's direct-axis and quadrature-axis magnetic behavior, commonly represented by unequal axis reactances. In negative-sequence analysis it can produce waveform distortion and small harmonic components.

### Reference frame

A coordinate system used to express electrical quantities, such as stationary phase coordinates or axes rotating with the rotor. A waveform's apparent frequency can change with the frame, so the frame must be stated when interpreting transient equations.

### Deterministic inventory

A repeatable, ordered record of selected files and their attributes, such as relative paths, byte counts, and content hashes. Determinism concerns stable output for the same scanned state and rules; it does not freeze a changing filesystem during the scan.


<!-- publication:2026-10-20 -->

## 2026-10-20

Source note: [2026-10-20](articles/2026-10-20-make-financial-charts-earn-their-ink.md).

### Clarity

A chart is clear when its intended comparison or trend can be understood without guessing at the meaning of its marks, labels, or scales. Clarity comes from choosing an appropriate visual form and supplying enough context for readers to interpret it.

### Accuracy

Accuracy in visualization includes plotting the correct observations and representing them with truthful scales, units, dates, and annotations. A correct dataset can still produce a misleading chart if the visual frame distorts or obscures its meaning.

### Simplicity

Simplicity means removing elements that do not help answer the chart’s question while retaining essential definitions and context. It is purposeful reduction, not omission of information readers need to interpret the data responsibly.

### Time series

A time series is a sequence of observations indexed by time, such as monthly revenue or daily prices. A line chart often helps reveal its direction and fluctuations, but gaps, irregular timing, and reporting changes need explicit attention.

### Baseline

A baseline is the reference value from which an axis or visual mark begins. Bar charts commonly use zero because bar length is interpreted proportionally; a truncated baseline can exaggerate differences. Line charts may use a narrower range, provided it is clear.

### Logarithmic scale

A logarithmic scale places equal multiplicative changes at equal visual distances. It can help compare relative growth across magnitudes, but changes the interpretation of spacing, cannot display zero, and should be identified clearly for readers.

### Annotation

An annotation is explanatory text or a marker placed alongside a chart’s data. It can identify a reporting change, notable value, or relevant event. Annotations should distinguish documented context from causal interpretations that the chart alone cannot establish.

### Color encoding

Color encoding uses color to represent categories, highlight observations, or distinguish series. It works best when applied consistently and with adequate contrast. Pairing color with labels or other visual cues helps readers who cannot distinguish particular colors.

### Directed cycle

A directed cycle is a path of dependency edges that eventually returns to its starting node. In a task graph, it creates circular prerequisites, so no valid topological order can include all affected nodes.


<!-- publication:2026-10-21 -->

## 2026-10-21

Source note: [2026-10-21](articles/2026-10-21-reading-images-by-their-frequencies.md).

### Spatial domain

A representation of an image by values at pixel locations. Each array position corresponds to a location in the image, and its value may represent grayscale intensity or a channel value. Spatial operations act directly on these pixels or their neighborhoods.

### Frequency domain

A representation that describes how strongly different spatial patterns contribute to an image. Frequencies indicate rates of variation and directions across the pixel grid. This representation can make periodic structures and filter design easier to inspect.

### Discrete Fourier transform

A finite-array transform that expresses sampled data as discrete frequency components. Its coefficients generally contain magnitude and phase information. A matching inverse transform reconstructs the input, subject to the library's normalization convention and numerical precision.

### Fast Fourier transform

An algorithmic family for computing a discrete Fourier transform more efficiently than a direct summation for many input sizes. FFT describes how the transform is computed, not a different mathematical representation or a filtering operation by itself.

### DC component

The zero-frequency coefficient of a transform. For an image, it is related to the sum or mean pixel intensity, depending on transform normalization. Changing the image's constant brightness offset changes this component.

### Magnitude spectrum

A display or analysis of the magnitudes of Fourier coefficients, often with logarithmic scaling to show both strong and weak components. It omits phase, so it cannot alone specify the original image or its reconstruction.

### Low-pass filter

A filter that retains or emphasizes low spatial frequencies while attenuating higher ones. Its effect commonly includes smoothing, but it can also remove fine details that are meaningful, such as narrow edges or small structures.

### High-pass filter

A filter that attenuates low spatial frequencies and retains higher ones. It can emphasize rapid intensity changes such as edges, but it may also emphasize high-frequency noise and produce artifacts.

### Convolution theorem

A Fourier relationship stating that convolution in the spatial domain corresponds to multiplication in the frequency domain, with the reverse relationship applying to multiplication. This connects spatial filters with transform-based filtering and can guide implementation choices.

### Deconvolution

An attempt to infer an image before blur by reversing a convolution model. Direct inversion can amplify noise where the blur response is small, so practical methods often need regularization, a noise model, or other assumptions.


<!-- publication:2026-10-23 -->

## 2026-10-23

Source note: [2026-10-23](articles/2026-10-23-tuples-data-boundary-csv-records.md).

### Tuple

An ordered Python collection whose slots cannot be reassigned after creation. Tuples commonly represent small, fixed-shape groups, such as coordinates or a record with a known set of fields. A tuple can still contain mutable objects, so immutability of the outer grouping does not imply every nested value is immutable.

### Unpacking

Assignment that distributes elements from an iterable to multiple target names by position. For example, `a, b = (3, 4)` assigns the first element to `a` and the second to `b`. Unless starred targets are used, the number of elements must match the number of targets.

### Iterable

An object that can provide its elements one at a time, such as a list, tuple, or string. Unpacking works with iterables, not only tuples. The iterable must yield an appropriate number of values for the assignment pattern, or Python raises an error.

### CSV

Comma-separated values is a text format for tabular records, often with a header row. Real CSV syntax includes quoting and escaping rules, so splitting each line on a comma is not a reliable general parser. Python's `csv` module is designed to handle those conventions.

### Schema

A description of a dataset's expected fields, their order or names, and often their types and constraints. A stable schema lets code interpret positions consistently. Shape checks catch some schema violations, but correct field counts alone do not prove that values have the intended meaning.

### Missing value

A value absent according to a chosen data policy. In this utility, an empty field or a field containing only whitespace is counted as missing. A nonnumeric string or a nonfinite numeric token is not counted as missing, even though it is excluded from the numeric summaries.

### Finite number

A numeric value that is neither positive infinity, negative infinity, nor NaN. The profiler includes values that parse as Python floats and pass a finiteness check. This prevents nonfinite values from contaminating reported counts, sums, minima, maxima, and means.

### Descriptive statistic

A numerical summary that describes observed data, such as a mean, minimum, or maximum. Such summaries do not by themselves establish statistical significance, causality, representativeness, or scientific validity. Interpretation requires context about sampling, measurement, and the question being studied.


<!-- publication:2026-10-26 -->

## 2026-10-26

Source note: [2026-10-26](articles/2026-10-26-python-basics-trustworthy-research-workflows.md).

### Virtual environment

An isolated Python installation context for a project’s packages. It helps prevent one project’s dependency choices from changing another project or the system interpreter, though it does not by itself record every dependency version or guarantee reproducibility.

### Simple return

The change in a value divided by its earlier value: $(P_t-P_{t-1})/P_{t-1}$. It expresses proportional change over an interval and differs from a log return. Its interpretation depends on consistent prices, timing, and adjustment conventions.

### DataFrame

A two-dimensional labeled tabular structure provided by pandas. Rows and columns can carry labels, which is useful for aligning observations and working with time series. Labels do not ensure that the underlying records are correct or complete.

### Vectorization

Applying an operation across an array or collection through library operations rather than writing an explicit Python loop for each element. NumPy and pandas support vectorized workflows, which can improve clarity or performance, but data types and missing-value behavior still matter.

### Encapsulation

An object-oriented design practice that groups related state and behavior behind a defined interface. It can make responsibilities easier to understand and maintain, but does not automatically make an implementation secure, correct, or impossible to misuse.

### Rolling window

A calculation applied repeatedly to a moving subset of ordered observations, such as the latest 20 values for each position. A window may count observations or represent elapsed time; those meanings differ when sampling intervals are irregular.

### Non-finite value

A numeric value that is not a finite real number, commonly NaN or positive or negative infinity in floating-point computing. Such values can propagate through calculations, so analysis code should define whether to reject, filter, or otherwise handle them.


<!-- publication:2026-10-27 -->

## 2026-10-27

Source note: [2026-10-27](articles/2026-10-27-classifier-scores-decisions-metrics.md).

### Log severity

A label such as DEBUG, INFO, WARN, ERROR, or FATAL that indicates an event's operational importance according to a logging convention. Severity labels are meaningful only when producers apply them consistently, and a summarizer can count labels but cannot verify that the chosen severity was correct.

### Matching line

A single input line for which the selected pattern finds at least one match. The utility counts each qualifying line once, even if the expression matches multiple separate substrings within that line.

### Confusion matrix

A table of counts comparing predicted binary labels with known actual labels. Its four outcomes are true positives, false positives, true negatives, and false negatives. The matrix supports threshold-specific metrics and should be interpreted with its positive class and row/column orientation stated.

### Precision

The fraction of positive predictions that are true positives: $TP/(TP+FP)$. It answers how often positive predictions are correct in the evaluated data. It is undefined when the classifier makes no positive predictions unless a reporting convention supplies a value.

### Recall

The fraction of actual positives identified: $TP/(TP+FN)$. Also called sensitivity or true positive rate, it focuses on missed positive cases. It is undefined when the evaluation set contains no actual positives.

### Decision threshold

A cutoff applied to a model score to turn a ranking or probability-like output into a binary label. Changing the threshold changes false-positive and false-negative counts, so the appropriate value depends on consequences and operational constraints.

### ROC AUC

The area under the receiver operating characteristic curve, which plots true positive rate against false positive rate across thresholds. It summarizes ranking discrimination, but does not by itself specify a usable threshold, guarantee calibrated probabilities, or state the number of resulting alerts.

### Decile

One of ten ranked groups formed by sorting observations by a score and dividing them into segments. Deciles help describe how outcomes concentrate across a ranking, but ties, small datasets, and bucket-construction rules can affect group boundaries.

### Kolmogorov-Smirnov statistic

A measure often used in binary scoring to report the maximum separation between cumulative score distributions for positive and negative classes. Its exact sign and calculation depend on convention; it describes separation and does not establish causation or future stability.


<!-- publication:2026-10-30 -->

## 2026-10-30

Source note: [2026-10-30](articles/2026-10-30-nand-boolean-rules-and-duplicate-reports.md).

### Boolean proposition

A statement modeled as having one of two truth values, true or false. Boolean algebra manipulates these values using operations such as conjunction, disjunction, and negation. Real systems may have unknown or missing states, so those must be modeled deliberately rather than silently treated as ordinary false values.

### NAND

The negation of conjunction: $p \uparrow q=(pq)'$. NAND is true unless both inputs are true. It is functionally complete, meaning any Boolean function can be constructed from NAND operations alone.

### Conjunction

The logical AND of propositions, written $pq$ or $p \land q$. It is true only when every input proposition is true. In a policy expression, a conjunction commonly represents conditions that must all hold.

### Negation

The operation that reverses a proposition’s truth value, commonly written with a prime such as $p'$. Negation applies to the expression within its scope, so parentheses matter when complementing a compound statement.

### Disjunction

The inclusive logical OR, written $p+q$ or $p \lor q$. It is true when at least one input is true, including the case where both inputs are true. This differs from exclusive OR.

### Exclusive OR

A connective, often written $p \mathbin{\pm} q$, that is true when exactly one of its two inputs is true. Its expression $pq' + p'q$ makes clear that the inputs must differ.

### Truth set

The set of points or cases for which a proposition is true, relative to a specified universe. For NAND, the truth set is the complement of the intersection of the truth sets for its inputs.

### Disjunctive normal form

A Boolean expression written as an OR of terms, where each term is typically a conjunction of literals. Replacing OR with XOR preserves the result only when the terms cannot be true together.

### Potential redundant bytes

The utility’s estimated storage represented by extra copies in a duplicate group. For files of size $s$ in a group of $n$ paths, it reports $s(n-1)$ bytes. This estimate does not establish that any copy is safe to remove.


<!-- publication:2026-11-02 -->

## 2026-11-02

Source note: [2026-11-02](articles/2026-11-02-spectrahedral-shadows-projections-and-data-quality.md).

### Spectrahedron

A subset of a finite-dimensional real vector space defined by a linear matrix inequality, typically the set of points where a symmetric affine-linear matrix is positive semidefinite. Spectrahedra are convex and closed.

### Spectrahedral shadow

The affine-linear image of a spectrahedron. It remains convex and semialgebraic, but it need not itself be a spectrahedron and may fail to be closed.

### Linear matrix inequality

A constraint requiring a symmetric matrix, whose entries depend affinely on decision variables, to be positive semidefinite. It imposes a joint matrix condition rather than independent scalar bounds.

### Lifted representation

A description that adds auxiliary variables and expresses a visible feasible set as the projection of a higher-dimensional set. The extra variables can enable a compact or structured formulation.

### Positive semidefinite

A real symmetric matrix is positive semidefinite when every quadratic form it defines is nonnegative, equivalently when all its eigenvalues are nonnegative.

### Projection

The map that retains selected coordinates and discards the others. In a lifted feasibility description, a visible point belongs to the projection if at least one choice of hidden coordinates makes the constraints feasible.

### Semialgebraic set

A set describable using finitely many polynomial equalities and inequalities combined with Boolean operations. Projections of semialgebraic sets remain semialgebraic by the projection theorem.

### Sum of squares

A polynomial expressible as a finite sum of squares of polynomials. A positive semidefinite Gram matrix can encode such a representation relative to a chosen polynomial basis.

### Lasserre-Parrilo relaxation

A family of semidefinite constructions based on truncated polynomial data and sums-of-squares conditions, used to approximate semialgebraic sets and, in suitable cases, convex hulls. Exactness depends on the problem and degree bounds.

### Ragged CSV row

A CSV record whose parsed field count differs from the header's field count. In `csv-profile`, such records are reported by CSV record number, which may differ from physical line number, and excluded from per-column statistics.


<!-- publication:2026-11-03 -->

## 2026-11-03

Source note: [2026-11-03](articles/2026-11-03-ordered-history-time-series-prediction.md).

### Ordinary least squares (OLS)

A method for estimating regression coefficients by minimizing the sum of squared differences between observed targets and model predictions. OLS describes a fitting criterion; it does not by itself ensure that a model is well specified or predicts future observations reliably.

### Regression

A modeling approach that relates input variables to a numeric outcome. Linear regression expresses the predicted outcome as a weighted sum of inputs, optionally plus an intercept, and is often used as a baseline because its structure is straightforward to inspect.

### Lag

A previous observation used as an input for a time-based prediction. With three lags, a training row uses three consecutive historical values to predict a later value. The chosen lag count controls input width, not a guarantee about how much history contains useful information.

### Design matrix

A matrix whose rows represent training cases and whose columns represent model inputs. In a lagged prediction problem, each row contains historical observations aligned with one later target.

### Target

The outcome a model is trained to predict. A target might be a future price level, return, or direction label. Defining the target precisely determines how inputs must be aligned and how predictions should be evaluated.

### Extrapolation

Using a fitted relationship to make predictions outside the range of input values represented in the training data. A model can calculate extrapolated values, but the calculation does not establish that the relationship continues beyond the observed range.

### Classification

A prediction task in which the outcome is a category rather than a continuous numeric value. A market example is labeling a future movement as up or down, with the exact label definition specified by the analyst.

### Logistic regression

A linear classification method that models class probabilities through a logistic function. Its output can support a class decision, but the target definition, evaluation design, and decision threshold remain important choices.

### Data leakage

The accidental use of information that would not have been available at the intended prediction time. In time-series work, reversed alignment or fitting preprocessing on future evaluation data can create leakage and make measured performance misleading.


<!-- publication:2026-11-04 -->

## 2026-11-04

Source note: [2026-11-04](articles/2026-11-04-green-test-run-not-guarantee.md).

### Line coverage

A measurement of which executable source lines ran during a particular test run. It can help locate unvisited code, but it does not show whether tests checked correct outcomes or whether the selected test inputs represent important cases.

### Branch coverage

A measurement of whether alternatives in control flow, such as both outcomes of a conditional, were exercised. Its exact reporting depends on the coverage tool and configuration. Exercising a branch still does not prove that the program's behavior is correct.

### Assertion

A test check that compares observed behavior with an expected result or condition. Assertions make tests informative: a test that merely calls a function may execute code without detecting an incorrect return value or missing error.

### Dependency declaration

A maintained record of packages an application or its tests require. Declaring dependencies lets clean environments install what the project needs instead of relying on packages that happen to be present on a developer's machine.

### tox

A tool for configuring and running commands in isolated Python test environments. A project can use it to standardize dependency installation and test commands, and to run checks across configured interpreter environments.

### Continuous integration

An automated process that runs configured checks, such as tests, on proposed or committed changes. It makes results repeatable across a team, but it cannot compensate for checks that were omitted or tests that do not verify requirements.

### Hidden path

A path containing a component whose name begins with a period, such as `.cache/data.bin`. The duplicate-report utility skips such paths, as well as symlinks, so its result intentionally excludes some files under the root.


<!-- publication:2026-11-05 -->

## 2026-11-05

Source note: [2026-11-05](articles/2026-11-05-from-messy-reality-to-rules-a-computer-can-run.md).

### Decomposition

The practice of dividing a larger problem into smaller responsibilities or subsystems. In software, decomposition helps separate input collection, decision logic, device control, and user interaction so each can be understood, implemented, and tested with fewer unrelated concerns.

### Abstraction

A representation that retains details relevant to a task while setting other details aside. A common sensor interface, for example, can expose readings without requiring every consumer to know the sensor’s physical design.

### Model

A deliberately simplified description of a system’s structure or behavior. A model is useful when it supports implementation, testing, or communication, but it should not be mistaken for a complete account of the real-world system.

### Predicate

A condition that evaluates to true or false for given inputs. Comparisons such as $T < 4.0$ are predicates; writing them precisely clarifies boundary behavior and makes rule logic easier to test.

### Rule

A defined relationship between observed conditions and a decision or action. Rules can represent threshold checks, state checks, or combinations of conditions, and should specify how ambiguous or boundary cases are handled.

### Subsystem

A distinguishable part of a larger system organized around a related responsibility. A subsystem may collect readings and react to them while depending on other parts for user interaction, communication, or shared data.

### Sensor

A physical or software source of measurements or observations. To interpret a sensor reading reliably, a system often needs context such as its identity, unit, location, and timestamp, as well as a policy for missing or invalid values.

### Hysteresis

A control technique that uses different thresholds for switching into and out of a state. The gap can reduce rapid toggling when measurements fluctuate near a single boundary; it does not by itself determine whether chosen thresholds are appropriate.


<!-- publication:2026-11-06 -->

## 2026-11-06

Source note: [2026-11-06](articles/2026-11-06-time-series-analysis-respect-the-clock.md).

### Sampling frequency

The schedule or rate at which observations are collected, such as hourly, daily, or once per trading session. Frequency determines how to interpret windows, gaps, and resampling, but irregular event data may not have a single fixed interval.

### Resampling

Changing a time series to a different temporal grouping or frequency, usually by aggregating observations or selecting values within intervals. The chosen rule, such as sum, mean, or last observation, changes the quantity being represented.

### Missing observation

An expected measurement that is absent or unavailable. It differs from a time when no measurement was scheduled, such as a market holiday. Filling missing values makes assumptions and can affect trends, returns, and estimates of variability.

### Trailing moving average

The arithmetic mean of a fixed number of current and preceding observations. It smooths short-term variation but generally lags changes. Its window counts observations, not calendar days, unless the sampling schedule makes those units equivalent.

### Centered moving average

A moving average aligned to the middle of its input window, using observations both before and after the timestamp it represents. It can help retrospective description, but using it in real-time prediction risks including future information.

### ARIMA

A family of time-series models combining autoregressive terms, differencing, and moving-average error terms. Its commonly denoted orders $(p,d,q)$ describe model structure, not a guarantee of forecast quality; fitting and validation require appropriate assumptions.


<!-- publication:2026-11-09 -->

## 2026-11-09

Source note: [2026-11-09](articles/2026-11-09-reading-regression-tests-without-fooling-yourself.md).

### Regression coefficient

A fitted parameter describing the modeled change in the response associated with a one-unit change in a predictor, conditional on the other included predictors. Its interpretation depends on the model, measurement units, and included variables.

### Standard error

An estimate of the sampling variability of a statistic, such as a regression coefficient. A larger coefficient standard error means less precision and, in a t-test, generally reduces the magnitude of the statistic for a fixed estimate.

### t-statistic

A test statistic formed by dividing the difference between an estimate and its null value by its estimated standard error. Its reference distribution and decision depend on the test design and degrees of freedom.

### Critical value

A cutoff from a test statistic's reference distribution, chosen for a specified test and significance level. For a two-sided t-test with 4 degrees of freedom at 0.05, the approximate cutoffs are -2.776 and 2.776.

### p-value

Assuming the null hypothesis and test model are correct, the probability of obtaining a statistic at least as extreme as the observed one. It is not the probability that the null is true, nor a measure of effect size.

### Degrees of freedom

A quantity reflecting the independent information available for estimating variability in a statistical procedure. In coefficient testing, the degrees of freedom help determine the reference distribution and critical value.

### Multicollinearity

A condition in multiple regression where predictors are strongly related and carry overlapping information. It can make individual coefficient estimates less precise, complicating attempts to distinguish their separate associations with the response.

### Coefficient of determination

The statistic $R^2$, which summarizes the proportion of observed response variation accounted for by a fitted regression in the data used for fitting. A high value alone neither proves a good model nor diagnoses multicollinearity.

### Residual

The difference between an observed response and the response predicted by a fitted model. Residual patterns can help assess whether model assumptions or the chosen functional form are plausible.

### Significance level

A threshold, commonly denoted by $\alpha$, used to define the rejection region for a hypothesis test. It is a decision convention set for the analysis, not a measure of practical importance.


<!-- publication:2026-11-10 -->

## 2026-11-10

Source note: [2026-11-10](articles/2026-11-10-logic-design-beyond-gate-count.md).

### Combinational circuit

A digital logic circuit whose outputs depend on the current input values, rather than on a stored history of earlier inputs. Its behavior can be described with Boolean functions or a truth table.

### Boolean function

A function over binary-valued inputs that produces a binary-valued output. Logic design expresses such functions with operators such as AND, OR, and NOT, then implements them using circuit components.

### Gate count

The number of logic gates used in a circuit representation. It is a useful measure of logic complexity, but it does not by itself determine package count, wiring burden, power, timing, or total implementation cost.

### IC package

The physical packaged component that contains one or more integrated circuits and exposes electrical pins for connection to a board. In the article’s context, a package may contain several gates, so its gate capacity affects how a design maps to hardware.

### SSI

Small-scale integration. The source section categorizes SSI packages as containing up to ten logic gates in one package. This integration-scale label does not alone specify the gates’ functions or suitability.

### MSI

Medium-scale integration. In the source section’s categorization, an MSI package contains eleven to one hundred logic gates. Practical use depends on the functions and connections provided by the particular device.

### LSI

Large-scale integration. The source section uses LSI for packages containing more than one hundred gates. The label describes integration scale, not whether a device meets a given system’s functional or electrical requirements.

### Interconnection

An electrical connection linking signals between gates, package pins, or other circuit elements. Package choice can affect how many connections must be made externally, which is one reason gate count alone is insufficient for practical comparisons.


<!-- publication:2026-11-11 -->

## 2026-11-11

Source note: [2026-11-11](articles/2026-11-11-central-place-theory-location-models.md).

### Central place

A settlement or service center that supplies goods or services to a nearby population and surrounding market area. In central place theory, different centers can offer different orders of goods, creating a hierarchy of places.

### Market area

The geographic region whose demand is served by a provider or group of providers. Its shape and membership depend on distance, the service offered, allocation rules, and the assumption that consumers choose among available centers.

### Range

The maximum distance a consumer is assumed willing to travel to obtain a particular good or service. A location model may use range as a cutoff for deciding which demand nodes a facility can serve.

### Threshold

The minimum amount of demand or sales required for a provider to be viable in a model. A threshold is an assumption or estimated input, not by itself evidence that a real firm will survive.

### Successively inclusive hierarchy

A service hierarchy in which a place offering a higher-order good must also offer all lower-order goods. Lower-order places may offer basic services without offering the specialized services found at higher levels.

### Location-allocation model

An optimization model that chooses facility locations and assigns demand to facilities. Constraints can represent service distance, provider capacity, minimum demand, budgets, or relationships between service levels.

### Boundary effect

A change in modeled behavior caused by the edge of a finite study region. Edge sites have different neighboring opportunities from interior sites, and omitted demand beyond the boundary can alter coverage or facility viability.

### Dispersion

The spatial separation of selected facilities. A dispersion objective favors spreading locations apart according to a specified distance measure, which is distinct from minimizing facility count or maximizing provider count.

### Pivot column

A column containing a leading nonzero entry, or pivot, in an echelon form of a matrix. Pivot columns identify a set of linearly independent original columns and are commonly indexed from zero in software outputs.

### Exact rational arithmetic

Arithmetic that represents values as ratios of integers rather than approximating them with binary floating-point numbers. It avoids rounding in operations such as rank and determinant calculation, although intermediate numerators and denominators can grow.


<!-- publication:2026-11-12 -->

## 2026-11-12

Source note: [2026-11-12](articles/2026-11-12-dangling-bonds-dependency-graphs.md).

### Dangling bond

An unsatisfied chemical bond at an atom where the expected bonding arrangement is incomplete. In the described tetrahedral carbon context, it can support an electronic state localized near the structural defect.

### Localized state

An electronic state whose wavefunction is concentrated in a limited region, often around a defect, rather than extending throughout an ideal crystal. Its energy may lie inside the gap between extended valence and conduction bands.

### Defect band

A range of energies associated with many structural defects whose electronic states interact or vary across local environments. Disorder and atomic relaxation can influence its width and position.

### Donor-type state

A defect state described by its tendency to supply an electron under relevant conditions. In the passage’s terminology, the neutral dangling-bond state with one electron is donor-type and neutral when occupied.

### Acceptor-type state

A defect state described by its ability to accept an electron. The passage associates the upper charge-state band with an added electron and describes it as neutral when empty.

### Hubbard correlation energy

The additional energy cost associated with placing a second electron on the same localized site, commonly denoted $U$. Its effective value averages the Coulomb interaction over relevant electronic configurations.

### Screening

The reduction or reshaping of an electric field by the response of other charges in a material. Mobile electrons can screen interactions, affecting how strongly electrons influence one another.

### Kinetic energy

The energy associated with particle motion. For electrons in a solid, delocalization can make more extended motion available, creating a competition between mobility and interaction costs.

### Mott metal-insulator transition

A change between conducting and insulating behavior associated with competition between electron mobility and interaction effects. A qualitative account alone does not determine a material-specific transition threshold.

### Topological ordering

A sequence of graph nodes in which every node appears after its declared prerequisites. Such an order exists for a directed acyclic graph, but not for a graph containing a dependency cycle.


<!-- publication:2026-11-16 -->

## 2026-11-16

Source note: [2026-11-16](articles/2026-11-16-model-evaluation-costs-and-matrix-audits.md).

### False positive rate

The share of actual negative cases incorrectly predicted positive, calculated as $FP/(FP+TN)$. It is plotted on the horizontal axis of a conventional ROC curve. It is not specificity, which is $TN/(TN+FP)$.

### F1 score

The harmonic mean of precision and recall, $2PR/(P+R)$. It combines these two measures into one score but does not include true negatives directly or encode an application’s error costs.

### Mean absolute error

The average magnitude of regression residuals, $\frac{1}{n}\sum_i|r_i|$. It remains in the target variable’s units and does not cancel positive and negative errors, though its average can still be affected by large errors.

### Rank

The number of linearly independent rows or columns of a matrix. Rank reveals algebraic dependencies, such as redundant columns in a design matrix, but does not measure predictive performance or numerical conditioning.

### Determinant

A scalar associated with a square matrix that is zero exactly when the matrix is singular. It is not defined by this utility for rectangular matrices, and a nonzero determinant alone does not guarantee a well-conditioned numerical problem.


<!-- publication:2026-11-18 -->

## 2026-11-18

Source note: [2026-11-18](articles/2026-11-18-trustworthy-sentiment-workflows.md).

### Sentiment analysis

A computational process for estimating an expressed attitude, opinion, or affect in data such as text, audio, or images. Its output depends on the defined target and labeling scheme; a sentiment label is not a direct measurement of market direction or a guarantee of predictive value.

### Transformer

A neural network architecture that uses attention mechanisms to represent relationships among elements in a sequence. Transformer-based language models can use surrounding context, but they can still misinterpret sarcasm, domain-specific language, or incomplete and biased inputs.

### Alternative data

Information outside conventional market feeds and financial statements, including examples such as satellite imagery, transaction records, geolocation, and social media. Its unconventional origin does not itself make it relevant, representative, lawful to use, or predictive.

### Data provenance

Information describing where data came from and how it was collected, transformed, and used. Provenance supports reproducibility, investigation, and review, while privacy and retention constraints may limit what should be retained.

### Coverage

The share of expected observations that were actually received or processed for a specified population and interval. Coverage helps expose gaps, but a high value does not establish that the observations are representative or correct.

### Event time

The time an underlying event occurred or was published, as distinct from when a system collected or processed its record. Keeping these timestamps distinct is essential for operational latency analysis and for preventing future-information leakage in backtests.

### Observability

The practice of using outputs such as logs, metrics, and traces to understand a system’s internal behavior. Observability can reveal failures and unusual patterns, but operational health indicators do not by themselves validate a model’s scientific or predictive claims.

### Explainability

Methods and records that help people understand factors or processes behind a model output or system decision. Explanations vary in scope and reliability; a plausible explanation is not automatically a complete account or proof that a model is fair.

### Material non-public information

Information that is not public and could be important to an investment decision. Its handling can raise serious legal and compliance concerns; organizations need appropriate controls and expert guidance rather than relying on a sentiment model to judge permissibility.


<!-- publication:2026-11-19 -->

## 2026-11-19

Source note: [2026-11-19](articles/2026-11-19-when-close-enough-breaks-a-data-model.md).

### Semantic model

A structured representation of concepts, entities, and the relationships among them. Its labels and relations have intended meanings, often with formal consequences for search, integration, or automated inference.

### Synonymy

A relation between terms treated as expressing the same or nearly interchangeable meaning in relevant contexts. Similarity, shared subject matter, and usefulness for query expansion do not alone establish synonymy.

### Hyponymy

A more-specific-to-more-general meaning relation, as between “pediatrician” and “doctor.” It should not be represented as synonymy because substituting the broader term may lose an important distinction.

### Identity

The claim that two model elements refer to the same thing, rather than merely similar or related things. Identity links can affect which statements a reasoning system treats as applying to both elements.

### Referential opacity

A risk in linking resources that refer to the same subject but carry statements that are not appropriate in both models. Strong identity can transfer or expose assertions that a receiving model does not intend to accept.

### owl:sameAs

An OWL property expressing identity between resources. Because statements about identical resources can be treated as statements about one another, it is stronger than a general cross-model similarity or mapping.

### owl:equivalentClass

An OWL relation asserting that two classes have equivalent extensions. It is distinct from asserting that the class resources themselves are identical, and should be chosen according to the intended modeling claim.

### skos:exactMatch

A SKOS mapping property for concepts considered an exact match across schemes. Unlike owl:sameAs, it does not require or imply merging all statements about the linked resources.

### Subclass

A relation from a more-specific class to a broader class. Every instance of the subclass is also an instance of the broader class, so using subclassing for an individual entity changes the meaning incorrectly.

### Instance

An individual member of a class. A particular city can be an instance of the class City; it is not ordinarily a subclass of City, which would represent a class rather than an individual.


<!-- publication:2026-11-20 -->

## 2026-11-20

Source note: [2026-11-20](articles/2026-11-20-reliable-automation-backtesting.md).

### Automated trading system (ATS)

Software and supporting infrastructure that processes market data, applies programmed decision rules, and may send orders. An ATS includes more than its strategy code: data handling, risk controls, execution, monitoring, and operational safeguards all affect its behavior.

### Backtesting

Evaluating specified strategy rules against historical data under stated assumptions about timing, fills, costs, and risk. A backtest is a conditional simulation, not a guarantee of future performance or a complete recreation of live markets.

### Look-ahead bias

An error that occurs when a historical simulation uses information that would not have been available at the simulated decision time. It can make a strategy appear more successful than a realistically timed process would be.

### Signal generation

The application of defined rules to input data to identify a possible action, such as entering or exiting a position. Signals depend on the data and timing rules supplied to them; they do not by themselves establish that an action is sound.

### Data integrity

The degree to which stored or transmitted data remains accurate, complete, and consistent with its intended source and format. Integrity checks can reveal corruption or gaps, but cannot alone prove that the original source was correct.

### Matrix rank

The number of linearly independent rows or, equivalently, columns in a matrix. Rank describes structural independence, not predictive quality, causal influence, or the practical usefulness of the variables represented by those rows or columns.

### Singular matrix

A square matrix that lacks an inverse. Equivalently, its rank is smaller than its number of columns and its determinant is zero. This structural property does not on its own explain why the represented system is deficient.


<!-- publication:2026-11-23 -->

## 2026-11-23

Source note: [2026-11-23](articles/2026-11-23-neighbors-noise-and-the-shape-of-a-decision.md).

### k-nearest neighbors (kNN)

A supervised learning method that predicts a new observation's label by finding the $k$ closest labeled training observations under a chosen distance rule. Its behavior depends on the features, preprocessing, distance measure, neighborhood size, and voting policy.

### Neighborhood size

The parameter $k$, which specifies how many training observations participate in a nearest-neighbor prediction. Small values can react strongly to individual examples; larger values usually smooth local variation but may obscure small or rare groups.

### Decision boundary

The division in feature space between regions assigned different predicted labels. In kNN, changing $k$, the data distribution, or the distance rule can alter the boundary; larger neighborhoods often produce smoother boundaries.

### Validation data

Observations kept apart from model fitting and used to compare choices such as neighborhood size or preprocessing. A sound split reflects the intended deployment setting and prevents related records or future information from leaking into evaluation.

### Multi-label classification

A prediction task in which one observation may receive several labels at once, rather than exactly one mutually exclusive class. A method must use an appropriate per-label decision rule instead of assuming a single majority-vote winner.

### Average nearest neighbor analysis

A spatial point-pattern approach that studies distances among points and may compare observed spacing with a reference expectation. It shares the idea of proximity with kNN, but addresses spatial arrangement rather than predicting labels from labeled examples.


<!-- publication:2026-11-24 -->

## 2026-11-24

Source note: [2026-11-24](articles/2026-11-24-small-p-value-not-whole-result.md).

### Null hypothesis

A statistical statement used as a reference model for a test. For a two-sample mean comparison, the null commonly states that the population means are equal. A test evaluates how compatible observed data are with this model and its assumptions; it does not establish that the null is true or false by itself.

### Welch's t-test

A two-sample t-test for comparing independent-group means that does not assume equal population variances. It estimates the standard error from each group's variance and sample size, then uses an approximate degrees-of-freedom calculation to assess the statistic.

### Confidence interval

An interval procedure that, under its model and assumptions, has a specified long-run coverage rate. A 95% confidence interval is not a probability statement that a particular fixed parameter has a 95% chance of lying in the calculated interval.

### Cohen's d

A standardized mean difference: a raw difference divided by a standard-deviation scale. Several variants exist, so reports should specify the denominator used. The result can aid comparisons across measurement scales but does not, by itself, indicate practical importance.

### Mann-Whitney U test

A rank-based test comparing the relative ordering of observations from two independent groups. Its interpretation is not generally identical to a test of equal means or medians. Distribution shape, ties, independence, and the research question affect what conclusions are justified.

### Effect size

A measure of the magnitude of a difference or relationship. It may be expressed in original units, such as minutes, or in standardized units, such as Cohen’s d. Effect size complements uncertainty estimates and must be interpreted in the application’s context.

### Practical significance

The importance of an effect for a real decision, such as whether a time saving justifies implementation cost. It depends on domain thresholds, consequences, and constraints. A statistically significant finding can be practically trivial, while an uncertain estimate may still include important effects.


<!-- publication:2026-11-25 -->

## 2026-11-25

Source note: [2026-11-25](articles/2026-11-25-when-volatility-forecast-is-not-tail-forecast.md).

### Value at Risk (VaR)

A quantile of a specified loss or return distribution over a stated horizon and confidence level. VaR is a threshold, not a complete description of tail severity beyond that threshold.

### GARCH

A generalized autoregressive conditional heteroskedasticity model, which represents conditional variance as evolving over time in response to past information, including past shocks. Its volatility dynamics can make multi-period return distributions more complicated than a fixed-variance normal model.

### Exceedance

An observation that crosses a forecast threshold in the tail being monitored. For a lower-tail return forecast, it is commonly recorded when the realized return falls below the forecast quantile.

### Unconditional coverage

The property that the long-run frequency of exceedances agrees with the nominal tail probability. It concerns the exception count or rate, not the order in which exceptions occur.

### Independence test

A test of whether exceedance indicators behave independently over time, rather than clustering or exhibiting serial dependence. It complements a frequency-based coverage test.

### Conditional coverage

A joint evaluation of whether exceedances occur at the expected rate and whether their sequence is independent. A failure can arise from either component or both.

### Likelihood-ratio statistic

A statistic comparing the maximized likelihood under a restricted null model with the likelihood under a less restricted alternative. The negative twice-log form converts likelihood ratios into a scale commonly assessed with an asymptotic chi-squared reference distribution.

### Conditional covariance matrix

A model-based estimate of asset return variances and covariances at a given time, conditional on information available to the model. It is not directly observable as a unique model-free quantity.


<!-- publication:2026-11-26 -->

## 2026-11-26

Source note: [2026-11-26](articles/2026-11-26-market-data-analysis-reproducible-workflows.md).

### Min-Max scaling

A linear transformation that maps values using the observed minimum and maximum, commonly to the interval [0,1]. It requires a nonzero range, and extreme values can compress the relative spread of the remaining observations.

### Z-score standardization

A transformation that subtracts a mean and divides by a standard deviation. The result is expressed in standard-deviation units relative to the data used to estimate those quantities; it is undefined when the standard deviation is zero.

### Simple moving average

The arithmetic mean of a fixed number of recent observations. Its window counts observations, which may not correspond to equal calendar durations when the series has gaps or irregular timestamps.

### Implied volatility

A volatility value inferred by finding the input to an option-pricing model that matches an observed option price. It depends on model and market inputs, and is not identical to subsequently realized volatility.


<!-- publication:2026-11-30 -->

## 2026-11-30

Source note: [2026-11-30](articles/2026-11-30-practical-statistics-time-series-arrays.md).

### Mean

The arithmetic average, found by adding observations and dividing by their count. It uses every value, so unusually large or small observations can move it substantially. The mean describes a dataset; it does not necessarily represent a typical future observation.

### Median

The middle value after observations are sorted, or the midpoint of the two central values when there is an even number of observations. It is less sensitive than the mean to extreme values, though it does not describe all aspects of a distribution.

### Variance

The average squared deviation from a mean under a population convention, or an adjusted estimate under a sample convention. Because deviations are squared, variance is expressed in squared units. State the divisor convention, such as NumPy's `ddof` setting, when reporting it.

### Standard deviation

The square root of variance, expressed in the same units as the observations. It summarizes spread around the mean. In financial examples it is often called volatility, but the value alone does not describe timing, tail behavior, or future risk.

### Skewness

A measure of distribution asymmetry. Its interpretation depends on the data and calculation convention; a negative value commonly indicates a longer or more influential left side. A sample estimate is not proof of the shape of the underlying process.

### Kurtosis

A measure related to distribution tail weight and concentration, with conventions that may report ordinary or excess kurtosis. Software options affect results. A positive value should not be treated on its own as a reliable forecast of extreme events.

### Covariance

A measure of how two variables vary together. Its sign indicates the direction of their observed joint movement, while its magnitude depends on both variables' units and scales. Paired observations must be aligned meaningfully before calculating it.

### Correlation

A standardized measure of linear association between paired variables, ranging from -1 to 1 when defined. It helps compare association across differently scaled quantities, but it does not establish causation or capture every nonlinear relationship.

### Rolling statistic

A statistic recalculated over successive subsets of a time-ordered series, such as a moving average over each complete five-observation window. Window size controls the balance between responsiveness and smoothing, and valid windows produce fewer outputs than input observations.


<!-- publication:2026-12-01 -->

## 2026-12-01

Source note: [2026-12-01](articles/2026-12-01-from-kpi-numbers-to-trustworthy-decisions.md).

### Key performance indicator (KPI)

A defined measure selected because it helps assess progress toward an important objective or informs a decision. A KPI needs a specified population, period, unit, and calculation; a number does not become useful merely because it appears on a dashboard.

### Metric

A quantitative or categorical measure used to describe an observed process, outcome, or state. A metric may be useful for exploration without being a KPI, which is more directly connected to an objective or decision.

### Operational measure

A measure of activity or process performance, such as support response time or production throughput. Operational measures can help teams investigate business outcomes, but movement in one measure does not by itself prove it caused movement in another.

### Financial measure

A measure describing financial performance or position, such as revenue, margin, or acquisition cost. Its interpretation depends on accounting definitions, time period, currency, and the population included in the calculation.

### Data quality

The degree to which data is suitable for its intended use. Relevant dimensions include completeness, consistency, valid structure, and correct meaning. A basic profile can reveal some issues, but domain rules and source knowledge are still needed.

### Descriptive statistics

Summaries that describe observed data, such as count, minimum, maximum, and mean. They do not, by themselves, establish statistical significance, representativeness, prediction quality, or causal effects.

### Metric definition

The documented rules that determine what a measure includes and how it is calculated. A robust definition states the population, unit, period, formula, exclusions, and relevant data sources so that results can be reproduced and compared fairly.


<!-- publication:2026-12-02 -->

## 2026-12-02

Source note: [2026-12-02](articles/2026-12-02-automation-respects-order-of-work.md).

### Dependency

A relationship in which one task must be completed before another can proceed. In a graph representation, the prerequisite is connected to the task that relies on it, though input formats may list prerequisites under each task.

### Directed graph

A set of nodes connected by edges that have a direction. For workflow modeling, nodes represent tasks and directed edges represent prerequisite relationships, allowing the graph to distinguish a task's inputs from its downstream work.

### Kahn's algorithm

A topological-sorting method that repeatedly selects nodes with no remaining prerequisites, emits them, and releases their dependents. If nodes remain when no more are ready, the graph contains a cycle or nodes blocked downstream of one.

### Ready queue

A collection of tasks whose prerequisites have all been satisfied according to the graph. A workflow can choose any ready task if it needs only a valid order, or apply a tie-breaking policy such as lexicographic order for repeatable results.

### Blocked node

A node that could not be emitted by the ordering algorithm. It may lie directly in a cycle or depend on a node that is in one, so a blocked-node list should not automatically be interpreted as an exact list of cycle members.


<!-- publication:2026-12-28 -->

## 2026-12-28

Source note: [2026-12-28](articles/2026-12-28-when-an-audit-queue-has-blind-spots.md).

### Audit starvation

A condition in which a limited review process gives too little attention to one or more kinds of violations. Aggregate detection can look acceptable while a specific category is rarely selected for human inspection.

### Audit budget

The number or share of decisions that humans can inspect in a given period. Comparing policies at the same budget helps separate allocation quality from simply reviewing more cases.

### Violation type

A labeled category describing how an action breaks an instruction or requirement. Type-specific reporting matters because aggregate recall can hide very different performance across categories.

### Monitor score

A numeric or ordered signal produced by an automated monitor for a decision. It can help prioritize review, but it is not automatically a calibrated probability or a verified judgment.

### Likelihood ratio

A ratio comparing how likely an observed score is under two alternative conditions, such as violation versus non-violation. Ranking by the true ratio has an aggregate optimality claim under the distribution and objective described in the paper abstract.

### Overall recall

The share of all labeled violations that a policy catches. When violation categories are pooled, common or easy categories can dominate this rate and conceal low recall for another type.

### Worst-type recall

The lowest recall across the violation types being evaluated. It highlights the least-served category, but should be interpreted with its sample count because rare types can yield noisy estimates.

### Calibration labels

Labeled examples used to relate monitor-score patterns to observed outcomes or to fit an allocation rule. Their coverage and representativeness matter; labels available during research may not be available in deployment.

### Prospective evaluation

An evaluation planned before new cases are collected or observed, then applied to those later cases. It can reduce opportunities to tailor an analysis to the particular outcomes, though it does not eliminate other sources of bias.

### Byte identity

Exact equality of file contents at the byte level. Identical hashes are used by this utility to report matching content, while visually similar or semantically equivalent files with different bytes are not treated as duplicates.


<!-- publication:2026-12-30 -->

## 2026-12-30

Source note: [2026-12-30](articles/2026-12-30-two-foci-mathematics-proof-understanding.md).

### Formalization

The expression of mathematical definitions, statements, and proofs in a precise formal language, often one a proof assistant can check. Formalization can make proof structure explicit and machine-verifiable, but it does not automatically supply an accessible explanation of motivation or relevance.

### Proof assistant

Software that checks formal mathematical arguments against specified logical rules and foundations. It can help establish that a proof is valid within its formal system; people still need to interpret the result, its assumptions, and why it matters.

### Production

In the paper's two-foci picture, the work of expanding mathematical knowledge, including its formalized corpus. Production concerns the creation and checking of results, but it is not the only valuable mathematical activity.

### Understanding

Work that helps people appropriate, reinterpret, and communicate mathematical knowledge. It may involve explanation, examples, teaching, or connections to other fields, and it is distinct from simply checking that a formal derivation is valid.

### Pivot

A nonzero entry selected during elimination to clear entries below it in its column. A pivot identifies a leading position in the resulting echelon process. The utility reports the column indices containing pivots, using zero-based indexing.

### Dataset provenance

Information about where data came from, how it was obtained or transformed, and what terms govern its use. Recording provenance and licence matters for reproducibility and responsible reuse, even when a tool only performs a calculation on the supplied values.


<!-- publication:2026-12-31 -->

## 2026-12-31

Source note: [2026-12-31](articles/2026-12-31-reading-3d-objects-from-scene-weights.md).

### Neural radiance field (NeRF)

A learned representation of a 3D scene that can generate views from different camera positions. A NeRF is a model of the scene, not merely a collection of captured images. In this paper, fitted NeRF parameters provide the input from which a separate reader predicts an object box.

### Tri-MipRF

The triplane-based neural scene representation studied in the paper. It stores axis-aligned feature planes, including mipmaps, with spatial structure that the authors use as input for image-based encoders. The reported results should not be assumed to transfer unchanged to other NeRF architectures.

### Weight-space learning

Learning a task-specific prediction from the parameters of another fitted model. Here, the reader consumes a scene representation's feature planes and predicts a 3D object box. The approach depends on the representation's structure and on training examples that connect model weights to target labels.

### Feature plane

A structured array of learned features associated with positions in a scene representation. The paper's reader encodes each of Tri-MipRF's three planes separately before combining their embeddings. This is more structured than treating all parameters as an arbitrary flat vector.

### 3D bounding box

A box in three-dimensional space used to describe an object's location and extent. Comparing predicted and reference boxes requires consistent coordinate conventions, units, and scene frames. A box prediction is not a full object shape or a complete scene reconstruction.

### Intersection over union (IoU)

An overlap measure computed as the intersection volume of a predicted and reference 3D box divided by the volume of their union. Values closer to one indicate greater overlap. Mean IoU and the fraction of predictions exceeding a chosen IoU threshold summarize performance in different ways.

### Render-and-detect

The comparison approach described in the abstract: render views from the fitted field, then run MediaPipe, the image-based 3D detector released with Objectron. Its accuracy and runtime depend on the view budget; the abstract reports results from 2 to 32 rendered views.

### Query-and-detect

The paper's alternative that samples field density on a dense grid and trains PointNet to localize an object from the resulting points. It is distinct from both reading the feature planes directly and detecting objects in rendered images.

# Two Foci, One Mathematics: Building Tools for Proof and Understanding

A proof assistant can check a formal argument against its rules. A mathematician may still need hours, a seminar, or a carefully chosen example to understand why the result matters. That gap is not just a software usability problem. It points to two different jobs that mathematical work has always had: producing dependable results and making those results intelligible to people.

In their 2026 paper, Raffaele Marco Carbone and Marco D'Ambra use the image of an ellipse to describe these jobs. Its two foci are **production**, which expands formalized mathematical knowledge, and **understanding**, which helps people appropriate, interpret, and communicate that knowledge. The authors argue that these are not rival kinds of mathematics. They are distinct, legitimate kinds of work that belong to one mathematical landscape.

That framing is useful well beyond proof assistants. Scientific software often produces outputs that are correct but hard to interpret. A good engineering workflow therefore needs both a trustworthy computation and a route from its output to human judgment. Here is how to think about that balance, and how a small exact-matrix utility can make one piece of it concrete.

## The problem is not just whether a proof checks

The paper starts from a recognizable situation: AI-assisted mathematical results may arrive alongside versions formalized for proof assistants. A proof assistant can establish that a formal proof follows the system's rules. But that does not automatically give a reader a useful explanation of the idea, its context, or its significance.

The authors connect this change to a transition from scarce proofs to abundant ones, an observation they attribute to Terence Tao. Their concern is not that formal proofs lack value. It is that mathematical communities need to ask what mathematics is for when producing checkable proofs becomes less scarce, while understanding those proofs remains demanding.

This distinction matters in software engineering, too. A test suite can confirm that a program behaves as specified on selected cases, but it does not explain whether the specification captures the right problem. A numerical result can be reproducible without being meaningful for a particular scientific question. Verification, explanation, and interpretation are related, but they are not interchangeable.

The paper is a conceptual and historical argument, not a report on a benchmark or a new proof-assistant implementation. Its abstract does not specify experiments, a dataset, or measured performance. That boundary is important: the authors offer a way to think about mathematical practice, not quantitative evidence that one workflow outperforms another.

## The ellipse: production and understanding

The paper's central image is a single curve with two foci. One focus is production: enlarging the corpus of formalized mathematical knowledge. The other is understanding: making mathematical results available for interpretation by mathematicians, researchers in other fields, society, and future generations.

The image avoids a false choice. It does not say that formalization is mechanical and understanding is the only human activity that counts. Nor does it say that two separate disciplines have emerged. Instead, the authors argue that mathematical objects lie along the trajectory between the foci, and that each focus calls for its own kind of work and its own conditions for success.

Their historical sketch proposes that, for centuries, these activities largely coincided in practice: mathematics resembled a circle centered on human work. Mathematical formalism, developed at the beginning of the modern era to free the human mind from calculation, helped make it possible for production and understanding to draw apart. The authors say the foci remained nearly overlapped until AI made their separation more visible.

That is the paper's account, not a universal timeline established by data in the abstract. As a practical interpretation, the image suggests a design question for technical tools: what does the machine produce, and what helps a person understand or use that product? A formal proof, a matrix rank, or a simulation output may serve production well. Documentation, examples, provenance, and review practices can help connect that output to understanding.

## From mathematical idea to a small engineering workflow

Consider a researcher who needs to check whether a small matrix is singular before using it in a calculation. Exact arithmetic can answer a sharply defined algebraic question. It cannot decide whether the matrix represents the right physical quantities, whether the measurements were collected correctly, or whether a later model is scientifically justified.

The `matrix-audit` utility illustrates that narrow but useful role. It accepts a JSON matrix and reports its exact rank, zero-based pivot-column indices, and, for square matrices, determinant and singularity status. It uses rational arithmetic rather than floating-point approximation. This is a concrete production capability: a repeatable calculation with clearly stated outputs. A researcher still has to supply sound data and interpret the result in context.

### Worked example: exact rank and determinant

Run the supplied command:

```bash
bash matrix-audit.sh --matrix '[[1,2],[3,4]]'
```

The first column has pivot $1$. Eliminate the entry below it by replacing row two with row two minus three times row one:

$$
\begin{bmatrix}1&2\\3&4\end{bmatrix}
\longrightarrow
\begin{bmatrix}1&2\\0&-2\end{bmatrix}.
$$

There are two pivots, in columns zero and one, so the rank is $2$. No row swap occurred, and the pivot product is $1\cdot(-2)=-2$, giving determinant $-2$. The matrix is square and has full rank, so it is not singular. The output therefore reports two rows, two columns, rank 2, `pivot_columns_zero_based` as `[0, 1]`, determinant `"-2"`, `singular` as `false`, and arithmetic as `"exact rational"`.

The arithmetic checks directly: $1\cdot4-2\cdot3=4-6=-2$. The example is intentionally small. It demonstrates what this utility computes, not a claim that exact arithmetic resolves every numerical issue in scientific computing.

## Dataset and product capability

**product_capability:** A small, auditable matrix-checking step could help researchers and engineers confirm exact rank, pivot columns, and square-matrix determinant before passing a matrix to a larger workflow. The utility does not infer scientific meaning, repair data, or build a formal proof. Its value is a transparent calculation that can be rerun from a recorded JSON input.

**dataset_requirements:** The tool needs one rectangular matrix encoded as JSON: an array of 1 to 100 row arrays, each with 1 to 100 entries. Each entry's string representation must be at most 80 characters. Entries must be numeric values or rational values expressed as strings, for example `"3/7"`. A public candidate for realistic test matrices is the SuiteSparse Matrix Collection, but availability and licensing vary by contributing dataset. Inspect each collection's terms and obtain files from its published source; conversion to this utility's JSON format is separate work. The paper itself specifies no dataset.

**application_fit:** A computational scientist or engineer can use the command as a preflight check for a small matrix, or as a reproducible teaching and debugging aid. The workflow is to select a matrix from a licensed source or a local calculation, encode it as JSON, run the audit, and review the result alongside domain knowledge. A dataset-backed extension could test conversion and edge cases against selected public matrices, with provenance and licence recorded per source.

**mvp_scope:** Keep the first useful slice deliberately small: accept a single JSON matrix, compute the stated exact outputs, and save or inspect the printed JSON result. Test square and rectangular inputs, singular cases, row swaps, and rational strings. Do not add a web interface, automated scientific interpretation, bulk ingestion, or claims of compatibility with every matrix-file format.

**feasibility_risks:** The implementation limits dimensions to 100 rows and 100 columns, and rational arithmetic can become expensive as values grow in size. The tool expects a rectangular array and has no missing-value imputation or scientific-data cleaning. Public matrix collections have source-specific access and licence conditions, and conversion can introduce errors. Rank and determinant alone do not validate a model or establish a causal or statistical conclusion; evaluation should check outputs against independently verified examples.

## How to use the two-foci idea responsibly

A practical engineering workflow can make both foci visible without pretending that a command-line tool solves the paper's philosophical question. For production, keep inputs, versions, and outputs reproducible. For understanding, explain what the outputs mean, show a worked example, and state what the tool cannot decide. In research software, that often means pairing machine-checkable artifacts with human-readable documentation and a clear account of assumptions.

For `matrix-audit`, assumptions include that the input represents the intended matrix and that exact rational arithmetic answers the user's question. The program performs elimination and returns exact results for the values it parses. It does not know whether a matrix came from a valid experiment, whether units are consistent, or whether rounding during upstream data collection already changed the values.

A few pitfalls are easy to avoid. Pivot columns are zero-based, which differs from the one-based numbering common in some mathematics texts. A rectangular matrix has no determinant in this utility's output, so its determinant field is `null` and its singularity field is also `null`. A square matrix is marked singular when its rank is below its number of columns. These outputs are algebraic descriptions, not quality scores for a dataset.

More broadly, a formal or exact result can be trustworthy within its assumptions while remaining difficult to interpret. The paper's ellipse is a reminder to make room for both tasks. The person who formalizes a result, the person who explains it, and the person who applies it may be doing different work, even when they are contributing to the same mathematical object.

## Exercises with short answers

1. **What does a proof assistant's successful check establish, and what does it not establish by itself?**
   **Short answer:** It establishes that the formal proof meets the assistant's rules. It does not by itself explain the proof's motivation, significance, or relevance to a particular application.

2. **For `[[1,2],[2,4]]`, what rank and determinant should exact elimination produce?**
   **Short answer:** Rank $1$ and determinant $0$. The second row is twice the first, so there is only one pivot and the square matrix is singular.

3. **Why should a workflow record the source and licence of a public matrix?**
   **Short answer:** Provenance helps others trace the data, while licence terms govern whether and how it may be reused. The utility's calculation does not remove those obligations.

## Reference

“Widening Mathematics: On the Two Foci of Mathematics in the Age of AI.” arXiv:2612.47111, 2026. https://arxiv.org/abs/2612.47111

---

Published 2026-12-30.

**Source:** [arXiv:2612.47111](https://arxiv.org/abs/2612.47111): *Widening Mathematics: On the Two Foci of Mathematics in the Age of AI* by Raffaele Marco Carbone, Marco D'Ambra (2026-12-29T18:23:06Z). Primary category: math.HO. License metadata was not supplied.

This is an original explanatory note and product translation. Only public metadata and the abstract were used as research input; the paper is not redistributed.

# Day 3 – Digital Logic with TL-Verilog and Makerchip

![TL-Verilog](https://img.shields.io/badge/Language-TL--Verilog-blue?style=for-the-badge)
![Makerchip](https://img.shields.io/badge/Platform-Makerchip-orange?style=for-the-badge)
![Digital Logic](https://img.shields.io/badge/Domain-Digital_Logic-green?style=for-the-badge)
![RISC-V](https://img.shields.io/badge/Architecture-RISC--V-red?style=for-the-badge)

[Main Repository](../README.md) | [Source Codes](./labs/) | [Simulation Results](./images/) | [Makerchip](https://makerchip.com/)

---

## Overview

Day 3 focuses on the fundamentals of digital logic design using Transaction-Level Verilog (TL-Verilog) and the Makerchip platform.

The experiments progress from basic combinational and sequential circuits to pipelined architectures, validity conditions and hierarchical design.

The primary objective is to understand how digital hardware can be designed, simulated and verified before implementing a RISC-V processor.

---

## Table of Contents

- [Introduction to TL-Verilog](#introduction)
- [Combinational Logic](#combinational)
- [Sequential Logic](#sequential)
- [Pipelined Logic](#pipeline)
- [Validity](#validity)
- [Design Hierarchy](#hierarchy)
- [Lab Summary](#labs)
- [Learning Outcomes](#outcomes)

---

<a id="introduction"></a>

## 1. Introduction to TL-Verilog

Transaction-Level Verilog (TL-Verilog or TLV) is a hardware description language that simplifies digital circuit design through timing abstraction, pipelining, validity and hierarchical organization.

It allows designers to describe the functionality of a circuit while managing pipeline stages and signal alignment.

### Makerchip Platform

Makerchip is a browser-based development environment used to design and simulate digital circuits.

It provides an integrated environment for writing TL-Verilog code, visualizing circuit diagrams and analyzing simulation waveforms.

| Feature | Description |
| --- | --- |
| Editor | Writing and modifying TL-Verilog code |
| Diagram | Visual representation of hardware logic |
| Waveform | Analysis of signal transitions |
| Visualization | Graphical representation of design behavior |
| Simulation | Functional verification of digital circuits |

**Platform:** [Makerchip IDE](https://makerchip.com/)

### Digital Design Flow

```mermaid
flowchart TD
    A[Design Specification] --> B[TL-Verilog Code]
    B --> C[Compilation]
    C --> D[Simulation]
    D --> E[Waveform Analysis]
    E --> F{Correct Output?}
    F -->|Yes| G[Verified Design]
    F -->|No| B
```

---

<a id="combinational"></a>

## 2. Combinational Logic

Combinational logic circuits produce outputs based on their present input values. They do not require memory elements to store previous states.

### 2.1 Introduction to Logic Gates

Logic gates are the fundamental building blocks of digital circuits.

| Logic Gate | Boolean Expression | TL-Verilog Expression |
| --- | --- | --- |
| AND | A · B | `$a & $b` |
| OR | A + B | `$a \| $b` |
| NOT | A' | `~$a` |
| XOR | A ⊕ B | `$a ^ $b` |
| NAND | (A · B)' | `~($a & $b)` |
| NOR | (A + B)' | `~($a \| $b)` |
| XNOR | (A ⊕ B)' | `~($a ^ $b)` |

### Truth Table

| A | B | AND | OR | XOR | NAND | NOR | XNOR |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

### 2.2 Basic Multiplexer Implementation

A multiplexer selects one of several input signals and forwards the selected input to the output based on the select signal.

For a 2:1 multiplexer, the Boolean expression is

$$
Y = \overline{S}A + SB
$$

| Select | Output |
| :-: | :-: |
| 0 | A |
| 1 | B |

### TL-Verilog Implementation

```verilog
$out = $sel ? $b : $a;
```

### 2.3 Combinational Logic Lab

The objective of this lab is to implement basic logic gates and multiplexers and verify their functionality using Makerchip waveforms.

**Verification**

- Apply different combinations of input signals.
- Observe the corresponding output signals.
- Compare the simulation results with the truth table.

### Simulation Results

**Logic Gates**

<!-- ![Logic Gates](./images/01-logic-gates.png) -->

**2:1 Multiplexer**

<!-- ![Multiplexer](./images/02-mux.png) -->

---

<a id="sequential"></a>

## 3. Sequential Logic

Sequential circuits depend on both present inputs and previously stored values.

Registers and flip-flops are used to store information across clock cycles.

### Combinational vs Sequential Logic

| Parameter | Combinational Logic | Sequential Logic |
| --- | --- | --- |
| Output dependency | Present inputs | Present inputs and previous state |
| Memory | Absent | Present |
| Clock | Not required | Required in synchronous designs |
| Feedback | Generally absent | Commonly used |
| Examples | Adder, MUX, Decoder | Counter, Register, FSM |

### 3.1 Counter Lab

A counter is a sequential circuit that increments or decrements its stored value on successive clock cycles.

### TL-Verilog Implementation

```verilog
$reset = *reset;

$count[3:0] = $reset ? 4'd0 : >>1$count + 4'd1;
```

The `>>1` operator accesses the signal value from the previous cycle.

### Expected Output

| Clock Cycle | Reset | Counter |
| :-: | :-: | :-: |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 2 | 0 | 2 |
| 3 | 0 | 3 |
| 4 | 0 | 4 |
| 5 | 0 | 5 |

A 4-bit counter increments from 0 to 15 before wrapping back to 0.

### Simulation Result

<!-- ![Counter Simulation](./images/03-counter.png) -->

### 3.2 Sequential Calculator Lab

A sequential calculator uses the result of a previous operation as an input for the next operation.

It introduces the concept of feedback in digital circuits.

| Operation | Function |
| --- | --- |
| Addition | A + B |
| Subtraction | A - B |
| Multiplication | A × B |
| Division | A / B for a nonzero divisor |

### Example

| Cycle | Previous Result | Operation | New Result |
| :-: | :-: | :-: | :-: |
| 1 | 0 | +5 | 5 |
| 2 | 5 | +3 | 8 |
| 3 | 8 | -2 | 6 |
| 4 | 6 | ×2 | 12 |

### Simulation Result

<!-- ![Sequential Calculator](./images/04-sequential-calculator.png) -->

---

<a id="pipeline"></a>

## 4. Pipelined Logic

Pipelining is a digital design technique in which a complex operation is divided into multiple stages.

Each stage performs a portion of the computation, allowing multiple independent transactions to be processed simultaneously.

### 4.1 Pipelined Logic and Retiming

Retiming involves changing the placement of registers within a circuit to balance combinational delays while preserving the intended behavior.

TL-Verilog simplifies pipeline implementation using stage notation.

| Syntax | Description |
| --- | --- |
| `\|calc` | Pipeline scope |
| `@0` | Pipeline stage 0 |
| `@1` | Pipeline stage 1 |
| `@2` | Pipeline stage 2 |
| `>>1` | Previous cycle value |
| `>>2` | Value from two cycles earlier |

### Pipeline Architecture

```mermaid
flowchart LR
    A[Input] --> B[Stage 1]
    B --> C[Register]
    C --> D[Stage 2]
    D --> E[Output]
```

### Pipeline Execution Example

| Transaction | Cycle 1 | Cycle 2 | Cycle 3 | Cycle 4 |
| --- | --- | --- | --- | --- |
| A | Stage 1 | Stage 2 | Output | - |
| B | - | Stage 1 | Stage 2 | Output |

### 4.2 Advantages of Pipelining

- Increases computational throughput.
- Reduces the combinational delay per stage.
- Supports higher clock frequencies.
- Allows overlapping execution of independent operations.
- Improves hardware utilization in suitable designs.

### Simulation Result

<!-- ![Pipeline Simulation](./images/05-pipeline.png) -->

### 4.3 Error Conditions Within a Computation Pipeline

Errors generated during computation must remain aligned with their corresponding transactions throughout the pipeline.

Examples of possible error conditions include

- Division by zero
- Arithmetic overflow
- Invalid operation selection
- Incorrect signal alignment

Error detection helps prevent incorrect results from being treated as valid outputs.

### Simulation Result

<!-- ![Pipeline Error](./images/06-pipeline-error.png) -->

### 4.4 Two-Cycle Calculator Lab

The objective of this lab is to implement a calculator that produces a result after two clock cycles.

The computation is divided into pipeline stages to demonstrate the relationship between latency, throughput and feedback.

| Parameter | Description |
| --- | --- |
| Pipeline Latency | Two clock cycles |
| Input | Operands and operation selection |
| Output | Calculated result |
| Verification | Cycle-by-cycle waveform analysis |

### Simulation Result

<!-- ![Two Cycle Calculator](./images/07-two-cycle-calculator.png) -->

---

<a id="validity"></a>

## 5. Validity

Validity identifies whether a transaction contains meaningful data that should be processed.

It helps control computations and prevents invalid transactions from updating the design state.

### 5.1 Advantages of Validity

- Prevents invalid data from affecting stored results.
- Enables conditional computation.
- Simplifies pipeline control.
- Supports clock-gating opportunities.
- Improves design readability.

### 5.2 Valid-When Condition Lab

The valid-when condition is used to specify when a particular computation is meaningful.

### TL-Verilog Implementation

```verilog
?$valid
   $sum[31:0] = $a[31:0] + $b[31:0];
```

| Valid Signal | Operation |
| :-: | --- |
| 0 | Result is not considered valid |
| 1 | Result is considered valid |

### Simulation Result

<!-- ![Valid When](./images/08-valid-when.png) -->

### 5.3 Total Distance Computation Lab

This experiment demonstrates the accumulation of valid distance values across multiple transactions.

The total distance is updated only when a valid input is received.

$$
D_{total} = \sum_{i=1}^{N} V_iD_i
$$

Where

- D represents the distance value.
- V represents the validity of the transaction.
- N represents the number of transactions.

### Example

| Cycle | Distance | Valid | Total Distance |
| :-: | :-: | :-: | :-: |
| 1 | 10 | 1 | 10 |
| 2 | 20 | 1 | 30 |
| 3 | 15 | 0 | 30 |
| 4 | 25 | 1 | 55 |

The invalid transaction during cycle 3 does not contribute to the accumulated distance.

### Simulation Result

<!-- ![Total Distance](./images/09-total-distance.png) -->

### 5.4 Two-Cycle Calculator with Validity

Validity is incorporated into the two-cycle calculator to ensure that only meaningful transactions update the calculator result.

The valid signal must remain aligned with its corresponding operands and output.

### Verification Objectives

- Verify valid and invalid transactions.
- Check the two-cycle computational latency.
- Observe the alignment of data and validity signals.
- Verify that invalid operations do not modify the stored result.

### Simulation Result

<!-- ![Valid Calculator](./images/10-valid-calculator.png) -->

### 5.5 Calculator with Single-Value Memory

This experiment extends the calculator by introducing a memory element capable of storing a single value for future operations.

| Operation | Description |
| --- | --- |
| Store | Saves the current result |
| Recall | Retrieves the stored value |
| Arithmetic | Performs the selected computation |
| Reset | Initializes the calculator state |

The experiment demonstrates the use of registers, feedback and conditional state updates.

### Simulation Result

<!-- ![Calculator Memory](./images/11-single-value-memory.png) -->

---

<a id="hierarchy"></a>

## 6. Introduction to Design Hierarchy

Design hierarchy is the process of organizing a complex digital circuit into smaller functional blocks.

In TL-Verilog, hierarchy allows related signals and operations to be grouped into named scopes.

### Example Architecture

```mermaid
flowchart TD
    A[Calculator] --> B[Arithmetic Unit]
    A --> C[Control Unit]
    A --> D[Memory Unit]
    B --> E[Addition and Subtraction]
    B --> F[Multiplication and Division]
    C --> G[Operation Selection]
    D --> H[Stored Result]
```

### TL-Verilog Hierarchy Example

```verilog
/counter
   $reset = *reset;
   $count[3:0] = $reset ? 4'd0 : >>1$count + 4'd1;

/adder
   $sum[8:0] = $a[7:0] + $b[7:0];
```

### Advantages

- Improves design organization.
- Simplifies debugging and verification.
- Encourages modular design.
- Reduces naming conflicts.
- Supports the development of complex processor architectures.

### Simulation Result

<!-- ![Design Hierarchy](./images/12-hierarchy.png) -->

---

<a id="labs"></a>

## 7. Lab Summary

| Lab No. | Experiment | Concept |
| :---: | --- | --- |
| 01 | Logic Gates | Boolean operations |
| 02 | Multiplexer | Data selection |
| 03 | Counter | Sequential logic |
| 04 | Sequential Calculator | Feedback |
| 05 | Pipeline Implementation | Retiming |
| 06 | Pipeline Error Detection | Error handling |
| 07 | Two-Cycle Calculator | Pipeline latency |
| 08 | Valid-When Condition | Conditional computation |
| 09 | Total Distance | Valid accumulation |
| 10 | Calculator with Validity | Transaction control |
| 11 | Single-Value Memory | Data storage |
| 12 | Hierarchical Design | Modular organization |

### Lab Resources

- [TL-Verilog Source Codes](./labs/)
- [Simulation Screenshots and Waveforms](./images/)

---

<a id="outcomes"></a>

## 8. Learning Outcomes

The key learning objectives of Day 3 include

- Designing combinational and sequential circuits using TL-Verilog.
- Understanding register behavior and feedback mechanisms.
- Implementing pipelined digital architectures.
- Understanding latency, throughput and retiming.
- Handling error conditions within computation pipelines.
- Implementing validity-based conditional operations.
- Designing calculators with memory elements.
- Organizing digital circuits using hierarchical design.
- Analyzing simulation waveforms using Makerchip.

---

## 9. Conclusion

Day 3 establishes the foundation for digital hardware design using TL-Verilog and Makerchip.

The progression from basic logic gates to pipelined calculators demonstrates how complex digital systems can be constructed from simple functional blocks.

These concepts provide a foundation for implementing instruction fetch, decode, execution and other stages of a RISC-V processor.

---

## References

- [Makerchip IDE](https://makerchip.com/)
- [TL-Verilog](https://www.tl-x.org/)
- [Makerchip Examples](https://github.com/stevehoover/makerchip_examples)
- [RISC-V International](https://riscv.org/)

---

**Author:** Madhurima Jindamwar  
**Department:** Electronics and Communication Engineering  
**Institution:** Anurag University

---

[Back to Main Repository](../README.md) | [Lab Programs](./labs/) | [Simulation Results](./images/)

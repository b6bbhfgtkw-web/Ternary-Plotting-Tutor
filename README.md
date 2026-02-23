# ABC Ternary Plot Tutor (Grid + Construction Lines)

A browser‑based **ternary plotting tutoring tool** designed to help students verify and understand **manual ternary diagram plotting** using explicit construction lines and normalization calculations.

This app is intentionally **generic (A–B–C)** rather than geological, making it suitable for teaching ternary geometry across disciplines (geology, chemistry, materials science, environmental science).

---

## Purpose

Students often struggle with *how* ternary plots are constructed, even when they understand the math.

This tool is designed to:
- Make **construction lines visible**
- Reinforce the rule that each component is plotted **parallel to the opposite side**
- Show **normalization explicitly**, step by step
- Allow students to **check hand‑plotted points** without simply giving an answer

It is a **tutoring and self‑checking tool**, not an automatic grader.

---

## Features

### Ternary Diagram
- Equilateral ternary diagram labeled **A**, **B**, and **C**
- **Background grid**:
  - Light grid lines every **2 units**
  - Heavy grid lines every **10 units**
- Scales cleanly to different screen sizes

### Construction Lines (Key Teaching Feature)
- Color‑coded construction lines drawn through the plotted point:
  - **A line (red)** — constant A, parallel to BC
  - **B line (green)** — constant B, parallel to AC
  - **C line (blue)** — constant C, parallel to AB
- The plotted point is shown at the **intersection** of these three lines

This matches the exact procedure students are taught to use when plotting by hand.

### Inputs
- User inputs values for **A**, **B**, and **C**
- Values may be raw amounts or percentages
- Values are normalized internally for plotting

### Normalization Explanation
After plotting, the app shows **explicit normalization math**, split into three easy‑to‑read boxes:

``

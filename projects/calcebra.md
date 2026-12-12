# Calcebra — AI math learning platform

**Founder · Full-stack and applied AI engineering**  
**Recognition:** Baylor New Venture Competition 2027 — Top 50  
**Live product:** [calcebra.com](https://calcebra.com)

## Problem

A student can arrive at an incorrect answer for many different reasons. Simply giving the correct answer does not tell the student where their reasoning broke down. Calcebra focuses on the student's written steps and provides guidance at the point of difficulty.

## Engineering

- Built an interactive whiteboard for handwritten mathematical work, with checking, hints, and guided explanations.
- Integrated handwriting recognition and language-model feedback with symbolic mathematics.
- Developed web and iOS interfaces, multilingual support, and responsive layouts.
- Built automated tests and evaluation workflows to support correctness and reliability.

## Conceptual architecture

The diagram illustrates the public-facing learning workflow, not the proprietary implementation.

```mermaid
flowchart LR
    A[Student writes a solution] --> B[Interpret mathematical steps]
    B --> C[Evaluate reasoning]
    C --> D[Explain or offer a hint]
    D --> E[Student revises solution]
    E --> A
```

**Technologies:** Python, JavaScript, FastAPI, SymPy, PostgreSQL, Capacitor, OCR and LLM integration.

## Explore

[Try the live product](https://calcebra.com) to see the whiteboard and learning experience.

This case study is a public overview. Proprietary source code, student data, internal evaluations, financial information and usage analytics are intentionally excluded.

[Back to portfolio](../README.md)

# COVID-19 SIR Model in Vensim PLE

**A simple, typical example for learning how to build and run a system dynamics model in Vensim**

## Purpose

This is a simplified teaching example. It is not a forecasting tool. Its purpose is to show, with the smallest useful model, how to work with Vensim PLE: stocks, flows, variables, arrows with polarity, feedback loops, simulation runs and a policy experiment.

The model follows a COVID-19 outbreak in a town of 10,000 people using the classic SIR structure:

- **Susceptible:** people who can still catch the disease
- **Infected:** people who have it and can pass it on
- **Recovered:** people who have had it and are immune

It has three stocks, two flows, four constants and three feedback loops: one reinforcing loop (contagion) and two balancing loops (depletion of susceptible people, and recovery).

## How to follow the files

Read the files in this order:

| Step | File | What to do with it |
|---|---|---|
| 1 | `Problem.docx` | Read the story behind the model and the definition of each variable. This also lists the questions to answer (Parts a, b and c). |
| 2 | `Vensim Guide.docx` | Open Vensim PLE and build the model yourself by following the steps one by one. This is the main learning step. |
| 3 | `SIR-COVID-Solution.docx` | Compare your sketch, graphs and answers with the solution, and read the interpretation of the results. |

Try to build the model and answer the questions before you open the solution.

## What you will practice

1. Setting up a new model and its time settings
2. Drawing stocks with the Box Variable tool and flows with the Rate tool
3. Adding variables and connecting them with arrows and polarity signs
4. Writing the equations and units
5. Labeling the feedback loops
6. Checking the model, simulating it and reading the graphs
7. Running a policy experiment (social distancing) and comparing two runs

## Requirements

- Vensim PLE, the free version: https://vensim.com/free-downloads/
- Vensim documentation, for reference: https://vensim.com/documentation/index.html

No prior experience with Vensim is needed.

## A note on scope

The model leaves out many features of real COVID-19, such as the incubation period, waning immunity, vaccination and changes in behavior. These simplifications are deliberate: they keep the example small enough to build in one sitting. The last question in the Problem asks you to think about how relaxing them would change the results.

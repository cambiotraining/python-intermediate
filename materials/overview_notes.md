---
title: Template Page
---

::: {.callout-tip}
#### Learning Objectives

- Bulleted list of learning objectives
:::

## Course structure

python course -  cover the following:

Day 1
1. Object oriented Programming paradigm

Day 2
2. More complex software management - building wheels/pip -e and more complex - writing reusable and installable code
3. Memory management - a deeper look into pointers and garbage collection processes
(Note than memory allocation is done by the interpreter - users should not interfere with this process unless they know what they're doing https://docs.python.org/3/c-api/memory.html)


4. Parallelisation - both CPU and GPU - thread pool executor, asyncio, Taichi - and then pytorch and anything else that is relevant  - talk about GIL and what it means for python
5. A more complex look at non python libraries and how they are used - using NumPy as an example - how do they interface etc. 
6. Decorators and context managers in more detail 

Possibly cover somewhere:

Modern Type System & Static Analysis: typing, mypy, pydantic

Whether to cover here or not:

Numpy and or pandas - if so probably remove the parallelisation stuff and put it in a higher intermediate/advanced python course - possibly with pytorch and taichi there. But I do think it is important to talk about GIL in an intermediate course... - now no GIL version support - good to flag.

2. course should flow - optimal order
3. field or sector agnostic course with examples that fit concretely and a range of challenging exercises

+Note that unlike the beginner course - where lecture/slides aspects were removed in favour of just the course materials being simpler - in this course, it definitely makes sense to have lectures - which can not be about python implementations, but rather the core concepts.

Ie OOP vs functional programming etc.

Outcome of Disussion with Hugo - a more concrete outline: 

- OOP: 1 day
- Numpy: 0.5 days (example of OOP - plus some interesting memory stuff)
- Memory management etc.(Pointers, Garbage collection - how to make and collapse variables in more details): 0.5 days
- Parallelisation (GIL and GIL Free, Taichi (No pytorch), Threadpoolexecutor etc.) - 0.5-0.75 days
- Package management (0.25-0.5)

For HigherPython/ML course 1 the following is the plan:

- Day 1 Pytorch (OOP matrix etc. etc.)
- day 2 and 3 ML 



# Section 1: 


## Section

Headings for material sections start at level 2. 

More guidelines for content available here: https://cambiotraining.github.io/quarto-course-template/materials/02-content_guidelines.html


## Summary

::: {.callout-tip}
#### Key Points

- Last section of the page is a bulleted summary of the key points
:::

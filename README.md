[README.md](https://github.com/user-attachments/files/35580805/README.md)
# Secure Software Development – e-Portfolio

**Sultan Alkaabi** · Postgraduate study · University of Essex Online

Welcome to my e-portfolio for the Secure Software Development module. I work in IT administration, looking after servers, user accounts and access to shared data, so I came to this module knowing a fair amount about keeping systems secure once they are running. What I wanted to learn was the other half: how to build software that is secure from the start. This repository records that journey, unit by unit.

## What the module was about

Over six units, the module followed the life of a piece of software. It started with planning and UML design, moved through programming languages, testing and cryptography, and finished with a debate on which languages are the safest to build with. Running through all of it was one idea: security is not a feature you add at the end, but a habit applied at every stage, from the first requirement to the final test.

## The project at the heart of it

The main thread of the module was the **Secure Copyright Enclave**, an application that lets songwriters and performers store lyrics, music scores and recordings so they can later prove a work is theirs and has not been changed.

- In **Unit 3**, I designed it in UML, with five diagrams covering who can do what, how the classes fit together, how data is stored and how an upload flows through the system.
- In **Unit 6**, I built it as a Python command-line application. Every file is encrypted with its own key, given a SHA-256 checksum and a signed timestamp, and kept as a history of versions that can never be overwritten. Every action is written to a tamper-evident audit log.

The finished application passes 65 automated tests, scores 10/10 in Pylint and has no Bandit security findings. The full code is in [`secure_copyright_enclave/`](secure_copyright_enclave/).

## Units

Each unit page explains what I studied, shows the work I produced and ends with a short reflection.

| Unit | Topic | What you'll find |
| --- | --- | --- |
| [Unit 1](units/unit-01.md) | Introduction to Secure Software Development | My first UML flowchart, tracing how a SQL injection flaw reaches live code |
| [Unit 2](units/unit-02.md) | UML Modelling to Support Secure System Planning | Security activities for each stage of Scrum; a blog post on managing insider risk |
| [Unit 3](units/unit-03.md) | Introduction to Programming Languages | What makes a language secure; a buffer overflow in C compared with Python |
| [Unit 4](units/unit-04.md) | Introduction to Testing | Linting and code complexity; my own encryption program and the GDPR |
| [Unit 5](units/unit-05.md) | Future Trends in Secure Software Development | A Flask API I debugged and reviewed for security; what came after microservices |
| [Unit 6](units/unit-06.md) | The Security of Programming Languages Debate | Python, Rust, Swift and F# compared for security |

## Assessments

| Assessment | What it is |
| --- | --- |
| [Assessment 1: Design proposal](assessments/assessment-1-design-proposal.md) | The UML design of the Secure Copyright Enclave, with my tutor's feedback |
| [Assessment 2: Implementation](assessments/assessment-2-implementation.md) | The working application, its README and the testing evidence |
| [Final reflective piece](assessments/reflective-piece.md) | My end-of-module reflection, skills matrix and development plan |

## What I'm taking away

The biggest lesson for me was that most security failures are not one careless mistake but a chain of small misses: a requirement nobody wrote, a review that only checked whether the code worked, a test that only used friendly data. The module taught me to look for the weak link at every stage, and to prove that a control works instead of assuming it does. I have already started applying that thinking to my own work, especially to how access is granted, reviewed and logged.

## How I reflected

Each reflection follows Rolfe, Freshwater and Jasper's (2001) model: **What?** happened, **So what?** did it mean, and **Now what?** will I do differently.

## Reference

Rolfe, G., Freshwater, D. and Jasper, M. (2001) *Critical reflection for nursing and the helping professions: a user's guide*. Basingstoke: Palgrave Macmillan.

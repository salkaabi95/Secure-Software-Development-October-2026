# Unit 3: Introduction to Programming Languages

[← Back to e-portfolio home](../README.md)

## What this unit covered

Unit 3 stepped back to look at where programming languages came from and why they work the way they do. We traced the history from the machine code of the Manchester Small Scale Experimental Machine, through EDSAC and LEO, to the languages of the 1950s such as Fortran, COBOL and Lisp. We then looked at core object-oriented ideas, including abstraction, inheritance and polymorphism, using Python as the example language. The unit also covered common programming security problems and how design patterns help developers build software that is easier to secure. It was also the unit in which I submitted my first assessment: the UML design proposal for the Secure Copyright Enclave.

## Learning outcomes

By the end of the unit I was expected to be able to:

- describe key milestones in the development of programming languages
- outline the main paradigms that define different types of language
- explain the concepts that determine how programming languages operate
- discuss common programming challenges and recommended best practice
- explain what design patterns are and when to use them

## What I did

- Read chapters 1, 3 and 4 of Buelta (2022) and Cifuentes and Bierman (2019).
- Answered the team discussion questions on secure programming languages.
- Compared a buffer overflow in C with the same mistake in Python, and ran Pylint.
- Submitted Assessment 1: the UML design proposal ([see its own page](../assessments/assessment-1-design-proposal.md)).

## Artefact 1: Team discussion – what is a secure programming language?

**1. What factors determine whether a programming language is secure or not?**

Cifuentes and Bierman (2019) argue that a secure language should prevent whole classes of vulnerability by design, instead of relying on programmers never making mistakes. The main factors are memory safety, so that code cannot read or write outside the memory it owns; type safety, so that data cannot be treated as the wrong kind of value; and support for handling untrusted data safely, which matters for injection attacks. Beyond the language itself, the safety of its standard library, its error handling and the quality of its tooling (compilers, linters and package management) all affect how secure real programs turn out to be.

**2. Could Python be classed as a secure language?**

Partly. Python is memory-safe and checks types at run time, so the buffer overflows that are common in C cannot happen in ordinary Python code. However, it is not secure by default. Functions such as `eval()` and `pickle` can run attacker-controlled code, SQL built with string formatting is still open to injection, and third-party packages bring supply-chain risk. Dynamic typing also means some errors only appear when the program runs. I would call Python *safer* than C, but security still depends on how it is used.

**3. "Python would be a better language to create operating systems than C." Discuss.**

I disagree, at least for the core of an operating system. A kernel needs direct access to memory and hardware, predictable timing and a very small runtime; Python is interpreted, relies on garbage collection and itself runs on an interpreter written in C. Python's safety is attractive, though, and it is already widely used for the tools that sit on top of an operating system. The more realistic answer to C's memory-safety problems in systems programming is a language such as Rust, which offers memory safety without a garbage collector.

**[ADD: one or two sentences on what your team agreed or disagreed about.]**

## Artefact 2: Buffer overflow in C and Python

**C (`bufoverflow.c`).** The program stores a name in an 8-character buffer using `gets()`. With a short name it simply prints the name back. With 10 or more characters, the input runs past the end of the buffer and overwrites neighbouring memory on the stack. On a modern compiler, the program is stopped with the message `*** stack smashing detected ***: terminated`. This means the compiler's stack protector noticed that the guard value placed next to the buffer had been changed, and it ended the program before the corrupted memory could be used. The compiler also warns that `gets()` is dangerous, because it has no way to limit how much it reads. In older or unprotected builds, this is exactly how an attacker can overwrite the return address and take control of a program.

**Python (`overflow.py`).** The same mistake, writing 11 values into a list of 10, does not corrupt memory. Python checks the index and stops with `IndexError: list assignment index out of range`. The error is caught safely at run time instead of silently damaging memory.

**Pylint.** Running Pylint on the file reported style issues, such as a missing module docstring, but it did not warn about the out-of-range index. Static analysis tools catch many problems, but they cannot replace careful logic and testing, which is a lesson I carried into Unit 6.

## Artefact 3: Assessment 1 – UML design proposal

This unit's main deliverable was my design for the Secure Copyright Enclave, submitted individually at the end of Unit 3. It uses five diagrams (use case, class, entity relationship, sequence and activity) and received **77/100**.

➡️ **[Read the full design proposal and tutor feedback](../assessments/assessment-1-design-proposal.md)**

## Reflection

**What?** This week I explored how language design affects security, saw a buffer overflow happen in C, and submitted my first design for the Secure Copyright Enclave.

**So what?** The buffer overflow exercise made an abstract idea concrete. In C, one missing length check let input spill into memory it should never have touched; in Python, the same mistake produced a clear, safe error. It showed me that the choice of language removes some risks entirely, but not all of them. Pylint missed the bug completely, which was a useful lesson about the limits of automated tools. My design proposal scored 77/100. The feedback was fair, and it stung a little: I had focused on showing many diagrams, while the tutor wanted more precision in each one. I also had not noticed that an ER diagram is not strictly a UML diagram, which taught me to check definitions instead of assuming.

**Now what?** I used every point of the tutor's feedback as a requirement for Unit 6. The implementation added explicit role permissions, master-key rotation, a visible integrity-verification step and a tamper-evident audit log. In future designs, I will show multiplicities and visibility on every class diagram, and I will make diagram text readable at normal zoom before submitting.

## References

Buelta, J. (2022) *Python architecture patterns: master API design, event-driven structures, and package management in Python*. Birmingham: Packt Publishing.

Cifuentes, C. and Bierman, G. (2019) 'What is a secure programming language?', *3rd Summit on Advances in Programming Languages (SNAPL 2019)*. Leibniz International Proceedings in Informatics, 136, pp. 3:1–3:15.

Rolfe, G., Freshwater, D. and Jasper, M. (2001) *Critical reflection for nursing and the helping professions: a user's guide*. Basingstoke: Palgrave Macmillan.

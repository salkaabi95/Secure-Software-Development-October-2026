# Unit 6: The Security of Programming Languages Debate

[← Back to e-portfolio home](../README.md)

## What this unit covered

The final unit brought the module together by asking a simple-sounding question: which programming language should we choose if security matters most? We compared Python, Rust, Swift and F#, looking at their security strengths and weaknesses and at how languages might need to evolve. The unit ended with a team debate on whether Python is the best language of the 21st century. Unit 6 was also when I submitted my two final assessments: the implementation of the Secure Copyright Enclave and my reflective piece.

## Learning outcomes

By the end of the unit I was expected to be able to:

- recommend which programming language is best suited to a secure system
- provide evidence to support that recommendation
- recommend ways in which programming languages could be extended to meet modern security needs

## What I did

- Read Zhu et al. (2022), Domínguez-Álvarez, Gorla and Caballero (2022), Sarcar (2023) and the Microsoft Security Response Center (2019).
- Prepared my position for the team debate and contributed to my team's stance on the module wiki.
- Submitted Assessment 2: the [Secure Copyright Enclave implementation](../assessments/assessment-2-implementation.md).
- Submitted my [final reflective piece](../assessments/reflective-piece.md).

## Artefact 1: Debate – "Python is the best programming language for the 21st century"

### My position

Python is the best language for *most people, most of the time*, but not the best choice when security is the main concern. My answer depends on what "best" is measured against.

| Criterion | Python | Rust | Swift | F# |
| --- | --- | --- | --- | --- |
| Security | Memory-safe, but dynamic typing hides errors until run time, and `eval`, `pickle` and third-party packages add risk | Memory-safe without a garbage collector; the compiler rejects data races and unsafe memory use | Memory-safe, with optionals that prevent null errors; mostly tied to Apple platforms | Strong static typing and immutability by default remove whole classes of bugs |
| Ease of use | Very easy to learn and read | Steep learning curve, especially ownership and lifetimes | Moderate; modern and readable | Harder for developers used to object-oriented code |
| Maintainability | Readable, but large codebases suffer without type hints | Strict compiler catches problems early | Good tooling within Apple's ecosystem | Concise, predictable code with fewer side effects |
| Functions and features | Huge library ecosystem for data, AI, web and automation | Systems programming, performance, WebAssembly | iOS and macOS apps | Data processing and finance on .NET |

**Security.** Microsoft reported that around 70% of the vulnerabilities it fixed each year were memory-safety problems (Microsoft Security Response Center, 2019). Python avoids these, but so do Rust, Swift and F#. Rust goes further by preventing them *at compile time* in code that also needs to be fast and low-level, which is why it is increasingly used for operating systems and security-critical components.

**Ease of use.** This is Python's strongest argument. Zhu et al. (2022) found that Rust's ownership rules are a real barrier for learners, and programmers often struggle to satisfy its compiler. A secure language that developers misuse or avoid does not make systems safer.

**Maintainability.** Python's dynamic typing makes large projects harder to keep correct, although type hints and linters help. F#'s immutability and functional style make code more predictable (Sarcar, 2023). Swift is well supported, but mainly within Apple's ecosystem: Domínguez-Álvarez, Gorla and Caballero (2022) show its steady growth in iOS apps alongside older Objective-C code.

**Conclusion.** For the Secure Copyright Enclave, Python was the right choice. It suited a prototype, came with strong standard-library cryptography support, and could be checked thoroughly with Pylint and Bandit. For a security-critical system where performance also matters, such as a storage engine or an operating system component, I would recommend Rust.

### How languages could be extended for security

- **Safer defaults:** dangerous functions such as `eval` and `pickle` should need an explicit opt-in.
- **Taint tracking:** the language should mark data from users as untrusted until it is validated, which would make injection attacks harder.
- **Built-in supply-chain checks:** package managers should verify signatures and flag known-vulnerable versions by default.
- **Gradual safety:** optional strict typing, as Python's type hints already allow, should be enforceable by the compiler or interpreter.

### Team stance and refutation

**[ADD: your team's stance as posted to the module wiki.]**

**[ADD: the team argument you chose to refute, and your refutation.]**

## Reflection

**What?** This week I compared four languages from a security point of view, took part in the team debate, and submitted my final assessments.

**So what?** Before the module, I would probably have answered the debate question with a simple yes, because Python is the language I find easiest. The reading changed that. Seeing that most serious vulnerabilities at a company the size of Microsoft come from one class of bug made me realise how much a language's design decides about security before a programmer writes a single line. Building the Secure Copyright Enclave in Python taught me the other side: a language being safe in one area does not make the application safe. I still had to choose authenticated encryption, parameterise every query and test for tampering myself. **[ADD: one sentence on how the team debate or vote changed your view.]**

**Now what?** I will choose languages based on what a system needs to protect rather than habit. For scripts and automation in my IT work, Python remains the practical choice. However, I now want to learn the basics of Rust, because memory-safe systems programming is clearly where security-critical software is heading.

## References

Domínguez-Álvarez, D., Gorla, A. and Caballero, J. (2022) 'On the usage of programming languages in the iOS ecosystem', in *2022 IEEE 22nd International Working Conference on Source Code Analysis and Manipulation (SCAM)*. Limassol: IEEE, pp. 176–180.

Microsoft Security Response Center (2019) *Why Rust for safe systems programming*. Available at: https://msrc.microsoft.com/blog/2019/07/why-rust-for-safe-systems-programming/ (Accessed: 29 November 2026).

Rolfe, G., Freshwater, D. and Jasper, M. (2001) *Critical reflection for nursing and the helping professions: a user's guide*. Basingstoke: Palgrave Macmillan.

Sarcar, V. (2023) 'Functional programming overview', in *Introducing functional programming using C#: leveraging a new perspective for OOP developers*. Berkeley, CA: Apress, pp. 3–32.

Zhu, S., Zhang, Z., Qin, B., Xiong, A. and Song, L. (2022) 'Learning and programming challenges of Rust: a mixed-methods study', in *Proceedings of the 44th International Conference on Software Engineering*. New York: ACM, pp. 1269–1281.

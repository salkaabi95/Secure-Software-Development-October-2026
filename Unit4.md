# Unit 4: Introduction to Testing

[← Back to e-portfolio home](../README.md)

## What this unit covered

Unit 4 was about testing: not only checking that software works, but checking that it cannot easily be broken. We looked at the questions to ask when planning tests, at industry testing guidance from OWASP and ISO/IEC/IEEE, and at the main kinds of testing, from functional and usability testing through to performance, penetration and vulnerability testing. The practical side focused on Python tools that automate quality and security checks: linters such as Pylint and flake8, the McCabe complexity checker and Bandit for security. The seminar then moved on to cryptography, where we wrote our own small encryption program.

## Learning outcomes

By the end of the unit I was expected to be able to:

- describe the key terms used in testing software for security
- prepare a list of questions to ask when designing a test plan for secure software
- design tests based on the ways software security can be breached
- design an ontology that can be used in standardised service deployments

## What I did

- Read Khan et al. (2022) on security risks and practices in secure software development, and the set chapters of Buelta (2022).
- Ran Pylint, flake8 and McCabe on the exercise files in Jupyter Notebook.
- Wrote an e-portfolio entry on whether cyclomatic complexity is still relevant.
- Built and demonstrated a Python program that encrypts a short piece of text.

## Artefact 1: Linting and code-quality exercises

| Question | Tool | What it checks | My result |
| --- | --- | --- | --- |
| 1 | Running `styleLint.py` | Whether the code runs as written | **[ADD: what happened and what you changed]** |
| 2 | Pylint on `pylintTest.py` | Errors, bad practice, naming, missing docstrings; gives a score out of 10 | **[ADD: main errors and how you fixed them]** |
| 3 | flake8 on `pylintTest.py` and `metricTest.py` | PEP 8 style, unused imports, line length | **[ADD: errors found and amendments made]** |
| 4 | McCabe on `sums.py` and `sums2.py` | Cyclomatic complexity of each function | **[ADD: the score for each file]** |

The clearest lesson from these exercises was how differently the tools report the same code. Pylint gives a long, explained list of problems, including design issues, and an overall score. flake8 is shorter and stricter about layout, reporting each issue as a code and line number, such as E501 for a line that is too long. McCabe looks at something else entirely: how many independent paths run through a function, which rises with every `if`, loop and boolean condition. Using all three together gives a fuller picture than any one of them alone.

## Artefact 2: Is cyclomatic complexity still relevant today?

McCabe (1976) proposed cyclomatic complexity as a way of measuring how many independent paths run through a piece of code. Almost fifty years later, I think it is still worth teaching and using, but only as one signal among several, not as a measure of quality on its own.

Its strongest argument is practical. The number tells you the minimum number of test cases needed to cover every path through a function, so it links code design directly to testing effort. A function with a score of 15 needs far more testing than one with a score of 3, and in practice it rarely gets it. Modern tools such as McCabe for Python and the complexity checks built into linters make the measure cheap to collect on every commit.

Its weaknesses are just as real. Shepperd (1988) criticised it for measuring little more than the number of decisions, and it ignores things that make code hard to understand, such as deep nesting, poor naming or complicated data flow. A long but simple `switch` statement can score higher than a short, genuinely confusing function.

For secure software, I think it remains relevant. Shin et al. (2011) found that complexity metrics, together with code churn and developer activity, can help predict which files are likely to contain vulnerabilities. That makes sense: every extra path is a path that might skip an input check or an authorisation step, and complex code is harder to review properly. I would therefore use cyclomatic complexity to decide where to focus security review and testing, rather than as a target in itself.

**[ADD: one or two sentences on how your team's view compared with yours.]**

## Artefact 3: Cryptography programming exercise

### My program

I chose **Fernet** from the `cryptography` library. It encrypts text with AES in CBC mode and adds an HMAC-SHA256 tag, so it protects both the secrecy and the integrity of the message (Python Cryptographic Authority, 2025). The program encrypts a message, decrypts it again, and shows that a changed token or the wrong key is rejected.

```python
"""Unit 4 seminar: encrypt and decrypt a short piece of text.

Uses Fernet from the `cryptography` library: AES-128 in CBC mode for
secrecy plus HMAC-SHA256 for integrity, with a random IV and a timestamp
in every token (Python Cryptographic Authority, 2025).

Install:  pip install cryptography
Run:      python3 unit4_encrypt.py
"""

from cryptography.fernet import Fernet, InvalidToken


def make_key() -> bytes:
    """Generate a new random 256-bit Fernet key (signing + encryption)."""
    return Fernet.generate_key()


def encrypt(text: str, key: bytes) -> bytes:
    """Encrypt a string and return the token."""
    return Fernet(key).encrypt(text.encode("utf-8"))


def decrypt(token: bytes, key: bytes) -> str:
    """Decrypt a token; fails if the token was altered or the key is wrong."""
    return Fernet(key).decrypt(token).decode("utf-8")


def main() -> None:
    """Show encryption, decryption and tamper detection."""
    key = make_key()
    message = input("Text to encrypt: ") or "Meet at the studio at 7pm"
    token = encrypt(message, key)
    print("Encrypted token:", token.decode())
    print("Decrypted text: ", decrypt(token, key))

    middle = len(token) // 2
    swap = b"A" if token[middle:middle + 1] != b"A" else b"B"
    tampered = token[:middle] + swap + token[middle + 1:]
    try:
        decrypt(tampered, key)
    except InvalidToken:
        print("Tampered token rejected: integrity check failed")

    try:
        decrypt(token, make_key())
    except InvalidToken:
        print("Wrong key rejected: the text cannot be read without the key")


if __name__ == "__main__":
    main()
```

Sample run:

```text
Text to encrypt: Meet at the studio at 7pm
Encrypted token: gAAAAABrDHSpdPcp4K0-_CGVJV6KCh2fhUX_8pA7ERnNXHSyhpjUISIDK4l7Ws_iVRK-L2uVsYpqkIAfn6HFVBNivlKg3uCXqd2S7vtU8Gu8-00zrIDUJQ4=
Decrypted text:  Meet at the studio at 7pm
Tampered token rejected: integrity check failed
Wrong key rejected: the text cannot be read without the key
```

The program scores 10/10 in Pylint and has no flake8 or Bandit findings. It is also saved in this repository as [`code/unit4_encrypt.py`](../code/unit4_encrypt.py).

### Why did I select this algorithm?

The tutorial covers classical ciphers such as Caesar, ROT13 and Vigenère. They are useful for understanding the idea of encryption, but they can be broken in seconds, so I did not want to use one for anything that might protect real data. Fernet uses AES, which is a published standard (National Institute of Standards and Technology, 2001), and it also detects tampering. That matters because, in my view, unauthorised changes are as dangerous as unauthorised reading. It is also hard to misuse: it generates a random IV for every message and does not ask the programmer to choose a cipher mode or padding scheme. Avoiding hand-made cryptography was the same reasoning I later used in my Unit 6 implementation, which uses AES-256-GCM from the same library.

### Would it meet the GDPR regulations?

On its own, no program "meets" the GDPR, but this one can help an organisation meet it. Article 32 names encryption as an example of an appropriate technical measure for protecting personal data (European Parliament and Council of the European Union, 2016). Article 34 also says that if encrypted data is breached and remains unintelligible to the attacker, the organisation may not have to notify every affected person. However, the GDPR is about the whole processing activity, not one algorithm. Compliance would also depend on keeping the key separate and secure, limiting who can decrypt, having a lawful basis for processing, keeping data only as long as needed, and being able to delete it on request. In my program the key exists only in memory and is lost when the program ends, which is safe for a demonstration but not a real key-management solution.

## Reflection

**What?** This week I ran Python linters and a complexity checker, wrote about whether cyclomatic complexity still matters, and built a small encryption program.

**So what?** I had always seen linters as tools for tidy code, so it was a surprise to see how much they overlap with security. A long, complex function is exactly where an input check gets missed. The cryptography exercise also changed how I think about "secure". My first idea was simply to make the text unreadable, but the tamper test showed me that integrity matters just as much as secrecy. The GDPR question made me realise that strong encryption is only one part of protecting data: without good key management, it does not mean much. **[ADD: one sentence on what you learned from the seminar or your team.]**

**Now what?** I will run Pylint, flake8 and Bandit as standard on my own code, and use complexity scores to decide where to look hardest during review. I did exactly this in Unit 6: the final application scored 10/10 in Pylint with no Bandit findings, and it uses authenticated encryption with proper key management rather than a key held only in memory.

## References

Buelta, J. (2022) *Python architecture patterns: master API design, event-driven structures, and package management in Python*. Birmingham: Packt Publishing.

European Parliament and Council of the European Union (2016) *Regulation (EU) 2016/679 (General Data Protection Regulation)*. Official Journal of the European Union, L119, pp. 1–88. Available at: https://eur-lex.europa.eu/eli/reg/2016/679/oj (Accessed: 29 November 2026).

Khan, R.A., Khan, S.U., Khan, H.U. and Ilyas, M. (2022) 'Systematic literature review on security risks and its practices in secure software development', *IEEE Access*, 10, pp. 5456–5481.

McCabe, T.J. (1976) 'A complexity measure', *IEEE Transactions on Software Engineering*, SE-2(4), pp. 308–320.

National Institute of Standards and Technology (2001) *Advanced Encryption Standard (AES)*. FIPS PUB 197. Gaithersburg, MD: National Institute of Standards and Technology. Available at: https://doi.org/10.6028/NIST.FIPS.197 (Accessed: 29 November 2026).

Python Cryptographic Authority (2025) *Fernet (symmetric encryption)*. Available at: https://cryptography.io/en/latest/fernet/ (Accessed: 29 November 2026).

Rolfe, G., Freshwater, D. and Jasper, M. (2001) *Critical reflection for nursing and the helping professions: a user's guide*. Basingstoke: Palgrave Macmillan.

Shepperd, M. (1988) 'A critique of cyclomatic complexity as a software metric', *Software Engineering Journal*, 3(2), pp. 30–36.

Shin, Y., Meneely, A., Williams, L. and Osborne, J.A. (2011) 'Evaluating complexity, code churn, and developer activity metrics as indicators of software vulnerabilities', *IEEE Transactions on Software Engineering*, 37(6), pp. 772–787.

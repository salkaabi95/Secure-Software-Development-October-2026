# Assessment 2: Secure Copyright Enclave – Implementation

[← Back to e-portfolio home](../README.md) · [Unit 6 page](../units/unit-06.md) · [Assessment 1: the design](assessment-1-design-proposal.md)

*Individual submission, end of Unit 6 · 60% of the module mark · README limit 1,300 words*

## The brief in short

Implement the Unit 3 design as a Python 3 command-line application, without web frameworks such as Django or Flask. The application had to create, read, update and delete artefacts, support multiple roles, store lyric sheets, scores and MP3s encrypted, calculate a checksum automatically for every item, and keep creation and modification timestamps. The code had to be commented to show the design patterns and justify any change from the design, tested with linters and security tools such as Bandit, and keep external code below 20%.

## Where to find everything

| Item | Location |
| --- | --- |
| Source code | [`secure_copyright_enclave/`](../secure_copyright_enclave/) |
| Automated tests | [`secure_copyright_enclave/tests/`](../secure_copyright_enclave/tests/) |
| Testing and tool evidence | [`secure_copyright_enclave/evidence/`](../secure_copyright_enclave/evidence/) |
| Demonstration video | **[ADD: link to your video]** |

## Evidence at a glance

**65 automated tests pass with 96% coverage**

![Unit tests](a2-unit-tests.png)

**Pylint 10.00/10 and no Bandit findings**

![Pylint](a2-pylint.png)

![Bandit](a2-bandit.png)

**Tampering is detected: a changed file fails verification and a deleted audit entry breaks the chain**

![Tamper detection](a2-tamper-detection.png)

## README submitted with the code

This README accompanies my implementation of the Secure Copyright Enclave, the application I designed in Unit 3. Songwriters need to show that a work is theirs and has not changed since a given date, and that need shaped every decision below. The result is a Python 3 command-line program in which rights holders store lyric sheets, music scores and audio recordings as ordered lists of versions that can never be overwritten. Every version is encrypted under its own key, given a SHA-256 checksum and a signed time, and every action is written to a hash-chained audit log.

### 1. Installing and running the application

The application needs Python 3.10 or later and runs on Windows, macOS and Linux.

```bash
cd secure_copyright_enclave
python3 -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt     # the one dependency, cryptography
python3 main.py                     # data is stored in ./enclave_data
```

On first run, the program creates an administrator and shows a one-time secret for an authenticator app. Every login then asks for a username, password and six-digit code; without a phone, `python3 tools/authenticator.py <secret>` prints the code. The `samples` folder holds a lyric sheet, a MusicXML score and an MP3, all my own work.

| Option | Rights holder | Administrator | Auditor |
| --- | --- | --- | --- |
| List, view, export, verify and show history | ✓ | ✓ | – |
| Upload, and modify **own** artefacts | ✓ | ✓ | – |
| Upload for another owner; delete | – | ✓ | – |
| Create, list or unlock accounts; rotate master key | – | ✓ | – |
| Review audit log and verify its hash chain | – | – | ✓ |

### 2. Database, data structures and data flows

Every part of the code traces back to one of my five Unit 3 diagrams.

| Unit 3 diagram | Where it lives in the code |
| --- | --- |
| Use case | Three roles in `access_policy.py`. Administrator inherits from RightsHolder, mirroring the generalisation, and "modify" is owner-only, as the diagram's note requires. |
| Class | `models.py` holds the abstract `User` and `Artefact`; each subclass overrides `getMediaType()`, and ownership is checked through `isOwnedBy()`. |
| ER | Five SQLite tables in `repository.py`. Ciphertext sits in `vault/`; `artefact_versions` holds its pointer, IV, wrapped key, SHA-256 and timestamp token. |
| Sequence (upload) | `ArtefactService.upload()` follows steps 3–16 in order: policy check, digest, data key, encryption, timestamp, save and audit. |
| Activity (modify) | `modify()` refuses and logs a non-owner. For the owner, it decrypts the current version, applies the change, re-hashes, encrypts a new version, timestamps it and logs it. |

The brief's CRUD operations correspond to `upload()`, `view()`, `modify()` and `delete()`. Because versions are never overwritten, any earlier one can still be exported, which is what a disputed claim would require.

### 3. Design patterns, comments and secure coding

Every statement in the code carries a comment, and each module opens by naming the diagram element it implements. Three patterns from Gamma et al. (1994) and Fowler (2003) give the program its shape. `ArtefactService` is a **Facade**: the client calls only `upload`, `view`, `modify` and `verify`, never the security classes behind them. `HashStrategy` and `CipherStrategy` are **Strategies**, so SHA-256 or AES-GCM could be replaced without changing any caller; one of the tests does exactly this with SHA3-256. `ArtefactRepository` is a **Repository** keeping all SQL in one auditable layer.

My security decisions follow the design principles of Saltzer and Schroeder (1975), particularly fail-safe defaults, least privilege and complete mediation, together with the OWASP Top 10 (OWASP Foundation, 2021). Content is encrypted with AES-256 (National Institute of Standards and Technology, 2001) in GCM mode, which also authenticates it, so any change is detected on decryption (Dworkin, 2007). With envelope encryption, each artefact has its own data key, stored only wrapped by a master key, and every file is bound to its artefact and version. The SHA-256 digest (National Institute of Standards and Technology, 2015) is taken before encryption and checked in constant time on every read. Timestamps come from the server, in UTC, and are signed together with the checksum, so they cannot be backdated or moved onto different content.

Access control is role-based (Sandhu et al., 1996). Only the Auditor reads the log, separating those being logged from the person reviewing them. Passwords are stored as PBKDF2-HMAC-SHA256 hashes with 600,000 iterations (OWASP Foundation, 2023). A time-based one-time code (M'Raihi et al., 2011) provides the second factor, and an account locks after five failed logins. Database triggers make versions immutable and the log append-only, and the hash chain exposes any edit that gets past them.

### 4. Variations from the Unit 3 design

Building the system showed me where the design needed to change. Each change is marked `DESIGN VARIANCE` in the code.

| # | Change | Reason |
| --- | --- | --- |
| 1 | Password hash, MFA secret and `authenticate()` held in `AuthService`, not `User` | Keeps secrets out of objects that could be printed or logged |
| 2 | `Auditor` class added | The Role enumeration and use case diagram had an Auditor, but the class diagram did not |
| 3 | `ArtefactFactory` added | Keeps the choice of subclass out of the Facade, so the Facade stays small |
| 4 | `SHA3_256Hasher` added | Shows in practice that the Strategy can be swapped |
| 5 | Master key held in an owner-only file | No hardware security module is available; the reference could later point to a key-management service |
| 6 | Local HMAC-signed token instead of an RFC 3161 authority (Adams et al., 2001) | The program must run offline; my Unit 3 evaluation had already noted the cost of that outside dependency |
| 7 | SQLite types instead of PostgreSQL | The brief asks for a self-contained application, and SQLite ships with Python (Python Software Foundation, 2025) |
| 8 | Command-line client instead of a web client over TLS | The brief requires a command-line interface, and nothing crosses a network |

My tutor's Unit 3 feedback also shaped the build. Role permissions are now explicit, key rotation re-wraps every data key without re-encrypting files, verification is a visible operation, failed security operations are logged as `FAILED`, and audit tampering is detectable.

### 5. Automated and security testing

Raw outputs are in `evidence/`, with screenshots in `evidence/screenshots/`.

| Tool | Result |
| --- | --- |
| unittest and coverage.py (Batchelder, 2025) | **65 tests pass, 96% coverage** |
| pylint (Pylint contributors, 2025) | 9.95 on the first run, then **10.00/10** |
| flake8 (PyCQA, 2025a) | No issues |
| Bandit (PyCQA, 2025b) | Two B608 warnings on the first build, caused by SQL built with an f-string; once rewritten as fixed queries, **no issues** |
| pip-audit (PyPA, 2025) | No known vulnerabilities |

```bash
python3 -m unittest discover -s tests -t . -v
python3 -m pylint enclave tools main.py
python3 -m bandit -r enclave tools main.py
```

### 6. Evidence of the application working

The tests store and retrieve a lyric sheet, a score and an MP3, and confirm that every copy returned matches the original exactly. They also show that checksums are generated automatically, that no stored content can be read without decryption, and that the creation time stays fixed while the modification time follows the latest version. Tampering is caught whether it targets a file, a checksum, a token, a timestamp or the audit log. My demonstration video walks through the same journey live: each role uses the menu, a non-owner is refused, and a simulated attacker's changes are detected by both the integrity check and the audit chain.

### 7. External libraries and sources

The only third-party library the program needs at run time is **cryptography** (Python Cryptographic Authority, 2025); I chose it because hand-written AES is a well-known source of flaws. The one-time codes and the MP3 (ISO/IEC, 1993) and FLAC (Xiph.Org Foundation, 2024) readers I wrote myself from their published specifications. Only 5 of the 1,399 lines of code (0.36%) call an external library, comfortably within the 20% limit.

### 8. Limitations and future improvements

Building the system exposed four weaknesses I would address next. If the newest audit entries were removed, the shorter chain would still verify; copying the latest hash to a separate server would close that gap. Timestamps are signed with a key on the same machine, so a thief could forge them; the external time-stamping authority in my Unit 3 design (Adams et al., 2001) would prevent this. A one-time code can be reused within its 30-second window, which recording the last accepted code would stop (M'Raihi et al., 2011). Finally, the master key shares a computer with the data it protects; in production it would move to a hardware security module or cloud key service.

### References

Adams, C., Cain, P., Pinkas, D. and Zuccherato, R. (2001) *Internet X.509 public key infrastructure time-stamp protocol (TSP)*. RFC 3161. Internet Engineering Task Force. Available at: https://doi.org/10.17487/RFC3161 (Accessed: 29 November 2026).

Batchelder, N. (2025) *Coverage.py documentation*. Available at: https://coverage.readthedocs.io/ (Accessed: 25 November 2026).

Dworkin, M. (2007) *Recommendation for block cipher modes of operation: Galois/Counter Mode (GCM) and GMAC*. NIST Special Publication 800-38D. Gaithersburg, MD: National Institute of Standards and Technology. Available at: https://doi.org/10.6028/NIST.SP.800-38D (Accessed: 29 November 2026).

Fowler, M. (2003) *Patterns of enterprise application architecture*. Boston, MA: Addison-Wesley.

Gamma, E., Helm, R., Johnson, R. and Vlissides, J. (1994) *Design patterns: elements of reusable object-oriented software*. Reading, MA: Addison-Wesley.

ISO/IEC (1993) *ISO/IEC 11172-3:1993 Information technology – Coding of moving pictures and associated audio for digital storage media at up to about 1,5 Mbit/s – Part 3: Audio*. Geneva: International Organization for Standardization.

M'Raihi, D., Machani, S., Pei, M. and Rydell, J. (2011) *TOTP: time-based one-time password algorithm*. RFC 6238. Internet Engineering Task Force. Available at: https://doi.org/10.17487/RFC6238 (Accessed: 29 November 2026).

National Institute of Standards and Technology (2001) *Advanced Encryption Standard (AES)*. FIPS PUB 197. Gaithersburg, MD: National Institute of Standards and Technology. Available at: https://doi.org/10.6028/NIST.FIPS.197 (Accessed: 29 November 2026).

National Institute of Standards and Technology (2015) *Secure Hash Standard (SHS)*. FIPS PUB 180-4. Gaithersburg, MD: National Institute of Standards and Technology. Available at: https://doi.org/10.6028/NIST.FIPS.180-4 (Accessed: 29 November 2026).

OWASP Foundation (2021) *OWASP Top 10:2021*. Available at: https://owasp.org/Top10/ (Accessed: 25 November 2026).

OWASP Foundation (2023) *Password storage cheat sheet*. Available at: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html (Accessed: 25 November 2026).

PyCQA (2025a) *Flake8 documentation*. Available at: https://flake8.pycqa.org/ (Accessed: 25 November 2026).

PyCQA (2025b) *Bandit documentation*. Available at: https://bandit.readthedocs.io/ (Accessed: 25 November 2026).

Pylint contributors (2025) *Pylint documentation*. Available at: https://pylint.readthedocs.io/ (Accessed: 25 November 2026).

PyPA (2025) *pip-audit*. Available at: https://github.com/pypa/pip-audit (Accessed: 25 November 2026).

Python Cryptographic Authority (2025) *cryptography documentation*. Available at: https://cryptography.io/ (Accessed: 25 November 2026).

Python Software Foundation (2025) *The Python standard library*. Available at: https://docs.python.org/3/library/ (Accessed: 25 November 2026).

Saltzer, J.H. and Schroeder, M.D. (1975) 'The protection of information in computer systems', *Proceedings of the IEEE*, 63(9), pp. 1278–1308. Available at: https://doi.org/10.1109/PROC.1975.9939 (Accessed: 29 November 2026).

Sandhu, R.S., Coyne, E.J., Feinstein, H.L. and Youman, C.E. (1996) 'Role-based access control models', *Computer*, 29(2), pp. 38–47. Available at: https://doi.org/10.1109/2.485845 (Accessed: 29 November 2026).

Xiph.Org Foundation (2024) *FLAC format specification*. Available at: https://xiph.org/flac/format.html (Accessed: 25 November 2026).

# Secure Software Development – Final Reflective Piece

[← Back to e-portfolio home](../README.md)

*Individual submission, end of Unit 6 · 20% of the module mark · 600 words*

## Introduction

This reflection covers my work on the Secure Software Development module. During the module I designed and then built the Secure Copyright Enclave, an application that lets songwriters store lyrics, scores and recordings so that they can later prove a work is theirs and has not been altered. I have structured the reflection around Rolfe, Freshwater and Jasper's (2001) model, which asks *What?*, *So what?* and *Now what?*. I chose it because it pushes me beyond describing events, towards understanding them and changing how I work.

## What?

Over the module I produced a series of linked artefacts:

- weekly quizzes
- a forum post comparing UML tools and mapping OWASP weaknesses into a flowchart
- a blog post applying ISO/IEC 27000 terms to insider risk
- a five-diagram UML design proposal in Unit 3
- a Python command-line implementation of that design in Unit 6

The critical incident came near the end. While finishing the implementation, I realised that my code and README had been built against an earlier draft of the design, not the version I had actually submitted. The roles, the encryption approach and the audit log all differed. With the deadline close, I had to decide whether to explain the differences away or to rebuild the application so that it honestly reflected my design. I chose to rebuild it.

## So what?

My first reaction was frustration, followed by something closer to embarrassment, because traceability between design and code was exactly what the module had been teaching. On reflection, the mistake was procedural rather than technical: I had kept several versions of the design with no single source of truth. McGraw (2006) argues that security has to be built into every stage of the development lifecycle rather than added at the end. My experience showed that the same is true of design decisions: once they drift away from the code, assurance is lost.

My tutor's feedback on Unit 3 (77/100) shaped the rebuild. It praised my justification of design decisions, but it asked for clearer role permissions, explicit key management, a visible integrity-verification process and more attention to audit-log tampering. Instead of reading this as criticism of finished work, I used it as a list of requirements. The second version therefore added an auditor role, a separate key for every artefact with master-key rotation, a verify operation that re-checks every version, and a hash-chained audit log. Each of these was proved by testing: 65 automated tests, a Pylint score of 10/10 and no Bandit findings. **[ADD: one comment a peer made on your forum or blog post, and how you responded.]**

I also noticed how I handled uncertainty. Early on, I was unsure whether the assessment required a working application or only a design, so I emailed my tutor instead of guessing. Asking felt uncomfortable at the time, but it saved me days of work. It also mirrors Saltzer and Schroeder's (1975) argument that explicit rules are safer than assumptions, a principle that applies to people as much as to systems.

## Now what?

I now keep one versioned design document in my GitHub repository, and every code module names the diagram element it implements, so design and code cannot quietly drift apart. I also treat feedback as a backlog: each comment becomes a task, with a test that proves it has been addressed. In my work administering Windows Server and Active Directory, I can apply the same discipline. I will document the permission model before changing shared-folder access, and keep audit evidence that would survive scrutiny. Finally, the tamper-detection work changed how I think about logs; I no longer assume a log is trustworthy simply because it exists.

## Artefacts and learning outcomes

Each artefact is linked to its page in this e-portfolio.

| Artefact | What it demonstrates | Skills and outcomes |
| --- | --- | --- |
| Weekly quizzes | Core secure-development concepts | Knowledge and understanding |
| [Forum post: UML tools and OWASP flowchart](../units/unit-01.md) | Choosing modelling tools; mapping weaknesses to design | Research, communication, risk identification |
| [Blog post: ISO/IEC 27000 terms and insider risk](../units/unit-02.md) | Applying a standard's vocabulary to a real threat | Research, ethical awareness |
| [Unit 3 UML design proposal (77/100)](assessment-1-design-proposal.md) | Five diagrams, design patterns, critical evaluation | Critical thinking, design for security |
| [Unit 4 encryption program](../units/unit-04.md) and [Unit 5 API review](../units/unit-05.md) | Cryptography, GDPR, finding and fixing faults | IT and digital, ethical awareness |
| [Unit 6 application, README and video](assessment-2-implementation.md) | Secure implementation, automated testing, linting and security analysis | IT and digital, problem-solving, communication |

## Professional skills matrix and action plan

Self-rated from 1 (beginner) to 5 (confident), at the start and end of the module.

| Skill | Start | Now | Evidence |
| --- | --- | --- | --- |
| Time management | 2 | 3 | Rebuilt the application before the Unit 6 deadline |
| Critical thinking and analysis | 3 | 4 | Evaluated RBAC against ABAC; documented eight design variances |
| Communication and literacy | 3 | 4 | README, forum and blog posts, demonstration video |
| IT and digital | 3 | 4 | Python, SQLite, AES-GCM, Git and GitHub |
| Numeracy | 3 | 3 | Coverage and external-code percentages |
| Research | 3 | 4 | NIST, OWASP and RFC standards used and cited |
| Interpersonal | 3 | 3 | Asked my tutor for clarification; forum replies |
| Problem-solving | 3 | 4 | Fixed Bandit and Pylint findings; tamper-detection design |
| Ethical awareness | 3 | 4 | Insider-risk blog post; honest limitations section |

| Goal | Action | By | Measure of success |
| --- | --- | --- | --- |
| Keep design and code aligned | One versioned design file per project in GitHub | Next module | Every module traces to a diagram |
| Manage time better | Plan coursework in weekly milestones | Next module | Drafts ready a week before deadlines |
| Improve threat modelling | Practise STRIDE on one work system | Within 3 months | A written threat model reviewed by a colleague |
| Strengthen team skills | Reply to at least two peers each discussion unit | Next module | Replies recorded in my e-portfolio |

## References

McGraw, G. (2006) *Software security: building security in*. Upper Saddle River, NJ: Addison-Wesley.

Rolfe, G., Freshwater, D. and Jasper, M. (2001) *Critical reflection for nursing and the helping professions: a user's guide*. Basingstoke: Palgrave Macmillan.

Saltzer, J.H. and Schroeder, M.D. (1975) 'The protection of information in computer systems', *Proceedings of the IEEE*, 63(9), pp. 1278–1308. Available at: https://doi.org/10.1109/PROC.1975.9939 (Accessed: 29 November 2026).

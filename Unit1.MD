# Unit 1: Introduction to Secure Software Development

[← Back to e-portfolio home](../README.md)

## What this unit covered

Unit 1 set the foundations for the rest of the module. We compared the traditional waterfall approach with agile methods and looked at how hard it can be to build security into each of them. We were also introduced to the Unified Modelling Language (UML) as a way of designing software before writing code, and to the industry standards used for secure development, especially ISO/IEC 27000. The last theme, and the one I found most useful, was that secure software depends on people as much as code. An organisation needs a risk-aware culture, in which the people who build and maintain software take responsibility for its security.

## Learning outcomes

By the end of the unit I was expected to be able to:

- identify academic literature on developing secure software within an agile process
- break an activity down into tasks and represent them as a UML flowchart
- explain why a culture of risk awareness matters, alongside secure code itself

## What I did

- Created my GitHub account and set up this e-portfolio.
- Attended the introductory seminar on the team project and the assessments.
- Prepared for the Unit 2 seminar on Scrum security reviews.
- Wrote my initial post for the discussion on UML tools and OWASP weaknesses (below).

## Artefact: Discussion – Initial Post

*Posted 24 October 2026*

I built my flowchart in Umbrello (KDE, 2026). I picked it partly because it's open source and runs on Windows, but mostly because it sticks to proper UML notation, which saved me second-guessing my symbols. For the weakness, I went with SQL injection. OWASP lists it under Injection, one of the most serious risks to web applications (OWASP, 2021), and MITRE tracks it as CWE-89 (MITRE, 2024).

Figure 1 shows how I think this kind of flaw usually ends up in live code. Someone specifies a login feature, but nobody writes a security requirement for it. The developer builds the query by gluing user input straight into the SQL string. Validation either doesn't happen or only happens in the browser, and parameterised queries never come into it. I added two decision points because I wanted to show where the problem should have been caught. Code review looked at whether the feature worked, not whether it was safe. Testing only used normal, well-behaved data. So the vulnerable query went live.

Drawing it out changed how I see this weakness. I used to think of SQL injection as one careless line of code. Now it looks more like a chain of small misses, and any one checkpoint doing its job would have stopped it.

For presenting the design of the proposed software, I'd choose three UML models. A use case diagram with misuse cases would be my starting point. Sindre and Opdahl (2005) argue that putting an attacker on the diagram next to normal users forces security requirements into the conversation early, before any code is written. Next, an activity diagram like Figure 1, because it shows the decision points clearly, including where input gets checked and what happens if the check fails. Finally, a sequence diagram. This one matters most for injection, since it follows user input from the interface through to the database, which is exactly the path an attack takes.

A class diagram would be useful later in development. At the design stage, though, I think these three give the clearest picture of where SQL injection can get in.

![Figure 1: Steps leading to SQL injection (created in Umbrello)](unit1-sql-injection-flowchart.png)

*Figure 1: Steps leading to SQL injection (created in Umbrello)*

## Reflection

**What?** This week I drew my first UML flowchart and used it to trace how a SQL injection flaw reaches production.

**So what?** The exercise changed how I think about vulnerabilities. Before, I saw them as individual coding mistakes; now I see them as process failures. The missing security requirement, the functional-only code review and the "happy path" testing each had a chance to stop the flaw, and none did. That links directly to the unit's point about risk-aware culture: tools such as parameterised queries only help if people are expected to use them and checks are in place to make sure they do. I was also surprised how much drawing the process helped. Writing the steps in boxes forced me to ask, at every stage, "who should have noticed this?"

**Now what?** In my own work I will treat security as a requirement from the start, not something checked at the end. When I design the module project, I will use misuse cases and sequence diagrams to find where untrusted input enters the system. I will also make sure every query is parameterised, which I later did in my Unit 6 implementation.

## References

KDE (2026) *Umbrello UML Modeller*. Available at: https://umbrello.kde.org (Accessed: 24 October 2026).

MITRE (2024) *CWE-89: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection')*. Available at: https://cwe.mitre.org/data/definitions/89.html (Accessed: 24 October 2026).

OWASP (2021) *A03:2021 – Injection*. Available at: https://owasp.org/Top10/A03_2021-Injection/ (Accessed: 24 October 2026).

Rolfe, G., Freshwater, D. and Jasper, M. (2001) *Critical reflection for nursing and the helping professions: a user's guide*. Basingstoke: Palgrave Macmillan.

Sindre, G. and Opdahl, A.L. (2005) 'Eliciting security requirements with misuse cases', *Requirements Engineering*, 10(1), pp. 34–44.

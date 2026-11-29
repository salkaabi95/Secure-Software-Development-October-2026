# Unit 2: UML Modelling to Support Secure System Planning

[← Back to e-portfolio home](../README.md)

## What this unit covered

Unit 2 built on the UML skills from Unit 1 and moved the focus onto planning. The main idea was that security should not be a single checkpoint at the end of development but something that runs through every stage of an agile life cycle. We read Sharma and Bawa's (2020) work on identifying and integrating security activities into agile development, and we started using the vocabulary of ISO/IEC 27000. A shared, precise language turned out to matter more than I expected: it lets developers, managers and security staff talk about risk without misunderstanding each other.

## Learning outcomes

By the end of the unit I was expected to be able to:

- research academic literature on agile development that prioritises security
- use the language and concepts of an ISO/IEC security standard

## What I did

- Wrote two peer responses on classmates' OWASP flowcharts from the Unit 1 discussion.
- Prepared a table of security activities for each stage of Scrum for the seminar.
- Wrote a blog post on managing insider risk using five ISO/IEC 27000 terms.
- Attended the Scrum Security Review seminar and continued working with my team.

## Artefact 1: Peer responses (Unit 1 discussion)

### Peer Response 1

**[ADD: paste your first peer response here, including which weakness your classmate chose, what you liked about their flowchart and how it could be improved.]**

### Peer Response 2

**[ADD: paste your second peer response here.]**

## Artefact 2: Seminar preparation – security in the Scrum life cycle

The table below sets out the security activities I would recommend at each stage of Scrum, drawing on Sharma and Bawa's (2020) argument that security activities must be built into each agile stage rather than added at the end.

| Scrum stage | Security activities I recommend |
| --- | --- |
| Product vision and backlog creation | Record security requirements as backlog items alongside features. Write misuse and abuse cases. Classify the data the product will handle and identify the laws and standards that apply. |
| Sprint planning | Threat-model the stories chosen for the sprint (for example with STRIDE). Add security acceptance criteria to each story and include security tasks in the sprint estimate. |
| Sprint execution (development) | Follow secure coding standards, use parameterised queries and validate all input. Run static analysis and dependency checks automatically on every commit, and include security in peer code review. |
| Daily Scrum | Raise security blockers early, such as an unclear requirement or a failing security test, so they are fixed within the sprint. |
| Testing and definition of done | Run security tests and vulnerability scans. A story is only "done" when its security acceptance criteria pass and no high-severity findings remain open. |
| Sprint review | Demonstrate security features to stakeholders as well as functional ones, and confirm that security requirements were met. |
| Sprint retrospective | Review any security issues found in the sprint, ask why they were missed, and improve the process for the next sprint. |
| Release and maintenance | Carry out a final security review, harden the configuration, monitor the live system, and feed incidents and new threats back into the product backlog. |

## Artefact 3: Blog post – "People: the weakest link, or the first line of defence?"

*Posted 28 October 2026*

People are often described as the weakest link in cyber security, and there is some truth in that. Verizon (2024) found that 68% of breaches involved a human element, usually a mistake, a misused privilege or a successful phishing attempt. Still, I don't think the problem is people as such. More often, it's how organisations manage them. Below, I use five terms from ISO/IEC 27000 (ISO/IEC, 2018) to explore how insider risk can be brought under control.

**Threat:** The standard describes a threat as a potential cause of an unwanted incident. When we talk about insider threats, we tend to picture a disgruntled employee stealing data. In practice, careless or poorly informed staff cause a large share of incidents too, and the two groups need to be handled quite differently (Cappelli, Moore and Trzeciak, 2012).

**Vulnerability:** A vulnerability is a weakness that a threat can exploit. With people, it is often simply a gap in knowledge, such as not being able to spot a phishing email. Short, regular training built around realistic scenarios tends to work far better than a single long session once a year.

**Access control:** This is where structure helps. In my own work managing folder permissions, I've seen how easily access builds up when staff move between roles and old rights are never removed. Applying least privilege and reviewing access regularly limits how much damage any one person can do, whether on purpose or by accident.

**Policy:** A policy sets out what management expects. However, a long document that nobody reads won't change anyone's behaviour. Policies need to be clear and concise, and managers need to be seen following them.

**Information security incident:** Staff are often the first to notice that something isn't right. If they fear being blamed, they may stay silent. In a culture where reporting is easy and honest mistakes aren't punished, problems tend to surface early, before they turn into serious incidents.

Overall, people do pose a real risk. Managed well, though, they can also be one of the strongest defences an organisation has.

## Reflection

**What?** This week I placed security activities into each stage of Scrum and wrote a blog post on insider risk using ISO/IEC 27000 vocabulary.

**So what?** Two things stood out. First, the Scrum table showed me that agile does not have to be less secure than waterfall. Short sprints actually give more chances to catch problems, as long as security is part of the definition of done rather than an afterthought. Second, writing the blog post made me connect the standard to my own job. I had seen permission creep in shared folders many times, but I had never described it as an access-control weakness that turns an ordinary employee into a potential threat. Using the standard's precise terms changed a vague feeling into something I could explain and act on. **[ADD: one sentence on what you learned from your peers' flowcharts or from the seminar discussion.]**

**Now what?** I will build security acceptance criteria into the user stories for the team project, so that "done" includes "secure". At work, I plan to suggest regular access reviews for shared folders when staff change roles, applying least privilege in practice and not only in theory.

## References

Cappelli, D.M., Moore, A.P. and Trzeciak, R.F. (2012) *The CERT guide to insider threats*. Upper Saddle River, NJ: Addison-Wesley.

ISO/IEC (2018) *ISO/IEC 27000:2018 Information technology – Security techniques – Information security management systems – Overview and vocabulary*. Geneva: ISO.

Rolfe, G., Freshwater, D. and Jasper, M. (2001) *Critical reflection for nursing and the helping professions: a user's guide*. Basingstoke: Palgrave Macmillan.

Sharma, A. and Bawa, R.K. (2020) 'Identification and integration of security activities for secure agile development', *International Journal of Information Technology*, 14, pp. 1117–1130.

Verizon (2024) *2024 Data Breach Investigations Report*. Available at: https://www.verizon.com/business/resources/reports/dbir/ (Accessed: 28 October 2026).

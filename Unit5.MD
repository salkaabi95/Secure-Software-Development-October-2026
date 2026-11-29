# Unit 5: Future Trends in Secure Software Development

[← Back to e-portfolio home](../README.md)

## What this unit covered

Unit 5 looked ahead. We explored where secure design, programming languages and operating systems seem to be heading, and what fog computing, the Internet of Things (IoT) and cyber-physical systems mean in practice. These systems push computing out of the data centre and into devices, vehicles and buildings, which brings software security much closer to physical safety. The unit also traced how software architecture has evolved, from monolithic systems to microservices, and asked us to think about what comes next. On the practical side, we built and tested a small RESTful API in Python using Flask.

## Learning outcomes

By the end of the unit I was expected to be able to:

- give examples of fog computing, IoT and cyber-physical system components and solutions
- describe some of the security issues these systems face
- recommend emerging technologies and solutions to investigate

## What I did

- Read chapters 1–3 of Haff (2021) and Velepucha and Flores (2023).
- Built and tested a RESTful API in Flask, and found and fixed a fault in the provided code.
- Wrote a section that could extend Velepucha and Flores's (2023) paper, describing what came after microservices.
- Prepared for the Unit 6 seminar debate on programming languages.

## Artefact 1: RESTful API with Flask

**Question 1 – Running the API**

I ran the code with:

```bash
python3 api.py
```

The terminal showed that Flask had started a local development server:

```text
 * Serving Flask app 'api'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
 * Debugger is active!
```

**[ADD: your screenshot of the terminal output here.]**

**Question 2 – `w3m http://127.0.0.1:5000/user/Ann`**

With the code exactly as provided, this returned **404 Not Found**, even though Ann is in the list. The reason is the last part of the code: `api.add_resource(User, "/user/")`. The route has no placeholder for the name, so Flask cannot match `/user/Ann` to the `User` resource at all. After changing the route to `"/user/<string:name>"`, the same command returned Ann's record as JSON with status 200:

```json
{
    "name": "Ann",
    "age": 32,
    "occupation": "Doctor"
}
```

This works because Flask now passes "Ann" into `get()`, which loops through the list and returns the matching user.

**Question 3 – `w3m http://127.0.0.1:5000/user/Adam`**

After the fix, this returned `"User not found"` with status **404**. Adam is not in the list, so the loop in `get()` finds no match and the method falls through to its final `return` line. This is the correct behaviour for a REST API: 404 tells the client that the resource does not exist.

**Question 4 – What capability does the Flask library provide?**

Flask is a lightweight web framework. It provides the web server, receives HTTP requests and routes each URL to the right Python function. Flask-RESTful, built on top of it, maps the HTTP methods GET, POST, PUT and DELETE onto class methods, parses request arguments and turns Python dictionaries into JSON responses. Together they let a few dozen lines of Python act as a working web API.

**Security observations.** Since this module is about secure software, I also reviewed the code critically:

- `debug=True` turns on Flask's interactive debugger. If the server were reachable by others, the debugger could be used to run code on the machine, so it must never be used in production.
- There is no authentication, so anyone who can reach the API can create or delete users.
- The age and occupation are not validated, so any value is accepted.
- The data lives in a global list in memory, so it disappears when the server stops and could be corrupted by simultaneous requests.
- The traffic is not encrypted, because it uses HTTP rather than HTTPS.

These are exactly the kinds of weakness OWASP lists under broken access control and security misconfiguration (OWASP Foundation, 2021).

The corrected code is saved as [`code/unit5_api.py`](../code/unit5_api.py).

## Artefact 2: After microservices – a proposed next section for Velepucha and Flores (2023)

*Written as a section that could be added to the paper.*

### Beyond microservices: containers, orchestration, serverless and the edge

Microservices solved the problem of large, tightly coupled systems, but they created a new one: managing hundreds of small services. The next phase of evolution has largely been about handling that complexity.

**Containers and orchestration.** Containers package each service with everything it needs to run, so it behaves the same on a laptop and in production. Running thousands of them by hand is impossible, which led to orchestration platforms such as Kubernetes. Kubernetes grew out of Google's internal systems for scheduling, scaling and restarting services automatically (Burns et al., 2016), and it has become the standard way to run microservices today.

**Service mesh.** As services multiplied, the network between them became a risk of its own. A service mesh adds a layer that handles encryption, authentication and monitoring of service-to-service traffic, so developers do not have to build these into every service.

**Serverless computing.** Serverless, or Function-as-a-Service, goes further still: developers deploy individual functions, and the cloud provider runs and scales them only when they are called (Jonas et al., 2019). It reduces operational work, but it increases dependence on a single provider.

**Edge and fog computing.** Finally, computing is moving closer to where data is created. Fog computing places processing between IoT devices and the cloud, which reduces delay for systems such as connected vehicles and smart buildings (Bonomi et al., 2012).

**Security implications.** Each step spreads the system across more components, networks and owners, which makes the traditional network perimeter meaningless. This has driven the move to zero-trust architecture, in which no request is trusted simply because of where it comes from (Rose et al., 2020). It has also driven DevSecOps, in which security checks are automated in the build pipeline. Most of these technologies are open source, as Haff (2021) shows, so software supply-chain security has become one of the main challenges of this new phase.

**[ADD: one or two sentences on what your team discussed.]**

## Reflection

**What?** This week I built and tested a small REST API, found a fault in the code provided, and wrote about how architectures have evolved since microservices.

**So what?** The 404 for Ann was the most useful moment of the week. My first thought was that I had typed the command wrongly. Tracing the problem to a single missing route placeholder reminded me how much a small configuration detail matters, and how important it is to test with known-good data before trusting a result. Reviewing the same code for security was a second lesson: it worked once fixed, but it would have been unsafe to deploy. "It works" and "it is secure" are not the same thing. The reading on fog computing and IoT also made me think about my own field. As more equipment becomes connected, the access-control discipline I apply to servers and shared folders will have to extend to devices that were never designed with security in mind.

**Now what?** I will treat debug settings, missing authentication and unvalidated input as standard review items in any web code I write or approve. I want to explore zero-trust architecture and container security further, because they connect directly to my infrastructure work and to the direction the industry is moving.

## References

Bonomi, F., Milito, R., Zhu, J. and Addepalli, S. (2012) 'Fog computing and its role in the Internet of Things', in *Proceedings of the First Edition of the MCC Workshop on Mobile Cloud Computing*. New York: ACM, pp. 13–16.

Burns, B., Grant, B., Oppenheimer, D., Brewer, E. and Wilkes, J. (2016) 'Borg, Omega, and Kubernetes', *ACM Queue*, 14(1), pp. 70–93.

Haff, G. (2021) *How open source ate software*. 2nd edn. Berkeley, CA: Apress.

Jonas, E. et al. (2019) *Cloud programming simplified: a Berkeley view on serverless computing*. Technical Report UCB/EECS-2019-3. Berkeley, CA: University of California, Berkeley.

OWASP Foundation (2021) *OWASP Top 10:2021*. Available at: https://owasp.org/Top10/ (Accessed: 29 November 2026).

Rolfe, G., Freshwater, D. and Jasper, M. (2001) *Critical reflection for nursing and the helping professions: a user's guide*. Basingstoke: Palgrave Macmillan.

Rose, S., Borchert, O., Mitchell, S. and Connelly, S. (2020) *Zero trust architecture*. NIST Special Publication 800-207. Gaithersburg, MD: National Institute of Standards and Technology. Available at: https://doi.org/10.6028/NIST.SP.800-207 (Accessed: 29 November 2026).

Velepucha, V. and Flores, P. (2023) 'A survey on microservices architecture: principles, patterns and migration challenges', *IEEE Access*, 11, pp. 88339–88358.

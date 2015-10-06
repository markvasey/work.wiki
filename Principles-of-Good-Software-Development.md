# High-level Objectives

From a customer's perspective, good software should play a part in achieving the following for their business.

**Cheaper**
* Optimise Costs
* Optimise people
 * Prefer automation over expensive humans

**Smarter**
* Eliminate inefficiencies
* Simplify; reduce complexity
* Minimise operational overheads

**Better**
* Deliver what the customer needs
 * (business, stakeholders, clients etc)
 * Quality of service to customers is primary
* Minimise the need for [End-User Developed Applications](https://en.wikipedia.org/wiki/End-user_development)
 * In a large enterprise, proliferation of EUDAs can become a burden

# Principles

This article is opinion about principles of good software development. It is distinct from enterprise architecture. This [post](http://eapj.org/on-slippery-ice-20141101/) gives a good distinction of the two.
## Culture

* Embrace Agile
 * small teams, self-sufficient, driven by product visions, serving customers, that can change direction quickly
 * without tight coupling to the rest of the org / architecture
* Embrace DevOps
 * which means get rid of IT Support teams, get rid of Infrastructure teams
 * combine dev & ops as one
 * not through org or process, through culture and constant collaboration
* “Live Service” Culture
 * Prioritise fixing the live services over adding new features, delivering projects etc.
 * See: [From Agile to DevOps at Microsoft Developer Division](http://download.microsoft.com/download/7/3/F/73FD407C-ABCD-4599-90A6-90FFEDFBC9E1/From%20Agile%20to%20DevOps%20at%20Microsoft%20Developer%20Division.pdf)
* Incentivise teams to fix issues rather than work around them
 * If you “address” the issue but the solution is more complex, with more process, or more people, you’ve failed
* Use the [“5-why’s”](https://en.wikipedia.org/wiki/5_Whys)([six-sigma](https://en.wikipedia.org/wiki/Six_Sigma)) to properly understand an issue
 * Properly understand the actual low-level cause not just a symptom
* Federate architecture (enterprise/systems/data)
 * Prefer good culture, cross-team collaboration to ivory towers
 * Facilitate with good information sharing tools (best of breed wiki’s, best of breed CASE tools, open access to information)
* Embrace (internal) Open Source
 * If you build something useful, share your service with the community
 * which could be the world, or within your own organisation
* Think [LEAN](http://www.lean.org/WhatsLean/)

### People
* Hire good people
* Let them do their job
* Keep good people
 * Hire motivated, smart people and provide an environment for them to deliver properly
* Foster openness and evolution (via natural selection)
 * Enable the good people to collaborate, and innovate
 * Prefer incremental innovation (where good ideas/solutions survive) to big, preconceived solutions
* Take inspiration from the natural/'outside' world
 * Observe, learn, apply rather than trying to solve problems in isolation
* Don’t tolerate mediocrity
 * Proactively exit non-performers, annually

## Architecture

### Architectural Drivers
* Identify a simple architecture
 * If you can't express an idea simply, it probably isn't simple
 * Make it is as simple as possible, but not simpler
* Design for automation
* Consider scalability - up and down!
* Think about how cost effective it is (easy to understand, optimise)
* Focus bespoke engineering effort on differentiating services
 * Consider off-the-shelf products and re-use for routine services

### Architectural Principles

Think outside your company; look at what companies/individuals in the outside world do.

* Prefer open standards to proprietary inventions
* Prefer open source software to vendor lock-in
* Prefer established design patterns to one-off solutions
* Prefer ("real-time") API interfaces to ("batch-based") file interfaces
 * A message-bus can be an API
* Prefer collaboration and knowledge sharing to committees and process
* Prefer time-boxed focused spikes/prototypes/proof-of-concepts to debate
* Prefer delivery to presentation
* Prefer engineering diagrams and code to PowerPoint, Word etc
* Prefer evolution to revolution (less risky)
* Prefer feasible to utopian
* When integrating a software package into a proprietary stack, abstract...
 * Avoid vendor lock-in by abstracting the integration points
 * Allow for technology swap-outs in the future
 * Use the core functionality of the software package, not every feature
* Plan for operational monitoring early
 * expose run-time performance metrics
 * [KPIs](https://en.wikipedia.org/wiki/Performance_indicator) with [SLAs](https://en.wikipedia.org/wiki/Service-level_agreement) etc
 * eg to enable continuous monitoring of [STP](https://en.wikipedia.org/wiki/Straight-through_processing)

#### Architectural corollaries
* Don't fall into the trap of building vertical (asset specific) solutions
* Don't fall into the trap of building siloed (function specific) solutions
* Be aware of building a complex, siloed utopian architecture
* Try and validate the complexity of a design (solution) up-front
* Try and validate costs of a design (solution) up-front

### Enterprise Architecture Factorisation

There will be natural lines of demarcation within the processes that you are designing. Identify these demarcation lines. Use them to factor the problem space.

Proper factorisation enables convergence of similar functions and hence standardisation of otherwise separate solutions. Factorisation enables abstractions which in turn can enable decoupling.

A layered architecture based on tenets that do not change as the fast as the business, will be longer lasting.

* Consider layers:
 * Data persistence & caching services
 * Messaging infrastructure
 * Computation services
 * Workflow & orchestration
 * User interaction
 * ...
* Look for similarities and synergies
 * with a view to building cross-function, cross-asset services
 * Avoid clear duplication; try to re-use systems, services, components etc

[Example factorisation](Principles-of-Good-Software-Development-example-architecture-factorisation).

## Data

### Data Modelling

* Data are facts
* Facts should have keys ([identifier](https://en.wikipedia.org/wiki/Identifier))
* Facts should have a master source
* There can be many master sources, but only one master source for a given fact
* A fact should be [versioned](https://en.wikipedia.org/wiki/Version_control)
* The history of facts should be recorded
 * eg [bitemporal](https://en.wikipedia.org/wiki/Bitemporal_data), [tuple versioning](https://en.wikipedia.org/wiki/Tuple-versioning)

### Data Quality
* Perform [Root Cause Analysis](https://en.wikipedia.org/wiki/Root_cause_analysis) and fix data errors/inconsistencies at source
* Prefer prevention and proactive detection rather than allowing errors to propagate
* Enrichment of facts should be via the keys of the facts
* Minimise manual data adjustments and corrections; reduce operational overheads

#### Data Quality Corollaries
* A fact should have a single master source; there should be a single *version* of "the truth"
 * Reduce data duplication
 * Minimise the need for reconciliations
 * Where possible only amend data at its master source
 * Data "copies" can lead to bifurcation, divergence, staleness and the need for reconciliation
* Publish data from the master source once
 * Don't forward data
 * Don't pass data through intermediate systems
 * All functions across the organisation should use the same data source(s)
* Leverage consolidation of data (stores)
 * Fully realise the value of the data, and minimise the costs of owning/managing the data
 * Realise this via storing the truth once, without duplication or lossy copies

### Data Governance, Architecture and Documentation
* Metadata associated with Master sources should be documented and maintained
 * This governance could be called Data Architecture

### Data Legal, Regulatory and Control Concerns
* Data must take into account all applicable local legislation, statutory obligations and relevant company policies
* Data must abide by all relevant IT, audit, data secrecy and security policies 

Consider data obfuscation, for instance when publishing for example by copying from production to test.

## Software & Automation

* Optimise what you have
 * Prefer incremental improvement to new build / replace
 * Unless the 5-why’s and these rules clearly indicate build/buy is better
* Reduce complexity rather than building on it
* Automate processes rather than employing people to provide operational processing
* Use extensive comprehensive detailed system monitoring (hardware, software, data, workflows) tightly coupled with the DevOps team to fix issues quickly and effectively
 * Minimise/remove handovers, written SLAS, email, “over-the-fence” mentality
 * Codify all important metrics/MI/control rules/measures; don’t rely on people to interpret/escalate etc

### Testing
* Incorporate testing into development so that unit testing is standard
* Implement assurance tests (agreed with product owners, stakeholders etc)
* Automate testing
* Promote visibility and transparency of the test results data to all stakeholders

### Services
* Read [Jeff Bezos' mandate](http://apievangelist.com/2012/01/12/the-secret-to-amazons-success-internal-apis/)
* Use open-standards APIs
 * eg REST, SQL, ODBC, JDBC
* Provide fit-for-purpose APIs
 * eg Authentication, Authorisation, Enablement, Perimissions
 * eg CRUD, Query, Streaming
 * eg Transactions support
* Converge on common APIs (technologies, patterns)
 * where it makes sense, and in order to ease interoperability
 * but not at the expense of innovation or evolution

### Data Services
* Prefer enterprise strength technology solutions
 * For example, spreadsheets can rapidly get out of control
* Prefer shared services
 * For example, bifurcated and stale copies on email, can rapidly get out of control

#### Data Service Corollaries
* Data should be made available via quality services that meet organisational requirements
* Do not (force application teams to) store local copies or duplicate data
* Prefer application teams to obtain data from the master sources
 * at run-time, on-demand, as required, rather than caching locally

## [Buy vs Build](buy-vs-build)

Deserves a whole page to itself!

## Infrastructure (Hardware)

An outcome of good infrastructure management could be infrastructure flexibility that hides the complexity of the environment / organisation from as many developers as possible.

* Prefer cloud over managing and maintaining your own data centers / servers / infrastructure
* Prefer tools over manual processes/procedures
* Prefer scripts/code over documentation
* Prefer machines over people

### Infrastructure Corollaries
* A cloud provider may be cheaper than attempting to purchase, host and operate infrastructure internally
* A cloud provider may be more transparent
* Cloud infrastructure can be scaled up or down
* Users of cloud infrastructure may be positively motivated to manage their costs better, eg through simpler billing and hence accountability
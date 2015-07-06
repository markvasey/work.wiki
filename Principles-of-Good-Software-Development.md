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

## Culture

* Embrace Agile
 * small teams, self-sufficient, driven by product visions, serving customers, that can change direction quickly
 * without tight coupling to the rest of the org / architecture
* Embrace DevOps
 * which means get rid of IT Support teams, get rid of Infrastructure teams
 * combine dev & ops as one
 * not through org or process, through culture and constant collaboration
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
* When integrating a software package into a proprietary stack, abstract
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

### Enterprise Architecture Factorisation
* Consider layers:
 * Data services
 * Computation services
 * Workflow services
 * User interaction services
 * Collaboration services
 * ...
* Look for similarities and synergies
 * with a view to building cross-function, cross-asset services
 * Avoid clear duplication; try to re-use systems, services, components etc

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
* A fact should have a single master source
 * Reduce data duplication
 * Minimise the need for reconciliations
 * Where possible only amend data at its master source
 * Data "copies" can lead to bifurcation, divergence, staleness and the need for reconciliation
* Publish data to the master source once
 * Don't forward data
 * Don't pass data through intermediate systems
 * All functions across the organisation should use the same data source(s)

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

<a name="buy-vs-build"></a>
## Buy/Build

**Services, Software Packages and Building Software**

When it comes to composing a software system, there are a myriad ways of acquiring, integrating and running software.

In general, one could consider buying a *platform* over buying a *service*, prefer buying a service over buying software packages, and prefer buying *software packages* over *building software*.

Buying a vendor platform, typically involves paying a vendor to manage the software system for you. It may be ran on-site or off-site, but the vendor will manage it all for you. Your users just use the platform.

Vendor platforms and vendor services typically both entail paying an annual license for a period (years), and in return getting a *managed service*. 

Software offerings:
* Vendor Platform ([e.g. see: Gartner's Trading Platforms "magic quadrant"](https://www.gartner.com/doc/2949725/magic-quadrant-trading-platforms))
* [Vendor Service]([i.e. Cloud Computing](https://en.wikipedia.org/wiki/Cloud_computing))
* [Vendor software package](https://en.wikipedia.org/wiki/Independent_software_vendor)
* [Vendor software component](https://en.wikipedia.org/wiki/Third-party_software_component)

Another option is to buy a service, and integrate that service into your system.

Service offerings ([explained](http://apprenda.com/library/paas/iaas-paas-saas-explained-compared/)):
* [Platform-as-a-Service](https://en.wikipedia.org/wiki/Platform_as_a_service)
* [Software-as-a-Service](https://en.wikipedia.org/wiki/Software_as_a_service)
* [Storage-as-a-Service](https://en.wikipedia.org/wiki/Storage_as_a_service)
* [Compute-as-a-Service](https://451research.com/report-long?icid=933)
* [Infrastructure-as-a-Service](http://searchcloudcomputing.techtarget.com/definition/Infrastructure-as-a-Service-IaaS)

Beyond platforms and services, you can integrate a smaller scale vendor software package or some software (components) into your own system. Vendor software and components may incur an initial license (with perpetual rights to use) or an ongoing license fee.

All software has various aspects.

Software aspects:
* Free vs Paid
* Open Source vs Closed Source
* Open license vs Proprietary License

Some considerations:
* Initial cost
* Ongoing cost
* Support & Maintenance (including cost)
* Expected lifetime
* Features
* Infrastructure requirements
* Operational requirements (how is your operating model affected)
* Customisability (what can be customised)
* Evolvability requirements (what may need to be changed)
* Upgrade paths
* Cost of change
* Cost to switch (decommission, replace, vendor lock-in)
* Appetite to managing software development
* Regulatory constraints (eg off-site hosting of data, encryption)
* Service Level Agreements
* Contractual Rights
* Expertise required (in-house)

## Infrastructure (Hardware)

* Prefer cloud over managing and maintaining your own data centers / servers / infrastructure
* Prefer tools over manual processes/procedures
* Prefer scripts/code over documentation
* Prefer machines over people
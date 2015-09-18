# Example Architectural Factorisation

Consider the complete technology stack of a complex enterprise [line-of-business application](https://en.wikipedia.org/wiki/Line_of_business), for instance a [trading system](http://www.investopedia.com/university/tradingsystems/) that provides front-to-back services across the functions of an [investment bank](http://www.investopedia.com/terms/i/investmentbank.asp).

## A [Use Case](https://en.wikipedia.org/wiki/Use_case)

Consider a trading system where there is connectivity to market data sources, to exchanges, to customers through portals and other electronic channels, where there is automated pricing, algorithmic trading, dealing, books and records, risk management, settlement, regulatory reporting etcetera. ([Purely _illustrative_ example](http://www.ksvali.com/wp-content/uploads/2009/08/fixed_income_trading_system_architecture.pdf).)

### Factorisation

Considering only the technology stack, and looking for "natural lines of demarcation", you might consider the following:

* looking at data flows
* looking at technology capabilities
* considering separation of concerns

### Domains

Looking at such a technology stack through the above lenses, you might identify the following domains.
An _domain_ is defined as a foundational technology service, that is business agnostic, but atop which you can compose business applications. A domain is analogous to an [AWS platform service](http://aws.amazon.com/products).

Domains are conceptual groupings of technology functions. They provide a logical framework to reason about a systems architecture.

A domain may map one-to-one to an enterprise service, ie a physical instantiation of the function realised as an actual software service.

### Some Domains Definitions

Reduced to a one-dimensional list for brevity.


Domain       | Definition | Comments
------------ | ---------- | --------
Presentation | Graphical User Interfaces | Including real-time dashboards,and any third party GUIs such as Bloomberg, Reuters, EBS
Distribution | Data distribution & delivery | Internally and externally, including file copies, email, FTP etc.
Reporting    | Report production | Both automated and manual, high and low fidelity, batch and ad hoc.
API          | Service interfaces | Includes both asset and function specific interfaces. Eg structured data generation (eg interest rate curve curve/volatility surface building).
Workflow     | IT orchestration and automation of business processes.
Computation  | Computational processing. | Eg large data, high complexity calculations; valuation of deals portfolios, risk calculations. Analytical processing. Eg large data, low complexity calculations; time series processing.
Messaging    | Inter- and intra- application (including inter process) communications. | Typically enterprise wide. Asynchronous communication mechanisms. Includes “low latency”, peer-to-peer and broker based “queues”. Includes real-time data distribution / messaging – eg for market data. Message transformation is included in this domain also.
Storage      | Data storage, query and distribution. | Includes [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete), streaming, and caching.
Warehousing  | Standardised, normalised, long-term retention of key data. | Typically extracted from storage and transformed to the target representations.
Sourcing     | Data sourcing - cleansing, normalisation, aggregation, validation and ingestion. | For example Bloomberg instrument data.
Connectivity | Market connectivity | For Market Data, Trading, Post Trade and Clearing. Including [colocation](https://en.wikipedia.org/wiki/Colocation_centre).

### XaaS Domains

Another factorisation could be by "as-a-service" as follows:

Domain         | [XaaS](https://en.wikipedia.org/wiki/Cloud_computing)  | Example
-------------- | ----- | -------
Platform       | [PaaS](https://en.wikipedia.org/wiki/Platform_as_a_service)  | -
Application    | [SaaS](https://en.wikipedia.org/wiki/Software_as_a_service)  | -
Data           | [DaaS](https://en.wikipedia.org/wiki/Data_as_a_service)  | [json](http://json.org/), [POJO](https://en.wikipedia.org/wiki/Plain_Old_Java_Object)
Database       | [DBaaS](https://en.wikipedia.org/wiki/Cloud_database) | RDBMS, Document, Graph, Time-series...
Container      | [IaaS](https://en.wikipedia.org/wiki/Cloud_computing#Infrastructure_as_a_service_.28IaaS.29)  | [Docker](https://www.docker.com/whatisdocker), [Kubernetes](http://kubernetes.io/), [OpenShift](https://enterprise.openshift.com/)...
Monitoring     | IaaS  | Corvil, Geneos, Splunk...
Operating System | IaaS  | [RHEL](http://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)...
Virtualisation | IaaS  | [Hypervisor](https://en.wikipedia.org/wiki/Hypervisor)
Storage        | IaaS  | [SSD](https://en.wikipedia.org/wiki/Solid-state_drive)...
Hardware       | Iaas  | [HP G7/G8 Servers](http://www8.hp.com/uk/en/products/proliant-servers/product-detail.html?oid=5177957)
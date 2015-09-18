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

### Some Domains Definitions

Domain       | Definition | Comments
------------ | ---------- | --------
Presentation | Graphical User Interfaces | Including real-time dashboards,and any third party GUIs such as Bloomberg, Reuters, EBS

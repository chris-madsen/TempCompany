# TempCompany glossary

> **How to read this document.** Definitions of participants, organisations, agents and delivery models. This is the language of the domain, not a list of technologies.
>
> **Language:** English · [Russian edition](../../RU/docs/GLOSSARY.md) · [Acronyms](ABBREVIATIONS.md).
>
> Statuses, exercise facts, hypotheses, calculations and technical constraints are preserved. Links to testable requirements point to the corresponding specification sections.

A short shared vocabulary for the fictional TempCompany product. This document contains only **domain concepts**, not database, cloud or queue decisions.

## Product and participants

**Organisation (tenant):** a corporate customer or isolated user space whose data must not overlap with other organisations' data.  
_Do not confuse with_: a user; a separate server; a compute-resource rental model.

**User:** a person whose work activity is recorded by the product and for whom reports may be generated.  
_Do not confuse with_: an organisation; an installed desktop agent.

**Desktop agent:** software installed on a user's computer that collects permitted information about work activity and sends it to the server.  
_Do not confuse with_: a background server-side worker.

**Activity event:** a single record of user activity, such as an open window, URL or action timing.  
_Do not confuse with_: an HTTP request; a data batch.

**Event batch:** a collection of activity events sent by a desktop agent during one synchronisation.  
_Do not confuse with_: an individual event; a report.

**Activity report:** a presentation of a user's accumulated and categorised events for a selected period.  
_Do not confuse with_: raw event history.

**AI report:** an activity report containing textual analysis or a summary generated with the assistance of an external LLM.  
_Do not confuse with_: the act of accepting an event.

## Product delivery models

**Boxed delivery (on-prem):** installation of TempCore and its storage on a corporate customer's infrastructure, operated by the customer.

**Hosted B2B:** a product edition whose infrastructure is operated by TempCompany and used by corporate customers as a service.

**B2C freemium:** a planned product offering for individual users and small teams, with a limited free tier and a subscription; specific prices have not yet been defined.

**Hosted B2B pilot:** a limited launch of the hosted edition for selected companies before expansion to a mass audience.

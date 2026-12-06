---
url: https://cunderwood.dev/2026/12/06/the-modern-marketing-implementation-process/
date_fetched: 2026-12-06
---

Back in the early 2010s, digital analytics was ‘easy’. Want to run advertising? Slap a Google Analytics or Ads tag on the site to measure conversion, check the reporting as needed and you were largely good to go.

However, in 2026, this process looks a lot different.  Let’s assume you have a website that needs a new analytics tag, marketing tag or something like that.  What *should* a modern process look like?  Well, if the system collects personal data (and most do) it **should** look something like the process outlined in this blog post.  A process that is dramatically different risks being in non-compliance with the various laws enacted over the past decade.

**Note**:  A given businesses specific scenario will change on a case by case basis.  Discussion with legal counsel knowledgeable about data privacy is advised as the exact requirements will vary both by which States / Regions are in play, as well as which industry verticals are involved.  This document seeks to be able to act as a good starting point for discussions with legal, privacy or security professionals.

## Risk Assessment

Over the last several years a slate of data privacy laws have entered into enforcement.  The first stop on this effort to enhance tracking is to conduct a Risk Assessment **prior to** collecting and processing the data.  What this looks like varies from region to region, but this is a documented assessment of the potential risks to the end user and a list of controls to be added to protect that data.  

It should be noted that some regions, such as California and Colorado are **very** specific to what goes into these assessments. These assessments may require input from several business groups, such as Security, Privacy, Legal and Marketing.  The assessments may have to be handed over to the relevant authorities on short turnaround and should accurately reflect the risks of the collection and processing.

California in particular is of note, as this risk process requires C-Level executive attestation to the State as of 2028 that this process is in fact happening and is of the required detail expected by the State of California.

Once the assessment is complete – it should be signed off by a Business Representative (as opposed to a developer or lawyer). This calls into scope document management and digital signature considerations to the overall effort.

## Procurement

Procurement is the process of selecting a vendor for purchase.  While it can be *very tempting* to just grab a pixel off the internet and install it – this should be avoided as it exposes the business to immense legal risk..

### Third Party Risk Assessment

Data Privacy laws increasingly now require an active Third Party Risk Management process to be in place **prior** to sending data to a vendor.   This process involves both a security review as well as a data privacy review and has to consist of *at least* (as defined by Delaware) * *a questionnaire answered by the vendor and a review of their policies and compliance efforts such as PCI-DSS, SOC 2 Type II or ISO Standards.  Typically this assessment should occur prior to contracting as findings by the assessment may be able to be addressed via contracting.

It should be noted that some vendors will lack all the required documentation, and this would present a heightened risk in the event of non-compliance to the business because things like Cyber Insurance payouts are predicated on meeting certain baselines. If the vendors a business chooses to employ can’t meet those standards the business may find the insurance vendor deny the claim in the event of an incident.

These assessments may have to be furnished upon request to the authorities and should be of sufficient detail. California in particular is of note, as this risk process requires C-Level executive attestation to the State as of 2028 that this process is in fact happening and is of the required detail expected by the State of California.

### Data Processing Agreement

Every State privacy law requires the business to enter into a contract with the vendor prior to data collection. The exact clauses in these agreements vary, but discuss things like who is the data controller, the data processor, processing terms, data retention terms and international data transfer considerations.

States have been known to request contracts for review and fine companies that either lack the documents, or have them without the required clauses.

### Other documents

Other documents may be material to procurement, such as Master Service Agreements (MSAs), Statements of Work (SoWs) and Service Level Agreements (SLAs). These will likely require legal review and in the case of SLAs may also require Security and Engineering sign off

### Artificial Intelligence

If the solution uses Artificial Intelligence – additional laws and controls may be pulled into scope. For example, a business may need to do model bias testing and maintain documentation during the operation of the solution.

## Implementation

Implementation is the process where the external vendor is added to the site, app or other existing system. There are several considerations that need addressing as part of the implementation process.

### Consent Management

One of the easiest things to overlook is Consent Management. Depending on region, industry and the specific data collected it may be required to operate a Consent Management solution that the new vendor has to integrate with.

What this looks like from vendor to vendor varies. Generally however the site would prevent data from flowing downstream to the vendor if the user declines to consent or revokes previously established consent. On a technical level this may mean the vendor’s tag does not fire.

Having a working consent manager is one of the easiest to check things that may indicate the company is not in compliance with laws and regulations. It is critical that the vendor solution (if required) properly interacts with the consent management platform.

### Global Privacy Control

Roughly half of the States with privacy laws require that sites acknowledge browser level opt out signals such as the Global Privacy Control. The specifics of how this works vary State to State – but this is also easy to test. California in particular has been known to enforce for lack of a working Global Privacy Control integration. It should be decided how the new vendor behaves when presented with such a signal.

### Client vs Server Tagging and configuration

The process that gets the most attention generally speaking also has multiple decision points. Should tagging be client or server side? What attribution are we attempting? What’s the lookback window?

Generally speaking client side tagging is easier to add, but is more susceptible to breaking in unexpected ways as browsers continue to enhance their privacy controls. Special controls may need to be added to prevent a special class of attack known as a supply chain attack (see below).

Server Side tagging is often more stable, but it is often more difficult technically to install and configure. This process commonly requires a developer familiar with cloud technology and vendor APIs. It also may not be viable on certain kinds of web architectures.

Depending on the vendor, laws and countries involved data localization requirements may be important. The vendor may have to be configured in specific ways to comply with the laws in play and the terms of the agreed upon data processing agreement.

Special considerations also need to be addressed. Does measurement occur between more than one platform? Multiple domains? Multiple services? Is this an omnichannel play that the site and a mobile app need to have the same understanding of the user? This “how” of the measurement can take a lot of time and configuration work given the modern state of how the Internet works.

### Data Mapping

Commonly implied by data privacy laws and explicitly required by Minnesota developing and maintaining an inventory of the personal data collected and the related systems may be legally required. It should be documented in detail. Authorities may request a copy of this inventory on demand and given the amount of effort to generate the inventory it is better to do it on your own timeline, rather than the timeline mandated by an Attorney General.

This process is inclusive of things like which data fields are in scope, table schemas, server hosting locations and a host of other data that may be required by law in regard to the collection and processing of personal data.

### Security Considerations

Every State (and several sector) privacy law required the establishment and operation of a modern Security program when dealing with personal or otherwise protected data. California goes so far as to require external audits of this program annually and requires the C-Level executive responsible for security to attest to the State that the program both exists and functions properly beginning in 2028.

What this looks like for marketing typically is partially informed by the technical implementation. However it can be expected that the following discussion points (at minimum) may become relevant:

- User identity access management (inclusive of things like Multi-Factor Authentication)
- Vendor integration into Identity Systems such as Entra or Google Cloud Identity.
- User Group Access Levels (for Role Based Access Controls).
- API Key secret management (for some vendors)
- Content Security Policy and Subresource Integrity work to protect against supply chain attacks from the vendor being compromised (such as recently happened to Optimizely).
- Static and Dynamic code analysis for server based components.
- SQL Injection mitigation.
- Field level encryption / hashing of data may prevent a disclosable data breach scenario. There are more than 50 different Data Breach laws. Having the proper level of encryption is critical to prevent mandatory reporting. Note: A business may be required to report for other reasons such as privacy laws, or sectoral laws. A company may have to file with the SEC if publicly traded.

### Data Subject Access Process

Now that a business has collected the data, it needs to be able to fulfill obligations for user rights (commonly referred to as DSARs – Data Subject Access Request). Which rights are afforded to users vary by region. Common rights include disclosure of data held, deletion of data on hand and opting out of the sale of data.

Implementation with the vendor ensures the vendor complies with these obligations. If the business got a DSAR request – the existing DSAR process in use by the business now needs to inform the vendor accordingly and the vendor needs to comply with-in the timeframe outlined by contract.

### DROP (and related processes)

If the business or the vendor is a data broker (as defined by law, requirements vary) they may have to comply with the slate of Data Broker laws such as California’s DELETE Act, and the related DROP program.

These laws may require systematic removal of personal data for people who opt-out of having their data shared. This may require both the business and the vendor to maintain a suppression list to prevent the user’s data from re-entering the system. It should be well understood and documented how the vendor complies with such processes.

Compliance with this process will likely be determined by external audit (current requirements are under discussion).

### Notices

Different States have various requirements – but all of them require a Privacy Notice be made available to the user detailing the data collected, how it is shared and how users may exercise their rights. Some States require additional disclosures in some scenarios. Further some vendors require specific clauses be added to the site’s privacy notice- such as with Youtube’s API terms. Implementation will need to address these considerations at the same time as the technical work so that all aspects of the implementation go live at the same time.

The privacy notice is an easily checked item for enforcement bodies. It must be maintained and updated as material changes to the data collection operations of the business evolve and new laws are adopted.

## Post Implementation Activities

Assuming the business did everything above – it can now begin using the new vendor for the intended purpose – such as analytic or attribution reporting.  Periodic review of the vendor should occur *at least* annually, or in a timely manner (as defined by law) when a material change to the vendor or data being collected occur.  Additionally monitoring of the vendor should occur on a regular basis – particularly for things such as security notices.

## Conclusion

It should be clear from the fact it took me over four pages to describe this process at a **high level** that the effort for installing a new vendor pixel **will take time**.  As the number of business stakeholders increases that time could turn from hours to months. However a process like the one above will assist in protecting the business from non-compliance, boost consumer trust and should the unfortunate happen, potentially reduce expected fines and /or increase the likelihood of insurance payout.

## Be First to Comment

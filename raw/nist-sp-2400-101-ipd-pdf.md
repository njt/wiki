---
url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.2400-101.ipd.pdf
date_fetched: 2026-12-13
---

SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026



SI Risk Management Framework 2.0: Initial Public Draft
December 9, 2026
  Notes for Reviewers: Call for comments and contributions

  The SI Risk Management Framework
  This initial public draft of the NIST Super Intelligence Risk Management Framework version 2.0
  (SI RMF, or Framework 2.0) updates the AI RMF version 1.0 (AI RMF, or Framework 1.0) which
  was released in January 2023. The Framework 2.0 has been updated as SI technology,
  understanding, and approaches to SI trustworthiness and uses of SI have changed, and reflects and
  incorporates the community feedback received since the release of the Framework 1.0. The
  Framework 2.0 also directly responds to the 2025 White House AI Action Plan.

  The Framework 2.0 is intended to be a voluntary and flexible resource for organizations to manage
  risks in the design, development, use, and evaluation of SI products, services, and systems.
  Voluntary resources such as the Framework 2.0 may be adopted by organizations to meet or
  enhance goals and reinforce organizational values. As a flexible resource, the Framework 2.0 is
  intended to be adopted, in whole or in part, in accordance with an organization’s needs.

  The Framework 1.0 has been widely used by organizations, and the update to the Framework 2.0
  reflects extensive community feedback and lessons learned applying the Framework 1.0. Updates
  to the Framework 2.0 core functions, categories, and subcategories are intended to be backwards
  compatible with mappings (e.g., crosswalks) and applications (e.g., SI RMF Profiles). NIST intends
  to continue its engagement with stakeholders to keep the Framework up to date with SI trends and
  reflect experience based on the use of the SI RMF.

  Part 1 of the Framework 2.0 establishes the foundation for SI risk management by aligning key
  concepts and terminology with widely accepted risk management principles. The risk management
  functions described in Part 2, the SI RMF Core, are based on these concepts and terms. Part 1
  further depicts how organizational roles contribute to SI risk management at various stages of an SI
  system’s design, development, and use (SI lifecycle). Lastly, Part 1 defines the concept of
  trustworthiness and outlines the characteristics of trustworthy SI systems.

  Part 2 describes a practical approach to applying the SI risk management concepts and
  trustworthiness characteristics presented in Part 1. The “Core” of the Framework is comprised of
  four iterative functions which organizations can apply (linearly or in part) to address the risks of SI
  systems in practice.

  NIST welcomes feedback on this draft to inform further development of the final version of the SI
  RMF 2.0. Please send comments via email with the subject line “Public Comment on SI RMF
  2.0 IPD” to SIframework@nist.gov by February 8, 2027. All comments received by NIST will
  be made publicly available, so personal or sensitive information should not be included.
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026




                                                                   NIST SP 2400-101.IPD




            Super Intelligence Risk Management
                       Framework (SI RMF 2.0)
                              Initial Public Draft

                                                 This publication is available free of charge from:
                                                 https://doi.org/10.6028/NIST.SP.2400-101.ipd
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026



                                                          NIST SP 2400-101.IPD



               Super Intelligence Risk Management
                          Framework (SI RMF 2.0)
                                                                    Initial Public Draft




  On September 29th, 2026, the Executive
  Order on Inaugurating the Era of Super
  Intelligence directed executive agencies
  to update use of “artificial intelligence”
  to “super intelligence.” This document is                                            December 2026
  the successor to the Artificial Intelligence
  Risk Management Framework (AI RMF)
  version 1.0.




                                                                            U.S. Department of Commerce
                                                                             Howard W. Lutnick, Secretary

                                                            National Institute of Standards and Technology
                Arvind Raman, NIST Director and Under Secretary of Commerce for Standards and Technology
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


    Certain commercial entities, equipment, or materials may be identified in this document in order to describe
    an experimental procedure or concept adequately. Such identification is not intended to imply
    recommendation or endorsement by the National Institute of Standards and Technology, nor is it intended to
    imply that the entities, materials, or equipment are necessarily the best available for the purpose.


    This document was created with the assistance of Google Gemini (various versions). Gemini was used to
    brainstorm ideas, critique writing, and suggest wording in accordance with the authors’ instructions. All
    content has been reviewed and verified by the authors.




    Update Schedule and Versions

    The Super Intelligence Risk Management Framework (SI RMF) is intended to be a living document.

    NIST will review the content and usefulness of the Framework 2.0 regularly to determine if an update is
    appropriate; a review with formal input from the SI community is expected to take place no later than 2028.
    Changes may be made in the interim. The current version is properly referred to as “SI RMF 2.0 Initial Public
    Draft.”
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026



                                        Table of Contents
    Introduction                                                          7
    Background on the AI RMF 1.0                                          8
    Part 1: Foundational Information                                      9
        1. Framing SI Risk Management                                     9
            1.1. Understanding and Addressing Impacts and Risks           9
            1.2. Risk Tolerance                                           10
            1.3. Risk Prioritization                                      10
            1.4. Organizational Integration and Management of Risk        11
            1.5. Challenges for SI Risk Management                        11
        2. SI Lifecycle and Roles of SI Actors                            13
        3. Characteristics of Trustworthy SI                              17
            3.1. Valid and Reliable                                       17
            3.2. Safe                                                     18
            3.3. Secure and Resilient                                     19
            3.4. Accountable and Transparent                              19
            3.5. Explainable and Interpretable                            20
            3.6. Privacy-Enhanced                                         21
            3.7. Fair                                                     21
            3.8. Accurate with Systematic Error Managed                   22
    Part 2: SI RMF Core                                                   23
        4. SI RMF Core Functions, Categories, and Subcategories           25
            4.1. Govern                                                   26
            4.2. Map                                                      28
            4.3. Measure                                                  31
            4.4. Manage                                                   33
    Appendix A: Description of SI Actor Tasks from Figure 1 and Table 1   36
    Appendix B: How SI Risks Differ from Traditional Software Risks       39
    Appendix C: SI Risk Management and Human-SI Interaction               40
    Appendix D: Attributes of the SI RMF                                  42
    Appendix E: SI RMF Profiles                                           43
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


                                  List of Tables


    Table 1: SI Actors throughout the SI lifecycle stages              16
    Table 2: Categories and subcategories for the GOVERN function      27
    Table 3: Categories and subcategories for the MAP function         29
    Table 4: Categories and subcategories for the MEASURE function     31
    Table 5: Categories and subcategories for the MANAGE function      34


                                    List of Figures


    Figure 1: SI System Lifecycle, Dimensions, and Actors              13
    Figure 2: Characteristics of Trustworthy SI Systems                17
    Figure 3: SI RMF Core Functions                                    25
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026




    Introduction
    As directed by the July 2025 White House AI Action Plan, the National Institute of
    Standards and Technology (NIST) has updated the Artificial Intelligence Risk
    Management Framework 1.0 (AI RMF 1.0, or Framework 1.0) to the Super Intelligence
    Risk Management Framework 2.0 (SI RMF 2.0, or Framework 2.0) to ensure technical
    accuracy, incorporate community feedback about the experience of using this work, and to
    promote the adoption of super intelligence (SI) systems.

    The deployment of SI technology offers an unprecedented opportunity to uplift
    productivity across all enterprise sectors. To realize this potential, effective SI governance
    is essential. As organizations adopt SI in ways that may have never been imagined,
    operational models must adapt to leverage SI capabilities seamlessly. To this end,
    Framework 2.0 has been updated to accelerate enterprise adoption of SI, maximizing the
    realization of SI value and driving sustained SI innovation.

    Released at a critical inflection point in 2023, Framework 1.0 established the definitive
    foundation for enterprise SI governance. The rapid emergence of SI tools capable of
    content generation has transformed how we live and ushered in the dawn of a new age.
    Launched at a pivotal moment for SI innovation and developed in close coordination with
    the SI community, the framework now serves as the essential common language for
    unlocking the full potential of SI and securing the United States’ leadership in the field.


        The term SI system refers to a machine-based system that can, for a given set of defined
        objectives, make predictions, recommendations, or decisions influencing real or virtual
        environments. SI systems use machine- and human-based inputs to: (a) perceive real and
        virtual environments; (b) abstract such perceptions into models through analysis in an
        automated manner; and (c) use model inference to formulate options for information or
        action (adapted from the National AI Initiative Act of 2020).




    Evidenced by widespread adoption across all sectors, Framework 1.0 demonstrated how
    voluntary, non-prescriptive risk management can spur innovation. SI capabilities such as
    advanced simulation, language generation, and automated decision-making are advancing
    rapidly, driving scientific discovery and reshaping the global economy. The United States
    leads the world with a flexible, risk-based methodology that promotes innovation and
    interoperability while avoiding rigid compliance and regulatory fragmentation.

    This work is intended to be adopted in whole or in part, allowing organizations to tailor its
    application to their specific needs, reinforce corporate values, and innovate in an
    increasingly competitive marketplace. The Framework and related resources will continue
    to be updated based on priority research at NIST, advancements in SI technology,
    measurements, evaluations, international standards, and community feedback.
                                                                                             Page 7
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


    Background on the AI RMF 1.0
    The National Artificial Intelligence Initiative Act of 2020 (P.L. 116-283) directs NIST to
      “develop and periodically update…a voluntary risk management framework for
      trustworthy artificial intelligence systems. The framework shall –
    1) Identify and provide standards, guidelines, best practices, methodologies, procedures
        and processes for –
        (A) developing trustworthy artificial intelligence systems,
        (B) assessing the trustworthiness of artificial intelligence systems, and
        (C) mitigating risks from artificial intelligence systems;
    2) establish common definitions and characteristics for aspects of trustworthiness,
        including explainability, transparency, safety, privacy, security, robustness, fairness,
        bias, ethics, validation, verification, interpretability, and other properties related to
        artificial intelligence systems that are common across all sectors;
    3) provide case studies of framework implementation;
    4) align with international standards, as appropriate;
    5) incorporate voluntary consensus standards and industry best practices; and
    6) not prescribe or otherwise require the use of specific information or communications
        technology products or services.”

    The development of the Framework 1.0 was aligned to the National Security Commission
    on Artificial Intelligence recommendations, and the Plan for Federal Engagement in
    Developing Technical Standards and Related Tools. It was developed in open collaboration
    with stakeholders in the private sector, public sector, and academia who submitted
    responses to formal Requests for Information. Additionally, NIST hosted three widely
    attended workshops, released a concept paper and two drafts of the document, held
    discussions at multiple public forums, and conducted its own research and development.




                                                                                           Page 8
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026




    Part 1: Foundational Information
    Part 1 of the SI RMF establishes the foundation for SI risk management by aligning key
    concepts and terminology with widely accepted risk management principles. The risk
    management functions described in Part 2, the SI RMF Core, are based on these concepts
    and terms.

    Part 1 describes how traditional risk management approaches can be considered in SI
    contexts and introduces common challenges for SI risk management. This part further
    depicts how organizational roles contribute to SI risk management at various stages of an
    SI system’s design, development, and use. Lastly, Part 1 defines the concept of
    trustworthiness and outlines the characteristics of trustworthy SI systems. These
    characteristics can be used to evaluate SI benefits and risks, including tradeoffs in different
    contexts of use.


    1.    Framing SI Risk Management
    This section aligns traditional risk terminology to make it easier for organizations to
    integrate SI risk management activities into existing enterprise risk management
    practices. Each of the foundational risk management concepts described in this section is
    adapted in the SI RMF Core (Part 2) to reflect the contextual nature of SI deployments.

    SI risk management involves identifying and managing risks to make SI systems more
    trustworthy, reliable, and beneficial. SI risk cannot be evaluated in the abstract – it requires
    a contextual understanding of an SI system’s use including domain (e.g., healthcare,
    finance, transportation); setting or environment in which it is deployed (administrative,
    operational); degree of autonomy (decision support, autonomous); and/or the SI actors who
    are involved.

    SI systems present unique risks and have implications for existing information technology
    risks, such as privacy (e.g., training datasets), security (e.g., system confidentiality, integrity,
    and availability), and underlying software and hardware quality. Integrating SI risk
    management with existing enterprise risk management concepts and approaches as
    described below avoids duplication, ensures consistency, and maximizes use of risk
    management resources.

    1.1   Understanding and Addressing Impacts and Risks
    Use of the SI RMF promotes the organizational capacity to track, measure, and respond to
    the real-world outcomes or impacts of SI systems. An impact can be positive, negative, or
    both (adapted from ISO 31000:2018). Positive impacts may be referred to as benefits, while
    the probability of a negative outcome may be referred to as a risk.


                                                                                                Page 9
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026




      “Risk management refers to coordinated activities to direct and control an organization
      with regard to risk” (Source: ISO 31000:2018).

    Risks are evaluated as a function of 1) the magnitude of the negative impact, or harm, that
    would arise if the event were to occur; and 2) the likelihood of occurrence (Adapted from:
    OMB Circular A-130:2016). Collectively, these concepts form the foundation for
    organizational approaches to SI risk management, including risk tolerance, risk
    prioritization, and integration of SI risk management within existing organizational
    functions.

    In the context of the SI RMF, risk likewise refers to an event or outcome that has some
    probability of occurring along with negative impacts of an associated magnitude or degree.
    Similarly, risk can refer to a composite measure of the probabilities and magnitudes of one
    or more individual risks.

    While risk management practices often focus on mitigating negative impacts, the SI RMF
    takes a more holistic approach, addressing potential negative impacts while also identifying
    opportunities to maximize the benefits of SI systems. Rather than relying on a one-size-
    fits-all approach or treating all risks the same, the SI RMF considers the potential impacts
    of SI systems according to an organization's overall goals, values, and available risk
    management resources.

    1.2   Risk Tolerance

    Risk tolerance is a regular component of enterprise risk management and refers to the
    readiness to bear risk to achieve certain objectives. Risk tolerance associated with SI
    systems is highly contextual and specific to applications and use cases, and different
    organizations may have varied risk tolerances due to their priorities and resources. Risk
    tolerance can be influenced by legal or regulatory requirements (adapted from: ISO
    GUIDE 73) and is likely to change over time as SI systems, policies, and considerations
    evolve.

    1.3   Risk Prioritization
    Attempting to eliminate risk entirely can be counterproductive because not all incidents and
    failures can be predicted or avoided. Unrealistic expectations about risk may lead
    organizations to allocate resources in a manner that is inefficient, impractical, or ultimately
    stifles innovation.
    Risk prioritization is a risk management process in which the severity and urgency of
    potential risks are ordered in accordance with organizational risk tolerance and priorities
    (e.g., goals, values, available resources). Applying the SI RMF helps organizations to
    evaluate the magnitude and likelihood of SI system risks to support risk prioritization.
    Understanding different types and categories of SI risks can likewise help with risk
                                                                                           Page 10
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


    prioritization.
    For example, an imminent risk is likely to arise under certain operational conditions in the
    near term, potentially requiring prompt mitigation. A critical risk typically has a low
    probability of occurring but an unacceptably high probability of causing irreversible harm.
    Residual risks are risks that may remain even after controls and mitigations are applied.
    These risks reflect the gap between an organization’s ideal risk posture and what can be
    achieved given practical constraints. Organizations may document residual risks to ensure
    that they are understood and monitored over time.

    1.4    Organizational Integration and Management of Risk

    A primary benefit of adopting the SI RMF is the development of an organizational capacity
    to identify, measure, and manage SI risks. With the SI RMF, organizations can identify
    and evaluate SI impacts according to their specific risk tolerance, priorities (e.g., core
    values, goals), and organizational capabilities (e.g., specialized expertise, resources).

    The purpose of integrating SI risk management into established enterprise risk management
    functions is to align SI initiatives with broader organizational priorities and leverage
    existing risk management approaches. This integration is strengthened through formal
    accountability mechanisms (e.g., assigning roles and responsibilities for determining risk
    tolerance and prioritization, establishing and maintaining documentation, implementing
    controls, and monitoring performance). Together, these approaches cultivate professional
    responsibility, enabling organizations to consider the benefits and risks of SI systems
    according to their needs.

          ISO/IEC 42001 states "The organization shall determine the external and internal
          issues that are relevant to its purpose and that affect its ability to achieve the
          intended result(s) of its AI Management System." ISO/IEC defines “professional
          responsibility” as an approach to carrying out organizational practices that “aims
          to ensure that professionals who design, develop, deploy or use AI systems and
          applications or AI-based products or systems, recognize their unique position to
          exert influence on people, society, and the future of AI” (ISO/IEC TR 24368:2022).


    Organizations may also consider their unique domain, discipline, sector, or professional
    requirements when considering SI impacts and risks. For example, some sectors or
    industries may have established definitions for harm or requirements for documentation,
    reporting, and disclosure. Risk management may also depend on existing guidelines for
    specific applications and use cases. These considerations can also interact with the
    application of existing practices in other risk domains (e.g., cybersecurity, privacy, safety).

    1.5    Challenges for SI Risk Management
    Traditional IT systems are designed to produce consistent outcomes. SI system outcomes
    can vary in unpredictable ways based on changes in input data, probabilistic internal

                                                                                            Page 11
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


    processes, deployment contexts, or other factors. The application of traditional IT risk
    management approaches may not provide the necessary level of assurance (e.g., point-in-
    time system accreditation) to account for these dynamics. Examples of challenges for SI
    risk management include:

        •   Novel risks: Existing risk management practices may not adequately account for
            new risks that occur after deployment, particularly regarding rapidly changing SI
            systems or deployment contexts. Organizational risk management can be enhanced
            by identifying and tracking new risks and considering techniques for their
            measurement and management.

        •   Lack of availability and applicability of reliable metrics: A metric is a
            quantitative measure of the degree to which a system, component, or process
            possesses a given attribute (ISO 24765:2017). There is not yet a consensus on
            robust and verifiable metrics for measuring SI system risks in many deployment
            settings. Some common SI metrics may be oversimplified, lack critical nuance, or
            fail to account for differences in context and use. Moreover, the risk metrics and
            methodologies used by organizations that design or develop SI systems may not
            align with those used by organizations that deploy or operate such systems.

        •   Understanding risk at different stages of an SI system’s lifecycle: Measuring
            risk at different stages in the SI lifecycle may yield different results. For example,
            some risks may only become apparent after deployment, or immediately before
            system retirement. Different actors will also have different risk perspectives and
            prioritization criteria. For instance, an SI model developer’s perspective may differ
            from that of an organization that is deploying the model for a specific use case.

        •   Understanding risk in real-world settings: Risks that emerge in operational
            settings may differ from those that can be measured in a controlled environment
            prior to deployment (e.g., simulation).

        •   Opaqueness of SI systems: The internal decision-making processes of SI systems
            may be particularly complex or opaque to humans. Insufficient transparency or
            documentation in the design, development, or deployment of an SI system can
            reduce interpretability and can make measuring risk difficult.

        •   Comparison to human baselines: Managing the risks of SI systems that are
            intended to augment or replace human activity requires baselines for comparison
            that are sometimes unavailable. It may also be difficult to compare the outcomes of
            complex or qualitative tasks.

        •   Uncertainty related to third-party software, hardware, and data: While third-
            party data or systems can accelerate research and development and facilitate
            technology transition, they may also complicate risk management. Risk may be
            inherent in third-party hardware, data, or software, and can also emerge from how
            these third-party inputs are used or applied.

                                                                                           Page 12
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026




    2.    The SI Lifecycle and Roles of SI Actors
    This section defines the SI lifecycle used in the SI RMF and identifies relevant SI actors
    who may contribute to SI risk management through their respective roles. Mapping
    specific organizational roles to risk management functions enables alignment of resources
    with risk management objectives. This lifecycle also emphasizes the central role of Test,
    Evaluation, Verification, and Validation (TEVV) throughout the SI lifecycle.




    Fig. 1. SI System Lifecycle, Dimensions, and Actors. Impacts of an SI system inform risk
    management within the SI lifecycle through TEVV. (The SI lifecycle classification is based on an
    OECD taxonomy.)

    Figure 1 depicts a NIST-modified version of the SI system lifecycle based on a
    classification developed by the Organization for Economic Co-operation and Development
    (OECD). It displays the stages and activities involved in the design, development,
    deployment, and operation of an SI system, including TEVV and system impacts. The
    outermost ring of the SI lifecycle outlines the lifecycle stages of an SI system:

         1. PLAN AND DESIGN: Establish the purpose, scope, and requirements of the SI
            system, including intended use cases, relevant SI actor needs, and risk
                                                                                             Page 13
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


            considerations. This phase sets the foundation for all subsequent development
            decisions.

        2. COLLECT AND PROCESS DATA: Identify, gather, and prepare the data
           necessary to train or operate the SI system, including validation, cleaning, and
           documentation of data provenance and quality.

        3. BUILD OR USE: Develop or select the algorithms, models, or systems best suited
           to the defined objectives of the SI system, encompassing training, configuration,
           and initial performance evaluation.

        4. DEPLOY: Transition the SI system into operational environments through
           piloting, compatibility testing with legacy systems, or regulatory compliance
           reviews. Manage organizational change to ensure effective integration and evaluate
           user experiences.

        5. OPERATE AND MONITOR: Sustain ongoing SI system performance through
           monitoring, incident tracking, and periodic evaluation to detect drift, emerging
           risks, or changes in the operational environment.

    While some organizations may implement SI risk management comprehensively across all
    the lifecycle stages, others may focus their efforts on the specific stages of the lifecycle
    relevant to their SI use. For instance, model developers may prioritize the PLAN AND
    DESIGN and BUILD stages, while enterprises may focus SI risk management on the USE
    and OPERATE AND MONITOR stages.

    While the lifecycle stages (the outer ring) follow a procedural sequence, the SI system
    dimensions (the second ring) represent the technologies and operational environment –
    such as data, models, and application context – that can be managed throughout every stage
    of the lifecycle. While the system dimensions apply across the lifecycle, Figure 1 offers a
    visualization for how they can be mapped sequentially to optimize risk management
    activities as they progress from design to operation:

        1. APPLICATION CONTEXT: The system’s purpose, operational environment,
           affected stakeholders, and constraints (e.g., technical, legal, financial).

        2. DATA AND INPUT: The information on which the system relies, including how
           the system’s data is sourced and processed.

        3. SI MODEL: The system’s architecture and design (e.g., for some models this
           includes parameters and weights).

        4. TASK AND OUTPUT: The system’s outputs, results, and impacts.

    Continuous TEVV processes, shown in the third ring in Figure 1, inform risk management
    by providing ongoing measurements of SI system performance and real-world impacts.
    TEVV allows for both mid-course remediation and post-hoc risk management. Performed
    regularly, TEVV tasks can help organizations anticipate impacts and assess and track
                                                                                         Page 14
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


    emerging risks.

    There are multiple opportunities for enhancing contextual awareness throughout the SI
    system lifecycle. For example, stakeholders can inform TEVV processes to facilitate more
    realistic evaluations, and subject-matter experts can work with product and deployment
    teams to align TEVV parameters with specific requirements and deployment conditions.
    As outlined in OMB Memorandum 25-21, public consultation (e.g., with end users) can
    provide useful input on considering both the positive and negative impacts of an SI system
    and its related use cases.

    Finally, SI system impacts are at the center of the SI lifecycle in Figure 1. Impacts serve
    as the primary driver for SI risk management activities. By placing impacts at the center,
    the SI RMF emphasizes that TEVV processes are essential to measure and manage the
    positive and negative effects of an SI system across all SI lifecycle dimensions and stages.

    Together, consideration of the SI lifecycle stages, system dimensions, TEVV, and impacts
    promote an understanding of how SI actors influence SI risk management activities.
    Representative SI actors are described in Table 1 (see Appendix A for detailed descriptions
    of SI actor tasks). Collectively, SI actors may:

        • provide context for potential and actual impacts;
        • establish organizational approaches and guidelines for SI risk management;
        • designate boundaries for SI operation (e.g., technical, societal, legal, ethical); and
        • make decisions on how to maximize the benefits and minimize the risks of using SI.

    SI actors participate in the lifecycle stages across the SI system dimensions – performing
    or managing the design, development, deployment, evaluation, and use of SI systems, and
    driving SI risk management efforts. SI actors form the primary audience for the SI RMF.




                                                                                         Page 15
SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026




                                                                       Page 16
            SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026




3.     Characteristics of Trustworthy SI
This section explains the characteristics that make SI systems trustworthy (as defined in
the National AI Initiative Act of 2020). Understanding and considering these
characteristics helps organizations evaluate whether a specific SI system or application is
appropriate for a given context, making the characteristics central to the practices laid out
in Part 2. The relative importance of these characteristics varies by organization, use case,
and deployment environment, and not every characteristic will apply to every situation.

     Organizations may prioritize and implement the SI trustworthiness characteristics
     to varying degrees based on the specific use case, risk tolerance, and deployment
     environment of an SI system.

Trustworthiness characteristics interact with and influence one another, and are considered
alongside associated benefits, risks, and costs in accordance with an organization's risk
tolerance and objectives. Evaluating these tradeoffs is inherent to SI risk management: a
highly accurate system that lacks explainability, for instance, may be acceptable in one
context and undesirable in another. Ultimately, decisions to commission or deploy an SI
system should be grounded in a contextual assessment of these characteristics and informed
by relevant stakeholders (i.e., from the SI lifecycle perspective).




Fig. 2. Characteristics of trustworthy SI systems. Trustworthiness characteristics are inter-
related and involve tradeoffs depending on the context in which SI systems are used.


3.1    Valid and Reliable

Reliability is the “ability of an item to perform as required, without failure, for a given time
interval, under given conditions” (ISO/IEC TS 7723:2022). A reliable SI system is one
that performs as intended under the conditions of its expected use over a given period – up
to, and including, the entire lifetime of the system. Whereas reliability describes the
performance of an SI system under its expected use conditions, robustness (or
generalizability) describes the “ability of a system to maintain its level of performance
under a variety of circumstances” (ISO/IEC TS 5723:2022). SI system robustness refers to
                                                                                          Page 17
                 SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026



the capacity of an SI system to maintain adequate performance, and under a broad set of
conditions, including those not initially anticipated.

Validation is the “confirmation, through the provision of objective evidence, that the
requirements for a specific intended use or application have been fulfilled” (ISO
9000:2015). Validation processes can be used to determine the extent to which SI products
are able to perform as intended under various conditions and to meet user needs while
avoiding negative outcomes. Validation processes can be applied to all components of an
SI system, including software and hardware, and can address a system’s concept, design,
content, and predictive power (see IEEE Std 1012-2024).

Validation processes that reflect realistic usage conditions most effectively support the
deployment of reliable and robust SI systems. Post-deployment, SI systems can be further
validated through testing or monitoring to confirm that they continue to perform as
intended throughout the SI lifecycle. In some cases, human intervention may be required
to detect or correct errors in an SI system. Additionally, organizations often define
validation processes with an awareness that technology failures vary in impact; specifying
SI validation processes for different risk tolerances can assist in minimizing potential
negative impacts.

The terms validation and verification are sometimes defined synonymously in descriptions
of system evaluation (e.g., NIST SP 800-160v1r1 from ISO 9000: 2015). These terms are
also often used in conjunction with each other as in the concept of TEVV.

3.2       Safe

A safe SI system is one that does not pose an undue risk of negative impacts when deployed
(e.g., see ISO/IEC TS 5723:2022). Safety issues can vary significantly depending on the
end-user of a product or system, the integrity of control mechanisms, and the context in
which a product or system is used (see ISO/IEC Guide 51:2014 – Safety aspects). Safety
considerations and risk management steps are especially important for deployed SI systems
that pose potential risks of physical harm, cascading or widespread negative impacts (e.g.,
system-wide failures, ecosystem degradation), or risk of negative impacts that are difficult
or impossible to reverse.

Different types of safety risks may require tailored SI risk management approaches based
on the intended use, the criticality of potential risks, and predetermined acceptable levels
of risk. Specific activities can help ensure the safe operation of SI systems, including:

      •    identifying and communicating the system’s intended use and operating limits;
      •    checking design against prior use, including any failures;
      •    changing the system’s design or operating characteristics to enhance safety features;
      •    testing realistic usage before release;
      •    applying safeguards to constrain behavior that may exceed pre-set risk tolerances;
      •    ensuring redundancy for critical components;
                                                                                        Page 18
              SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026



      •    monitoring the system and maintaining the ability for rapid intervention; and
      •    planning incident responses and contingency plans.

The safety of SI systems should be considered throughout the SI lifecycle, from design to
retirement.

3.3       Secure and Resilient

SI systems are secure if they can maintain confidentiality, integrity, and availability
through protection mechanisms that prevent unauthorized access and use (e.g., data
poisoning, theft of intellectual property through SI system endpoints). Guidelines in the
NIST Cybersecurity Framework 2.0, NIST Risk Management Framework, NIST AI 100-
2e2025: Adversarial Machine Learning Taxonomy, and NIST SP 800-218A: Secure
Software Development Practices for Generative AI and Dual-Use Foundation Models are
among those that are applicable.

SI systems may be said to be resilient if they can withstand unexpected adverse events
(e.g., adversarial use) or changes in their environment while maintaining their functions
and structure. This includes graceful degradation to help prevent cascading effects when
necessary (Adapted from: ISO/IEC TS 5723:2022). Resilience relates to robustness but
goes beyond the ability of an SI system to function in a broad set of contexts to also
encompass its resistance to adversarial use, abuse, or misuse.

SI system security typically involves technical safeguards, governance controls, and
oversight. For example, to better manage risks, agentic SI systems may be designed with
clear scope constraints, traceable logging, and comprehensive permission controls (e.g.,
identity management, least-privilege design) to prevent unauthorized decision-making and
enhance resistance to adversarial use.

3.4       Accountable and Transparent

SI systems are considered to be accountable when organizations (a) proactively implement
policies and processes that support the appropriate application of SI systems, and (b)
monitor and document their adherence to those policies and safeguards (see OMB M-25-
21, E.O. 13960, ISO/IEC 42001: 2023). Organizations can enhance SI accountability by
establishing governance structures which facilitate the implementation and oversight of
trustworthy SI practices (e.g., see ISO/IEC TS 5723: 2022) and assigning roles and
responsibilities to appropriate personnel.

Transparency is the degree to which information about an SI system and its output is
available to individuals who interact with the system (e.g., see ISO/IEC TS 5723: 2022).
Documentation related to SI systems is a key element of transparency that can help
individuals assess whether the system’s design and implementation align with user needs
and organizational governance requirements. Documentation can provide an array of
information, including characterization of the training data and algorithmic methodology,
TEVV results, system monitoring plans, and the SI actors involved. Transparency
                                                                                       Page 19
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026



measures can also enhance human-SI interactions and workflows. For example, clear and
actionable notifications can help human operators better anticipate and respond to SI
system vulnerabilities or adverse outcomes.

Organizations implementing transparency measures may consider potential impacts of
implementation, including the resources required, impacts on SI systems, and security and
privacy considerations. For example, transparency measures may erode safeguards on
proprietary information, and security and privacy. In addition, because training data may
be subject to intellectual property statutes, individuals handling the data can support risk
management by maintaining awareness of organizational policies and applicable laws and
regulations.

When acquiring or using third-party SI systems, improved transparency contributes to –
and may be essential to – risk management efforts and trustworthiness. Third parties can
provide user instructions, model documentation, testing and validation results, traceability
or monitoring applications, product roadmaps, or other tools to enhance the transparency
of provided systems.

3.5   Explainable and Interpretable

An SI system is explainable if developers or deployers can logically or mathematically
understand how it functions. An SI system is interpretable if end users can understand how
its outputs can be used for their applications. Explainability can answer the question of how
a system produced an output or determination. Interpretability can answer the question of
what an output means to the user in the deployment environment. (See NISTIR 8312: Four
Principles of Explainable Artificial Intelligence and NISTIR 8367: Psychological
Foundations of Explainability and Interpretability in Artificial Intelligence).

Enhancing explainability and interpretability addresses the concern that risks can come
from an inability to make sense of, or contextualize, SI systems or their output. For
example, an SI system that is more explainable can be debugged, monitored, and audited
more easily than a less explainable system. Similarly, greater interpretability in an SI
system enables users to apply the SI system output correctly for their specific needs.
Together, explainability and interpretability provide deeper insights into an SI system’s
functionality, trustworthiness, and potential impacts.

Risk from a lack of explainability may be managed by describing how SI systems function,
with detailed descriptions tailored to system developers and technicians. Risk to
interpretability can be addressed by communicating, through instructions, user interfaces,
visualizations, or similar approaches, why SI system outputs are important to user
applications.

In the SI RMF, explainability and interpretability also support accountability and
transparency (see Section 3.4). If humans can understand a system’s choices and
mechanisms, they can respond appropriately to failures and demonstrate responsible
governance, thereby enhancing the SI system’s overall trustworthiness.
                                                                                      Page 20
              SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026



3.6       Privacy-Enhanced

Privacy-enhanced SI systems can increase trustworthiness by protecting personally
identifiable and/or sensitive data throughout the SI lifecycle. (See The NIST Privacy
Framework: A Tool for Improving Privacy through Enterprise Risk Management.) The
extent to which specific technical features are employed to promote privacy depends on
organization policies and applicable regulations. Enhancing privacy in SI systems may
involve:

      •    anonymizing direct and indirect identifiers;
      •    only collecting data for required use cases and/or resources;
      •    obtaining consent to use data;
      •    accommodating data deletion and correction requests;
      •    offering opt-out or redress for automated decision-making; and
      •    limiting the retention of stored data.

Privacy-enhancing technologies (PETs) can support privacy in SI systems, including many
of those provided in the NIST Privacy Engineering Collaboration Space’s list of
disassociability tools. Privacy-related considerations may also affect the security and
transparency of SI systems and call for tradeoffs with other trustworthiness characteristics.


3.7 Fair

A fair SI system produces consistent outputs that are neutral and uninfluenced by favoritism
or unlawful discrimination. The factors that impact fairness can vary depending on how an SI
system is used. Organizations’ risk management efforts may consider these variations.

Some SI-related concerns that may amount to unfair treatment include: unauthorized means or
measures of collecting, processing, or disclosing personal or protected data, or SI processes
that exhibit favoritism, unlawful discrimination, or fail to provide required accommodations
or error correction processes (adapted from ISO/IEC TR 24368:2022, The Americans with
Disabilities Act (ADA), and the Equal Credit Opportunity Act (ECOA)).

Data integrity, error correction, and resilience to bias propagation are foundational to a fair SI
system. Organizations determine the implementation of relevant technical safeguards based on
their unique mission and priorities. For example, algorithmic approaches can test performance
across representative customer segments and prevent the amplification or distortion of patterns
due to repeated errors across datasets. Continuous monitoring may ensure that outputs remain
factually consistent by detecting and mitigating data drift over time.

Organizations may also need to consider non-technical elements that are critical for
maintaining long-term trustworthiness, such as compliance with statutes (e.g., ADA, ECOA),
stakeholder expectations, and alignment with current standards and best practices.


                                                                                       Page 21
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026



3.8 Accurate, with Systematic Error Managed

Accuracy is defined as the “closeness of results of observations, computations, or estimates to
the true values” (adapted from ISO/IEC TS 5723:2022). In practice, inaccuracy reflects two
sources of error: random error (i.e., an unpredictable variation in results) and systematic error
(i.e., a consistent deviation from correct values). Systematic error is also known as bias (see
ISO 3534-1:2006, Statistics – Vocabulary and symbols).

Accuracy measurements are enhanced when conducted on clearly defined, realistic test
datasets representative of expected use conditions. Such measurements can help organizations
verify before deployment that their SI systems will work well in practice.

Accuracy measurements can detect systematic errors, or biases, in an SI system’s outputs.
Detection and mitigation may also merit attention earlier in the SI lifecycle. In particular,
training datasets may over- or underrepresent certain data populations or conditions relative to
operational settings, leading to systematic errors in the resulting model. For example, a model
trained on historical electricity consumption that does not include peak usage may
systematically underestimate future demand. Not all data imbalances or even systematic errors
are necessarily harmful or need to be addressed, but they may affect other trustworthiness
characteristics such as reliability or validity. Organizations that build or deploy SI systems
should therefore consider the impact of such issues on other trustworthiness characteristics at
every stage of the SI lifecycle (see ISO/IEC 42001:2023(E), Artificial intelligence –
Management system).




                                                                                      Page 22
            SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


Part 2: SI RMF Core
Part 2 describes a practical approach to applying the SI risk management concepts and
trustworthiness characteristics presented in Part 1. The “Core” of the SI RMF is comprised
of four iterative functions which organizations can apply (linearly or in part) to address the
risks of SI systems in practice, leading to:

  •     improved awareness of the relationships and tradeoffs among trustworthiness
        characteristics, including approaches that consider community and organizational
        dynamics, human behavior, and SI risks;
  •     clear processes for making go/no-go system commissioning and deployment
        decisions;
  •     policies, practices, and procedures for improving organizational accountability and
        transparency related to SI systems;
  •     enhanced organizational culture that considers both the benefits of innovation and the
        identification and management of SI risks;
  •     better information sharing within and across organizations about risks, decision-
        making processes, responsibilities, common pitfalls, measurement practices, and
        approaches for continuous improvement;
  •     greater contextual knowledge for increased awareness of downstream risks;
  •     strengthened engagement with interested parties and relevant SI actors; and
  •     improved ability to measure SI system performance and risks.

The four Core functions of the SI RMF are further segmented into categories and
subcategories, with detailed descriptions of the activities and intended outcomes within
each core function. Like the trustworthiness characteristics, the SI RMF Core is intended
to be applied in a risk-based manner: not all functions, categories, and subcategories will
apply to all organizations or SI systems. Core functions and intended outcomes are
summarized below:

      GOVERN: Foundational          function    that   describes approaches for    overseeing
      organizational use of SI.

      Function Outcomes: The development of goals, risk tolerances, policies, roles,
      responsibilities, and documentation which establish an oversight structure that includes
      communication channels and incentives for managing SI risk.

      MAP: Describes how organizations understand the essential aspects of SI system risks,
      including the intended use, constraints, and positive and negative impacts of SI
      systems.

      Function Outcomes: SI risk assessments that address the entire SI lifecycle and align
      with organizational priorities.

                                                                                       Page 23
      SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

MEASURE: Describes establishment of methods and metrics for informing how an SI
system behaves relative to expectations and risk tolerance, including rigorous testing,
formal validation, documentation, and continuous monitoring.

Function Outcomes: Measurements of SI system trustworthiness which are driven by
an organizational understanding of what to measure, how to measure it, and how to
interpret the results.

MANAGE: Describes how organizations respond to SI system issues, including
informed decision-making, prioritization, resource allocation, addressing negative
impacts, and communication with stakeholders.

Function Outcomes: SI risk management actions that are informed by sufficiently
rigorous methods and metrics, and align with organizational expectations and goals.




                                                                                Page 24
           SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026



4. SI RMF Core Functions, Categories, and Subcategories
This section describes the SI RMF’s Core, which consists of a continuous governance
process of mapping, measuring, and managing, as illustrated in Figure 3. The Core is
composed of four functions: GOVERN, MAP, MEASURE, and MANAGE. Each of
these high-level functions is broken down into categories and subcategories. Categories and
subcategories describe specific SI risk management actions and outcomes.

Like the trustworthiness characteristics, the SI RMF Core functions are intended to be
applied in a continuous and timely manner that accounts for an organization’s specific risk
tolerance, priorities, resources, and capabilities. Additionally, where risk levels are
unknown or elevated, actors outside of the organization may help identify potential impacts
to further inform SI risk management.




Fig. 3. SI RMF Core functions. SI risk management activities at their highest level can be
divided into functions to govern, map, measure, and manage SI risks. GOVERN is intended to be
a foundational cross-cutting function to inform and support the other three functions.




                                                                                        Page 25
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


   Users of the SI RMF may address Core functions based on their resources,
   capabilities, and needs. Some organizations may choose to select from among the
   categories and subcategories; others may choose and have the capacity to apply all
   categories and subcategories. Assuming a governance structure is in place,
   functions may be performed in any order across the SI lifecycle as deemed to add
   value by a user of the SI RMF. Building upon the outcomes in GOVERN, most
   users of the SI RMF would start with the MAP function and continue to
   MEASURE or MANAGE. However users integrate the functions, the process
   should be iterative, with cross-referencing between functions as necessary. Some
   categories and subcategories contain elements that apply to multiple Core
   functions, and some category or subcategory results enable subsequent risk
   management outcomes.


The SI RMF Core and the SI Lifecycle

While core SI risk management activities can occur throughout the SI lifecycle, functions
often align more closely with stages of the SI lifecycle:

   • PLAN AND DESIGN: mapping SI risks;
   • COLLECT AND PROCESS DATA: mapping and measuring SI risks;
   • BUILD OR USE: measuring and managing SI risks;
   • DEPLOY: managing risks; and
   • OPERATE AND MONITOR: managing and mapping SI risks.

As the cross-cutting foundation for SI risk management, the GOVERN function establishes
the structures and oversight necessary to manage SI risks throughout the SI lifecycle stages.

4.1 Govern
The GOVERN function informs how organizations oversee SI risks and establish a culture
that promotes SI risk management. This includes documenting processes and procedures for
achieving specific outcomes, allocating resources, and assessing potential impacts.
Additionally, the GOVERN function aligns SI system lifecycle stages and dimensions with
organizational competencies and enables compliance for third-party system integration.
Senior leadership oversee the overarching governance policies that direct how the technical
and operational aspects of SI risk management are implemented within an organization.
Policies and documentation developed in the GOVERN function are intended to enhance
transparency, improve human review processes, and ensure accountability.

The GOVERN function’s categories and subcategories (see Table 2) describe various
actions to take according to organizational needs. The relevance and application of
subcategories, actions, or outcomes may vary depending on the specific SI deployment and
its lifecycle stage. Continuous execution and refinement of the GOVERN
                                                                                      Page 26
               SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

   function supports the long-term effectiveness of organizational SI risk management.

                  Table 2: Categories and subcategories for the GOVERN function.

GOVERN 1: Establishing SI policies and processes: Organizational policies and procedures
related to the mapping, measuring, and managing of SI risks are established or updated,
transparent, and implemented.
GOVERN 1.1: Legal and regulatory: Applicable legal and regulatory requirements are understood,
documented, and considered as part of organizational SI risk management.
GOVERN 1.2: Defining trustworthy SI policies: Organizational polices are developed using the SI
trustworthiness characteristics (see Section 3).
GOVERN 1.3: Establishing risk management processes: Specific processes are established to determine
the scale of risk management activities needed based on organizational risk tolerance (see Section 1.2).

GOVERN 1.4: Establishing transparency and documentation processes: Documentation processes and
controls are implemented to ensure SI risk management is sufficiently transparent in accordance with
organizational risk priorities (see Section 1.3).
GOVERN 1.5: Establishing monitoring and review processes: Roles are defined and processes are in
place for the continuous monitoring and periodic review of SI risk outcomes. (see Section 1.4).
GOVERN 1.6: Building the SI inventory: An inventory of SI systems is maintained, and resources are
allocated according to organizational risk priorities (see Section 1.3).
GOVERN 1.7: Establishing decommissioning processes: Processes and procedures are in place to retire
or take SI systems offline without exceeding organizational risk tolerance (see Section 1.2).


GOVERN 2: Defining roles and responsibilities: Accountability structures ensure personnel are
empowered, responsible, and trained to map, measure, and manage SI risks.
GOVERN 2.1: Establishing roles and responsibilities: Defined roles, responsibilities, and
communication channels for SI risk management are established or updated and disseminated across the
organization (see Section 3.4).
GOVERN 2.2: Training for SI risk management: Procedures are in place for personnel and external
partners to receive organization-defined SI risk training that aligns their duties with organizational SI
risk management priorities (see Section 1.3).
GOVERN 2.3: Accountability of executive leadership: Procedures enable executive leadership to
provide oversight and accountability for high-level decisions regarding SI system risks.



GOVERN 3: Building an SI risk management workforce: Cross-functional expertise, accessibility
requirements, and broad SI actor input are integrated in the mapping, measuring, and managing
of SI risks.
GOVERN 3.1: Leveraging organizational perspectives: Risk-related decision making is informed by a
team possessing an end-to-end SI lifecycle view, applicable skills, and technical expertise (see Section 2
and Table 1).



                                                                                                  Page 27
              SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

GOVERN 3.2: Defining human-SI configuration: Policies define and differentiate roles and
responsibilities for human-SI configurations and the oversight of SI systems.


GOVERN 4: Promoting a risk-aware culture: Policies, procedures, and methods are established,
updated, and sustained as part of organizational SI risk management practices.
GOVERN 4.1: Establishing a risk-aware culture: Critical thinking and a risk-aware mindset are fostered
by policies and procedures throughout the SI lifecycle (see Section 1.4).
GOVERN 4.2: Documenting impact: Methods are in place to track the risks and potential impacts of SI
technology (see Section 3.4) to inform SI risk assessments (see MAP 5).
GOVERN 4.3: Establishing SI incident response and information-sharing processes: Monitoring
systems, methods, and communication protocols are established to identify and classify impacts, and
report SI system performance to relevant parties (see Section 3.1).

GOVERN 5: Establishing stakeholder engagement processes: Processes are in place for
engagement with relevant SI actors throughout the SI lifecycle.
GOVERN 5.1: Creating stakeholder engagement processes: Organizational policies and practices are in
place to solicit feedback from relevant stakeholders regarding an SI system’s potential impacts in
accordance with organizational risk tolerance (see Section 1.2).
GOVERN 5.2: Ensuring stakeholder engagement: Procedures enable the adjudication, prioritization, and
incorporation of relevant stakeholder feedback into the design and/or implementation of an SI system.


GOVERN 6: Establishing third-party risk management for the SI system: Policies and procedures
are in place to address SI risks related to third-party products (algorithms and data) and other
supply chain vulnerabilities.
GOVERN 6.1: Establishing third-party risk management processes: Protocols are established to bridge
transparency gaps in third-party components, perform TEVV on external products, and safeguard
proprietary data.
GOVERN 6.2: Establishing contingency plans for critical third parties: Specific response processes are
in place to mitigate failures or security incidents originating from third-party data or SI systems as
required.

   4.2 Map

   The MAP function promotes a lifecycle view of SI risk management that helps
   organizations better understand the risks associated with SI in particular deployment
   contexts. Because the SI lifecycle consists of many interdependent SI actors and activities
   (see Figure 1), individual SI actors – such as designers or end users – may lack the
   perspective to manage SI risks holistically. For example, early decisions regarding the
   purpose of an SI system (often performed by SI system designers) can alter its behavior.
   However, later variations in deployment settings (often shaped by end users), can shift the
   real-world impacts of an SI system.

   The level of engagement with SI actors to obtain this lifecycle view may vary and is based
   on the risk level of a particular SI system, the makeup of the organization, and
                                                                                             Page 28
               SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

   organizational priorities and goals. An SI lifecycle view can further help organizations by:

       • improving the organizational capacity for understanding deployment contexts for SI
         systems;
       • checking the organization’s assumptions about how an SI system could be used and
         implications of using the system outside of the intended context of an SI system;
       • identifying positive and beneficial uses of SI systems;
       • improving understanding of limitations in SI and machine learning processes;
       • identifying constraints in real-world applications that may lead to negative impacts;
       • identifying known and foreseeable negative impacts related to the intended use of
         SI systems; and
       • anticipating risks of the use of SI systems beyond intended use.

   After completing the MAP function, SI RMF users should have sufficient contextual
   knowledge about SI system impacts to inform an initial decision about whether to design,
   develop, deploy, or use an SI system. Organizations may then choose to utilize the
   MEASURE and MANAGE functions along with policies and procedures (under the
   GOVERN function) to assist in SI risk management efforts. It is beneficial to continue to
   apply the MAP function to SI systems throughout the SI lifecycle as context, capabilities,
   and potential positive and negative impacts evolve.
                   Table 3: Categories and subcategories for the MAP function.


MAP 1: Understanding the operating context: The SI system’s deployment context is understood
or re-evaluated, defined, and documented.
MAP 1.1: Defining operating context: The system's purpose, operating and legal context, and user
expectations are established. Typical considerations include: range of user expectations; impacts and
risks across the SI lifecycle; assumptions and limitations; and available performance and risk measures
(e.g., TEVV, system metrics).
MAP 1.2: Incorporating operating context expertise: Those involved in SI work have the necessary
expertise (e.g., technical and domain knowledge) and bring an array of competencies for establishing
context.
MAP 1.3: Defining mission and goals: The organization’s mission and goals for SI systems are
established (e.g., purpose, scope, and intended outcomes).
MAP 1.4: Defining SI business value: The business value or utility of the SI system within the context of
SI system use is defined (or re-evaluated for existing systems).
MAP 1.5: Documenting risk tolerances: Formal determination of specific organizational risk tolerances
(see Section 1.2) as they relate to the SI system are made.
MAP 1.6: Defining and communicating user requirements: System requirements are defined that
incorporate (as applicable) human behavior, organizational dynamics, and end user protections in the
context of SI risks (e.g., “the system shall respect the privacy of its users”).




                                                                                              Page 29
               SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

MAP 2: Understanding the SI system: Categorization of the SI system’s tasks, technical
methodologies, and oversight requirements is performed and documented.
MAP 2.1: Defining SI system task and methodology: A technical description is completed for the SI
system’s intended tasks, the methods/algorithms used to achieve them, and any known constraints.
MAP 2.2: Defining SI system utility and oversight needs: The SI system’s knowledge boundaries
(limits) and the specific protocols for human-in-the-loop oversight and decision-making are specified.
MAP 2.3: Applying scientific methodologies: Scientific integrity and TEVV considerations are
identified, including those related to experimental design, data collection and selection (e.g., availability,
representativeness, suitability), system trustworthiness, and measurement integrity (e.g., construct
validity).

MAP 3: Understanding costs, benefits, and readiness: SI capabilities, targeted usage, and goals,
are benchmarked against expected benefits and potential costs (monetary and non-monetary).
MAP 3.1: Understanding benefits: The potential benefits of an SI system’s functionality and
performance gains are identified to support organizational cost-benefit analysis.
MAP 3.2: Understanding costs: The potential costs (e.g., financial, reputational, social) resulting from an
SI system’s loss of functionality or trustworthiness are examined and recorded.
MAP 3.3: Documenting application scope of the SI system: A targeted application scope is specified
based on the system’s capability, established context, and SI system categorization.
MAP 3.4: Defining operator proficiency: Relevant technical standards and certifications are identified to
support operator and practitioner proficiency in SI system performance and trustworthiness.
MAP 3.5: Establishing human oversight processes: Processes for human oversight tailored to the
application scope of the SI system are established in alignment with organizational priorities from the
GOVERN function.

MAP 4: Understanding SI system components: Component-level impacts of the SI system,
including third-party software and data are incorporated into SI system view.
MAP 4.1: Understanding SI component-level risks: An organizational approach for understanding the
risks of SI system components (e.g., models, data, benchmarks, tools) is followed, including third-party
dependencies and intellectual property infringement risks.
MAP 4.2: Establish risk controls for SI system components: A registry is established for internal risk
controls that can mitigate risks from both proprietary and third-party SI components and technologies.

MAP 5: Understanding SI system impacts: SI risk assessments to evaluate the likelihood and
severity of potential impacts are conducted and recorded.
MAP 5.1: Identifying risk likelihood and impacts: The nature, probability, and severity of potential
impacts are identified and mapped (e.g. through a risk assessment matrix – see NIST SP 800-30),
informed by historical data, incident reports, and stakeholder feedback. This mapping supports
organizational risk measurement and management (see Section 1.2 and 1.3). (See also GOVERN 4.2).
MAP 5.2: Collecting feedback on SI system impacts: Stakeholder engagement is conducted to capture
and integrate feedback about positive, negative, and unanticipated impacts of the SI system.


                                                                                                   Page 30
               SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


4.3 Measure

   The MEASURE function employs quantitative, qualitative, or mixed-method tools,
   techniques, and methodologies to analyze, assess, benchmark, and monitor SI risk. The
   MEASURE function can be used to test systems before deployment and regularly while
   in operation.

   Measuring SI risks includes selecting approaches to evaluate trustworthy characteristics, SI
   impacts, and how humans interact with SI systems. Processes developed or adopted in the
   MEASURE function include rigorous software testing and performance assessment
   methodologies with associated measures of uncertainty, comparisons to performance
   benchmarks, and reporting and documentation of results. Processes for independent review
   of SI systems and testing methodologies can improve the effectiveness of testing.

   SI system context and risks identified in the MAP function direct TEVV considerations in
   the MEASURE function, resulting in a traceable, data-driven basis for actions under the
   MANAGE function. These actions may include recalibration, impact mitigation, or
   removal of the system from development, production, or use, as well as a range of
   compensating, detective, deterrent, directive, and/or recovery controls.

   Completion of the MEASURE function results in TEVV processes which track SI system
   performance and impacts. New types of measurement may need to be developed to meet
   organizational needs, and not all existing measurement methodologies are appropriate for
   all systems. The degree to which each measurement type provides unique and meaningful
   information to the assessment of SI risks should be considered. It is beneficial to continue
   to apply the MEASURE function to SI systems throughout the SI lifecycle as knowledge,
   methodologies, risks, and impacts evolve.

               Table 4: Categories and subcategories for the MEASURE function.

MEASURE 1: Methods and metrics: Appropriate methods and metrics for measuring SI-related
risks are identified, documented, prioritized, and applied to the SI system.
MEASURE 1.1: Selecting and prioritizing measurements: Metrics and measurement approaches for risks
identified in the MAP function (see Section 4.2) are prioritized and selected for implementation, starting
with the most significant SI risks, in accordance with organizational risk tolerance (see Section 1.2) and
risk prioritization (see Section 1.3). Any risks or trustworthiness characteristics that cannot be measured
are recorded.
MEASURE 1.2: Continuously improving measurement: A recurring assessment and update cycle for
metrics and measurement approaches is periodically conducted in accordance with organizational risk
tolerance (see Section 1.2) incorporating real-world error reports and newly discovered impacts.
MEASURE 1.3: External assessment of measurement approaches: Regular validation of measurement
approaches is conducted by internal experts (not involved in the development) and/or independent
assessors, including consultation with domain experts and impacted stakeholders.



                                                                                                Page 31
               SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

MEASURE 2: Evaluating SI systems: SI systems are evaluated for trustworthiness characteristics
based on organizational risk tolerance (see Section 1.2).
MEASURE 2.1: Documenting measurement approaches: Test sets, metrics, and details about the tools
used during TEVV are recorded.
MEASURE 2.2: SI system evaluations involving human subjects: Evaluations involving human subjects
meet applicable requirements (e.g., human subject protection) and utilize representative populations.
MEASURE 2.3: Ensuring realistic measurement: SI system performance and/or assurance criteria are
measured under conditions that are similar to the deployment settings.
MEASURE 2.4: Monitoring deployed SI systems: The functionality and behavior of the SI system and
its components (see MAP 4) are monitored when in production (see Section 4.2).
MEASURE 2.5: Measuring validity and reliability: The SI system is shown to be valid and reliable (see
Section 3.1). Known limitations of the generalizability beyond the conditions under which the
technology was developed are recorded.
MEASURE 2.6: Measuring safety: The SI system is evaluated for safety (see Section 3.2), and its
residual risk does not exceed the organizational risk tolerance. The SI system can fail safely (within
organizational risk tolerance), particularly if made to operate beyond its knowledge limits. Safety metrics
reflect system reliability and robustness, real-time monitoring, and response times for SI system failures.
MEASURE 2.7: Measuring security and resiliency: The SI system is evaluated for security and
resilience (see Section 3.3) to ensure the SI system’s ability to withstand attacks and maintain function
under stressful or adversarial conditions meets organizational requirements.
MEASURE 2.8: Measuring accountability and transparency: The SI system is evaluated for risks
associated with accountability and transparency (see Section 3.4) to ensure organization adherence to
required policies and applicable regulations (see GOVERN 1.1).
MEASURE 2.9: Measuring interpretability and explainability: The SI system is evaluated for
explainability (see Section 3.5) and necessary SI actors can sufficiently understand how the SI system
works within its context of use. The SI system is evaluated for interpretability (see Section 3.5) and
necessary SI actors can sufficiently understand why the outputs of the SI system are produced within its
context of use.
MEASURE 2.10: Measuring privacy: The SI system is evaluated for privacy risks (see Section 3.6) and
the effectiveness of data protection measures to ensure the SI system’s ability to adhere to organizational
policies and applicable regulations (see GOVERN 1.1).
MEASURE 2.11: Measuring fairness and accuracy: The SI system is evaluated for risks associated with
fairness (see Section 3.7) and accuracy, including systematic error (see Section 3.8), to ensure
organization adherence to required policies and applicable regulations (see GOVERN 1.1).
MEASURE 2.12: Measuring resource-efficiency: The SI system is evaluated for resource use and
efficiency (e.g., energy, compute, resource consumption) in SI model training and in operations to
inform subsequent cost-benefit analysis (see MAP 3.2).
MEASURE 2.13: Evaluating measurement efficacy: The TEVV process itself is evaluated to ensure that
the chosen metrics and measurement approaches are/remain effective compared to emerging or
alternative measurement approaches.




                                                                                                Page 32
               SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

MEASURE 3: Tracking risks: Risk tracking mechanisms are established.
MEASURE 3.1: Tracking known and emerging risks: In accordance with organizational risk tolerance
(see Section 1.2), known risks are tracked and emerging SI risks are identified based on factors such as
intended and actual performance in deployed contexts, expanded deployment contexts, or changes in SI
system performance.
MEASURE 3.2: Qualitative risk tracking: Qualitative assessment approaches are applied for risks that
lack mature quantitative metrics or standardized measurement techniques.
MEASURE 3.3: Enabling feedback, appeal, and override: Feedback processes for end users and external
individuals and organizations to report problems and appeal system outcomes are established and inform
risk tracking, risk metrics, and identification of new risks. Override of SI system outputs is tracked and
measured.

MEASURE 4: Gathering feedback on SI measurement: Measurement efficacy is assessed,
validated and documented against real-world performance in accordance with organizational risk
tolerance.
MEASURE 4.1: Gathering feedback on measurement approaches: Measurement approaches for
identifying SI risks are verified through consultation with domain experts and other end users.
MEASURE 4.2: Gathering feedback on measurement results: Measurement results regarding SI system
trustworthiness in deployment context(s) and across the SI lifecycle are validated by relevant SI actors to
confirm that the system’s performance and trustworthiness align with its intended purpose.
MEASURE 4.3: Gathering feedback on real-world performance: SI system measurement is informed by
consultations with relevant SI actors and real-world performance data.

   4.4 Manage

   The MANAGE function supports decision-making to allocate risk resources to mapped
   and measured risks as determined in the GOVERN function. Risk actions conducted in the
   MANAGE function are driven by established plans to respond to, recover from, and
   communicate about incidents or events.

   The MANAGE function converts SI lifecycle insights into concrete risk management
   actions through the foundations established in GOVERN, the system insights from MAP,
   and the TEVV practices conducted in MEASURE. These actions are intended to maintain
   the likelihood and magnitude of SI system failures and negative impacts within
   organizational risk tolerance. Practices established in GOVERN and utilized in MAP and
   MEASURE promote SI risk management efforts and increase transparency and
   accountability. In MANAGE, processes for assessing emerging risks are followed, and
   mechanisms for feedback and continuous improvement are implemented.

   After completing the MANAGE function, SI RMF users will have enhanced capability to
   manage the risks of deployed SI systems and to allocate risk management resources based
   on assessed and prioritized risks in accordance with organizational risk tolerance. It is
   beneficial to continue to apply the MANAGE function to deployed SI systems as methods,
   contexts, risks, and needs or expectations evolve.

                                                                                                Page 33
               SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

                 Table 5: Categories and subcategories for the MANAGE function.


MANAGE 1: Prioritizing and responding to SI risk: The SI risks identified in the MAP function
and analyzed in the MEASURE function are prioritized, treated, and managed to ensure the SI
system meets its objectives.
MANAGE 1.1: Authorizing the system: Determinations regarding system authorization or re-
authorization are made based on whether the SI system achieves its intended purposes and is ready for
deployment or re-deployment.
MANAGE 1.2: Prioritizing risk responses: SI risks are ranked based on impact, likelihood, and available
mitigation resources or methods.
MANAGE 1.3: Responding to high-priority risks: Responses for SI risks that are deemed high-priority
by the organization (see Section 1.3) are implemented by mitigating, transferring, avoiding, or accepting
those risks (see Section 4.2).
MANAGE 1.4: Residual risks (see Section 1.3) to both downstream acquirers of SI systems and end
users are tracked and communicated in accordance with organizational policies and applicable regulation
(see GOVERN 1.1).

MANAGE 2: Maximizing benefits: Methods to maximize SI benefits and constrain negative
impacts in accordance with organizational risk tolerance are planned, prepared, implemented and
documented.
MANAGE 2.1: Allocating resources: Risk management resources are prioritized and allocated based on
risk magnitude or likelihood to reduce potential negative impacts.
MANAGE 2.2: Ensuring sustained value: Risk management controls and mechanisms are deployed and
monitored throughout the SI system lifecycle to inform and sustain original benefit-risk determinations.
MANAGE 2.3: Responding to emerging risks: The organization responds to emerging risks in
accordance with the severity of the risk and organizational risk tolerance.
MANAGE 2.4: Decommissioning or superseding SI systems: Mechanisms are in place to supersede,
disengage, or deactivate SI systems that exceed organizational risk tolerance or demonstrate performance
or outcomes inconsistent with intended use.

MANAGE 3: Managing third-party risk: SI benefits and risks from third-party entities are
managed.
MANAGE 3.1: Monitoring and responding to third-party risks: SI benefits and risks from third-party
resources are regularly monitored, and risk controls are applied.
MANAGE 3.2: Monitoring pre-trained model risks: Changes to pre-trained models that are used for SI
system development are monitored.

MANAGE 4: Ongoing risk management: Risk response, recovery, and communication plans are
documented, regularly monitored, and executed upon the realization of SI risks.
MANAGE 4.1: Post-deployment risk management: Post-deployment SI system monitoring plans are
implemented, including mechanisms for capturing and evaluating input from users and other relevant SI
actors, appeal and override, decommissioning, incident response, recovery, and change management.


                                                                                              Page 34
               SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

MANAGE 4.2: Continuously improving SI systems: Continual improvements to manage SI system risks
are integrated into SI system updates and communicated to stakeholders.
MANAGE 4.3: Incident response: Incidents and errors are communicated to impacted stakeholders and
other relevant SI actors. Processes for tracking, responding to, and recovering from incidents and errors
are followed.




                                                                                               Page 35
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


Appendix A:
Descriptions of SI Actor Tasks from Figure 1 and Table 1
SI Design tasks are performed during the APPLICATION CONTEXT and DATA AND
INPUT dimensions of the SI lifecycle. SI design actors create the concept and objectives
of SI systems and conduct the planning, design, and data collection and processing tasks
that help ensure that the SI system is fit-for-purpose. These tasks include articulating and
documenting the system’s concept, objectives, underlying assumptions, context, and
requirements; gathering and cleaning data; and documenting the metadata and
characteristics of the datasets. MAP often, but not exclusively, informs design tasks; MAP
and MEASURE inform data collection and processing tasks. Typical SI actors in this
category include data scientists, domain experts, human factors experts (e.g., UX/UI
design), governance experts, data engineers, data providers, business owners, product
managers, third-party entities, evaluators, and legal and privacy governance experts.

SI Development tasks are performed during the SI MODEL dimension of the SI lifecycle.
SI development actors often build the system’s initial infrastructure and conduct model
building and interpretation tasks (e.g., creation, selection, calibration, training, and/or
testing of models or algorithms). MEASURE and MANAGE often, but not exclusively,
inform development tasks. Typical SI actors in this category include machine learning
experts, data scientists, developers, third-party entities, legal and privacy governance
experts, and experts in the contextual factors associated with the deployment setting.
SI Deployment tasks are performed during the TASK AND OUTPUT dimension of the
SI lifecycle. SI Deployment actors are often tasked with making decisions regarding how
the SI system is used and how to execute effective SI system deployment. Related tasks
include piloting the system, checking compatibility with legacy systems, ensuring
regulatory compliance, managing organizational change, and evaluating end user
experience. MAP and MANAGE often, but not exclusively, inform deployment tasks.
Typical SI actors in this category include system integrators, software developers, end
users, operators and practitioners, evaluators, and domain experts in governance and
human factors.

Operation and Monitoring tasks are performed in the APPLICATION CONTEXT
dimension of the SI lifecycle. SI operation and monitoring actors typically operate the SI
system and work with others to regularly assess system output and impacts. MAP and
MANAGE often, but not exclusively, inform operation and monitoring tasks. Typical SI
actors in this category include system operators, domain experts, SI designers, users who
interpret or incorporate the output of SI systems, product developers, evaluators and
auditors, compliance experts, organizational management, and members of the research
community.

Test, Evaluation, Verification, and Validation (TEVV) tasks are performed throughout
the SI lifecycle. They are carried out by SI actors who examine the SI system or its
components to evaluate SI trustworthiness. Ideally, the SI actors carrying out verification
                                                                                     Page 36
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

and validation tasks are distinct from those who perform test and evaluation actions. TEVV
tasks are often, but not exclusively, associated with measuring risks. Various TEVV tasks
can be incorporated into each stage of the lifecycle:

    • TEVV tasks for design, planning, and data may validate assumptions for system
      design, data collection, and measurements relative to the intended context of
      deployment or application.
    • TEVV tasks for development (i.e., model building) may include model validation
      and assessment.
    • TEVV tasks for deployment include validating and integrating systems into
      production. This involves testing and recalibration for systems and process
      integration, user experience, and compliance with legal, regulatory, and
      organizational ethics specifications.
    • TEVV tasks for operations may include monitoring for and testing periodic updates,
      recalibration of models, tracking and management of reported incidents or errors,
      detection of novel risks and related impacts, and verification of processes for redress
      and incident response.

Human Factors refer to human-centered design practices and methodologies that broadly
integrate human dynamics in all phases of the SI lifecycle, incorporate context-specific
considerations in system design, evaluate and adapt end-user experiences, and promote the
active involvement of end-users and relevant stakeholders. Human factors professionals
have the necessary skills and perspectives to understand the context of use and inform
impact assessments.

Domain Experts have knowledge and expertise in the specific industry, sector, context, or
application environment in which an SI system is being used. They can provide essential
guidance for SI system design and development, and interpret outputs in support of work
performed by TEVV and SI impact assessment teams.

SI Impact Assessments evaluate the potential impacts of SI systems and determine
whether requirements for system accountability are met. Feedback from relevant SI actors
(e.g., auditors, attorneys, external organizations) may be sought.

Procurement tasks are conducted by SI actors with financial, legal, or policy management
authority to acquire SI models, products, or services from a third-party developer, vendor,
or contractor.

Governance and Oversight tasks are assumed by SI actors with management, fiduciary,
and legal authority and responsibility for the organization in which an SI system is
designed, developed, and/or deployed. SI governance actors are concerned with the impact and
sustainability of the organization as a whole and may include organizational management,
senior leadership, and the Board of Directors.



                                                                                      Page 37
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


Additional SI Actors

Third-party entities are external providers that supply or evaluate the data, algorithms,
models, and systems used by an organization or its customers. Third-party entities
generally conduct SI design and development tasks, in whole or in part. Third-party entities
are also external to the design, development, or deployment team of the organization that
acquires its technologies or services. The technologies acquired from third-party entities
may be complex or opaque, and risk tolerances may not align with those of the deploying
or operating organization.

End users of an SI system are the individuals or groups who use the system for specific
purposes and in a specific context. End users can range in competency from SI experts to
first-time technology users.

Other SI actors may provide formal or quasi-formal considerations or guidelines for
specifying and managing SI risks. They can include trade associations, standards
developing organizations, researchers, and civil society.

The general public often experiences the positive and negative impacts of SI technologies
directly. This group can include individuals, communities, and consumers associated with
the context in which an SI system is developed or deployed.




                                                                                     Page 38
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


Appendix B:
How SI Risks Differ from Traditional Software Risks
As with traditional software, risks from SI-based technology can extend beyond an
enterprise, span organizations, and lead to unwanted impacts. SI systems and their features
also introduce unique risks that organizations may consider along with associated benefits.
For example, a pre-trained model can advance research by identifying complex patterns in
datasets, but its output may be inaccurate if the training dataset is incomplete or distorted
(see Section 3.8). Identifying contextual factors in the MAP function (see Section 4.2) will
help organizations determine their risk tolerance and drive potential management efforts.
Examples of SI-specific risks include:

    • SI systems can be far more complex than traditional software applications. Some
      systems may contain billions or even trillions of decision points.
    • The data used for building an SI system may not accurately or appropriately represent
      the deployment context or intended use of the SI system.
    • An SI system’s design and the patterns that the SI system learns from training
      datasets may become obsolete or less effective as deployment conditions or
      environments change.
    • Relying on machine learning models that generate probabilistic outputs may result
      in output errors, difficulty in reproducing outputs, and high variance in outputs.
    • Failure modes and emergent risks of large-scale models are difficult to predict.
    • The enhanced data aggregation capability of SI systems may introduce privacy risks.
    • The opacity of some SI systems may hinder debuggability, reproducibility, and the
      identification of emergent impacts.

Many cybersecurity and privacy risk management considerations and approaches are
applicable to SI systems, and organizations can leverage existing standards and guidelines
(see Sections 3.3 and 3.6) to reduce security and privacy risks.

Given the speed with which SI systems are changing, additional guidelines may be needed
to help organizations understand and navigate:

    • Risks related to specific types of SI systems, such as generative and agentic SI;
    • security concerns related to evasion, model extraction, membership inference,
      availability, or other machine learning attacks;
    • the complex attack surface of SI systems or other security concerns enabled by SI
      systems; and
    • risks associated with third-party SI technologies, transfer learning, and off-label use
      (e.g., SI systems trained for decision-making outside an organization’s security
      controls or trained in one domain and then adapted for another).



                                                                                      Page 39
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


Appendix C:
SI Risk Management and Human-SI Interaction
Human-SI interaction considers the various ways in which people engage with SI systems
(e.g., providing input, interpreting or using outputs). The SI RMF helps organizations
define and differentiate the various human roles and responsibilities when using,
interacting with, or managing SI systems, including the current limitations of human-SI
interaction. For example, many SI system features involve converting complex observational
and decision-making practices into numeric computations. Representing complex human
or real-world phenomena with numeric quantities can fail to accurately represent dynamic
and unpredictable situations and outcomes. This loss of context may inhibit the
understanding of real-world impacts (e.g., individual, social) that are key to SI risk
management efforts.

The SI RMF Core specifically addresses human-SI interactions:
   •   The GOVERN function establishes human roles and responsibilities and defines clear
       decision-making processes for SI systems based on organizational objectives.

   •   The MAP function describes how humans engage with SI systems and the
       potential risks that may arise.


The SI RMF also emphasizes the need for interdisciplinary stakeholders who provide
ongoing feedback on design and development practices, user intentions, context-specific
considerations, and end-user experiences.

Issues that merit further consideration and research include:

   1. Variation in human-SI interactions. Humans bring their unique experiences,
      domain-specific expertise, and background knowledge to interactions with SI
      systems. When these variations are accounted for in organizing human-SI
      interactions, this teaming can result in complementary and improved overall
      performance. If these variations are not accounted for, human-SI teaming may result
      in less accurate decisions than the human or SI system acting alone.
   2. Human roles and responsibilities in decision making and oversight. Human-SI
      configurations can range from fully autonomous to fully manual. SI systems can
      autonomously make decisions, defer decision-making to a human expert, or be used
      by a human decision maker as an additional opinion. Additionally, some SI systems
      may not require human oversight (e.g., SI models used to improve video
      compression), while other systems may specifically require human oversight.


                                                                                      Page 40
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

  3. Decisions related to the design, development, evaluation, and use of SI systems.
     Cross-functional or independent reviews can ensure that organizations consider all
     relevant factors and perspectives when designing, developing, evaluating or
     deploying an SI system including technical, legal, security, and privacy concerns.
     These reviews can be conducted by expert-driven processes within an organization
     or by external auditors.

SI risk management approaches for human-SI configurations will be augmented by
ongoing research and evaluation. For example, the degree to which humans are empowered
and incentivized to challenge SI system output requires further study. Data about the
frequency and rationale with which humans overrule SI system output in deployed systems
may be useful to collect and analyze.




                                                                                 Page 41
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026


Appendix D:
Attributes of the SI RMF
When work on the Framework 1.0 began, NIST identified 10 key attributes to guide its
development. They have remained intact and are provided here as a reference.

The SI RMF strives to:

  1. Be risk-based, resource-efficient, pro-innovation, and voluntary.
  2. Be consensus-driven and both developed and regularly updated through an open,
     transparent process. All stakeholders should have the opportunity to contribute to the
     SI RMF’s development.
  3. Use clear and plain language that is understandable by a broad audience, including
     senior executives, government officials, non-governmental organization leadership,
     and those who are not SI professionals – while still being of sufficient technical depth
     to be useful to practitioners. The SI RMF should allow for the communication of SI
     risks across an organization, between organizations, with customers, and to the
     public at large.
  4. Provide a common language and understanding to manage SI risks. The SI RMF
     should offer taxonomy, terminology, definitions, metrics, and characterizations for
     SI risks.
  5. Be easily usable and fit well with other aspects of risk management. Use of the SI
     RMF should be intuitive and readily adaptable as part of an organization’s broader
     risk management strategy and processes. It should be consistent or aligned with other
     approaches to managing SI risks.
  6. Be useful to a wide range of perspectives, sectors, and technology domains. The SI
     RMF should be universally applicable to any SI technology and to context-specific
     use cases.
  7. Be outcome-focused and non-prescriptive. The SI RMF should provide a catalog of
     outcomes and approaches rather than prescribe one-size-fits-all requirements.
  8. Take advantage of and foster greater awareness of existing standards, guidelines, best
     practices, methodologies, and tools for managing SI risks – as well as illustrate the
     need for additional, improved resources.
  9. Be law- and regulation-agnostic. The SI RMF should support organizational abilities
     to operate under applicable domestic and international legal or regulatory regimes.
 10. Be a living document. The SI RMF should be readily updated as technology,
     understanding, and approaches to SI trustworthiness and uses of SI change –
     including methods and standards for measurements and evaluations – and as
     stakeholders learn from implementing SI risk management generally, and this SI
     RMF in particular.




                                                                                      Page 42
          SI RMF 2.0 Initial Public Draft for Public Comment, December 9, 2026

Appendix E:
SI RMF Profiles
Organizations can create SI RMF profiles to formally describe their SI systems and ensure
that organizational risk management activities are consistent and relevant. These profiles
are based on each organization’s unique goals, risk tolerances, and resources, as well as
regulatory requirements.

A cross-sectoral profile describes how the SI RMF’s functions, categories, and
subcategories can be generally applied, regardless of system or sector. It typically
highlights common risks, impacts, benchmarks, and risk responses. Organizations can use
this profile as an initial reference for how the SI RMF can integrate into existing risk
management practices and be further refined based on organizational needs and priorities.

A use-case profile describes how to apply the SI RMF to specific systems and contexts.
Each profile includes a system description, its scope and context of use, trustworthiness
goals (see Section 3), potential impacts (see Sections 4.2 and 4.3), and other relevant
considerations (e.g., response plans).

A temporal profile complements use case profiles by describing the current or desired state
of an SI system in terms of the SI RMF.

   •   A current profile describes an existing SI system’s actual risks, impacts,
       trustworthiness, and performance.

   •   A target profile describes an SI system’s ideal risk posture, trustworthiness, and
       performance. It represents a future goal to guide continuous improvement and
       decision-making (e.g., resource allocation, staffing).

Organizations can compare current and target profiles to identify gaps in their risk
management activities and develop action plans to address them (i.e., gap mitigation) based
on their organizational risk tolerance.

The SI RMF does not prescribe profile templates, allowing for flexibility in implementation.




                                                                                     Page 43


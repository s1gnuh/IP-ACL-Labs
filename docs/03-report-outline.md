# Report outline

The report follows the template format. The note after each item says what to write.

## Front matter
- Abstract: short summary of the problem, solution and results
- Table of Contents
- List of Figures and Tables
- List of Abbreviations (if necessary)

## Introduction
- Motivation and Problem Statement: why a small enterprise network needs access control
- Research Objectives: internal segmentation, management protection, perimeter filtering
- Research Scope: IP ACLs (standard and extended) in a simulated environment
- Research Methodology: design, simulate, compare before and after
- Thesis Structure: the tasks carried out to meet the objectives

## Chapter 1. Overview and Related Work
- 1.1. Background and overview of the research topic: ACLs in network security, least privilege, defense in depth
- 1.2. Problem definition and requirements: the company scenario, assets to protect, security requirements
- 1.3. Review of related studies and existing solutions: the sources under References, ACLs compared with firewalls
- 1.4. Research gaps and proposed approach: map each rule to a threat and assess the limits too

## Chapter 2. Theoretical Background and Methodology / System Analysis and Design and Proposed Methodology
- 2.1. Fundamental theories and technologies: standard and extended ACLs, wildcard masks, processing order, implicit deny, stateless filtering
- 2.2. Analysis of the research problem: threats and the access matrix
- 2.3. Proposed methods, algorithms, or system design: topology, IP addressing, rule table, ACL placement
- 2.4. Justification for the selected approach: why IP ACLs

## Chapter 3. Implementation, Experiments and Evaluation
- 3.1. Development environment and tools: Cisco Packet Tracer and the simulated devices
- 3.2. Implementation of the proposed solution: deployment steps for each protection layer
- 3.3. Experimental setup and evaluation criteria: test cases, policy enforced, no legitimate traffic blocked, rule match counters
- 3.4. Results and discussion: results before and after applying the ACLs
- 3.5. Comparison with baselines or existing methods (where applicable): against the network without ACLs, and when a firewall or IDS/IPS is needed

## Conclusion
- Summary of the main achievements
- Fulfillment of the research objectives: check each objective against the results
- Limitations: no packet content inspection, no session tracking, hard to scale
- Future research directions: firewall, IDS/IPS, automated rule management

## References
- [RFC 2827 (BCP 38): Network Ingress Filtering](https://www.rfc-editor.org/info/rfc2827)
- [RFC 3704 (BCP 84): Ingress Filtering for Multihomed Networks](https://www.rfc-editor.org/info/rfc3704)
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)

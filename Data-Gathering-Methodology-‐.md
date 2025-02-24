# OWASP Top 10 for LLM GenAI Apps - Data Gathering Methodology

## Overview

Welcome to the GitHub wiki dedicated to understanding and advancing the data-gathering methodology for OWASP's Top 10 for LLM AI Applications. As AI and deep learning technologies evolve rapidly, securing these systems is crucial. This wiki serves as a central repository for methodologies, strategies, and tools aimed at identifying and prioritizing vulnerabilities in LLMs based on real-world data.

The **Data Gathering Methodology, Mapping, Risk, and Exploit** initiative is designed to collect real-world data on vulnerabilities and risks associated with Large Language Models (LLMs). This effort supports the ongoing update of the OWASP Top 10 for LLMs list while maintaining mappings to major cybersecurity frameworks. By employing a comprehensive data collection approach, the initiative aims to enhance AI security guidelines and offer insights to help organizations secure their LLM-based systems.

## Why this Wiki?

- **Centralized Knowledge Base:** With the complex nature of LLM vulnerabilities, having a single repository where developers, researchers, and security experts can find and contribute the most recent methodologies is invaluable.
- **Collaborative Environment:** GitHub offers an interactive platform for community members to collaborate, provide insights, updates, and refinements to the existing methodology.
- **Transparency & Open-Source Spirit:** In line with OWASP and open-source principles, this wiki promotes transparency in the data-gathering process, making best practices in vulnerability assessment widely accessible.
- **Adapting to Emerging Threats:** AI security is a rapidly growing field. This wiki will act as a live document, continuously evolving to capture the latest threats and vulnerabilities.

## How to Contribute

- Join our Slack channel: [#team-llm-datagathering-methodology](https://owasp.slack.com/archives/C05P16PKD7W)
- Reach out to Emmanuel via [email](mailto:emmanuel.guilhermejunior@owasp.org)

## Methodology

1. **Data Collection**
   - **Sources:** 
     - Industry reports, academic papers, vulnerability databases, and real-world exploit analysis.
     - Partner organizations contributing vulnerability disclosures and risk assessments.
   - **Approach:** 
     - Manual review and automated data scraping.
     - Use of standardized templates for data consistency.
     - Prioritization based on impact, exploitability, and prevalence.
   - We seek collaboration with organizations and individuals willing to share relevant datasets for LLM protection.

2. **Data Analysis**
   - **Initial Review:** 
     - Classification of vulnerabilities by type, origin, and potential impact.
   - **Statistical Analysis:** 
     - Python scripts validate and analyze gathered data for accuracy and completeness.
   - **Risk Scoring:** 
     - Application of scoring frameworks (e.g., CVSS) to rank vulnerabilities based on severity.

3. **Data Validation**
   - **Python Code:** 
     - Automated scripts ensure the integrity and accuracy of collected data.
   - **Peer Review:** 
     - Involvement of cybersecurity experts for manual verification and risk assessment.

## OWASP Top 10 for LLM Applications (GenAI) - AI Risk Database Collaboration

The OWASP Top 10 for LLM Applications (GenAI) is proud to collaborate with leading AI risk authorities, including the [MIT AI Risk Repository](https://airisk.mit.edu/), [MITRE AI Risk Database](https://airisk.io/), [NIST Framework](https://www.nist.gov/itl/ai-risk-management-framework), and [AI Agent Index](https://aiagentindex.mit.edu/index/). We believe advancing AI safety is a community effort, and by directing users to these comprehensive databases, we aim to create synergy and a centralized hub for identifying and addressing risks. Reporting new vulnerabilities and risks to these partnered organizations ensures we consolidate efforts into a single, accessible resource, streamlining mitigation strategies and enhancing safety across the AI ecosystem more effectively than fragmented approaches.

## Datasets

The initiative will maintain several datasets, including:

- [**Vulnerability Dataset:**](https://github.com/emmanuelgjr/2025llmtop10datasets) Real-world vulnerabilities affecting LLM applications.
- [**Exploit Dataset:**](https://github.com/emmanuelgjr/2025llmtop10datasets) Documented exploits and attack techniques targeting LLMs.
- [**Risk Assessment Dataset:**](https://github.com/emmanuelgjr/2025llmtop10datasets) Mapped risk assessments for various LLM deployments.

## Mapping to Cybersecurity Frameworks

Collected data is mapped to widely recognized security frameworks, including:

### 1. Foundational Cybersecurity Standards
1. [**NIST Cybersecurity Framework CFS2.0**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/NISTCSF2.md)
   - Provides comprehensive guidelines for managing cybersecurity risk.
   - Recognized globally as a foundational cybersecurity framework.

### 2. ISO/IEC Standards
2. [**ISO/IEC 27001**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISO27001.md) (Information Security Management)
   - Establishes security controls and ensures global business compliance.
3. [**ISO/IEC 20547-4:2020**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISO20547.md) (Big Data Security and Privacy)
   - Focuses on securing big data environments.
4. [**ISO/IEC 5338**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISO5338.md)
   - A newer standard for AI and ML security.
   - Crucial for compliance and information security.
5. [**ISO/IEC 38507**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISO38507.md)
   - Governs digital governance of AI.
   - Provides guidelines on the governance of artificial intelligence in organizations.
6. [**ISO/IEC 23894**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISO23894.md)
   - Focuses on privacy in AI systems.
   - Provides requirements for privacy in AI, addressing risks and compliance with data protection laws.
7. [**ISO/IEC 24028**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISO24028.md)
   - Covers bias in AI systems.
   - Guidelines to identify, manage, and mitigate biases in artificial intelligence systems.
8. [**ISO/IEC 23053**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISO23053.md)
   - AI framework for transparency and explainability.
   - Ensures AI systems' outputs are understandable and transparent.
9. [**ISO/IEC 22989**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISO22989.md)
   - Standard on AI trustworthiness.
   - Focuses on building trust in AI through reliability, accuracy, and ethical principles.
10. [**ISO/IEC 42001**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISO42001.md)
    - AI management system standard.
    - Traceability, transparency, reliability and ethical considerations.

### 3. Risk and Threat Modeling
11. [**MITRE ATT&CK**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/MITREATTCK.md)
    - A knowledge base for understanding and defending against cyberattacks.
    - Valuable for threat modelling and analyzing adversarial tactics and techniques.
12. [**STRIDE**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/STRIDE.md)
    - A threat modelling methodology to identify potential security threats.
    - Commonly used in early software development stages for proactive security.
13. [**FAIR (Factor Analysis of Information Risk)**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/FAIR.md)
    - Focuses on quantifying and managing cybersecurity risk.
    - Helps organizations evaluate cyber risks in financial terms.

### 4. Application and Data Security
14. [**CIS Controls**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/CISControls.md)
    - Developed by the Center for Internet Security, offering practical, actionable security controls.
    - Highly regarded for its effectiveness in strengthening defences.
15. [**ASVS (Application Security Verification Standard)**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ASVS.md)
    - Framework for testing and assessing web application security controls.
    - Widely used for securing web applications.
16. [**SOC 2**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/SOC2.md) (Service Organization Control 2)
    - Primarily for SaaS and service providers, relevant for secure handling of customer data.
    - Complements application security, especially in LLM contexts.
17. [**PCI DSS**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/PCIDSS.md)
    - Ensures data security for applications dealing with payment information.
    - Crucial for compliance in payment and financial services.

### 5. OT-Specific Frameworks (if applicable)
18. [**ISA/IEC 62443**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ISA62443.md)
    - Designed specifically for OT environments, focusing on ICS security.
    - Widely adopted in OT for its standardized approach to securing industrial systems.

### 6. Software Development and Maturity Models
19. [**SAMM (Software Assurance Maturity Model)**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/SAMM.md)
    - Supports integrating security into software development.
    - Helps organizations benchmark and improve their software security practices.
20. [**BSIMM (Building Security In Maturity Model)**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/BSIMM.md)
    - Measures and enhances software security initiatives.
    - Ideal for tracking and improving organizational software security practices.
21. [**OPENCRE**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/OPENCRE.md)
    - Facilitates alignment of cybersecurity controls across various standards.
    - Acts as a cross-framework bridge, enhancing interoperability.

### 7. Specialized and Emerging Standards
22. [**MITRE ATLAS**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/MITREATLAS.md)
    - Focused on adversarial behaviour modelling for threat analysis.
    - Specific and detailed, but not all-encompassing for cybersecurity management.
23. [**ENISA**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/ENISA.md)
    - The European Union Agency for Network and Information Security, providing guidance on cybersecurity best practices.
    - Especially relevant for European compliance.
24. [**CycloneDX Machine Learning SBOM**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/CycloneDXMLSBOM.md)
    - Provides a standard for advanced supply chain security capabilities.
    - Enables detailed tracking of software, hardware, and services in the software supply chain.
25. [**COBIT (Control Objectives for Information and Related Technologies)**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/COBIT.md)
    - A governance framework aligning IT operations with enterprise objectives.
    - Useful for integrating governance into LLM applications.
26. [**TOGAF (The Open Group Architecture Framework)**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/TOGAF.md)
    - Enterprise architecture framework with security applications.
    - Valuable for complex systems and secure architecture mapping.
27. [**NIST AI RMF 1.0/AI 100-1**](https://github.com/emmanuelgjr/2025LLMTop10Mapping/blob/main/NISTAIRMF.md) (AI Risk Management Framework)
    - Provides guidelines for managing risks related to AI systems.
    - Emphasizes reliability, robustness, and trustworthiness of AI implementations.

This mapping ensures compatibility and compliance, facilitating broader adoption across organizations.

## LLM Data Security Best Practices

This initiative produced a **white paper** detailing best practices for securing data in LLM-based systems, focusing on:

- Risk types
- Risk mitigation strategies
- Best Practices
- Secure LLM deployment architectures
- Governance models for AI security

Given the rapid evolution of this technology, always monitor new TTPs, frameworks, regulations, and tools.

## Additional Resources

- **Data Validation:** [Python Code Repository](https://github.com/emmanuelgjr/2025llmtop10datavalidation/blob/main/phytoncode.md)
- **White Paper:** [LLM Data Security Best Practices](https://genaisecurityproject.com/resource/llm-and-gen-ai-data-security-best-practices/)

---

For more details or contributions, please reach out to the OWASP Top 10 for LLM GenAI Apps team.


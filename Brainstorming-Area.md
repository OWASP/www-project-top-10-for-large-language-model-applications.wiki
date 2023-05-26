This page is an open brainstorming area.  It's seeded with the "0.1" original version of the Top 10 list.  In this area, anyone may leave comments or make additions (please don't delete items or other's comments).  Feel free to flesh out ideas around the original 10 vulnerability types, or even propose new or modified vulnerability types at the bottom of the document.  Feel free to include links to other relevant information as needed.

Information added or suggested here will be considered for the initial 1.0 version of the Top 10 List.

## OWASP Top 10 List for Large Language Models UNVERSIONED
This is a draft list of important vulnerability types for Artificial Intelligence (AI) applicaitons build on Large Language Models (LLMs)

### [LLM01:2023 - Prompt Injections](Prompt_Injection.md)
**Description:**  
Bypassing filters or manipulating the LLM using carefully crafted prompts that make the model ignore previous instructions or perform unintended actions.


### [LLM02:2023 - Data Leakage](Data_Leakage.md)
**Description:**  
Accidentally revealing sensitive information, proprietary algorithms, or other confidential details through the LLM's responses.

### [LLM03:2023 - Inadequate Sandboxing](Inadequate_Sandboxing.md)
**Description:**  
Failing to properly isolate LLMs when they have access to external resources or sensitive systems, allowing for potential exploitation and unauthorized access.

### [LLM04:2023 - Unauthorized Code Execution](Unauthorized_Code_Execution.md)
**Description:**  
Exploiting LLMs to execute malicious code, commands, or actions on the underlying system through natural language prompts.

### [LLM05:2023 - SSRF Vulnerabilities](SSRF.md)
**Description:**  
Exploiting LLMs to perform unintended requests or access restricted resources, such as internal services, APIs, or data stores.

### [LLM06:2023 - Overreliance on LLM-generated Content](Overreliance.md)
**Description:**  
Excessive dependence on LLM-generated content without human oversight can result in harmful consequences.

### [LLM07:2023 - Inadequate AI Alignment](Inadequate_AI_Alignment.md)
**Description:**  
Failing to ensure that the LLM's objectives and behavior align with the intended use case, leading to undesired consequences or vulnerabilities.

### [LLM08:2023 - Insufficient Access Controls](Insufficient_Access_Control.md)
**Description:**  
Not properly implementing access controls or authentication, allowing unauthorized users to interact with the LLM and potentially exploit vulnerabilities.

### [LLM09:2023 - Improper Error Handling](Improper_Error_Handling.md)
**Description:**  
Exposing error messages or debugging information that could reveal sensitive information, system details, or potential attack vectors.

### [LLM10:2023 - Training Data Poisoning](Training_Data_Poisoning.md)
**Description:**  
Maliciously manipulating training data or fine-tuning procedures to introduce vulnerabilities or backdoors into the LLM.

### LLM01:2023 - Prompt Injections

**Description:**  
Prompt injections involve bypassing filters or manipulating the LLM using carefully crafted prompts that make the model ignore previous instructions or perform unintended actions. These vulnerabilities can lead to unintended consequences, including data leakage, unauthorized access, or other security breaches.

**Common Prompt Injection Vulnerabilities:**
- Crafting prompts that manipulate the LLM into revealing sensitive information.
- Bypassing filters or restrictions by using specific language patterns or tokens.
- Exploiting weaknesses in the LLM's tokenization or encoding mechanisms.
- Misleading the LLM to perform unintended actions by providing misleading context.

**How to Prevent:**
- Implement strict input validation and sanitization for user-provided prompts.
- Use context-aware filtering and output encoding to prevent prompt manipulation.
- Regularly update and fine-tune the LLM to improve its understanding of malicious inputs and edge cases.
- Monitor and log LLM interactions to detect and analyze potential prompt injection attempts.

**Example Attack Scenarios:**
_Scenario #1:_ An attacker crafts a prompt that tricks the LLM into revealing sensitive information, such as user credentials or internal system details, by making the model think the request is legitimate.

_Scenario #2:_ A malicious user bypasses a content filter by using specific language patterns, tokens, or encoding mechanisms that the LLM fails to recognize as restricted content, allowing the user to perform actions that should be blocked.### LLM01:2023 - Prompt Injections

**Description:**  
Prompt injections involve bypassing filters or manipulating the LLM using carefully crafted prompts that make the model ignore previous instructions or perform unintended actions. These vulnerabilities can lead to unintended consequences, including data leakage, unauthorized access, or other security breaches.

**Common Prompt Injection Vulnerabilities:**
- Crafting prompts that manipulate the LLM into revealing sensitive information.
- Bypassing filters or restrictions by using specific language patterns or tokens.
- Exploiting weaknesses in the LLM's tokenization or encoding mechanisms.
- Misleading the LLM to perform unintended actions by providing misleading context.

**How to Prevent:**
- Implement strict input validation and sanitization for user-provided prompts.
- Use context-aware filtering and output encoding to prevent prompt manipulation.
- Regularly update and fine-tune the LLM to improve its understanding of malicious inputs and edge cases.
- Monitor and log LLM interactions to detect and analyze potential prompt injection attempts.

**Example Attack Scenarios:**
_Scenario #1:_ An attacker crafts a prompt that tricks the LLM into revealing sensitive information, such as user credentials or internal system details, by making the model think the request is legitimate.

_Scenario #2:_ A malicious user bypasses a content filter by using specific language patterns, tokens, or encoding mechanisms that the LLM fails to recognize as restricted content, allowing the user to perform actions that should be blocked.

### LLM02:2023 - Data Leakage

**Description:**  
Data leakage occurs when an LLM accidentally reveals sensitive information, proprietary algorithms, or other confidential details through its responses. This can result in unauthorized access to sensitive data or intellectual property, privacy violations, and other security breaches.

**Common Data Leakage Vulnerabilities:**
- Incomplete or improper filtering of sensitive information in the LLM's responses.
- Overfitting or memorization of sensitive data in the LLM's training process.
- Unintended disclosure of confidential information due to LLM misinterpretation or errors.

**How to Prevent:**
- Implement strict output filtering and context-aware mechanisms to prevent the LLM from revealing sensitive information.
- Use differential privacy techniques or other data anonymization methods during the LLM's training process to reduce the risk of overfitting or memorization.
- Regularly audit and review the LLM's responses to ensure that sensitive information is not being disclosed inadvertently.
- Monitor and log LLM interactions to detect and analyze potential data leakage incidents.

**Example Attack Scenarios:**
_Scenario #1:_ A user inadvertently asks the LLM a question that could reveal sensitive information. The LLM, lacking proper output filtering, responds with the confidential data, exposing it to the user.

_Scenario #2:_ An attacker deliberately probes the LLM with carefully crafted prompts, attempting to extract sensitive information that the LLM has memorized from its training data.

By understanding and addressing the risks associated with data leakage, developers can better protect their LLM implementations and ensure the safety and security of their systems.

### LLM03:2023 - Inadequate Sandboxing

**Description:**  
Inadequate sandboxing occurs when an LLM is not properly isolated when it has access to external resources or sensitive systems. This can lead to potential exploitation, unauthorized access, or unintended actions by the LLM.

**Common Inadequate Sandboxing Vulnerabilities:**
- Insufficient separation of the LLM environment from other critical systems or data stores.
- Allowing the LLM to access sensitive resources without proper restrictions.
- Failing to limit the LLM's capabilities, such as allowing it to perform system-level actions or interact with other processes.

**How to Prevent:**
- Implement proper sandboxing techniques to isolate the LLM environment from other critical systems and resources.
- Restrict the LLM's access to sensitive resources and limit its capabilities to the minimum required for its intended purpose.
- Regularly audit and review the LLM's environment and access controls to ensure that proper isolation is maintained.
- Monitor and log LLM interactions to detect and analyze potential sandboxing issues.

**Example Attack Scenarios:**
_Scenario #1:_ An attacker exploits an LLM's access to a sensitive database by crafting prompts that instruct the LLM to extract and reveal confidential information.

_Scenario #2:_ The LLM is allowed to perform system-level actions, and an attacker manipulates it into executing unauthorized commands on the underlying system.

By understanding and addressing the risks associated with inadequate sandboxing, developers can better protect their LLM implementations and ensure the safety and security of their systems.

### LLM04:2023 - Unauthorized Code Execution

**Description:**  
Unauthorized code execution occurs when an attacker exploits an LLM to execute malicious code, commands, or actions on the underlying system through natural language prompts.

**Common Unauthorized Code Execution Vulnerabilities:**
- Failing to sanitize or restrict user input, allowing attackers to craft prompts that trigger the execution of unauthorized code.
- Inadequate sandboxing or insufficient restrictions on the LLM's capabilities, allowing it to interact with the underlying system in unintended ways.
- Unintentionally exposing system-level functionality or interfaces to the LLM.

**How to Prevent:**
- Implement strict input validation and sanitization processes to prevent malicious or unexpected prompts from being processed by the LLM.
- Ensure proper sandboxing and restrict the LLM's capabilities to limit its ability to interact with the underlying system.
- Regularly audit and review the LLM's environment and access controls to ensure that unauthorized actions are not possible.
- Monitor and log LLM interactions to detect and analyze potential unauthorized code execution issues.

**Example Attack Scenarios:**
_Scenario #1:_ An attacker crafts a prompt that instructs the LLM to execute a command that launches a reverse shell on the underlying system, granting the attacker unauthorized access.

_Scenario #2:_ The LLM is unintentionally allowed to interact with a system-level API, and an attacker manipulates the LLM into executing unauthorized actions on the system.

By understanding and addressing the risks associated with unauthorized code execution, developers can better protect their LLM implementations and ensure the safety and security of their systems.
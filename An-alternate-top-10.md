## OWASP Top 10 List for Large Language Models UNVERSIONED
This is a draft list of important vulnerability types for Artificial Intelligence (AI) applicaitons build on Large Language Models (LLMs).  Please feel welcome to edit this page - it was started by Adam to be more AI-centered, not to be "Adam's page"

### LLM01:2023 - Prompt Injections
**Description:**  
Bypassing filters or manipulating the LLM using prompts that make the model ignore previous instructions or perform unintended actions.

_This is an example comment.  Feel free to post your own suggestions anywhere in the doc.  Put suggestions in italics for attention.  Sign your suggestion to make it easy for people to know who suggested -Steve Wilson_

### LLM02:2023 - Data Leakage
**Description:**  
Accidentally revealing sensitive information, proprietary algorithms, or other confidential details through the LLM's responses.

### LLM03:2023 - Hallucination
**Description:**  
LLMs confidently output tokens that look like real information, but are a result of the model combining information in ways that don't reflect reality. 

### LLM04:2023 - Overreliance on LLM-generated Content
**Description:**  
Excessive dependence on LLM-generated content without human oversight can result in harmful consequences.

### LLM05:2023 - Inadequate AI Alignment
**Description:**  
Failing to ensure that the LLM's objectives and behavior align with the intended use case, leading to undesired consequences or vulnerabilities.

### LLM06:2023 - Inexplicability
**Description:**  
The LLM may produce output which is hard to understand or debug

### LLM07:2023 - Bias
**Description:**  
LLMs reflect their training data, which usually include biased representations of the world, such as nurses are women and doctors are men. This differs from intentionally poisoned training data in that the biases are present in the world.

### LLM08:2023 - Training Data Poisoning
**Description:**  
Maliciously manipulating training data or fine-tuning procedures to introduce vulnerabilities or backdoors into the LLM.

### LLM09:2023 - Insecure development 
**Description:**  
Failure to address 'traditional' appsec issues that apply to all systems, including LLMs.

### LLM10:2023 - Insecure deployment
**Description:**  
Failing to properly isolate LLMs when they have access to external resources or sensitive systems, allowing for potential exploitation and unauthorized access.

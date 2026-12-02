# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE:   02.12.2026                                                                         
### REGISTR NUMBER : 212223240141
## Aim: 
To write theprompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). 
* Zero-shot Prompting
* Few-shot Prompting
* Chain of Thought
* Persona Pattern
* Reverse Prompting
* Graph Prompting
* Active Prompting 

## Procedure:

### 1. Define the Scenario and Use Case:

### Scenario:

The manufacturing industry is looking to reduce manual monitoring and increase efficiency through automation. The system will utilize IoT devices and embedded controllers to automate equipment, monitor performance, and enable predictive maintenance. The goal is to streamline the production process, minimize downtime, and enhance energy efficiency.

### Target Audience:

Manufacturing companies, specifically in sectors like automotive, electronics, and food processing, where automation can significantly improve productivity.

### Main Objectives:

- Improve production efficiency by 30%.
- Minimize machinery downtime with predictive maintenance.
- Enable real-time monitoring and remote control of manufacturing systems.
- Reduce energy consumption by optimizing processes.

### 2. Identify Prompt Patterns for Each Design Aspect:

### Idea Generation Prompts:

**Comparative Analysis Prompt:**

Definition: Asking for a comparison between two or more concepts, often highlighting similarities and differences.

- "Compare and contrast deep learning and machine learning."
- "How do renewable and non-renewable energy sources differ?"

**Experiential Perspective Prompt:**

- "As a software engineer, what are the benefits of using cloud computing in your projects?"
- "From a student's perspective, describe the challenges of online learning."

**Everyday Functioning Prompts:**

- "Describe the role of machine learning in everyday apps like YouTube or Netflix."
- "How is encryption used in daily life when sending WhatsApp messages?"

**Universal Prompt Structures:**

- "Explain [concept] in simple terms with an example."
- "Explain the process of [task] step by step."

**Prompt Size Limitations:**

- "Translate this 5000-word essay into Tamil."
  - Manageable chunks: "Translate the first 1000 words into Tamil, then continue."
- "Give me 50 examples of AI applications."
  - Adjust for size: "Give me 10 AI applications at a time."

---

## Implementation of Advanced Prompt Engineering Techniques:

### 1. Zero-Shot Prompting:

**Description:**

Zero-Shot Prompting is a technique in which an AI model is given a task without providing any examples. The model generates an output based on its existing knowledge.

**Case Study: Smart Manufacturing Automation**

**Prompt:**

Design a smart manufacturing automation system using IoT sensors and embedded controllers to monitor machine performance, improve production efficiency, and reduce equipment downtime.

**Output:**

A smart manufacturing automation system can be developed using the following components:

1. IoT Sensors – Monitor machine temperature, vibration, and operating conditions.
2. Embedded Controllers – Process sensor information and control equipment.
3. Cloud Platform – Store and analyze production data.
4. Predictive Maintenance System – Identify unusual machine behavior.
5. Automated Control System – Adjust machine operations based on monitoring data.
6. Energy Monitoring System – Track and optimize electricity consumption.

The system continuously monitors equipment performance and identifies abnormal conditions. It generates maintenance alerts when potential problems are detected, helping reduce unexpected downtime and improve production efficiency.

**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | Moderate    |
| Correctness | High        |
| Token Usage | Low         |

**Advantages:**
- Requires no prior examples.
- Generates quick responses.
- Suitable for basic engineering tasks.

**Limitations:**
- May provide general solutions.
- Does not include detailed implementation instructions.
- Output depends on the clarity of the prompt.

**Conclusion:**

Zero-Shot Prompting is useful for generating initial ideas and basic solutions for smart manufacturing applications.

---

### 2. Few-Shot Prompting:

**Description:**

Few-Shot Prompting is a technique in which the AI model is provided with a few examples before solving a new task. It helps the model understand the expected input and output pattern.

**Case Study: Smart Manufacturing Automation**

**Prompt:**

Consider the following examples of manufacturing system conditions and their corresponding actions.

**Example 1:**

Input: Machine temperature exceeds the normal limit.

Output: Generate an alert and activate the cooling system if available.

**Example 2:**

Input: Abnormal vibration is detected in a machine.

Output: Generate a maintenance notification for inspection.

**Example 3:**

Input: Machine production speed decreases unexpectedly.

Output: Notify the operator and request performance inspection.

**Now solve:**

Input: Energy consumption exceeds the expected daily limit.

Determine the appropriate system response.

**Output:**

The system should analyze the energy consumption data, identify equipment with unusually high power usage, and notify the operator. It can recommend optimizing machine operating schedules and checking equipment efficiency to reduce unnecessary energy consumption.

**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | High        |
| Correctness | High        |
| Token Usage | Medium      |

**Advantages:**
- Improves response consistency.
- Follows the pattern of given examples.
- Suitable for equipment monitoring and classification.

**Limitations:**
- Requires relevant examples.
- Incorrect examples may affect output quality.
- Uses more tokens than zero-shot prompting.

**Conclusion:**

Few-Shot Prompting helps generate consistent manufacturing decisions by learning from previously provided examples.

---

### 3. Chain of Thought Prompting:

**Description:**

Chain of Thought Prompting encourages the AI model to explain a problem-solving process through a sequence of logical steps. It is useful for breaking complex engineering problems into smaller tasks.

**Case Study: Predictive Maintenance in Manufacturing**

**Prompt:**

Explain the steps involved in using a smart manufacturing automation system to identify possible machine failures and reduce unexpected downtime.

**Output:**

**Step 1: Data Collection**

Collect machine operating information using temperature, vibration, and pressure sensors.

**Step 2: Data Monitoring**

Continuously monitor the collected sensor readings.

**Step 3: Abnormality Detection**

Identify unusual changes in machine operating conditions.

**Step 4: Failure Prediction**

Analyze historical and current data to identify possible equipment problems.

**Step 5: Maintenance Alert**

Generate notifications when abnormal operating conditions are detected.

**Step 6: Maintenance Scheduling**

Arrange equipment inspection and maintenance before a potential failure occurs.

**Step 7: Performance Evaluation**

Monitor machine performance after maintenance to improve operational efficiency.

**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | Very High   |
| Correctness | High        |
| Token Usage | High        |

**Advantages:**
- Provides an organized problem-solving approach.
- Breaks complex tasks into smaller steps.
- Improves understanding of engineering processes.

**Limitations:**
- Generates lengthy responses.
- Requires more tokens.
- Generated steps need technical verification.

**Conclusion:**

Chain of Thought Prompting is useful for understanding complex manufacturing processes through structured problem-solving steps.

---

### 4. Persona Pattern:

**Description:**

Persona Pattern is a technique in which the AI model is assigned a specific professional role. It generates responses based on the responsibilities and knowledge associated with that role.

**Case Study: Smart Manufacturing Automation**

**Prompt:**

Act as an Industrial Automation Engineer. Recommend suitable technologies and improvements for a smart manufacturing system that aims to improve production efficiency, reduce machine downtime, and optimize energy consumption.

**Output:**

As an Industrial Automation Engineer, I recommend the following improvements:

1. IoT Integration – Install sensors to monitor machine performance continuously.
2. Predictive Maintenance – Use machine data to identify possible equipment failures.
3. Automated Controllers – Integrate embedded controllers to manage machine operations.
4. Cloud Monitoring – Store and analyze production information.
5. Energy Management – Monitor electricity consumption and identify energy wastage.
6. Remote Monitoring – Provide a dashboard for operators to monitor equipment conditions.

These improvements can help manufacturing industries improve equipment reliability, reduce operational costs, and increase production efficiency.

**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | High        |
| Correctness | High        |
| Token Usage | Medium      |

**Advantages:**
- Provides domain-specific suggestions.
- Produces professional responses.
- Improves relevance to the selected engineering field.

**Limitations:**
- Depends on the clarity of the assigned role.
- May generate general recommendations.
- Does not guarantee expert-level accuracy.

**Conclusion:**

Persona Pattern helps generate professional and domain-oriented recommendations by assigning a specific engineering role to the AI model.

---

### 5. Reverse Prompting:

**Description:**

Reverse Prompting is a technique in which the user provides a desired result or output, and the AI model generates a suitable prompt that can be used to achieve that result.

**Case Study: Smart Manufacturing Automation**

**Desired Output:**

A manufacturing plant achieves improved production efficiency, reduced machine downtime, real-time equipment monitoring, and optimized energy consumption through automation.

**Prompt:**

Generate an effective prompt that can be used to design a smart manufacturing automation system capable of achieving the above objectives.

**Output:**

**Generated Prompt:**

"Design a smart manufacturing automation system that integrates IoT sensors, embedded controllers, predictive maintenance, and cloud-based monitoring. The system should monitor machine performance in real time, detect abnormal operating conditions, reduce unexpected equipment downtime, and optimize energy consumption. Explain the main components and working process."

**Evaluation:**

| Metric      | Observation      |
| ----------- | ---------------- |
| Reasoning   | High             |
| Correctness | Moderate to High |
| Token Usage | Medium           |

**Advantages:**
- Helps generate prompts from expected results.
- Saves time in prompt creation.
- Useful when the desired output is already known.

**Limitations:**
- Generated prompts may need modifications.
- Depends on the clarity of the expected result.
- Does not guarantee the final system performance.

**Conclusion:**

Reverse Prompting helps create effective instructions by working backward from the expected manufacturing automation outcome.

---

### 6. Graph Prompting:

**Description:**

Graph Prompting is a technique in which information is represented through nodes and connections. It helps explain the relationships between different components of a system.

**Case Study: Smart Manufacturing Automation**

**Prompt:**

Represent a smart manufacturing automation system as a graph showing the relationships between IoT sensors, embedded controllers, cloud platforms, predictive maintenance systems, and maintenance alerts.

**Output:**

The manufacturing automation system can be represented using the following graph structure:

| Node                  | Connected Node          | Description                         |
| --------------------- | ----------------------- | ----------------------------------- |
| IoT Sensors           | Embedded Controller     | Collect machine operating data      |
| Embedded Controller   | Data Gateway            | Transfer processed sensor data      |
| Data Gateway          | Cloud Platform          | Send information for storage        |
| Cloud Platform        | Analytics System        | Analyze machine performance         |
| Analytics System      | Maintenance Alerts      | Identify possible equipment issues |
| Maintenance Alerts    | Maintenance Team         | Notify operators about problems     |
| Cloud Platform        | Energy Monitoring System| Monitor power consumption           |

**Graph Representation:**

```text
       IoT Sensors
            |
            v
   Embedded Controller
            |
            v
       Data Gateway
            |
            v
      Cloud Platform
         /       \
        v         v
   Analytics   Energy Monitoring
     System        System
        |
        v
 Maintenance Alerts
        |
        v
 Maintenance Team
```

The graph illustrates how sensor information moves through different manufacturing components to support equipment monitoring, maintenance planning, and energy management.

**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | High        |
| Correctness | High        |
| Token Usage | Medium      |

**Advantages:**
- Represents system relationships clearly.
- Improves understanding of component connections.
- Helps visualize complex engineering systems.
- Supports organized information presentation.

**Limitations:**
- Large graphs may become difficult to understand.
- Requires correct relationship identification.
- Does not automatically perform system optimization.

**Conclusion:**

Graph Prompting is effective for representing the connections between different components of a smart manufacturing automation system.

---

### 7. Active Prompting:

**Description:**

Active Prompting is a technique in which the AI model identifies missing information and asks the user for additional details before generating a suitable response.

**Case Study: Smart Manufacturing Automation**

**Prompt:**

Suggest an automation strategy for a manufacturing plant to improve production efficiency, reduce machinery downtime, and optimize energy consumption.

**Output:**

Before recommending a suitable automation strategy, please provide the following information:

1. Industry Type – Automotive, electronics, or food processing?
2. Number of Machines – How many machines are currently operating?
3. Production Capacity – What is the current production output?
4. Existing Automation Level – Is the plant manually operated or partially automated?
5. Machine Conditions – What are the current equipment operating conditions?
6. Energy Consumption – What is the average daily electricity usage?

After receiving these details, an appropriate automation strategy can be suggested based on the manufacturing requirements.

**Evaluation:**

| Metric      | Observation    |
| ----------- | -------------- |
| Reasoning   | Very High      |
| Correctness | High           |
| Token Usage | Medium to High |

**Advantages:**
- Identifies missing information.
- Reduces unnecessary assumptions.
- Produces more relevant recommendations.
- Supports requirement-based decision-making.

**Limitations:**
- Requires additional user interaction.
- Takes more time to obtain the final output.
- May increase token consumption.

**Conclusion:**

Active Prompting improves the relevance of manufacturing solutions by collecting the required information before generating recommendations.

---

## Comparison of Prompting Techniques:

The seven prompting techniques are compared based on reasoning, correctness, and token usage.

| Prompting Technique      | Reasoning | Correctness      | Token Usage    |
| ------------------------ | --------- | ---------------- | -------------- |
| Zero-Shot Prompting      | Moderate  | High             | Low            |
| Few-Shot Prompting       | High      | High             | Medium         |
| Chain of Thought         | Very High | High             | High           |
| Persona Pattern          | High      | High             | Medium         |
| Reverse Prompting        | High      | Moderate to High | Medium         |
| Graph Prompting          | High      | High             | Medium         |
| Active Prompting         | Very High | High             | Medium to High |

---

## Evaluation Using Rubric Method:

The seven techniques are evaluated using a scoring system based on reasoning, correctness, and token efficiency.

**Scoring Criteria:**

- 1 – Poor
- 2 – Fair
- 3 – Average
- 4 – Good
- 5 – Excellent

For token efficiency, a higher score indicates lower token consumption.

| Prompting Technique      | Reasoning (5) | Correctness (5) | Token Efficiency (5) | Total (15) |
| ------------------------ | ------------- | --------------- | -------------------- | ---------- |
| Zero-Shot Prompting      | 3             | 4               | 5                    | 12         |
| Few-Shot Prompting       | 4             | 4               | 4                    | 12         |
| Chain of Thought         | 5             | 5               | 2                    | 12         |
| Persona Pattern          | 4             | 4               | 4                    | 12         |
| Reverse Prompting        | 4             | 4               | 4                    | 12         |
| Graph Prompting          | 4             | 5               | 4                    | 13         |
| Active Prompting         | 5             | 5               | 3                    | 13         |

### Overall Evaluation:

- Zero-Shot Prompting provides quick responses with low token usage.
- Few-Shot Prompting improves output consistency through examples.
- Chain of Thought provides detailed problem-solving steps.
- Persona Pattern generates domain-specific recommendations.
- Reverse Prompting creates prompts based on desired results.
- Graph Prompting organizes system components and their relationships.
- Active Prompting collects additional information to generate relevant solutions.

Graph Prompting and Active Prompting achieved the highest illustrative scores because they support structured representation and context-based decision-making.

---

## Conclusion:

The seven advanced prompt engineering techniques were successfully implemented using a smart manufacturing automation scenario. Each technique demonstrated a different approach to generating AI-based engineering solutions. The generated outputs were evaluated based on reasoning, correctness, and token usage. The comparison showed that different prompting techniques provide different benefits depending on the requirements of the engineering application.

## Result:

Thus, the seven advanced prompt engineering techniques were successfully implemented and evaluated using the smart manufacturing automation case study.

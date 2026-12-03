
# EXPERIMENT 4: Generate and Evaluate Prompts Using Different Prompt Engineering Patterns

### DATE: 03/12/2026
### REGISTER NUMBER: 212225040006

---

## Aim

To design, execute, and evaluate prompts using seven different prompt engineering patterns: **Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting**. The prompts are evaluated using different AI tools and a suitable evaluation method to analyse their response quality, accuracy, relevance, and clarity.

---

## Explanation

Prompt engineering is the process of designing effective instructions to obtain accurate and meaningful responses from AI tools. Different prompt patterns help improve the quality, structure, and usefulness of AI-generated results.

In this experiment, an AI-powered smart agriculture system is selected as the use case. The system uses IoT sensors, artificial intelligence, and automated irrigation to monitor soil conditions, detect crop diseases, optimize water consumption, and improve agricultural productivity.

---

## Procedure

### 1. Define the Scenario and Use Case

**Scenario:**

The agricultural industry faces several challenges, including water scarcity, unpredictable weather conditions, crop diseases, and inefficient farming methods. Traditional farming requires farmers to manually monitor soil conditions and irrigation requirements.

An AI-powered smart agriculture system can solve these problems by using IoT sensors and AI technologies to monitor agricultural fields, analyse environmental conditions, and automate irrigation.

**Target Audience:**

Farmers, agricultural researchers, agritech companies, and agricultural management organizations.

**Main Objectives:**

- Monitor soil moisture, temperature, and humidity in real time.
- Automate irrigation based on soil moisture levels.
- Detect early signs of crop diseases.
- Reduce water wastage through intelligent irrigation.
- Improve crop productivity and farming efficiency.
- Provide useful recommendations based on collected agricultural data.

---

### 2. Identify Prompt Patterns for Each Design Aspect

#### 1. Zero-shot Prompting

**Definition:**

Zero-shot prompting is a technique where an AI model is given a task without providing any examples. The model generates an answer based on its existing knowledge and understanding.

**Prompt:**

"Design an AI-powered smart agriculture system that uses IoT sensors to monitor soil moisture, temperature, and humidity. Explain how the system can automatically control irrigation, reduce water wastage, and improve crop productivity. Present the explanation in simple language."

---

#### 2. Few-shot Prompting

**Definition:**

Few-shot prompting provides a small number of examples before asking the AI model to perform a similar task. These examples help the model understand the expected response format and pattern.

**Prompt:**

"You are an AI assistant for smart agriculture. Study the following examples and generate a suitable recommendation for the given soil conditions.

Example 1:

Soil Moisture: 20%

Temperature: 35°C

Condition: Soil is dry.

Recommendation: Start irrigation to provide sufficient water to the crops.

Example 2:

Soil Moisture: 75%

Temperature: 28°C

Condition: Soil has sufficient moisture.

Recommendation: Stop irrigation to avoid unnecessary water usage.

Example 3:

Soil Moisture: 45%

Temperature: 30°C

Condition: Soil has moderate moisture.

Recommendation: Monitor soil moisture and schedule irrigation if the moisture level decreases.

Now analyse the following condition:

Soil Moisture: 15%

Temperature: 38°C

Generate the condition and an appropriate irrigation recommendation using the same format."

---

#### 3. Chain of Thought Prompting

**Definition:**

Chain of Thought prompting encourages an AI model to break a complex problem into smaller logical steps before providing a final answer. It helps organize problem-solving and produce structured explanations.

**Prompt:**

"A smart agriculture system detects that soil moisture has decreased from 60% to 18% within a short period, while the temperature has increased to 37°C. Analyse this situation by considering the soil condition, possible reasons for moisture reduction, irrigation requirements, and suitable actions. Present the important steps clearly and provide a final recommendation."

---

#### 4. Persona Pattern

**Definition:**

Persona Pattern prompting assigns a specific role or identity to an AI model. This helps generate responses from the perspective of a particular professional or expert.

**Prompt:**

"Act as an experienced agricultural technology specialist with knowledge of IoT and artificial intelligence. Explain how you would design a smart irrigation system for a farm using soil moisture sensors, temperature sensors, a microcontroller, and an automatic water pump. Recommend suitable technologies and explain how the system helps farmers save water and improve crop growth."

---

#### 5. Reverse Prompting

**Definition:**

Reverse prompting is a technique in which an AI model is asked to analyse a desired output or solution and work backwards to identify the prompt, requirements, or steps needed to produce it.

**Prompt:**

"The desired output is an AI-powered smart irrigation system that automatically waters crops when soil moisture becomes too low, stops irrigation when sufficient moisture is reached, and sends alerts to farmers through a mobile application.

Work backwards from this expected result and generate a detailed prompt that could be given to an AI system to design this solution. Include the required hardware components, software technologies, working process, and expected results."

---

#### 6. Graph Prompting

**Definition:**

Graph prompting is a technique that uses graph structures to represent relationships between different components, processes, or concepts. It helps AI models understand connections and dependencies between different elements.

**Prompt:**

"Create a Mermaid flowchart representing the working process of an AI-powered smart agriculture system. Include the following components: IoT soil moisture sensor, temperature sensor, microcontroller, AI analysis, irrigation decision, water pump, and farmer notification.

Show the connections between these components and include a decision node to check whether soil moisture is below 30%. If the moisture is below 30%, start irrigation. Otherwise, keep the water pump OFF. Present the result using Mermaid flowchart syntax."

---

#### 7. Active Prompting

**Definition:**

Active prompting is a technique where the AI model asks relevant questions to collect missing information before generating a response. This helps produce more accurate and context-specific results.

**Prompt:**

"I want to develop an AI-powered smart agriculture system for a farm. Before suggesting a complete solution, ask me five important questions about the farm size, crop type, soil condition, water availability, and budget.

After collecting my answers, recommend suitable IoT sensors, microcontrollers, irrigation methods, and AI technologies. Provide a solution based on my requirements."

---

## Output

### 1. Zero-shot Prompting

**Prompt:**

> Design an AI-powered smart agriculture system that uses IoT sensors to monitor soil moisture, temperature, and humidity. Explain how the system can automatically control irrigation, reduce water wastage, and improve crop productivity. Present the explanation in simple language.

**Generated Output:**

An AI-powered smart agriculture system uses IoT sensors and artificial intelligence to monitor agricultural conditions and automate farming activities.

**Working Process:**

1. **Data Collection:** Soil moisture, temperature, and humidity sensors collect information from the agricultural field.
2. **Data Processing:** A microcontroller receives the sensor readings and sends the information to an AI-based monitoring system.
3. **Data Analysis:** The AI system analyses the collected data and identifies whether the soil requires water.
4. **Automatic Irrigation:** If soil moisture is below the required level, the system activates the water pump.
5. **Monitoring:** Farmers can monitor field conditions through a mobile application.

**Benefits:**

- Reduces unnecessary water consumption.
- Saves time and manual effort.
- Improves irrigation efficiency.
- Helps maintain suitable soil conditions.
- Supports better crop productivity.

Thus, smart agriculture helps farmers make better decisions using real-time data and automation.

---

### 2. Few-shot Prompting

**Prompt:**

> You are an AI assistant for smart agriculture. Study the following examples and generate a suitable recommendation for the given soil conditions.
>
> Example 1:
>
> Soil Moisture: 20%
>
> Temperature: 35°C
>
> Condition: Soil is dry.
>
> Recommendation: Start irrigation to provide sufficient water to the crops.
>
> Example 2:
>
> Soil Moisture: 75%
>
> Temperature: 28°C
>
> Condition: Soil has sufficient moisture.
>
> Recommendation: Stop irrigation to avoid unnecessary water usage.
>
> Example 3:
>
> Soil Moisture: 45%
>
> Temperature: 30°C
>
> Condition: Soil has moderate moisture.
>
> Recommendation: Monitor soil moisture and schedule irrigation if the moisture level decreases.
>
> Now analyse the following condition:
>
> Soil Moisture: 15%
>
> Temperature: 38°C
>
> Generate the condition and an appropriate irrigation recommendation using the same format.

**Generated Output:**

**Soil Moisture:** 15%

**Temperature:** 38°C

**Condition:** Soil is extremely dry, and the high temperature may increase water loss through evaporation.

**Recommendation:** Start irrigation to provide sufficient water to the crops. Continue monitoring the soil moisture level and stop the water pump when the required moisture level is reached.

**Expected Result:**

The irrigation system provides water when needed and helps prevent unnecessary water consumption.

---

### 3. Chain of Thought Prompting

**Prompt:**

> A smart agriculture system detects that soil moisture has decreased from 60% to 18% within a short period, while the temperature has increased to 37°C. Analyse this situation by considering the soil condition, possible reasons for moisture reduction, irrigation requirements, and suitable actions. Present the important steps clearly and provide a final recommendation.

**Generated Output:**

**Step 1: Identify the Soil Condition**

The soil moisture has decreased from 60% to 18%, indicating that the soil is becoming dry and may not contain sufficient water for healthy crop growth.

**Step 2: Identify Possible Reasons**

- High temperature can increase evaporation.
- Plants may absorb more water during hot weather.
- Insufficient irrigation can reduce soil moisture.

**Step 3: Analyse Irrigation Requirements**

The current moisture level is relatively low. The system should check the crop-specific moisture requirements before deciding the amount of irrigation needed.

**Step 4: Take Suitable Action**

- Activate the irrigation system if the soil moisture is below the required threshold.
- Monitor soil moisture continuously.
- Stop irrigation when the target moisture level is reached.

**Final Recommendation:**

The smart agriculture system should initiate controlled irrigation based on the crop's moisture requirements and continue monitoring the soil conditions to prevent water wastage.

---

### 4. Persona Pattern

**Prompt:**

> Act as an experienced agricultural technology specialist with knowledge of IoT and artificial intelligence. Explain how you would design a smart irrigation system for a farm using soil moisture sensors, temperature sensors, a microcontroller, and an automatic water pump. Recommend suitable technologies and explain how the system helps farmers save water and improve crop growth.

**Generated Output:**

As an agricultural technology specialist, I recommend developing an IoT-based smart irrigation system that continuously monitors soil conditions and automatically controls water supply.

**Recommended Components:**

| Component | Purpose |
|---|---|
| Soil Moisture Sensor | Measures the water content in soil. |
| Temperature Sensor | Monitors environmental temperature. |
| ESP32 Microcontroller | Collects sensor data and controls the system. |
| Relay Module | Controls the water pump. |
| Water Pump | Supplies water to agricultural fields. |
| Mobile Application | Displays sensor readings and notifications. |

**Working Process:**

1. Sensors collect soil moisture and temperature information.
2. ESP32 processes the collected sensor data.
3. The system checks whether the soil moisture is below the required threshold.
4. If the soil is dry, the relay activates the water pump.
5. When sufficient moisture is reached, the pump is switched OFF.
6. Farmers receive updated information through a mobile application.

**Recommended Technologies:**

- Hardware: ESP32, soil moisture sensor, temperature sensor, relay module.
- Programming: Embedded C or Arduino IDE.
- Communication: Wi-Fi and MQTT.
- Dashboard: Blynk or a web-based monitoring application.
- Data Analysis: Python and machine learning.

**Expected Benefits:**

- Reduces manual irrigation work.
- Saves water and electricity.
- Provides real-time field monitoring.
- Improves irrigation management.
- Supports efficient agricultural practices.

---

### 5. Reverse Prompting

**Prompt:**

> The desired output is an AI-powered smart irrigation system that automatically waters crops when soil moisture becomes too low, stops irrigation when sufficient moisture is reached, and sends alerts to farmers through a mobile application.
>
> Work backwards from this expected result and generate a detailed prompt that could be given to an AI system to design this solution. Include the required hardware components, software technologies, working process, and expected results.

**Generated Output:**

**Reverse-Generated Prompt:**

"Design an IoT-based smart irrigation system using an ESP32 microcontroller, soil moisture sensors, temperature sensors, a relay module, and a water pump. Develop a system that continuously monitors soil moisture and automatically activates irrigation when the moisture level falls below a predefined threshold. Stop the water pump when the required moisture level is reached. Integrate Wi-Fi communication and a mobile application to display real-time sensor readings and send alerts to farmers. Explain the hardware connections, software requirements, working principle, and expected benefits of the system."

**Identified Requirements:**

| Requirement | Description |
|---|---|
| Sensor Monitoring | Collect soil moisture and temperature readings. |
| Controller | Use ESP32 to process sensor data. |
| Irrigation Control | Activate and deactivate the water pump automatically. |
| Communication | Use Wi-Fi to transfer sensor information. |
| Mobile Application | Display field conditions and alerts. |
| Expected Result | Reduce water wastage and improve irrigation efficiency. |

The reverse-generated prompt contains the main requirements needed to design the expected smart irrigation system.

---

### 6. Graph Prompting

**Prompt:**

> Create a Mermaid flowchart representing the working process of an AI-powered smart agriculture system. Include the following components: IoT soil moisture sensor, temperature sensor, microcontroller, AI analysis, irrigation decision, water pump, and farmer notification.
>
> Show the connections between these components and include a decision node to check whether soil moisture is below 30%. If the moisture is below 30%, start irrigation. Otherwise, keep the water pump OFF. Present the result using Mermaid flowchart syntax.

**Generated Output:**

The AI system follows a connected process from sensor data collection to automatic irrigation and farmer notification.

```mermaid
flowchart TD
    A([Start]) --> B[Collect Sensor Data]
    B --> C[Soil Moisture Sensor]
    B --> D[Temperature Sensor]
    C --> E[ESP32 Microcontroller]
    D --> E
    E --> F[AI Data Analysis]
    F --> G{Soil Moisture < 30%?}
    G -->|Yes| H[Turn ON Water Pump]
    G -->|No| I[Keep Water Pump OFF]
    H --> J[Send Farmer Notification]
    I --> J
    J --> K[Monitor Soil Conditions]
    K --> B
```

**Explanation:**

1. Soil moisture and temperature sensors collect agricultural data.
2. ESP32 receives and processes the sensor readings.
3. The AI system analyses the collected information.
4. If soil moisture is below 30%, the water pump is activated.
5. Otherwise, the pump remains OFF.
6. The farmer receives a notification about the irrigation status.
7. The process continues through continuous monitoring.

This graph represents the relationship between different hardware and software components in the smart agriculture system.

---

### 7. Active Prompting

**Prompt:**

> I want to develop an AI-powered smart agriculture system for a farm. Before suggesting a complete solution, ask me five important questions about the farm size, crop type, soil condition, water availability, and budget.
>
> After collecting my answers, recommend suitable IoT sensors, microcontrollers, irrigation methods, and AI technologies. Provide a solution based on my requirements.

**Generated Output:**

Before designing the smart agriculture system, the AI assistant asks the following questions:

**Question 1: What is the size of your agricultural land?**

Expected Answer: 2 acres.

**Question 2: Which crop are you planning to cultivate?**

Expected Answer: Tomato.

**Question 3: What type of soil is available on your farm?**

Expected Answer: Red soil.

**Question 4: What is your main source of water?**

Expected Answer: Borewell.

**Question 5: What is your estimated project budget?**

Expected Answer: ₹15,000.

**Personalized Recommendation:**

Based on the provided answers, the AI recommends the following solution:

| Requirement | Recommendation |
|---|---|
| Microcontroller | ESP32 |
| Soil Monitoring | Capacitive Soil Moisture Sensor |
| Temperature Monitoring | DHT22 Sensor |
| Irrigation Method | Drip Irrigation |
| Pump Control | Relay Module |
| Communication | Wi-Fi |
| Monitoring Platform | Blynk Mobile Application |
| Programming | Arduino IDE |

**Expected Benefits:**

- Automatic irrigation based on soil conditions.
- Reduced water wastage.
- Remote monitoring through a mobile application.
- Reduced manual monitoring.
- Better irrigation management for tomato cultivation.

The final design and component selection should be verified against actual field conditions, sensor compatibility, and the available budget.

---

## Evaluation Using Rubrics

The generated outputs are evaluated using a rubric-based evaluation method.

### Evaluation Criteria

| Criteria | Marks |
|---|---:|
| Relevance to the given scenario | 5 |
| Accuracy of generated information | 5 |
| Clarity and understanding | 5 |
| Completeness of the response | 5 |
| **Total** | **20** |

### Comparative Evaluation of Prompt Patterns

| Prompt Pattern | Relevance | Accuracy | Clarity | Completeness | Total |
|---|---:|---:|---:|---:|---:|
| Zero-shot Prompting | 5 | 4 | 5 | 4 | 18/20 |
| Few-shot Prompting | 5 | 5 | 5 | 4 | 19/20 |
| Chain of Thought | 5 | 4 | 5 | 5 | 19/20 |
| Persona Pattern | 5 | 5 | 5 | 5 | 20/20 |
| Reverse Prompting | 5 | 4 | 5 | 4 | 18/20 |
| Graph Prompting | 5 | 5 | 5 | 5 | 20/20 |
| Active Prompting | 5 | 4 | 5 | 5 | 19/20 |

*Note: These are illustrative evaluation scores based on the generated sample outputs. Actual scores should be assigned after testing the same prompts in the selected AI tools.*

### Comparison Using Different AI Tools

The prompts can be tested using the following AI tools:

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot

The same prompt should be submitted to each AI tool. Their responses can then be compared using the evaluation criteria mentioned above.

| AI Tool | Evaluation Focus |
|---|---|
| ChatGPT | Response relevance, explanation quality, and structured output. |
| Google Gemini | Technical suggestions, reasoning, and response clarity. |
| Microsoft Copilot | Practical recommendations, completeness, and formatting. |

The comparison should be performed using the same prompts and evaluation rubric to maintain fairness.

---

## Conclusion

In this experiment, an AI-powered smart agriculture system was designed using seven different prompt engineering patterns: **Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting**.

Zero-shot prompting generated a complete solution without examples, while few-shot prompting produced recommendations by following the given examples. Chain of Thought prompting organized the irrigation problem into logical steps. Persona Pattern generated technical recommendations from the perspective of an agricultural technology specialist.

Reverse Prompting worked backwards from the expected solution to generate the required design prompt. Graph Prompting represented the complete system workflow using a Mermaid flowchart. Active Prompting collected additional information about the farm before generating personalized recommendations.

The rubric-based evaluation demonstrated how different prompt patterns can influence the relevance, accuracy, clarity, and completeness of AI-generated responses. Comparing the same prompts across multiple AI tools also provides a way to understand their response quality and effectiveness.

Thus, prompt engineering plays an important role in developing AI-based solutions for real-world applications such as smart agriculture, automation, and intelligent monitoring systems.

---

## Result

Thus, the seven prompt engineering patterns were successfully designed and executed for the AI-powered smart agriculture use case. Their generated outputs were evaluated using a rubric-based evaluation method, and the effectiveness of different prompting techniques was analysed.

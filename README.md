# EXPERIMENT NO. 5 COMPARATIVE STUDY OF DIFFERENT PROMPTING TECHNIQUES FOR ENGINEERING PROBLEM SOLVING

**DATE:** 10/12/2026  
**NAME:** KAPILASRI G  
**REGISTER NUMBER:** 212225040170

## 1. AIM

To investigate and compare various AI prompting techniques for solving a real-world engineering problem. The experiment focuses on developing an AI-based smart waste management system and analysing how different prompting methods influence the quality, accuracy, clarity and feasibility of AI-generated solutions.

## 2. INTRODUCTION

Artificial Intelligence is widely used in modern engineering applications to solve real-world problems. Prompt engineering is an important method of communicating with AI systems by providing suitable instructions and information.

The quality of an AI-generated response depends on how clearly the problem is explained and what instructions are provided.

A simple prompt may produce a general answer, whereas a detailed prompt with suitable conditions can generate a more structured and practical solution.

In this experiment, different prompting techniques are applied to the same engineering problem. The generated responses are examined and compared to identify which technique provides the most useful engineering solution.

## 3. PROJECT TITLE

**AI-Based Smart Waste Management and Monitoring System**

## 4. PROBLEM STATEMENT

Waste management is one of the major challenges in cities, colleges and public places. Traditional waste collection methods mainly depend on fixed schedules and manual inspection.

Sometimes, dustbins become full before collection vehicles arrive. This creates an unhygienic environment and causes unnecessary difficulties for people.

The proposed system uses Artificial Intelligence and Internet of Things (IoT) technology to monitor waste-bin levels and improve waste collection activities.

The system collects information about the amount of waste inside a dustbin using sensors. Based on the collected information, it identifies bins that require attention and sends notifications to the concerned cleaning staff.

The main objective is to reduce overflowing waste, improve cleanliness and make waste collection more efficient.

## 5. SELECTED ENGINEERING SCENARIO

Consider a college campus that contains several dustbins in classrooms, corridors, laboratories and outdoor areas.

Cleaning staff members manually inspect these dustbins to identify which ones need to be emptied.

To improve this process, the college plans to introduce an AI-based smart waste monitoring system.

The proposed system contains the following components:

1. Ultrasonic Sensor – Measures the distance between the sensor and the waste level.
2. Microcontroller – Collects and processes sensor readings.
3. IoT Connectivity – Transfers collected information to the monitoring platform.
4. Database – Stores dustbin information and sensor readings.
5. AI-Based Analysis – Identifies bins that may require collection.
6. Notification System – Alerts cleaning staff when a bin reaches a predefined waste level.

**Main Engineering Challenge:**

The major challenge is to develop a reliable system that monitors waste levels, processes sensor information and provides timely notifications to improve waste collection.

## 6. BASE PROMPT (NAIVE PROMPT)

### Definition

A naive prompt is a basic instruction given to an AI model without providing detailed background information, specific conditions or a defined output format.

It is mainly used to obtain a general understanding of a topic.

### Prompt

```text
Create an AI-based smart waste management system.
```

### Sample ChatGPT Output

An AI-based smart waste management system can be developed using IoT sensors and Artificial Intelligence.

Sensors are installed inside dustbins to measure the waste level. The collected information is sent to a monitoring system.

When the dustbin becomes full, the system sends a notification to cleaning staff. This helps improve waste collection and maintain cleanliness.

### Observation

The response provides a basic idea of the project but does not explain the complete architecture, hardware requirements, software tools or implementation procedure.

## 7. IMPROVED PROMPTING TECHNIQUES

### TECHNIQUE 1 – STRAIGHTFORWARD PROMPTING

**Definition:**

Straightforward prompting gives the AI a clear and direct instruction about the required task. It focuses on obtaining a specific answer without unnecessary background information.

**Prompt:**

```text
Develop a basic AI-based smart waste management
system using IoT technology.

Explain how ultrasonic sensors can measure
the waste level inside dustbins.

Describe the working process, required
components and basic implementation steps.
Use simple technical language.
```

**Sample ChatGPT Output:**

A smart waste management system can be developed using ultrasonic sensors and a microcontroller.

The development process includes:

1. Sensor Installation: Install an ultrasonic sensor inside the dustbin.
2. Data Collection: Measure the distance between the sensor and waste surface.
3. Data Processing: Send the sensor readings to a microcontroller.
4. Waste-Level Calculation: Calculate the approximate percentage of dustbin capacity used.
5. Monitoring: Display the waste level on a monitoring dashboard.
6. Notification: Send an alert when the waste level reaches a predefined limit.

An ESP32 or Arduino-based system can be used for the initial prototype.

**Advantages:**
- Easy to prepare and understand.
- Provides direct technical information.
- Suitable for basic engineering tasks.

**Limitation:**

It may not provide advanced design details unless additional instructions are given.

### TECHNIQUE 2 – ROLE-BASED PROMPTING

**Definition:**

Role-based prompting assigns a specific professional identity to the AI model. This encourages the model to answer from the perspective of a person with relevant technical knowledge.

**Prompt:**

```text
Act as an experienced IoT and Artificial
Intelligence engineer.

Design a smart waste monitoring system
for a college campus.

The system should use ultrasonic sensors,
ESP32, cloud storage and an alert mechanism.

Explain the hardware requirements, software
requirements, system architecture, working
procedure and possible challenges.

Present the solution as a college engineering
project.
```

**Sample ChatGPT Output:**

As an IoT engineer, I recommend developing the system using an ESP32 microcontroller and ultrasonic sensors.

**System Architecture:**

1. Input Layer: Ultrasonic sensors collect waste-level information.
2. Processing Layer: ESP32 processes the sensor readings.
3. Communication Layer: Wi-Fi transfers information to the cloud.
4. Storage Layer: A database stores the collected readings.
5. Application Layer: A dashboard displays the waste levels.
6. Alert Layer: Notifications are generated when bins require collection.

**Required Technologies:**

- Hardware: ESP32, ultrasonic sensor, power supply and dustbin.
- Programming: Python or Arduino C.
- Database: Firebase or another suitable cloud database.
- Interface: Web dashboard.

This architecture provides a basic approach for monitoring multiple dustbins from a central location.

**Advantages:**
- Produces technically organized responses.
- Provides domain-specific information.
- Helps in engineering project planning.

**Limitation:**

The quality of the response depends on the role and instructions provided.

### TECHNIQUE 3 – FEW-SHOT PROMPTING

**Definition:**

Few-shot prompting provides multiple examples to the AI before asking it to solve a new problem. These examples help the model understand the expected output pattern.

**Prompt:**

```text
You are developing an intelligent waste
monitoring application.

Follow these examples:

Example 1:

Input:
Waste Level = 25%

Output:
Status = Low
Action = Continue Monitoring

Example 2:

Input:
Waste Level = 60%

Output:
Status = Medium
Action = Plan Collection

Example 3:

Input:
Waste Level = 90%

Output:
Status = High
Action = Send Collection Alert

Now consider:

Input:
Waste Level = 78%

Identify the waste-bin status and suggest
a suitable action.

Use the same output format.
```

**Sample ChatGPT Output:**

Input:

Waste Level = 78%

Status = High

Action = Schedule Waste Collection

Explanation:

The dustbin is approaching its capacity limit. The system should notify the cleaning staff so that waste collection can be planned before the bin overflows.

**Advantages:**
- Helps maintain a consistent output format.
- Demonstrates pattern-based responses.
- Useful for classification-related tasks.

**Limitation:**

The output depends on the quality and relevance of the examples supplied. The example thresholds must be defined and validated for the actual system.

### TECHNIQUE 4 – STEPWISE PROMPTING

**Definition:**

Stepwise prompting divides a complex problem into smaller stages. It asks the AI to organize the solution in a logical sequence.

This technique is useful for engineering problems involving several development stages.

**Prompt:**

```text
Develop an AI-based smart waste management system.

Explain the solution in the following stages:

1. Identify the system requirements.
2. Select suitable hardware components.
3. Explain sensor data collection.
4. Describe data transmission.
5. Explain waste-level calculation.
6. Describe the notification process.
7. Explain system testing.
8. Suggest future improvements.

Present each stage with a clear explanation.
```

**Sample ChatGPT Output:**

**Step 1 – Requirement Identification:**

Identify the number of dustbins and determine the monitoring requirements.

**Step 2 – Hardware Selection:**

Select ultrasonic sensors, ESP32 and a suitable power supply.

**Step 3 – Data Collection:**

The ultrasonic sensor measures the distance between the sensor and the waste surface.

**Step 4 – Data Transmission:**

The microcontroller transfers the readings through Wi-Fi.

**Step 5 – Waste-Level Calculation:**

The measured distance is converted into an approximate waste percentage using the known dimensions of the bin.

**Step 6 – Notification:**

An alert is generated when the waste level crosses the configured threshold.

**Step 7 – System Testing:**

Test the sensor readings at different waste levels and compare them with manual measurements.

**Step 8 – Future Improvements:**

Add route optimization, multiple-bin monitoring and a mobile application.

**Advantages:**
- Organizes the solution into manageable stages.
- Improves readability.
- Helps understand the complete development process.

**Limitation:**

It may produce lengthy responses for simple engineering questions.

### TECHNIQUE 5 – CONSTRAINT-BASED PROMPTING

**Definition:**

Constraint-based prompting provides specific requirements and limitations that the AI must consider while preparing a solution.

It helps generate responses that are more closely related to the actual project requirements.

**Prompt:**

```text
Design a smart waste monitoring system
with the following technical requirements:

1. Use ESP32 as the microcontroller.
2. Use an ultrasonic sensor to measure waste level.
3. Use Wi-Fi for data transmission.
4. Use Python for data analysis.
5. Store sensor readings in a cloud database.
6. Generate an alert when the waste level
   reaches 80%.
7. Provide a simple web dashboard.
8. Keep the prototype affordable.
9. Explain hardware and software requirements.
10. Include a basic testing procedure.

Do not assume that the system has been
successfully tested.

Present an implementable engineering solution.
```

**Sample ChatGPT Output:**

The proposed system can be developed using ESP32, an ultrasonic sensor and cloud connectivity.

**Hardware Requirements:**

- ESP32 development board.
- Ultrasonic sensor.
- Connecting wires.
- Power supply.
- Dustbin prototype.

**Software Requirements:**

- Arduino IDE.
- Python.
- Cloud database.
- Web dashboard.

**Implementation Process:**

1. Connect the ultrasonic sensor to the ESP32.
2. Program the controller to collect distance readings.
3. Calculate the approximate waste level.
4. Transfer readings through Wi-Fi.
5. Store the information in a cloud database.
6. Display the readings on a dashboard.
7. Generate an alert when the waste level reaches 80%.

The system should be tested with different waste levels to verify sensor accuracy and notification performance.

**Advantages:**
- Provides a practical implementation plan.
- Considers project limitations.
- Helps avoid unnecessary components.
- Produces specific technical requirements.

**Limitation:**

The selected components and design must still be checked against actual hardware specifications and project requirements.

## 8. EXPERIMENTAL WORKFLOW

The following steps represent the overall process followed in the experiment.

1. Select a real-world engineering problem.
2. Identify the main objectives of the proposed project.
3. Prepare a simple base prompt.
4. Create improved prompts using different techniques.
5. Enter the prompts into ChatGPT separately.
6. Collect the generated responses.
7. Examine the technical information provided by the AI.
8. Compare the outputs using evaluation criteria.
9. Identify the most effective prompting method.
10. Prepare a refined prompt for the final engineering solution.

## 9. EXPERIMENTAL WORKFLOW DIAGRAM

Draw the following flowchart:

```text
       +----------------------+
       |        START         |
       +----------------------+
                  |
                  v
       +----------------------+
       | Select Engineering   |
       |      Problem         |
       +----------------------+
                  |
                  v
       +----------------------+
       | Prepare Base Prompt  |
       +----------------------+
                  |
                  v
       +----------------------+
       | Apply Different      |
       | Prompting Techniques |
       +----------------------+
                  |
                  v
       +----------------------+
       | Generate AI Outputs  |
       +----------------------+
                  |
                  v
       +----------------------+
       | Evaluate Responses   |
       +----------------------+
                  |
                  v
       +----------------------+
       | Compare Techniques   |
       +----------------------+
                  |
                  v
       +----------------------+
       | Select Best Prompt   |
       +----------------------+
                  |
                  v
       +----------------------+
       | Engineering Testing  |
       +----------------------+
                  |
                  v
       +----------------------+
       |         END          |
       +----------------------+
```

## 10. COMPARISON OF PROMPTING TECHNIQUES

The generated responses can be compared based on the information provided by each prompting technique.

| Technique | Response Quality | Technical Depth | Main Benefit |
|---|---|---|---|
| Naive Prompt | Basic | Low | General understanding |
| Straightforward | Good | Moderate | Direct instructions |
| Role-Based | Very Good | High | Technical guidance |
| Few-Shot | Good | Moderate | Pattern-based output |
| Stepwise | Very Good | High | Organized explanation |
| Constraint-Based | Very Good | High | Practical implementation |

## 11. RESPONSE EVALUATION

The AI-generated responses are evaluated using a five-point rating system.

**Rating Scale:**

- 1 – Poor
- 2 – Below Average
- 3 – Average
- 4 – Good
- 5 – Excellent

### Evaluation Table

| Criteria | Naive | Straightforward | Role-Based | Few-Shot | Stepwise | Constraint-Based |
|---|---:|---:|---:|---:|---:|---:|
| Relevance | 3 | 4 | 5 | 4 | 5 | 5 |
| Accuracy | 3 | 4 | 4 | 4 | 4 | 5 |
| Completeness | 2 | 4 | 5 | 3 | 5 | 5 |
| Clarity | 3 | 5 | 5 | 4 | 5 | 5 |
| Feasibility | 2 | 4 | 5 | 3 | 5 | 5 |
| Usefulness | 2 | 4 | 5 | 4 | 5 | 5 |
| **Total** | **15** | **25** | **29** | **22** | **29** | **30** |

*Note: The above scores are illustrative. Replace them with actual scores after evaluating the responses generated during the experiment.*

## 12. GRAPHICAL ANALYSIS

The evaluation scores can be represented using a bar graph.

**X-axis:** Prompting Techniques

**Y-axis:** Total Evaluation Score

Suggested values:

- Naive Prompt – 15
- Straightforward Prompt – 25
- Role-Based Prompt – 29
- Few-Shot Prompt – 22
- Stepwise Prompt – 29
- Constraint-Based Prompt – 30

The graph helps identify differences in the responses produced by each technique.

## 13. ANALYSIS AND OBSERVATIONS

The experiment demonstrates that the structure of a prompt has a significant influence on the type of response generated by an AI model.

The naive prompt provides only a general description of the smart waste management system. It does not include detailed technical requirements or implementation stages.

Straightforward prompting improves the response by providing direct instructions about sensor usage and system development.

Role-based prompting produces more technical information by assigning the AI the role of an IoT engineer.

Few-shot prompting is useful for demonstrating how sensor readings can be classified into different waste-level categories. However, the classification depends on the examples and threshold values supplied.

Stepwise prompting provides an organized explanation of the complete engineering workflow, making the development process easier to understand.

Constraint-based prompting provides a practical solution by specifying the hardware, software, communication method and system requirements.

### Important Findings

1. Detailed prompts generally produce more informative answers.
2. Clear instructions improve the relevance of AI-generated responses.
3. Examples help AI understand the expected output format.
4. Role-based prompts are useful for domain-specific explanations.
5. Stepwise prompts help divide complex engineering problems into smaller tasks.
6. Constraint-based prompts help generate solutions according to project requirements.
7. Simple prompts are still useful when only a basic explanation is required.

## 14. FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Constraint-Based Prompting**

Constraint-based prompting is selected as the most suitable method for the proposed smart waste management project.

The reason for selecting this method is that it allows the user to specify hardware components, software tools, sensor requirements, communication methods and system limitations.

It produces a structured implementation plan that can be checked against the actual engineering requirements.

However, the generated solution must be validated through hardware testing before practical use.

## 15. REFINED / FINAL PROMPT

The following refined prompt combines role, context and technical constraints to obtain a more complete engineering solution.

```text
Act as an experienced IoT and AI engineer.

I am developing an AI-Based Smart Waste
Management and Monitoring System for a
college campus.

The main objective is to monitor waste
levels inside dustbins and notify cleaning
staff when collection is required.

Project requirements:

1. Use ESP32 as the main controller.
2. Use ultrasonic sensors for waste-level
   measurement.
3. Use Wi-Fi for communication.
4. Use Python for data processing.
5. Store the sensor readings in a cloud
   database.
6. Create a dashboard to display waste levels.
7. Generate notifications when the waste
   level reaches 80%.
8. Keep the design affordable and simple.

Explain the following:

- System architecture.
- Hardware and software requirements.
- Sensor data collection.
- Waste-level calculation.
- Communication process.
- Database design.
- Alert generation.
- Testing and validation.
- Possible limitations.
- Future improvements.

Use simple technical language and provide
a step-by-step implementation plan.

Do not invent testing results or claim
that the system is fully operational.

Mention practical issues such as sensor
accuracy, power supply, network failures
and maintenance requirements.
```

## 16. ENGINEERING VALIDATION

Engineering validation is the process of checking whether the AI-generated solution is technically correct and practically implementable.

The proposed system should be validated through the following stages.

### 16.1 Hardware Validation

Check whether the ESP32 and ultrasonic sensor are connected correctly and can collect distance measurements.

### 16.2 Sensor Validation

Compare the sensor readings with manually measured distances at different waste levels.

### 16.3 Data Validation

Check whether the collected sensor readings are transferred and stored correctly.

### 16.4 Communication Validation

Verify whether the ESP32 can successfully send information to the cloud platform through Wi-Fi.

### 16.5 Notification Validation

Check whether the system generates an alert when the configured waste-level threshold is reached.

### 16.6 System Validation

Run the complete prototype and examine whether all components work together as expected.

### Expected Validation Output

The proposed system should display the approximate waste level of each monitored dustbin and generate notifications when collection is required.

Actual performance should be confirmed through prototype testing.

## 17. LIMITATIONS OF THE PROPOSED SYSTEM

1. Sensor readings may be affected by irregular waste surfaces.
2. Internet connectivity is required for remote monitoring.
3. Continuous sensor operation requires a reliable power supply.
4. Dust and moisture may affect hardware performance.
5. Incorrect sensor readings may generate unnecessary alerts.
6. Regular maintenance is required for reliable operation.

## 18. FUTURE ENHANCEMENTS

The proposed system can be improved by adding the following features:

- Mobile application for cleaning staff.
- GPS-based dustbin location tracking.
- Automatic waste collection route planning.
- Solar-powered sensor units.
- Camera-based waste classification.
- Predictive analysis of waste generation.
- Centralized monitoring of multiple locations.

## 19. CONCLUSION

This experiment helped in understanding the importance of different prompting techniques in solving real-world engineering problems using Artificial Intelligence.

A smart waste management system was selected as the engineering scenario. Different prompting methods, including straightforward, role-based, few-shot, stepwise and constraint-based prompting, were applied to the same problem.

The generated responses were compared based on relevance, accuracy, completeness, clarity, feasibility and usefulness.

The experiment demonstrated that detailed instructions and suitable constraints can improve the technical quality of AI-generated solutions. Among the illustrative results, constraint-based prompting provided the most complete implementation guidance.

It was also understood that AI-generated engineering solutions must be checked through actual testing before they are used in real-world applications.

## 20. RESULT

Thus, different AI prompting techniques were successfully applied to the selected smart waste management engineering problem. The generated responses were analysed and compared using various evaluation criteria.

Constraint-based prompting was identified as the most suitable technique in the illustrative evaluation because it provided a detailed and practical engineering approach.

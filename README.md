# EXPERIMENT NO. 5 COMPARATIVE STUDY OF DIFFERENT PROMPTING TECHNIQUES FOR ENGINEERING PROBLEM SOLVING

**DATE:** 10/12/2026  
**NAME:** KAPILASRI G  
**REGISTER NUMBER:** 212225040170

## 1. AIM

To compare different AI prompting techniques for solving an engineering problem and identify the technique that produces the most accurate, clear and practical solution.

## 2. INTRODUCTION

Artificial Intelligence helps solve many real-world engineering problems. Prompt engineering is the process of giving clear instructions to AI to obtain useful results.

Different prompting techniques can produce different responses. In this experiment, five prompting techniques are used to develop an AI-based smart waste management system.

## 3. PROJECT TITLE

**AI-Based Smart Waste Management and Monitoring System**

## 4. PROBLEM STATEMENT

Traditional waste collection depends on manual inspection. Sometimes dustbins become full before cleaning staff arrive, causing an unhygienic environment.

The proposed system uses IoT sensors and AI-based analysis to monitor waste levels and notify cleaning staff when collection is required.

## 5. SELECTED ENGINEERING SCENARIO

The system is designed for a college campus containing multiple dustbins.

It uses the following components:

1. Ultrasonic Sensor – Measures waste level.
2. ESP32 – Processes sensor readings.
3. Wi-Fi – Transfers data.
4. Cloud Database – Stores readings.
5. Dashboard – Displays waste information.
6. Notification System – Alerts cleaning staff.

**Main Challenge:** To monitor dustbins and provide timely alerts before they overflow.

## 6. BASE PROMPT (NAIVE PROMPT)

**Definition:** A naive prompt is a simple instruction without detailed information.

**Prompt:**
```text
Create an AI-based smart waste management system.
```

**Sample Output:**

The system uses sensors to measure waste levels inside dustbins. The information is sent to a monitoring platform. When a bin becomes full, an alert is sent to cleaning staff.

**Observation:** The response gives a basic idea but lacks technical details and implementation steps.

## 7. IMPROVED PROMPTING TECHNIQUES

### Technique 1 – Straightforward Prompting

**Definition:** Gives direct and clear instructions to AI.

**Prompt:**
```text
Develop a smart waste management system
using ultrasonic sensors and ESP32.

Explain the components, working process
and implementation steps in simple language.
```

**Sample Output:**

1. Install an ultrasonic sensor inside the dustbin.
2. Measure the distance between the sensor and waste.
3. Send readings to ESP32.
4. Calculate the waste level.
5. Display the result on a dashboard.
6. Send an alert when the bin is nearly full.

**Advantages:** Simple, clear and easy to understand.

**Limitation:** May not provide advanced technical details.

### Technique 2 – Role-Based Prompting

**Definition:** Assigns a specific professional role to AI to obtain domain-related answers.

**Prompt:**
```text
Act as an IoT engineer.

Design a smart waste monitoring system
for a college campus using ESP32,
ultrasonic sensors and cloud storage.

Explain the hardware, software and
working process.
```

**Sample Output:**

The system can be developed using ESP32 and ultrasonic sensors.

- Input: Sensor collects waste-level data.
- Processing: ESP32 processes the readings.
- Communication: Wi-Fi transfers data.
- Storage: Cloud database stores readings.
- Display: Dashboard shows waste levels.
- Alert: Notification is sent when the bin is full.

**Advantages:** Provides organized and technical information.

**Limitation:** Depends on the role and instructions provided.

### Technique 3 – Few-Shot Prompting

**Definition:** Provides examples to AI before asking it to solve a new problem.

**Prompt:**
```text
Example 1:
Waste Level: 25%
Status: Low
Action: Continue Monitoring

Example 2:
Waste Level: 60%
Status: Medium
Action: Plan Collection

Example 3:
Waste Level: 90%
Status: High
Action: Send Alert

Now classify:

Waste Level: 78%

Follow the same format.
```

**Sample Output:**

Waste Level: 78%  
Status: High  
Action: Schedule Waste Collection

**Advantages:** Maintains a consistent format and helps with classification.

**Limitation:** Depends on the examples and threshold values provided.

### Technique 4 – Stepwise Prompting

**Definition:** Divides a complex problem into smaller steps to obtain an organized solution.

**Prompt:**
```text
Develop a smart waste management system.

Explain these steps:
1. Identify requirements.
2. Select hardware.
3. Collect sensor data.
4. Transfer information.
5. Calculate waste level.
6. Generate alerts.
7. Test the system.
```

**Sample Output:**

1. Identify the number of dustbins.
2. Select ESP32 and ultrasonic sensors.
3. Collect distance readings.
4. Transfer readings through Wi-Fi.
5. Calculate the waste percentage.
6. Generate alerts when the bin reaches the set limit.
7. Test the system with different waste levels.

**Advantages:** Easy to follow and understand.

**Limitation:** May produce lengthy answers.

### Technique 5 – Constraint-Based Prompting

**Definition:** Provides specific conditions and limitations that AI must follow.

**Prompt:**
```text
Design a smart waste monitoring system.

Requirements:
1. Use ESP32.
2. Use ultrasonic sensors.
3. Use Wi-Fi.
4. Use Python for data processing.
5. Store data in a cloud database.
6. Send alerts at 80% waste level.
7. Create a simple dashboard.
8. Keep the design affordable.

Explain the implementation and testing process.
```

**Sample Output:**

The system uses ESP32 to collect sensor readings. The readings are transferred through Wi-Fi and stored in a cloud database.

Python can process the data, while a dashboard displays waste levels. An alert is generated when the waste level reaches 80%.

**Advantages:** Provides practical and requirement-based solutions.

**Limitation:** The proposed design must be checked against actual hardware specifications.

## 8. EXPERIMENTAL WORKFLOW

1. Select an engineering problem.
2. Prepare a basic prompt.
3. Apply different prompting techniques.
4. Generate AI responses.
5. Collect and examine the outputs.
6. Compare the responses.
7. Select the best technique.
8. Validate the proposed solution.

## 9. WORKFLOW DIAGRAM

Draw this simple flowchart:

```text
       START
         |
         v
 Select Engineering Problem
         |
         v
   Prepare Prompts
         |
         v
 Apply Prompting Techniques
         |
         v
 Generate AI Responses
         |
         v
 Evaluate and Compare
         |
         v
 Select Best Technique
         |
         v
 Engineering Validation
         |
         v
        END
```

## 10. COMPARISON OF PROMPTING TECHNIQUES

| Technique | Response Quality | Main Benefit |
|---|---|---|
| Naive | Basic | General idea |
| Straightforward | Good | Direct answer |
| Role-Based | Very Good | Technical guidance |
| Few-Shot | Good | Example-based output |
| Stepwise | Very Good | Organized steps |
| Constraint-Based | Very Good | Practical solution |

## 11. RESPONSE EVALUATION

The responses can be evaluated using a five-point scale.

**Rating:** 1 – Poor, 2 – Below Average, 3 – Average, 4 – Good, 5 – Excellent.

| Technique | Score |
|---|---:|
| Naive | 15 |
| Straightforward | 25 |
| Role-Based | 29 |
| Few-Shot | 22 |
| Stepwise | 29 |
| Constraint-Based | 30 |

*Note: These are illustrative scores. Actual scores should be based on the responses generated during the experiment.*

## 12. GRAPHICAL ANALYSIS

Represent the evaluation scores using a bar graph.

- X-axis: Prompting Techniques
- Y-axis: Evaluation Score

The graph shows that constraint-based prompting received the highest illustrative score.

## 13. ANALYSIS AND OBSERVATIONS

The experiment shows that different prompting techniques produce different types of AI responses.

- Naive prompting provides basic information.
- Straightforward prompting gives direct answers.
- Role-based prompting provides technical explanations.
- Few-shot prompting follows given examples.
- Stepwise prompting organizes complex tasks.
- Constraint-based prompting provides solutions based on specific requirements.

**Observation:** Clear instructions improve the usefulness and relevance of AI-generated responses.

## 14. FINAL SELECTED TECHNIQUE

**Selected Technique: Constraint-Based Prompting**

Constraint-based prompting is selected because it considers hardware, software, budget and project requirements. It provides a more practical implementation plan.

## 15. REFINED / FINAL PROMPT

```text
Act as an experienced IoT engineer.

Develop an AI-based smart waste
management system for a college campus.

Use ESP32, ultrasonic sensors, Wi-Fi,
Python and cloud storage.

Explain the system architecture,
hardware requirements, software tools,
data collection, waste-level calculation,
alert generation and testing process.

Keep the design affordable and simple.
Mention possible limitations and
future improvements.
```

## 16. ENGINEERING VALIDATION

The proposed system must be checked through the following tests:

1. Hardware Testing – Check sensor and ESP32 connections.
2. Sensor Testing – Compare sensor readings with manual measurements.
3. Data Testing – Check whether readings are stored correctly.
4. Communication Testing – Verify Wi-Fi connectivity.
5. Alert Testing – Check notifications at the configured threshold.
6. System Testing – Verify that all components work together.

## 17. LIMITATIONS

1. Sensor readings may sometimes be inaccurate.
2. Internet connection is required for remote monitoring.
3. Regular hardware maintenance is needed.
4. Power supply problems may affect operation.
5. Dust and moisture may affect sensors.

## 18. FUTURE ENHANCEMENTS

- Mobile application for cleaning staff.
- GPS-based dustbin tracking.
- Automatic collection route planning.
- Solar-powered sensors.
- Camera-based waste classification.
- Predictive waste-level analysis.

## 19. CONCLUSION

This experiment helped understand the importance of prompt engineering in solving engineering problems using AI.

Five prompting techniques were applied to the smart waste management project and compared based on their response quality and usefulness.

The experiment showed that constraint-based prompting provides a more structured and practical solution when clear technical requirements are given.

AI-generated solutions should always be verified through actual engineering testing.

## 20. RESULT

Thus, different prompting techniques were applied and compared for the selected engineering problem. Constraint-based prompting was identified as the most suitable technique based on the illustrative evaluation.

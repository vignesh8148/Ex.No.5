# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios
# Name: VIGNESH K
# Reg.no: 212225240183

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

### ALGORITHM AND OUTPUT

Below is a complete sample student submission using my own engineering project example. It includes the project problem, naïve prompt, five improved prompting techniques, sample AI outputs, comparison, analysis and engineering validation.

Sample Student Submission

# **Comparative Analysis of AI Prompting Techniques for Smart Water Leakage Detection**

**1. Project title**

AI-Based Smart Water Leakage Detection and Monitoring System Using IoT.

**2. Problem statement**

Water leakage in residential buildings and industries leads to water wastage, increased expenses and damage to infrastructure. Traditional methods require manual inspection and may fail to detect leakage at an early stage.

The proposed project aims to develop an IoT-based smart system that monitors water flow, identifies abnormal consumption patterns, detects possible leakage and sends alerts to users.

**3. Selected engineering scenario**

Develop a smart water leakage detection system using:

- ESP32 microcontroller.
- Water flow sensor.
- Python for data analysis.
- Machine learning for anomaly detection.
- IoT dashboard for monitoring.
- Alert notification system.

## **4. Base prompt (Naïve prompt)**

**Prompt:**

Suggest a method to detect water leakage using IoT.

**Sample AI-generated output:**

A water leakage detection system can be developed using a water flow sensor and an ESP32 microcontroller. The sensor measures water flow and sends data to the controller. If abnormal water flow is detected, the system sends an alert to the user through an IoT application.

## **5. Improved prompts using different techniques**

**Technique 1 – Role-based prompting**

**Prompt:**

Act as an IoT engineer. Design a smart water leakage detection system using ESP32 and water flow sensors. Explain the hardware components, software requirements, working principle and implementation procedure.

**Sample AI output:**

- Use ESP32 as the main controller.
- Connect a water flow sensor to measure water consumption.
- Process sensor readings using embedded software.
- Send readings to an IoT dashboard through Wi-Fi.
- Identify unusual flow conditions using predefined thresholds.
- Send notifications when leakage is suspected.

**Technique 2 – Context-based prompting**

**Prompt:**

I am developing a third-year engineering project to detect water leakage in residential pipelines. The project has a limited budget and uses ESP32, water flow sensors and Python. The system should monitor water consumption continuously and identify unusual water flow. Suggest a suitable architecture and implementation method.

**Sample AI output:**

The system can be divided into four modules:

1. Data collection using water flow sensors.
2. Data transmission through ESP32 Wi-Fi.
3. Data analysis using Python.
4. Alert generation through an IoT dashboard.

A database can store water consumption history for future analysis.

**Technique 3 – Step-by-step prompting**

**Prompt:**

Help me develop a smart water leakage detection system step by step. First identify the requirements, then select hardware components, design the architecture, develop the detection algorithm, generate Python code, explain testing and suggest project documentation.

**Sample AI output:**

1. Identify the water leakage detection requirements.
2. Select ESP32 and a compatible water flow sensor.
3. Connect the sensor to the microcontroller.
4. Collect and transmit water flow readings.
5. Analyse flow patterns using Python.
6. Detect abnormal flow conditions.
7. Generate alerts and test the system under different conditions.

**Technique 4 – Constraint-based prompting**

**Prompt:**

Design a low-cost water leakage detection system using ESP32, one water flow sensor and Python. The total hardware budget should be below ₹2,000. Avoid expensive cloud services. Suggest a feasible architecture, algorithm and implementation plan.

**Sample AI output:**

A low-cost prototype can use an ESP32, water flow sensor and a local Python-based monitoring application. A threshold-based algorithm can identify continuous unexpected water flow. The system can send alerts through a local dashboard or a supported notification service.

Actual component prices should be checked before procurement.

**Technique 5 – Few-shot prompting**

**Prompt:**

Consider these examples:

- Normal condition: Water flow stops when the tap is closed.
- Abnormal condition: Water continues flowing even when no water usage is expected.

Based on these examples, design a water leakage detection approach using ESP32 and Python. Explain how the system classifies normal and abnormal flow conditions.

**Sample AI output:**

The system can monitor flow readings and compare them with expected usage conditions. Continuous flow during a period when water usage is not expected can be classified as a possible leakage event. The system should verify the condition over a defined time interval before generating an alert.

## **6. Comparison and evaluation table**

Illustrative scores for this sample experiment, not measured benchmark results.

| Criteria       | Naïve  | Role   | Context | Step-by-step | Constraint | Few-shot |
| -------------- | ------ | ------ | ------- | ------------ | ---------- | -------- |
| Relevance      | 3      | 4      | 5       | 5            | 5          | 4        |
| Accuracy       | 3      | 4      | 4       | 4            | 4          | 4        |
| Completeness   | 2      | 4      | 5       | 5            | 4          | 4        |
| Clarity        | 3      | 4      | 4       | 5            | 4          | 4        |
| Feasibility    | 3      | 4      | 4       | 4            | 5          | 4        |
| Usefulness     | 2      | 4      | 5       | 5            | 5          | 4        |
| **Total / 30** | **16** | **24** | **27**  | **28**       | **27**     | **24**   |

## **7. Analysis and observations**

1. The naïve prompt generated a basic explanation but did not provide sufficient implementation details.
2. Role-based prompting generated a more technically focused response.
3. Context-based prompting improved relevance by explaining the actual project requirements.
4. Step-by-step prompting provided a structured implementation approach.
5. Constraint-based prompting produced a more practical solution considering the limited budget.
6. Few-shot prompting helped AI understand the expected classification behaviour.

The step-by-step technique achieved the highest illustrative evaluation score because it provided a complete development sequence. However, constraint-based prompting was particularly useful for practical implementation.

## **8. Final selected prompting technique**

Selected: Step-by-step + Context-based prompting

This combination is selected because it provides project-specific information and divides the development process into manageable stages.

## **9. Refined / final prompt**

**Final prompt:**

Act as an experienced IoT and machine learning engineer. I am developing a low-cost AI-based smart water leakage detection system for residential pipelines using ESP32, water flow sensors and Python.

Help me develop this project in the following stages:

1. Analyse the engineering problem.
2. Identify hardware and software requirements.
3. Design the system architecture.
4. Explain the sensor data collection process.
5. Develop a leakage detection algorithm.
6. Generate Python implementation code.
7. Explain ESP32 integration.
8. Prepare test cases for normal and abnormal water flow.
9. Evaluate the system's accuracy and limitations.
10. Prepare technical documentation.

Consider a limited project budget, beginner-friendly implementation and practical engineering constraints. Do not assume that every continuous flow condition is a leak. Explain how the system can distinguish expected water usage from possible leakage.

## **10. Engineering validation**

The proposed system should be validated through the following tests:

| Test case                  | Expected result                     |
| -------------------------- | ----------------------------------- |
| No water flow              | Normal condition                    |
| Normal tap usage           | Normal condition                    |
| Continuous unexpected flow | Leakage alert                       |
| Sudden abnormal flow       | Investigate possible leakage        |
| Wi-Fi disconnected         | Store readings locally if supported |
| Sensor disconnected        | Sensor fault alert                  |

**Validation methods:**

- Compare sensor readings with a known measured water volume.
- Check flow measurements under different operating conditions.
- Test the detection algorithm using normal and simulated leakage data.
- Verify alert generation.
- Measure false-positive and false-negative rates.
- Confirm that the prototype works reliably in actual pipeline testing.

## **11. Conclusion**

This experiment demonstrates that different prompting techniques influence the quality of AI-generated engineering solutions. Simple prompts provide general information, whereas role-based, context-based, step-by-step, constraint-based and few-shot prompts provide more structured and relevant responses.

Step-by-step prompting combined with context-based prompting was the most suitable approach in this illustrative experiment. Engineering validation remains essential because AI-generated solutions may contain incorrect assumptions or technical limitations.

&#x20;Share complete experiment

**Note:** The scores and AI outputs above are illustrative sample results. For an actual laboratory submission, students should run each prompt in ChatGPT, save the real responses and assign scores based on their own evaluation.



# RESULT: The prompt for the above said problem executed successfully

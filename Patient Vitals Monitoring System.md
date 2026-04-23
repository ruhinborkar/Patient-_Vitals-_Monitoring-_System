**Patient Vitals Monitoring System**
End-to-End Deterministic Signal Intelligence Pipeline

**System Overview**
This project builds a deterministic patient monitoring pipeline that converts raw ICU vitals into structured, explainable clinical insights.

The system emphasizes:
Determinism
Traceability
Interpretability

# Entry Point
Key Features
✔ Rule-based signal detection (tachycardia, hypoxia, fever, etc.)
✔ Risk classification (LOW / MEDIUM / HIGH)
✔ Explainable AI layer (human-readable insights)
✔ Structured output (JSON-like format)
✔ System logging for traceability
✔ Patient-level analysis
✔ Dashboard visualizations

**Technologies Used**
Python 
Pandas (Data Processing)
Matplotlib (Visualization)
Google Colab

# Core Execution Flow (System Pipeline)
Load Data ↓ Signal Detection Layer ↓ Risk Engine ↓ AI Interpretation Layer ↓ Structured Output (JSON) ↓ System Logging ↓ Patient Analysis ↓ Visualization Dashboard

**Step-by-Step Implementation**
STEP 1: Data Loading
import pandas as pd
df = pd.read_csv("patient_vitals.csv")

# Convert timestamp
df['timestamp'] = pd.to_datetime(df['timestamp'])  # Convert timestamp into proper datetime format

# Display the shape of dataset (rows, columns) to verify size of data
print("Data Loaded Successfully")
print("Shape:", df.shape)
Data Loaded Successfully
Shape: (383540, 25)

✔ Ensures structured time-series data
# To detect abnormal patient conditions (like high heart rate, low oxygen, etc.) using predefined medical rules.
STEP 2: Signal Detection Layer 
def detect_signals(row):
    signals = []
    trace = []

    if row['heart_rate'] > 100:
        signals.append("tachycardia")
        trace.append(f"HR={row['heart_rate']} > 100")

    if row['respiratory_rate'] > 20:
        signals.append("tachypnea")
        trace.append(f"RR={row['respiratory_rate']} > 20")
if row['spo2'] < 92:
        signals.append("hypoxia")
        trace.append(f"SpO2={row['spo2']} < 92")

    return signals, trace

df['signals'], df['trace'] = zip(*df.apply(detect_signals, axis=1))

✔ Converts raw vitals into clinical signals
✔ trace ensures explainability

**Risk Engine**
# To convert detected signals into a risk level (LOW / MEDIUM / HIGH) so that patient condition can be easily understood and prioritized.
def compute_risk(signals):
    if len(signals) == 0:
        return "LOW"
    elif len(signals) <= 2:
        return "MEDIUM"
    else:
        return "HIGH"

df['risk'] = df['signals'].apply(compute_risk)

✔ Deterministic classification
✔ No randomness

**AI Interpretation Layer**
To convert system output into human-readable explanations, so users (doctors/analysts) can easily understand the patient 
def ai_layer(row):
    """
    AI does NOT decide risk.
    It ONLY explains system output.
    """
# Extract signals and risk from the row
    signals = row['signals']
    risk = row['risk']

# If no abnormal signals → patient is stable
    if len(signals) == 0:
        return "Patient vitals are stable with no abnormal physiological signals detected."

# Create base explanation with detected signals
    explanation = f"Patient shows {', '.join(signals)}."

# Add interpretation based on risk level
    if risk == "LOW":
        explanation += " Condition is stable."
    elif risk == "MEDIUM":
        explanation += " Mild physiological stress detected, monitoring required."
    else:
        explanation += " Critical instability detected, immediate attention required."

    return explanation

# Apply AI explanation to each row
df['ai_explanation'] = df.apply(ai_layer, axis=1)
print("AI Layer Completed")

✔ Improves readability
✔ Does NOT affect logic

def create_output(row):        # Convert each row into structured dictionary format
    return {
        "patient_id": row['patient_id'],        # unique patient identifier
        "timestamp": str(row['timestamp']),     # time of record (converted to string)
        "signals": row['signals'],              # detected abnormalities
        "risk": row['risk'],                    # risk level (LOW / MEDIUM / HIGH)
        "ai_explanation": row['ai_explanation'],# human-readable explanation
        "trace": row['trace']
    }

# Apply function to entire dataset and create new 'output' column
df['output'] = df.apply(create_output, axis=1)

**Advanced System Logging**
To log each system decision in a structured and readable format, making it easy to track, debug, and understand how the system is behaving.

**Dashboard Visualization**
To visualize how patients are distributed across risk levels (LOW / MEDIUM / HIGH), giving a quick overview of system outcomes.
![RISK DISTRIBUTION](image.png)
![TOP SIGNALS ONLY](image-1.png)
![SMOOTHED HEART RATE TREND](image-2.png)

# Patient-Level Analysis (Individual Monitoring)
To analyze a single patient’s condition over time and show:
overall risk distribution current status AI interpretation
Overall Risk distribution
Current Status and AI interpretation

📌 Patient: P0005
Total Records: 577
LOW: 342 | MEDIUM: 175 | HIGH: 60

📈 Distribution:
LOW: 59.27%
MEDIUM: 30.33%
HIGH: 10.40%

📊 Current Status:
Time: 2025-01-07 05:00:00
Risk: MEDIUM
Signals: ['tachycardia']
AI: Patient shows tachycardia. Mild physiological stress detected, monitoring required.

# Risk Validation (Presence Check)
To verify that all risk levels (LOW, MEDIUM, HIGH) are generated by the system, ensuring it is working correctly and not biased.
Risk Presence Check:
LOW ✔ Present
MEDIUM ✔ Present
HIGH ✔ Present

This step validates that all risk categories are present in the output, ensuring system completeness and correctness.


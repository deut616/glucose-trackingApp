# Glucose-trackingApp
Java Exercise-Focused Metabolic Simulation Engine

A real-time simulation engine modeling glycogen depletion and caloric expenditure based on the Mifflin-St Jeor equation. Designed for exercise and metabolic research applications.

Core Components
1. BMR.java – Basal Metabolic Rate Calculator

Calculates BMR, the energy required to maintain life at rest.

Algorithm: Mifflin-St Jeor Equation
Gender-Specific Offsets: Male +5, Female -161
Glycogen Insight: Estimates resting glycogen burn assuming 25% of basal energy comes from glucose
2. User.java – Data Model

Represents the individual being tracked.

Reactive State Management: Automatically recalculates metabolic rates when weight, height, or age changes
Validation: Ensures all physical metrics remain within realistic biological bounds
3. BioEngine.java – Simulation Engine

Tracks energy and glycogen in real time.

Real-Time Sync: Lazy-update pattern with nanosecond precision calculates glycogen burn since last update
Guardrails: Clamp glycogen levels to prevent values below zero or exceeding liver and muscle storage capacity
Biological Model

BMR Calculation:

𝐵𝑀𝑅=(10×weight(𝑘𝑔)+(6.25×height(𝑐𝑚)−(5×age 𝑦)+𝑠BMR=(10×weight kg)+(6.25×height(cm)−(5×agey)+s where 𝑠 is the gender-specific offset.
Hourly Glycogen Burn:
Glycogen Burn (g/h)=0.25×𝐵𝑀𝑅/24×4
Glycogen Burn (g/h)=24×4 /0.25×BMR
25% of daily BMR is assumed to come from glucose
4 kcal/g represents the energy density of glycogen
Usage Example
User user = new User("Alex", 75.0, 180.0, 25, BMR.Gender.MALE);
BioEngine engine = new BioEngine();

// Set metabolic rate
engine.setMetabolicRate(user.getMetabolicRate());

// Add pre-workout carbohydrates (grams)
engine.addCarbs(50.0);

// Retrieve current glycogen level
System. out.println("Current Glycogen: " + engine.getReading() + " g");
Features
Real-time modeling of glycogen depletion and caloric expenditure
Nanosecond-precision updates for accurate tracking
Built-in validation and clamping to ensure physiological realism


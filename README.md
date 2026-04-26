# Academic Data Drift & Copy Behavior Analyzer

## Overview
This project analyzes how improper data copying (shallow copy) can lead to data drift and inconsistencies in student academic records. It uses Python, NumPy, and Pandas for statistical analysis and detection.

---

## Features
- Random student data generation
- Nested data structures (list of dictionaries)
- Shallow vs Deep Copy comparison
- Data mutation using math functions
- Statistical analysis (mean, standard deviation)
- Data drift detection
- Copy failure detection
- Manual calculation (without NumPy)

---

## Key Concept
Shallow copy shares inner objects, so modifying nested data affects the original dataset, causing copy failure. Deep copy prevents this issue.

---

## Workflow
1. Generate student data  
2. Create shallow and deep copies  
3. Apply mutations based on roll number  
4. Analyze using NumPy & Pandas  
5. Detect drift and classify system behavior  

---

## Technologies Used
- Python
- NumPy
- Pandas
- Random
- Math
- Copy module

---

## Output
- Original DataFrame  
- Shallow Copy DataFrame  
- Deep Copy DataFrame  
- Drift Value  
- Tuple Output (mean, drift, std deviation)  
- Final Classification  

---

## Result Categories
- Stable Data  
- Minor Drift  
- Critical Drift  
- Copy Failure Detected  

---

## Learning Outcome
- Understanding shallow vs deep copy
- Detecting data drift using statistics
- Applying personalized logic in coding
- Combining multiple Python libraries

---

# Heart disease risk prediction

A Streamlit app that estimates 10-year coronary heart disease risk from 13 clinical features, using a Random Forest classifier trained on the UCI Cleveland heart dataset extended to 1,018 rows.

## What it does

- Takes 13 clinical inputs: age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, resting ECG, maximum heart rate, exercise-induced angina, ST depression, ST slope, number of major vessels and thalassemia.
- Scales the inputs and returns a risk probability from the trained classifier.
- Adds a what-if simulator, SHAP-based explanation of which inputs moved the prediction, a risk timeline and a session history.
- Three interface modes (patient, clinician, admin) and an adjustable risk threshold.

## Limits

- 1,018 rows, one dataset, no external validation.
- A probability from this app is not a diagnosis and is not clinical guidance.
- The explainability view shows which inputs moved the prediction. It does not explain the patient.

## Source and licence

This repository is the public overview of the project: description and licence. The source code is private.

All rights reserved. No permission is granted to copy, modify, distribute, sublicense or reuse the project or the material here without prior written permission. See [LICENSE](LICENSE).

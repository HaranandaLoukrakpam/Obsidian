# [[Healthcare]]

[[Healthcare]] is the organized maintenance, restoration, and improvement of physical and mental health through the prevention, diagnosis, treatment, and recovery of illness, injury, and chronic conditions delivered by clinical professionals, health systems, and public health institutions.

## Levels of Care Delivery

* **[[Primary Care]]:** First-contact, continuous, and comprehensive outpatient care addressing routine illness, preventive screenings, immunizations, and chronic disease management (e.g., general practitioners, family medicine).
* **[[Secondary Care]]:** Specialized medical consultation and acute diagnostics provided upon referral from primary care providers (e.g., cardiologists, dermatologists, community hospitals).
* **[[Tertiary Care]]:** Highly specialized, resource-intensive inpatient care for complex conditions requiring advanced procedures and technology (e.g., neurosurgery, oncology centers, organ transplantation).
* **[[Quaternary Care]]:** Ultra-specialized, experimental, or uncommon diagnostic and surgical medicine concentrated in academic research hospitals.
* **[[Public Health]] & [[Preventive Medicine]]:** Population-level interventions targeting sanitation, epidemiology, vaccination campaigns, and health education rather than individual clinical treatment.

## System Models & Financing

* **[[Beveridge Model]]:** Healthcare is funded and provided directly by the government through general taxation as a public service (e.g., United Kingdom NHS).
* **[[Bismarck Model]]:** Healthcare is financed jointly by employers and employees through regulated, non-profit payroll-deducted sickness funds (e.g., Germany, Japan).
* **[[National Health Insurance]] (NHI):** Combines private-sector healthcare delivery with a single-payer, government-run insurance fund financed by taxes (e.g., Canada, South Korea).
* **[[Out-of-Pocket Model]] & Market-Based Systems:** Relies on private health insurance or direct point-of-service patient payments where universal coverage is absent or fragmented.

## Core Health Metrics & Formulations

* **[[Incidence Rate]]:** Measures the rate of new disease cases occurring in a population at risk over a specified time period:
  $$\text{Incidence Rate} = \frac{\text{Number of New Cases During Period}}{\text{Total Person-Time at Risk}}$$
* **[[Prevalence]]:** Measures the total proportion of a population living with a condition at a given point or period in time:
  $$\text{Prevalence} = \frac{\text{Total Existing Cases}}{\text{Total Population}}$$
* **[[Quality-Adjusted Life Year]] (QALY):** Standard health economics metric combining survival duration with health-related quality-of-life weights $w \in [0, 1]$:
  $$\text{QALY} = \sum_{t=1}^{T} w_t \cdot \Delta t$$
* **[[Incremental Cost-Effectiveness Ratio]] (ICER):** Evaluates the economic value of a medical intervention relative to a comparator:
  $$\text{ICER} = \frac{C_1 - C_0}{E_1 - E_0}$$
  where $C$ denotes total cost and $E$ denotes health effectiveness (typically measured in QALYs).

## Digital Health & Data Standards

* **[[Electronic Health Records]] (EHR):** Longitudinal digital patient charts storing clinical notes, laboratory results, prescriptions, and imaging.
* **Interoperability Standards:** [[HL7 FHIR]] (Fast Healthcare Interoperability Resources) for structured clinical data exchange, [[ICD-11]] for diagnostic classification, and [[SNOMED CT]] for standardized clinical terminology.
* **[[Clinical Decision Support Systems]] (CDSS) & [[Medical AI]]:** Predictive risk stratification, computer-aided medical imaging diagnostics ([[DICOM]]), and remote patient monitoring via [[Telemedicine]].

## Boundaries

* **[[Healthcare]] vs. [[Health]]:** [[Health]] is the holistic state of complete physical, mental, and social well-being (shaped heavily by [[Social Determinants of Health]] such as nutrition, housing, and environment), whereas [[Healthcare]] is the formal clinical and institutional system designed to protect and restore that state.
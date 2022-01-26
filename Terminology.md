The **Digital Health Connections model** is a representation of the system of services that can make up digital health software.

Much like the OSI model (https://en.wikipedia.org/wiki/OSI_model), the Digital Health Connections components is a stack of common services, functions, protocols, elements and terms.  The model partitions the information flow into 10 abstraction layers, from the common data elements to the highest level of representation of information occurs, with the Patient Health Manager.

  Questions and issues: This is represented as a linear stack or flow. However, it’s not linear or completely hierarchal. Do you have any suggestions on showing non-linearity?  
Trauma, surgery, and other medical disciplines may prescribe to parts of this model. We need to show those disciplines in the model.  

This is an open source project (https://github.com/goinvo/DigitalHealthServiceComponents), licensed under the Apache 2.0 license.
Please email us feedback: hello@goinvo.com.

*** 

## Making terms rules: 1 line definition a high schooler can understand, followed by 2-3 sentences of details, ending with 1-2 real, visual examples + references.


**Patient Health Manager** is the primary self-care front-end service(s) on an individual’s mobile phone that empowers them to take action for their health through:
1. tailored health education, prompts, and decision support
1. coordination of care between the patient, family, and clinical teams and
1. the individual’s ownership of their day-to-day health


**Clinician Health Manager** is the front-end service(s) on a clinician’s mobile phone that strengthens primary care delivery by:
1. supporting patient education
1. involving the patient, family, and clinical teams in each step of the process and
1. tracking significant data points

**Stakeholder Health Manager** is the front-end service(s) for a care-taker, parent, child or access-approved stakeholder to aid the patient in their care.

***

**Health Picture** is a patient's overall health status in one picture.

***

**Result Summary** is the return of information summary from a lab or test or wearable device.


**Result Detail** is the detailed biometric or lab report.

***

**Financial Trade-offs**

***

**Insurance Coverage**

***

**Costs**

***

**"Advice"**

***

**Care Plan** is a synthesis of all plans of care produced by the patient and their providers to managea person's health day to day. It serves as a continuous, conceptual framework shared by all of the care team members to guide the patient's care.


Reference: https://www.goinvo.com/features/careplans/

***

**Treatment Agent** provides evidence-driven, standards of care for conditions (based on each diagnosis).

***

**Diagnosis Agent** looks at health data, symptoms, and patterns to identify specific conditions and diagnosis. Working independently of the patient, or with the patient, or with the entire care team, ratchets up the quality and accuracy of the diagnosis. 

***

**Bioassay explained** in 5th grade level, labs explanation [how is this different from result summary?]


**Biometrics explained** is a summary of a patient's body measurements, physiological characteristics, and calculations, presented in an understandable story.

References:
https://en.wikipedia.org/wiki/Biometrics

***

**Condition Health Education**

**Population Health Education**

***

***

**Review of Systems (RoS)** is a checklist and catalog of a patient’s body systems, collected by a series of questions.

  A goal in healthcare is to have an accurate, up-to-date, and in-depth personal and family history. An always-evolving RoS aids in identifying signs and symptoms, creating care plans, and learning about a patient. Seeing a person’s entire system information and dynamics help to provide the right care, at the right time, at the right dose, in the right setting.

***

**Patient-Reported Health Data (PRDs)** is any status of a patient’s health coming directly from the patient, without any interpretation or interference.  

The patient is most under used health sensor in the entire healthcare system.  

Patient feelings, pain, environment, symptoms, and experiences can be captured in short, structured data through low-burden methods (such as voice, multi-second reporting, sound snippets, etc). The PRO Pump is the PRO collection service, which is critical for closing the learning health system loop.

[formerly PRO Pump]

References:
https://www.goinvo.com/vision/open-pro/

![](https://dd17w042cevyt.cloudfront.net/images/features/open-pro/platform.jpg?w=200)

***

**Patient Data Use Agreement (pDUA)** is a contract between the patient and a service provider that states in clear, simple language or graphics, how data will be used and accessed.

The pDUA is evidence for patients of how the service provider’s will use, or not use, their information. More than just terms & conditions, the pDUA gives options for the terms of the agreement itself. It allows everyone to assess the trustworthiness and practices of a third party service. Options also include how data is transitioned, if the agreement is terminated. Patients need to be on the same legal altitude as healthcare services, apps, and hospitals. A binding data contract, governed by the patients, is critical to putting patients in control and protecting patients from corporate overreach.

  References: 
datauseagreement.org 

1 pager:   https://www.healthcareitnews.com/news/why-patients-and-providers-need-model-patient-data-use-agreement 

***

A **Consent** process shows and tells the patient about the purpose, benefits, and risks of the medical activity they’re about to engage in. To proceed in using the product or completing the intervention, the patient needs to agree to participating and understands the pros and cons of participating.

  Guide to Designing Consent: https://www.goinvo.com/vision/patient-centered-consent/

  Sage Bionetworks Consent Toolkit: https://sagebionetworks.org/tools_resources/elements-of-informed-consent/

***

**Access Controls** for a Patient Data Manager shares data with anyone, as directed by the patient. The PDM always needs a patient’s permission before sharing data.  

Patients can share data for research, so scientists can learn more about humans and discover new treatments.
  One can share data automatically during an emergency. First responders would be able to see critical health information about the patient.  

Patients can review who has access to their data, and can stop sharing at any time.

***

**Outside Health Services API** integrates with third party health services [Part of PDM]

**EHR, PHR API** forwards data to all stakeholders [Part of PDM, Patient Data Receipt]

***

**Disclaimer**

***

An **Intervention Engine** uses patient health projections and relevant recommendations to care plan in near-real time. Intervention services feed digital care plans with personal health content and metrics, and behave autonomously or in-conjunction with medical providers.   

Poster: https://www.goinvo.com/old/images/features/careplans/part3/intervention_engine_poster_final.pdf

***

**Patient Behavior Model** is a psychologic, biologic, and environmental-based model of how a human acts and what stimulus they may best respond to. Personalized behavior interventions, based on a feedback loop of PRDs, physical and voice activities, and known conditions,  

***

**Clinical Decision Support (CDS)** services... Tools for patients and clinicians that aid in decision-making with diagnosis, treatment, and care planning. Models based on personal information and peer-reviewed evidence of many-like people, reveal options on how to diagnose or treat a condition or warn of possible futures.

  An example is the Mayo Clinic Statin CDS: https://statindecisionaid.mayoclinic.org/ 

***

**Health Score** is a data-driven summary (in a single number) of a person’s health risk. It’s based on a person’s determinants of health and aids health decision making at the individual and population levels. Over time, a health score indicates a person’s health and well-being, and suggests ways to improve the score.  

Reference: https://en.m.wikipedia.org/wiki/Health_Score


***

**Patient Data Manager (PDM)** is a digital service working on behalf of a patient to continually find, retrieve, add, edit, correct, and normalize data and construct a person’s longitudinal health record. Because a patient’s data comes from many places, the PDM takes it and puts it into the same place (one, comprehensive health record).    

Visual process diagram:
![](https://github.com/goinvo/DigitalHealthServiceComponents/blob/main/design/concepts/PDReceipt_PDM_PDUA_StdPHR.png)


***

**Manual Inputs** is required for any data in your record. Mistakes happen. This is why you can correct and comment on your data.   

***

**Patient Data Receipt (PDR)** is a digital record, a data record, of what happened at an encounter. Every clinical visit, every reading from a wearable, and all activity is digitally captured. The transaction between the service(s) and that patient is recorded in a PDR, and sent to the patient and legally required parties.   

***

**Standard Patient Health Record** is a nationally shared and consistent definition of health data (structure, terminology, content) for the US and planet. It's a specification that contains definitions for all critical patient information such as ID, emergency care, primary care, oncology care, with future extensions for representing human biology, behavior, environment, and social circumstances in code.

Reference: http://standardhealthrecord.org/

***

**Financial Data**

**EHR Data**

**Study Data** such as SDoH questions, onboarding questionnaires, etc.

**Wearables Data**

**Bioassay Data**

**Genome Data**

**Social, Behavioral, Environmental Data**

**Standard Primary Care Core Data** (think US CDI v2+)

**Life Data**


***

**Common Data Elements**

Human and machine-readable definitions (key terms or concepts) of health data elements used to describe human biology, activity, and scenarios. A data element is like an attribute, which then maps to a value or set of values.

   Standard Health Record: http://standardhealthrecord.org/ https://github.com/standardhealth

  NIH Common Data Elements: https://cde.nlm.nih.gov/home

***


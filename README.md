# Crop Health Early Warning & Advisory System: UML Diagrams

UML design for the problem statement **"Early detection and management of crop diseases and pest
infestations"**. All diagrams were drawn in **StarUML 7**, and the images were exported with
StarUML's built-in diagram exporter.

> **Problem in short:** farmers often notice diseases and pests only after the damage has spread.
> Extension staff and laboratories are not always available, and weather, crop stage, variety,
> soil and local pest history are rarely combined into farm-level alerts. The system should
> provide image-based detection, trap/sensor inputs, weather-based risk forecasting, hotspot
> maps, expert validation, multilingual IPM advisories with safe pesticide use, lab referral,
> follow-up monitoring, learning from field confirmations, and dashboards for officials.

**Full explanation:** [`ARCHITECTURE.md`](ARCHITECTURE.md) explains the system architecture (components
and data flows) and then each diagram: what it shows, how to read its symbols, and a step-by-step
walkthrough, plus quick answers for the viva.

## Contents

| Path | What it is |
|---|---|
| `CropHealth-UML.mdj` | StarUML project with every model and diagram. It is saved so that older StarUML versions show it the same way (see [Opening the model](#opening-the-model)) |
| `ARCHITECTURE.md` | System architecture and a detailed explanation of every diagram |
| `diagrams/CropHealth-UML-all-diagrams.pdf` | All 16 diagrams in one PDF, one per page. Opens on any PC without StarUML |
| `diagrams/png/` | PNG export of every diagram |
| `diagrams/svg/` | SVG export of every diagram (sharp at any zoom) |
| `docs/DIAGRAM_PLAN.md` | The plan written before drawing: what each diagram contains and why |
| `ui/index.html` | Clickable UI prototype of the system (mobile app and web portal). Opens in any browser, with no install or internet needed (see [UI prototype](#ui-prototype)) |

## How each requirement is covered

| Requirement from the problem statement | Use case | Sequence diagram |
|---|---|---|
| Image-based symptom identification | Diagnose Crop from Image | SD03 |
| IPM actions + safe pesticide use | Get IPM Advisory | SD04 |
| Multilingual advisories | View Alerts & Advisories | SD05 |
| Pest-trap / sensor inputs | Submit Trap & Sensor Data | SD06 |
| Weather-based risk forecasting | Forecast Pest & Disease Risk | SD07 |
| Expert validation | Validate Diagnosis | SD08 |
| Referral to laboratories | Refer Case to Lab | SD09 |
| Follow-up monitoring | Record Follow-up & Feedback | SD10 |
| Hotspot mapping + dashboards for officials | View Dashboard & Hotspot Map | SD11 |
| Learning from field confirmations | Retrain AI Model | SD12 |
| Crop stage, variety, soil as context | Manage Farm Profile | SD02 |
| Role-based access | Login | SD01 |

## UI prototype

`ui/index.html` is a clickable prototype of the system's screens, built from the use cases and sequence
diagrams in this repository. It is a single HTML file with no dependencies, so it works offline on any PC.

**To open it:** double-click `ui/index.html`, or drag it into Chrome, Edge or Firefox. On another PC,
download the repository (*Code → Download ZIP* on GitHub), unzip it and open the same file.

Log in as any role. The demo mobile number is filled in for each role and any password works.

| Role | Client | What to try | Use cases shown |
|---|---|---|---|
| Farmer | Mobile app | Diagnose a sample photo, read the advice in English, Kannada or Hindi, check alerts, edit the farm profile | Login, Manage Farm Profile, Diagnose Crop from Image, Get IPM Advisory, View Alerts & Advisories |
| Extension worker | Mobile app | Diagnose a crop for a farmer, enter a trap count above the threshold, record a follow-up visit | Diagnose Crop from Image, Submit Trap & Sensor Data, Record Follow-up & Feedback |
| Agri expert | Web portal | Confirm or correct an uncertain diagnosis, send a case to a lab and record the result | Validate Diagnosis, Refer Case to Lab |
| Agriculture officer | Web portal | See the hotspot map and dashboard, run the daily risk forecast | View Dashboard & Hotspot Map, Forecast Pest & Disease Risk |
| Admin | Web portal | Retrain the AI model, add a user | Retrain AI Model, Login |

Use the *View as* menu at the top to switch roles and follow one case from the photo to the closed case.
Each case shows its journey through the states of the state diagram. The AI results, weather and SMS
alerts are simulated, everything is saved only in your browser, and *Reset demo data* on the login page
starts again.

---

## 1. Use Case Diagram

![Use case diagram](diagrams/png/01_use_case_diagram.png)

* **Actors:** Farmer, Extension Worker, Agri Expert, Agriculture Officer and Admin all
  specialise the abstract **User**, so *Login* is drawn only once. **Weather Service** and
  **IoT Sensor** are external systems.
* **«include»:** every *Diagnose Crop from Image* always runs *Get IPM Advisory*.
* **«extend»:** *Refer Case to Lab* runs only when the expert decides a lab test is needed
  during *Validate Diagnosis*.

## 2. Class Diagram

![Class diagram](diagrams/png/02_class_diagram.png)

* **17 classes in three groups:** users (top), the diagnosis core (middle) and early warning (bottom right).
* **Inheritance:** `User` is abstract, and the five user roles inherit `userId`, `name`, `phone`, `language`, `login()` and `logout()` from it.
* **`Diagnosis` is the central class.** It analyzes `CropImage`s, is generated by the `AIModel`, identifies a `PestDisease`, is validated by an `AgriExpert`, can be referred to a `LabReferral`, results in an `Advisory`, and is tracked by `FollowUp` visits. Its `status` holds the current state from the state diagram.
* **Early warning:** a `RiskAlert` is based on `WeatherData` and `SensorReading`, and warns about a `PestDisease`.
* `AIModel`'s operations (`predict`, `retrain`, `deploy`) are exactly the messages it receives in SD03 and SD12.

## 3. Sequence Diagrams (one per use case)

All sequence diagrams use the same simple participants: the **actor**, the **MobileApp**
(farmer, extension worker) or **WebPortal** (expert, officer, admin), the **Server**, the
**AIModel**, the **Database**, and the **NotificationService**. Solid arrows are calls, dashed
arrows are replies, `alt` / `opt` boxes show conditions, and `ref` boxes point to another
sequence diagram.

### SD01 – Login
![SD01](diagrams/png/03_sequence_01_login.png)

### SD02 – Manage Farm Profile
![SD02](diagrams/png/03_sequence_02_manage_farm_profile.png)

### SD03 – Diagnose Crop from Image
![SD03](diagrams/png/03_sequence_03_diagnose_crop_from_image.png)

### SD04 – Get IPM Advisory (included in SD03)
![SD04](diagrams/png/03_sequence_04_get_ipm_advisory.png)

### SD05 – View Alerts & Advisories
![SD05](diagrams/png/03_sequence_05_view_alerts_and_advisories.png)

### SD06 – Submit Trap & Sensor Data
![SD06](diagrams/png/03_sequence_06_submit_trap_and_sensor_data.png)

### SD07 – Forecast Pest & Disease Risk
![SD07](diagrams/png/03_sequence_07_forecast_pest_and_disease_risk.png)

### SD08 – Validate Diagnosis
![SD08](diagrams/png/03_sequence_08_validate_diagnosis.png)

### SD09 – Refer Case to Lab (extends SD08)
![SD09](diagrams/png/03_sequence_09_refer_case_to_lab.png)

### SD10 – Record Follow-up & Feedback
![SD10](diagrams/png/03_sequence_10_record_follow_up_and_feedback.png)

### SD11 – View Dashboard & Hotspot Map
![SD11](diagrams/png/03_sequence_11_view_dashboard_and_hotspot_map.png)

### SD12 – Retrain AI Model
![SD12](diagrams/png/03_sequence_12_retrain_ai_model.png)

## 4. State Diagram: Diagnosis Lifecycle

![State diagram](diagrams/png/04_state_diagram.png)

A diagnosis moves through **Submitted → Analyzing → Diagnosed → Under Treatment → Resolved**.
A poor image sends it to *Image Rejected* until the farmer retakes it. Low AI confidence sends it
to *Expert Review*, and the expert can request *Lab Testing*. If the crop is not improving during
treatment, the case goes back to *Expert Review*. Resolved cases are saved for AI retraining.

## 5. Activity Diagram: Crop Health Workflow

![Activity diagram](diagrams/png/05_activity_diagram.png)

The diagram uses four swimlanes: Farmer, System, Agri Expert and Extension Worker. The flow
covers capture and upload, the image quality check, AI detection, expert validation with an
optional lab test, and IPM advisory generation. Next, the advisory is sent in the local language
while the hotspot map is updated in parallel (fork/join). It ends with treatment, a follow-up
visit, and either saving the confirmation for AI retraining or sending the case back to the
expert.

---

## Opening the model

1. Install [StarUML](https://staruml.io).
2. Use *File → Open* and choose `CropHealth-UML.mdj`.
3. The Model Explorer is organised as **Use Case Model**, **Domain Model** (class diagram),
   **System Components**, **Sequence Diagrams** (SD01–SD12) and **Behaviour** (state and activity diagrams).

### On an older StarUML (for example, college lab PCs)

The model was made in StarUML 7. When StarUML 7 saves a file, it normally leaves out every setting that
is at its default value. Older versions fill in missing settings with *their own* defaults. So a normal
StarUML 7 file can look slightly different in them: association names get a `+` in front (`+owns`), and
some right-angled lines are drawn diagonally.

To avoid that, `CropHealth-UML.mdj` in this repository is saved with **every setting written out**.
Every element type it uses already existed in older StarUML versions. The file was also checked by loading
it the way older versions load files, and all 16 diagrams came out identical to the images in `diagrams/`.

* Check the lab's version with *Help → About StarUML*.
* **Keep this file as it is for the lab.** If you edit and save it in StarUML 7, it goes back to the
  normal StarUML 7 format. It will still open in older versions, but with the small differences above. To
  fix them in the older version, select the association lines and turn off *Format → Show Visibility*.
  For lines that should be right-angled, use *Format → Line Style → Rectilinear*.
* If the lab's StarUML cannot open the file at all, use `diagrams/CropHealth-UML-all-diagrams.pdf` or the
  PNG/SVG images. They open on any PC.

# System Architecture & Diagram Guide

**Crop Health Early Warning & Advisory System: UML design in StarUML**

This guide explains how the whole system is put together. It then walks through each of the five
UML diagram types one at a time: what the diagram shows, how to read its symbols, and a walkthrough
you can use when presenting it. The images are in `diagrams/png/`, all diagrams are in one PDF at
`diagrams/CropHealth-UML-all-diagrams.pdf`, and the editable model is `CropHealth-UML.mdj`.

## Contents

1. [The problem and the idea](#1-the-problem-and-the-idea)
2. [System architecture](#2-system-architecture)
3. [How the five diagrams fit together](#3-how-the-five-diagrams-fit-together)
4. [Use case diagram](#4-use-case-diagram)
5. [Class diagram](#5-class-diagram)
6. [Sequence diagrams](#6-sequence-diagrams)
7. [State diagram](#7-state-diagram-diagnosis-lifecycle)
8. [Activity diagram](#8-activity-diagram-crop-health-workflow)
9. [How the diagrams stay consistent](#9-how-the-diagrams-stay-consistent)
10. [Quick answers for the viva](#10-quick-answers-for-the-viva)

---

## 1. The problem and the idea

**Problem.** Farmers usually notice a pest or disease only after it has already spread. Extension
staff and laboratories are few, and weather, crop stage, variety, soil and local pest history are
rarely combined into a warning for a particular farm.

**Idea.** A mobile app and a web portal, both connected to one central server:

* A farmer photographs a sick plant. An AI model identifies the pest or disease in seconds, and the
  farmer gets an **IPM advisory** (what to do, which pesticide is safe, what dose) in their own language.
* Uncertain results go to an **agri expert**. Difficult cases are referred to a **laboratory**.
* An **extension worker** visits the farm later to check that the treatment worked. Confirmed cases are
  used to **retrain the AI model**, so it keeps getting better.
* Separately, the system combines **weather forecasts** with **pest-trap and sensor counts** to warn
  every farmer in a region *before* an outbreak.
* **Agriculture officers** see hotspots on a map and a dashboard.

---

## 2. System architecture

### 2.1 Architecture style

The system uses a **three-tier (client-server) architecture**:

| Tier | Parts | Job |
|---|---|---|
| Presentation | Mobile App, Web Portal | What users see and touch |
| Application | Server, AI Model, Notification Service | All business rules and processing |
| Data | Database | Stores everything permanently |

Two **external systems** feed data in: a **Weather Service** and **IoT sensors / pest traps**.

Why this style:

* **One set of rules.** Every user goes through the same server, so all business logic lives in one place.
* **Thin clients.** The phone app only captures, shows and sends data. That keeps it light enough for cheap phones.
* **Replaceable AI.** The model lives on the server, so it can be retrained and swapped without
  updating every phone.

### 2.2 Architecture diagram

```
 PRESENTATION TIER
 +-----------------------------+             +-----------------------------+
 |         Mobile App          |             |         Web Portal          |
 |  Farmer, Extension Worker   |             | Agri Expert, Officer, Admin |
 | photo + GPS, local language |             | case review, lab referral,  |
 | voice, trap counts, visits  |             | dashboard, map, retraining  |
 +--------------+--------------+             +--------------+--------------+
                |             HTTPS / REST API              |
                +---------------------+---------------------+
                                      |
 APPLICATION TIER                     v
 +-------------------------------------------------------------------------+
 |                                 Server                                  |
 |   Login & roles           Farm profiles           Diagnosis workflow    |
 |   IPM advisories          Risk forecasting        Lab referrals         |
 |   Follow-ups              Hotspots & dashboard    AI model retraining   |
 +------+-----------------+-------------------+-------------------+--------+
        |                 |                   |                   ^
        v                 v                   v                   |
 +-------------+  +---------------+  +----------------+  +-----------------+
 |  AI Model   |  |   Database    |  |  Notification  |  | External inputs |
 |  predict()  |  |  (DATA TIER)  |  |    Service     |  | Weather Service |
 |  retrain()  |  | users, farms, |  | SMS / app push |  |  IoT sensors &  |
 |  deploy()   |  | cases, alerts |  |   to farmers   |  |   pest traps    |
 +-------------+  +---------------+  +----------------+  +-----------------+
```

### 2.3 Components

| Component | Used by | Responsibilities | Where it appears |
|---|---|---|---|
| **Mobile App** | Farmer, Extension Worker | Takes photos with GPS. Shows results and alerts in the local language as text and voice. Handles the farm profile, trap counts and follow-up visits. | `MobileApp` lifeline in SD01, SD02, SD03, SD05, SD06, SD10 |
| **Web Portal** | Agri Expert, Agriculture Officer, Admin | Lets experts review pending cases and refer them to a lab. Gives officers the dashboard, hotspot map and reports, and the admin the AI retraining. | `WebPortal` lifeline in SD08, SD09, SD11, SD12 |
| **Server** | Both clients | Handles login and roles, and validates input. Runs the diagnosis workflow and builds and translates IPM advisories. Checks thresholds, runs the daily risk forecast, and manages referrals, follow-ups and hotspot detection. | `Server` lifeline in every sequence diagram |
| **AI Model** | Server | `predict(image)` returns the pest or disease and a confidence. `retrain(newData)` returns the new accuracy. `deploy()` puts a better model into use. | `AIModel` class, and lifeline in SD03 and SD12 |
| **Database** | Server | Stores users, farms, images, diagnoses, advisories, readings, alerts, referrals and follow-ups. | `Database` lifeline |
| **Notification Service** | Server | Sends SMS and app notifications in the farmer's language. | `NotificationService` lifeline in SD07, SD08, SD09 |
| **Weather Service** (external) | Server | Supplies the temperature, humidity and rainfall forecast for a region. | Actor in the use case diagram, lifeline in SD07 |
| **IoT Sensor / pest trap** (external) | Server | Sends readings automatically. | Actor in the use case diagram, lifeline in SD06 |

### 2.4 The three main flows

**Flow 1: diagnose and advise (the core flow).**

1. The farmer (or an extension worker) photographs the crop, and the app uploads the photo with its GPS location.
2. The server asks the AI model for a prediction (pest or disease, plus a confidence) and saves a `Diagnosis`.
3. If confidence is **80% or more**, the server builds the IPM advisory right away. The advisory lists the cultural,
   biological and chemical options and picks a safe pesticide, dose and waiting period. The server then translates it,
   saves it and sends it to the farmer.
4. If confidence is **below 80%**, the case goes to an agri expert. The expert confirms or corrects it, or
   refers it to a lab first.
5. Later an extension worker visits the farm. Solved cases are closed and saved as training data.
   Unsolved cases go back to the expert.

Shown in: SD03, SD04, SD08, SD09, SD10, the state diagram and the activity diagram.

**Flow 2: early warning.**

1. IoT sensors send readings automatically, and extension workers type in pest-trap counts. The server
   stores them and flags the area if a count crosses a threshold.
2. Once a day the server gets the weather forecast for each region. It combines that with recent readings
   and crop stages and calculates a risk level (LOW, MEDIUM or HIGH).
3. If the risk is **HIGH**, the Notification Service sends an SMS or app alert in the local language to the farmers in that region.

Shown in: SD06 and SD07. The farmer reads the alerts in SD05.

**Flow 3: monitor and improve.**

1. Agriculture officers open the dashboard for a district. It shows cases, forecasts and alerts, plus
   hotspots worked out from the case locations. Officers can export a PDF report.
2. The admin retrains the AI model with the confirmed cases. The new version is used only if its
   accuracy is better.

Shown in: SD11 and SD12.

### 2.5 Where each requirement is handled

| Requirement (problem statement) | How the design handles it | Diagrams / classes |
|---|---|---|
| Image-based symptom identification | Phone camera, then `AIModel.predict()` | Diagnose Crop from Image, SD03, `CropImage`, `Diagnosis`, `AIModel` |
| Pest-trap or sensor inputs | IoT sensors and manual trap entry, then a server threshold check | Submit Trap & Sensor Data, SD06, `SensorReading` |
| Weather-based risk forecasting | Weather Service plus a daily server forecast | Forecast Pest & Disease Risk, SD07, `RiskAlert`, `WeatherData` |
| Geospatial hotspot mapping | GPS on every photo, then `findHotspots()` on the server | SD11, `CropImage.gpsLocation`, `Farm.location` |
| Expert validation | Web portal for agri experts | Validate Diagnosis, SD08, the *Expert Review* state |
| Multilingual advisories | `User.language`, server translation, Notification Service, voice playback | SD04, SD05, SD07, `Advisory.language` |
| IPM actions and safe input usage | `generateAdvisory()` and `selectSafePesticide(dose, waitingPeriod)` | Get IPM Advisory, SD04, `Advisory`, `PestDisease.ipmMeasures` |
| Referral to extension staff and labs | Lab referral by the expert, field visits by extension workers | Refer Case to Lab, SD09, SD10, `LabReferral`, `FollowUp` |
| Follow-up monitoring | Extension worker records each visit | Record Follow-up & Feedback, SD10, the *Under Treatment* state |
| Learning from field confirmations | Confirmed cases are added to training data, then `AIModel.retrain()` | SD10, SD12, the *Resolved* state |
| Dashboards for officials | Web portal dashboard and PDF report | View Dashboard & Hotspot Map, SD11 |
| Crop stage, variety, soil as context | Farm profile, then `getCropStage()` | Manage Farm Profile, SD02, `Farm` |

### 2.6 Suggested technologies (if you are asked how you would build it)

These choices are not part of the UML. They are a realistic answer if an examiner asks.

| Part | A sensible choice |
|---|---|
| Mobile App | Android app (Kotlin or Flutter) using the camera, GPS and text-to-speech |
| Web Portal | React (or plain HTML/JS) with Leaflet and OpenStreetMap for the hotspot map |
| Server | REST API in Python (FastAPI or Flask) or Node.js |
| AI Model | CNN image classifier (e.g. MobileNet or EfficientNet) trained on public plant-disease images (such as PlantVillage) plus confirmed field photos |
| Database | PostgreSQL with PostGIS for locations |
| Notifications | SMS gateway plus Firebase Cloud Messaging |
| Weather | A weather API such as OpenWeatherMap, or the national weather service |

---

## 3. How the five diagrams fit together

| Diagram | Question it answers | Kind | In this project |
|---|---|---|---|
| Use case | Who uses the system, and for what? | Requirements (outside view) | 1 diagram: 8 actors, 12 use cases |
| Class | What information does the system keep, and how is it connected? | Structure | 1 diagram: 17 classes, 14 associations, 1 inheritance tree |
| Sequence | For one use case, in what order do the parts talk to each other? | Behaviour (interaction) | 12 diagrams, one per use case |
| State | What stages does one diagnosis case go through? | Behaviour (one object) | 8 states of a `Diagnosis` |
| Activity | What is the whole workflow, and who does each step? | Behaviour (whole process) | 4 swimlanes, 13 actions |

A simple order for presenting: **use case** (what the system does), then **class** (what data it
keeps), then **sequence** (how each use case works inside), then **state** (the life of one case),
and finally **activity** (the full process end to end).

---

## 4. Use case diagram

![Use case diagram](diagrams/png/01_use_case_diagram.png)

**What it shows.** The diagram shows four things:

* the system boundary: the large rectangle named *Crop Health Early Warning & Advisory System*;
* the **actors** outside it;
* the **12 use cases**, the services the system offers;
* how the actors and use cases are related.

It describes *what* the system does, not *how*.

### How to read it

| Symbol | Meaning |
|---|---|
| Stick figure | **Actor**: a role that uses the system (a person, a device or another system) |
| Oval | **Use case**: one goal an actor can achieve with the system |
| Large rectangle | **System boundary**: everything inside it is what we are building |
| Plain line (actor to use case) | The actor takes part in that use case |
| Line with a hollow triangle | **Generalization**: Farmer *is a* User, so it inherits what User can do |
| Dashed arrow labelled «include» | The base use case **always** uses the included one |
| Dashed arrow labelled «extend» | The extending use case adds **optional** behaviour to the base, only under a condition |

### Actors

| Actor | Kind | What it does |
|---|---|---|
| *User* | Abstract (name in italics) | Parent of every human role. Linked only to *Login*. |
| Farmer | Primary | Manages the farm profile, diagnoses crops from photos, reads alerts and advisories |
| Extension Worker | Primary | Diagnoses crops for farmers, submits pest-trap/sensor data, records follow-up visits |
| Agri Expert | Primary | Validates uncertain diagnoses (and may refer them to a lab) |
| Agriculture Officer | Primary | Views the dashboard and the hotspot map |
| Admin | Primary | Retrains the AI model |
| IoT Sensor «device» | Secondary (external device) | Sends sensor and trap readings automatically |
| Weather Service «system» | Secondary (external system) | Supplies weather forecasts |

*Primary* actors start a use case. *Secondary* actors are other systems or devices that the system talks to.
*User* is **abstract**: nobody logs in as a plain "User", only as one of the five roles.

### Use cases

| # | Use case | Actor(s) | What happens | Sequence diagram |
|---|---|---|---|---|
| 1 | Login | User (so every role) | Sign in with phone and password; the role decides which screens you get | SD01 |
| 2 | Manage Farm Profile | Farmer | Save crop, variety, sowing date and soil type; the system works out the crop stage | SD02 |
| 3 | Diagnose Crop from Image | Farmer, Extension Worker | Upload a crop photo with GPS; the AI names the pest or disease and its confidence | SD03 |
| 4 | Get IPM Advisory | none (included by 3) | Build the treatment: IPM options, a safe pesticide, its dose and waiting period, translated | SD04 |
| 5 | View Alerts & Advisories | Farmer | See alerts sorted by risk level and listen to them as voice | SD05 |
| 6 | Submit Trap & Sensor Data | Extension Worker, IoT Sensor | Trap counts and sensor readings come in; the area is flagged if a count is above the threshold | SD06 |
| 7 | Forecast Pest & Disease Risk | Weather Service | A daily risk calculation; HIGH risk sends an SMS or app alert | SD07 |
| 8 | Validate Diagnosis | Agri Expert | Confirm or correct low-confidence results | SD08 |
| 9 | Refer Case to Lab | none (extends 8) | Create a lab referral and notify the lab and the farmer | SD09 |
| 10 | Record Follow-up & Feedback | Extension Worker | Record the outcome of a field visit; close or reopen the case | SD10 |
| 11 | View Dashboard & Hotspot Map | Agriculture Officer | Charts, a hotspot map and a downloadable PDF report | SD11 |
| 12 | Retrain AI Model | Admin | Retrain the AI with confirmed cases; use the new model only if it is better | SD12 |

### Relationships

* **Generalization (User and the five roles).** *Login* is drawn once, for *User*, and every role
  inherits it. That avoids five extra lines.
* **«include»: Diagnose Crop from Image → Get IPM Advisory.** A diagnosis is not finished until an
  advisory has been produced. That happens immediately for confident results, or after the expert
  confirms the others. The arrow points **from the base use case to the included one**.
* **«extend»: Refer Case to Lab → Validate Diagnosis**, condition *lab test needed*. A lab referral
  happens only sometimes, during validation. The arrow points **from the extension to the base use case**.
* **Forecast Pest & Disease Risk has no human actor.** The server runs it on a daily schedule, using the
  Weather Service.

**In one minute:** *"There are five kinds of users, and all of them are special cases of a general User
who can log in. Farmers and extension workers diagnose crops from photos in the mobile app, and every
diagnosis includes an IPM advisory. Experts validate uncertain diagnoses, which can be extended by
referring the case to a lab. Extension workers also submit trap counts and record follow-ups, officers
watch the dashboard, and the admin retrains the AI. Two non-human actors feed data in: IoT sensors and
a weather service."*

---

## 5. Class diagram

![Class diagram](diagrams/png/02_class_diagram.png)

**What it shows.** The diagram has three parts:

* the information the system keeps: **classes** and their **attributes**;
* what each class can do: its **operations**;
* how the classes are connected: **associations** and **inheritance**.

It is the blueprint for the database tables and the code.

### How to read it

| Notation | Meaning |
|---|---|
| Box with three parts | Class name / attributes / operations |
| *User* in italics | **Abstract class**: never created directly, only through its subclasses |
| `-name: String` | Private (`-`) attribute `name` of type `String` |
| `+login(): Boolean` | Public (`+`) operation that returns a `Boolean` |
| Line with a verb (`owns`) | **Association**; read it as a sentence: *Farmer owns Farm* |
| `1`, `0..1`, `0..*`, `1..*` | **Multiplicity**: exactly one, zero or one, any number, at least one |
| Line ending in a hollow triangle | **Generalization (inheritance)**: *Farmer is a User* |

**Reading a multiplicity:** the number next to a class says how many objects of *that* class are linked
to *one* object at the other end. *Farmer `1` owns `1..*` Farm* means each farmer owns at least one
farm, and each farm belongs to exactly one farmer.

### The 17 classes, in three groups

**Users (top).** `User` is abstract. It holds what every role shares: `userId`, `name`, `phone`, `language`,
`login()` and `logout()`. Each subclass adds what is special about its role:

| Class | Extra attribute | Operations |
|---|---|---|
| `Farmer` | `village` | `uploadCropImage()`, `viewAlerts()` |
| `ExtensionWorker` | `area` | `submitTrapData()`, `recordFollowUp()` |
| `AgriExpert` | `specialization` | `validateDiagnosis()`, `referToLab()` |
| `AgricultureOfficer` | `district` | `viewDashboard()` |
| `Admin` | none | `retrainModel()`, `manageUsers()` |

The `language` attribute in `User` is what makes every advisory and alert multilingual.

**Diagnosis core (middle).**

| Class | Key attributes | Operations | What it is |
|---|---|---|---|
| `Farm` | `location`, `soilType`, `cropName`, `variety`, `sowingDate` | `getCropStage()` | The farm profile. Gives the crop context; the stage comes from the sowing date. |
| `CropImage` | `imageUrl`, `capturedOn`, `gpsLocation` | none | A photo the farmer uploads. Its GPS feeds the hotspot map. |
| `Diagnosis` | `diagnosisId`, `confidence`, `status`, `date` | `confirm()`, `close()` | **The central class**: one case from photo to closure |
| `AIModel` | `version`, `accuracy` | `predict(image: CropImage): Diagnosis`, `retrain(newData): float`, `deploy()` | The image classifier |
| `PestDisease` | `name`, `type`, `symptoms`, `ipmMeasures` | none | Catalogue of known pests and diseases with their IPM measures |
| `LabReferral` | `labName`, `status`, `result` | `updateResult()` | A case sent to a laboratory |
| `Advisory` | `recommendation`, `pesticide`, `dosage`, `safetyNote`, `language` | `translate(lang)` | The treatment advice sent to the farmer |
| `FollowUp` | `visitDate`, `outcome`, `problemSolved` | `record()` | An extension worker's field visit |

**Early warning (bottom right).**

| Class | Key attributes | Operations | What it is |
|---|---|---|---|
| `RiskAlert` | `region`, `riskLevel`, `message`, `date` | `calculateRisk()`, `send()` | The risk worked out for a region, and the alert sent about it |
| `WeatherData` | `temperature`, `humidity`, `rainfall` | none | Data from the Weather Service |
| `SensorReading` | `sensorType`, `value`, `recordedAt` | none | Data from IoT sensors and pest traps |

### The 14 associations, read as sentences

| Association | Read it as |
|---|---|
| Farmer `1` — owns — `1..*` Farm | A farmer owns one or more farms; each farm has one owner. |
| ExtensionWorker `1` — conducts — `0..*` FollowUp | An extension worker conducts any number of follow-up visits. |
| AgriExpert `0..1` — validates — `0..*` Diagnosis | An expert validates many diagnoses; a diagnosis is validated by at most one expert (confident ones need none). |
| Admin `1` — retrains — `1` AIModel | The admin is responsible for retraining the model. |
| Farm `1` — has — `0..*` CropImage | Photos are taken on a farm. |
| Diagnosis `1` — analyzes — `1..*` CropImage | A diagnosis is based on one or more photos. |
| AIModel `1` — generates — `0..*` Diagnosis | Every diagnosis is produced by the AI model. |
| Diagnosis `0..*` — identifies — `1` PestDisease | Each diagnosis names exactly one pest or disease. |
| Diagnosis `1` — referred to — `0..1` LabReferral | A case can be sent to a lab at most once. |
| Diagnosis `1` — results in — `0..1` Advisory | A case leads to one advisory (none while it is still being reviewed). |
| Diagnosis `1` — tracked by — `0..*` FollowUp | A case can have several follow-up visits. |
| RiskAlert `0..*` — warns about — `1` PestDisease | Each alert is about one pest or disease. |
| RiskAlert `0..*` — based on — `1..*` WeatherData | An alert is worked out from one or more weather records. |
| RiskAlert `0..*` — uses — `0..*` SensorReading | It also uses any number of sensor and trap readings. |

### Design decisions worth mentioning

* **Inheritance** puts the login data in one place instead of repeating it in five classes.
* **`Diagnosis` is the hub.** Everything about one case connects to it, so a case can be followed from
  start to end.
* **`Diagnosis.status`** stores the case's current state from the state diagram (Submitted, Analyzing,
  Diagnosed and so on).
* **`PestDisease` joins the two halves.** Diagnoses *identify* it and risk alerts *warn about* it.
* **`RiskAlert`** keeps the forecast and the alert in one class, which keeps the model small.
* The operations of `AIModel` are exactly the messages it receives in the sequence diagrams:
  `predict(image)` in SD03, and `retrain(newData)` and `deploy()` in SD12.

---

## 6. Sequence diagrams

**What they show.** For one use case, the diagram shows which objects take part and the exact order of
the messages between them. Time runs from top to bottom. There is one sequence diagram for each use case (SD01 to SD12).

### How to read them

| Notation | Meaning |
|---|---|
| Box at the top with a dashed line below | **Lifeline**: one participant over time (`: Server` means "an object of class Server") |
| Stick figure at the top | The actor that starts the interaction |
| Thin rectangle on a lifeline | **Activation**: the participant is busy doing work |
| Solid line with a filled arrowhead | **Synchronous call**: the caller waits for the answer |
| Solid line with an open arrowhead | **Asynchronous message**: the caller does not wait (notifications, sensor readings) |
| Dashed line | **Reply**, or the returned value |
| Arrow that loops back to the same lifeline | **Self call**: an internal step such as `checkPassword()` |
| `alt` box split by a dashed line | **If / else**: only the part whose `[guard]` is true runs |
| `opt` box | **Optional**: runs only if its `[guard]` is true |
| `ref` box | **Reference**: "the steps of this other sequence diagram happen here" |
| `1 :`, `2 :` before a message | Message order |

**Participants used throughout:** the **actor**, then **MobileApp** (farmers, extension workers) or
**WebPortal** (experts, officers, admin), then the **Server**, **AIModel**, **Database**,
**NotificationService**, and any external actor (**IoT Sensor**, **Weather Service**).

### Walkthrough of each diagram

**SD01 – Login** (User, MobileApp, Server, Database)

![SD01](diagrams/png/03_sequence_01_login.png)

1. The user enters a phone number and password, and the app calls `login(phone, password)`.
2. The server fetches the user record with `findUser(phone)` and runs `checkPassword()`.
3. **alt:** if the credentials are valid, `loginSuccess(role)` opens the home screen for that role. If not, `loginFailed` shows an error.

**SD02 – Manage Farm Profile** (Farmer, MobileApp, Server, Database)

![SD02](diagrams/png/03_sequence_02_manage_farm_profile.png)

1. The farmer enters crop, variety, sowing date and soil type, and the server runs `validateDetails()`.
2. **alt:** if the details are valid, the server calls `insertFarm`, gets back a `farmId`, runs `calculateCropStage()` and the app shows the profile.
3. If they are invalid, the server returns `validationErrors` and the app highlights the wrong fields.

**SD03 – Diagnose Crop from Image** (Farmer, MobileApp, Server, AIModel, Database)

![SD03](diagrams/png/03_sequence_03_diagnose_crop_from_image.png)

1. The farmer takes a photo, and the app uploads it with GPS.
2. The server calls `predict(image)` on the AI model, which returns the pest or disease and a confidence. The result is saved with `saveDiagnosis`.
3. **alt:** if confidence is 80% or more, **`ref` Get IPM Advisory** (SD04) runs and the diagnosis is returned with its advisory.
4. If confidence is below 80%, the server calls `markForExpertReview` and the farmer is told an expert will check the case.
5. Either way, the app shows the result in the local language.

**SD04 – Get IPM Advisory** (Server, Database), *included in SD03*

![SD04](diagrams/png/03_sequence_04_get_ipm_advisory.png)

1. The server runs `generateAdvisory(diagnosis)` and calls `getIPMMeasures(pestOrDisease, cropStage)`, which returns cultural, biological and chemical options.
2. It runs `selectSafePesticide(dose, waitingPeriod)`.
3. **opt:** if the farmer's language is not English, the server runs `translate(advisory, language)`.
4. Finally `saveAdvisory` returns an `advisoryId`.

**SD05 – View Alerts & Advisories** (Farmer, MobileApp, Server, Database)

![SD05](diagrams/png/03_sequence_05_view_alerts_and_advisories.png)

1. `openAlerts()` leads to `getAlerts(farmerId)` and then `fetchAlerts(farmerId)`.
2. The server translates the alerts, and the app shows them sorted by risk level.
3. **opt:** if the farmer taps *Listen*, `playAudio(alertId)` reads the advisory aloud in the local language.

**SD06 – Submit Trap & Sensor Data** (IoT Sensor, Extension Worker, MobileApp, Server, Database)

![SD06](diagrams/png/03_sequence_06_submit_trap_and_sensor_data.png)

1. **alt:** for an automatic reading, the sensor sends `sendReading(sensorId, value)` asynchronously.
2. For a manual entry, the extension worker types `trapId, pest, count` and the app submits it asynchronously.
3. Either way, the server saves the reading and runs `checkThreshold(pest, count)`.
4. **opt:** if the count is above the threshold, the server calls `flagRiskArea(location)`.

**SD07 – Forecast Pest & Disease Risk** (Farmer, NotificationService, Server, Database, Weather Service)

![SD07](diagrams/png/03_sequence_07_forecast_pest_and_disease_risk.png)

1. The server's daily job `startDailyForecast()` gets the weather forecast (temperature, humidity, rainfall) for the region.
2. It loads the sensor readings and crop stages from the database, runs `calculateRisk()` and saves the forecast.
3. **opt:** if the risk level is HIGH, the server sends an asynchronous `sendAlert(farmers, message)` to the Notification Service.
4. The Notification Service sends the farmer an SMS or app alert in the local language.

**SD08 – Validate Diagnosis** (Agri Expert, WebPortal, Server, Database, NotificationService)

![SD08](diagrams/png/03_sequence_08_validate_diagnosis.png)

1. The expert opens the pending cases (`fetchCases(status = PENDING)`), reviews the images and submits a decision.
2. **alt:** if the diagnosis is confirmed or corrected, the server calls `updateStatus(CONFIRMED)` and sends an asynchronous `notifyFarmer(caseId)`.
3. If a lab test is needed, **`ref` Refer Case to Lab** (SD09) runs.
4. The portal then shows a confirmation.

**SD09 – Refer Case to Lab** (Agri Expert, WebPortal, Server, Database, NotificationService), *extends SD08*

![SD09](diagrams/png/03_sequence_09_refer_case_to_lab.png)

1. The expert calls `referToLab(caseId, labName)`, which leads to `createReferral` and `saveReferral`.
2. The server calls `updateStatus(REFERRED)`.
3. It sends asynchronous `notifyLab(referralId)` and `notifyFarmer(sampleInstructions)` messages.
4. The expert sees the referral ID.

**SD10 – Record Follow-up & Feedback** (Extension Worker, MobileApp, Server, Database)

![SD10](diagrams/png/03_sequence_10_record_follow_up_and_feedback.png)

1. The extension worker opens the follow-up visits that are due, visits the farm and submits `submitFollowUp(caseId, outcome, photo)`. The server saves it.
2. **alt:** if the problem is solved, the server calls `closeCase` and `addToTrainingData`. This is how the AI learns from field confirmations.
3. If the crop has not improved, the server calls `reopenForExpert`.

**SD11 – View Dashboard & Hotspot Map** (Agriculture Officer, WebPortal, Server, Database)

![SD11](diagrams/png/03_sequence_11_view_dashboard_and_hotspot_map.png)

1. `openDashboard(district)` makes the server load cases, forecasts and alerts.
2. The server runs `findHotspots(caseLocations)` and the portal shows charts and the hotspot map.
3. **opt:** if the officer downloads a report, `exportReport()` returns a PDF.

**SD12 – Retrain AI Model** (Admin, WebPortal, Server, Database, AIModel)

![SD12](diagrams/png/03_sequence_12_retrain_ai_model.png)

1. `startRetraining()` makes the server call `getConfirmedCases()`, which returns labelled images.
2. The server calls `retrain(newData)` on the AI model, which returns `newAccuracy`.
3. **alt:** if accuracy improved, the server calls `deploy()` and reports "model updated". If not, it reports "old model kept".

---

## 7. State diagram: Diagnosis lifecycle

![State diagram](diagrams/png/04_state_diagram.png)

**What it shows.** Every state that **one `Diagnosis` object** can be in, from the moment the photo arrives
until the case is closed, and the events that move it from one state to the next. It describes a single
object. The activity diagram, by contrast, describes the whole process.

### How to read it

| Notation | Meaning |
|---|---|
| Filled black circle | **Initial state**: where the object's life begins |
| Rounded rectangle | **State**. `entry/` is an action done on entering the state; `do/` is an activity that goes on while in it |
| Arrow with text | **Transition**, written `event [guard]`. The event triggers it, and the guard must be true |
| Small diamond | **Choice**: follows the outgoing arrow whose guard is true |
| Circle with a dot inside | **Final state**: the case is finished |

### States

| State | Activity | Meaning |
|---|---|---|
| Submitted | `entry / store image & GPS` | The photo has been received |
| Analyzing | `do / run AI model` | The AI is working on it |
| Image Rejected | `entry / ask to retake image` | The photo is not usable |
| Diagnosed | `entry / send IPM advisory` | The result is accepted and the advisory is sent |
| Expert Review | `entry / notify agri expert` | Waiting for an expert to check it |
| Lab Testing | `entry / send sample to lab` | Waiting for a lab result |
| Under Treatment | `do / follow-up visits` | The farmer is applying the treatment |
| Resolved | `entry / save case for AI training` | The problem is solved |

### Walkthrough

1. The case starts in **Submitted**. The event `image uploaded` moves it to **Analyzing**.
2. From Analyzing there are two exits:
   * `[poor image quality]` goes to **Image Rejected**, and `retake image` goes back to Submitted.
   * `[good image quality]` goes to the **choice**.
3. The choice checks the confidence. `[confidence >= 80%]` goes to **Diagnosed**, and
   `[confidence < 80%]` goes to **Expert Review**.
4. In Expert Review, `diagnosis confirmed` goes to Diagnosed. `lab test needed` goes to **Lab Testing**,
   and `lab result received` comes back to Expert Review.
5. From Diagnosed, `advisory sent` moves the case to **Under Treatment**.
6. Each follow-up visit decides what happens next. `follow-up [problem solved]` goes to **Resolved**, and
   `follow-up [not improved]` goes back to Expert Review.
7. From Resolved, `case closed` reaches the **final state**.

The `status` attribute of the `Diagnosis` class holds the current state shown here.

---

## 8. Activity diagram: Crop health workflow

![Activity diagram](diagrams/png/05_activity_diagram.png)

**What it shows.** The complete workflow from the first photo to the closed case, drawn like a flowchart.
**Swimlanes** show who is responsible for each step.

### How to read it

| Notation | Meaning |
|---|---|
| Vertical lanes with a title | **Swimlanes (partitions)**: who does the steps inside the lane |
| Filled black circle | **Start** (initial node) |
| Rounded rectangle | **Action**: one step of work |
| Diamond with one arrow in and several out | **Decision**: each outgoing arrow has a `[guard]` |
| Diamond with several arrows in and one out | **Merge**: different paths join again |
| Thick bar with one arrow in and several out | **Fork**: the following steps run **in parallel** |
| Thick bar with several arrows in and one out | **Join**: waits until **all** parallel steps have finished |
| Circle with a dot inside | **End** (activity final node) |

**Swimlanes:** Farmer | System (Mobile App & Server) | Agri Expert | Extension Worker.

### Walkthrough

1. **Farmer:** *Capture crop image*, then *Upload image via app*.
2. **System:** *Check image quality*. Then a decision:
   * `[poor quality]` goes to the farmer's *Retake image*, which loops back to *Upload image via app*.
   * `[good quality]` goes to *Detect pest / disease using AI model*.
3. **Confidence decision:**
   * `[confidence >= 80%]` goes straight on.
   * `[confidence < 80%]` crosses to the **Agri Expert**'s lane: *Validate diagnosis*.
4. **Expert's decision:**
   * `[lab test needed]` goes to the **Extension Worker**, who will *Send sample to lab & get result*. The
     result comes back to the expert, who validates again.
   * `[confirmed]` returns to the System lane.
5. **Merge:** both paths (confident AI result, or expert-confirmed) lead to *Generate IPM advisory (safe pesticide & dose)*.
6. **Fork:** *Send advisory in local language* and *Update hotspot map & dashboard* happen **at the same
   time**. The **join** waits for both.
7. **Farmer:** *Apply recommended treatment*, then **Extension Worker:** *Follow-up field visit*. Then a decision:
   * `[problem solved]` goes to *Save confirmation for AI retraining*, and then to **end**.
   * `[not improved]` goes back to the expert for another review.

**Why use a fork/join?** Sending the advisory and updating the map do not depend on each other, so the
farmer does not have to wait for the map to update.

**Merge diamonds.** The diamond above *Validate diagnosis* joins three paths: low confidence, a returned
lab result and *not improved*. The diamond above *Generate IPM advisory* joins the confident path and the
expert-confirmed path.

---

## 9. How the diagrams stay consistent

| Link between diagrams | Example in this project |
|---|---|
| Use case → sequence diagram | Each of the 12 use cases has exactly one sequence diagram with the same name (SD01–SD12) |
| «include» / «extend» → `ref` | SD03 contains `ref Get IPM Advisory` (the include). SD08 contains `ref Refer Case to Lab` (the extend). |
| Actor → first lifeline | The actor who starts each use case is the first lifeline of its sequence diagram |
| Use case actors → classes | *User* and its five roles appear in both diagrams, with the same inheritance |
| Class operations → messages | `AIModel` has `predict()`, `retrain()` and `deploy()`, which are exactly the messages it receives in SD03 and SD12 |
| Class → state diagram | The state diagram is the life of a `Diagnosis`; its `status` attribute stores the current state |
| State diagram ↔ activity diagram | Both use the same branches: image quality, the 80% confidence threshold, expert review and lab test, and *problem solved* / *not improved* |
| Actors → swimlanes | The activity swimlanes are actors from the use case diagram, plus the System |

---

## 10. Quick answers for the viva

**Why is `User` abstract?** Nobody is just a "user"; everyone has a role. The abstract class holds what all
roles share (id, name, phone, language, login), so it is written only once.

**What is the difference between «include» and «extend»?** *Include* always happens (every diagnosis needs an
advisory). *Extend* happens only under a condition (a lab referral only when a lab test is needed). The
include arrow points to the included use case; the extend arrow points to the base use case.

**`alt` or `opt`?** `alt` is an if / else with two or more branches, and exactly one of them runs. `opt` is a
single *if* with no else.

**Synchronous or asynchronous?** In a synchronous call the caller waits, e.g. the server waits for the AI
result. An asynchronous message is fire-and-forget, e.g. notifications and sensor readings.

**Why 80%?** It is the confidence threshold. Above it the AI result is trusted; below it an expert must
check. It is a setting that can be tuned once real accuracy data is available.

**How does the system learn?** Follow-up visits confirm whether the diagnosis and treatment worked (SD10).
Confirmed cases are added to the training data. The admin retrains the model (SD12), and the new model
replaces the old one only if it is more accurate.

**How does it support many languages?** Every user has a `language`. Advisories are translated before they are shown
(SD04, SD05), alerts are sent in the local language (SD07), and farmers can also listen to them as voice.

**Where does the hotspot map come from?** Every photo carries its GPS location (`CropImage.gpsLocation`). The
server groups nearby cases (`findHotspots`) and shows them on the officer's dashboard (SD11).

**State diagram or activity diagram?** A state diagram follows **one object** (a `Diagnosis`) through its
states and events. An activity diagram shows the **whole workflow** across people: the steps, the decisions
and the work that happens in parallel.

**What do fork and join do?** A fork splits one flow into parallel flows. A join waits until all of them
have finished. Here the advisory is sent while the map is updated.

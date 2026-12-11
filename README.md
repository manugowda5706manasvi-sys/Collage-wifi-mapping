# REVA CAMPUS WI-FI MAPPING SYSTEM

> **An Innovation and Design Thinking (IDT) project prototype for understanding and comparing campus Wi-Fi performance across locations.**

---

## Table of Contents

1. [Project Title](#1-project-title)
2. [Project Overview](#2-project-overview)
3. [Problem Identification](#3-problem-identification)
4. [Need for the Project](#4-need-for-the-project)
5. [Design Thinking Approach](#5-design-thinking-approach)
6. [Proposed Solution](#6-proposed-solution)
7. [Key Features](#7-key-features)
8. [Prototype Screens / Application Modules](#8-prototype-screens--application-modules)
9. [System Architecture](#9-system-architecture)
10. [Technology Used](#10-technology-used)
11. [Prototype Implementation](#11-prototype-implementation)
12. [Demonstration Dataset](#12-demonstration-dataset)
13. [Testing and Validation](#13-testing-and-validation)
14. [Innovation and Value Proposition](#14-innovation-and-value-proposition)
15. [Benefits](#15-benefits)
16. [Limitations](#16-limitations)
17. [Future Scope](#17-future-scope)
18. [Learning Outcomes](#18-learning-outcomes)
19. [Team Members](#19-team-members)
20. [Conclusion](#20-conclusion)
21. [References](#21-references)

---

## 1. Project Title

# REVA Campus Wi-Fi Mapping System

**Tagline:** A campus-focused prototype that organises Wi-Fi performance readings and turns them into understandable location-wise information and reports.

---

## 2. Project Overview

The REVA Campus Wi-Fi Mapping System is a campus-focused Wi-Fi performance mapping and monitoring prototype. It helps organise information about campus locations, access points, campus participants and Wi-Fi readings such as signal strength, download speed, upload speed and latency.

The system presents this information through a web dashboard and analytical reports. It makes it easier to:

- Understand differences in Wi-Fi performance across campus locations.
- Identify areas associated with weak signal readings.
- Compare access-point performance.
- Review performance by time slot and campus participant role.

The readings included in the prototype are demonstration data. The application is therefore presented as a proof of concept rather than a live university network monitoring tool.

---

## 3. Problem Identification

Wi-Fi performance can vary substantially from one campus location to another. Buildings, room layouts, surrounding infrastructure and distance from an access point may affect signal quality and response time.

Campus users may experience:

- Weak or unstable signals.
- Slow downloads or uploads.
- High latency while using online applications.
- Difficulty identifying where or why connectivity problems occur.

When Wi-Fi information is not organised, it becomes difficult to compare locations or identify access points that appear to perform poorly. This creates a need for a centralised system that can organise campus Wi-Fi performance information and present it in an understandable format.

---

## 4. Need for the Project

This project addresses a practical need for several groups in the university community:

| Stakeholder | Need |
|---|---|
| **Students** | A clearer understanding of locations and access points with weaker connectivity. |
| **Faculty** | Better awareness of signal and speed variations when teaching or working in different campus areas. |
| **Campus IT administrators** | A central view for organising readings and comparing access-point or location performance. |
| **University infrastructure management** | Support for informed discussion and prioritisation of future network improvements. |

The prototype demonstrates how organised performance information could help stakeholders move from anecdotal complaints to a structured review of campus connectivity conditions.

---

## 5. Design Thinking Approach

The project follows the five stages of Design Thinking.

### Empathize

The first stage considers the connectivity difficulties that campus users may experience. Students, faculty and staff may need dependable Wi-Fi for learning, communication and campus services. Poor signal strength or high latency can disrupt these activities.

### Define

The problem is defined as the lack of a centralised, easy-to-understand way to organise and analyse Wi-Fi performance across campus locations. The project focuses on location information, access points, readings and visual summaries.

### Ideate

The proposed idea is a campus Wi-Fi mapping and monitoring prototype that:

- Organises locations and access points.
- Stores performance readings.
- Identifies weak-signal records.
- Compares locations and access points.
- Displays results through a dashboard and reports.

### Prototype

The proposed solution was developed as a web application using **HTML, CSS, JavaScript, Node.js, Express.js and MySQL**. The prototype provides an interactive dashboard, management modules and report views based on the demonstration dataset.

### Test

The prototype was tested through the available automated validation tests and by checking the implemented application behaviour. Validation covers required and optional text, allowed values, positive identifiers, measurement ranges, decimal precision and date/time formats. The application modules are also structured for create, view, update and delete operations and report generation.

This stage represents prototype-level technical testing. No user survey or real-world field testing is claimed.

---

## 6. Proposed Solution

The REVA Campus Wi-Fi Mapping System provides a central web interface for organising campus Wi-Fi information. It connects location, access-point, participant and reading information to help users review performance patterns.

The solution organises:

- **Campus locations:** facilities and campus blocks categorised by area type.
- **Wi-Fi access points:** access-point identifiers, locations, network labels and status.
- **Campus participants:** simulated participant codes, roles and departments.
- **Wi-Fi performance readings:** signal strength, download speed, upload speed and ping.
- **Time-based readings:** morning, afternoon and evening measurement periods.
- **Analytical reports:** location summaries, weak-signal records, role activity, speed comparisons and access-point performance.

The prototype is intended to make performance information easier to organise and compare, while clearly distinguishing demonstration data from actual network measurements.

---

## 7. Key Features

| Feature | Implemented Capability |
|---|---|
| **Dashboard and performance overview** | Displays campus totals, average signal, weak-signal readings, high-latency indicators and location/access-point charts. |
| **Campus location management** | Supports viewing, adding, editing and deleting campus locations. |
| **Access-point management** | Supports viewing, adding, editing and deleting access points and their status. |
| **Campus participant management** | Supports viewing, adding, editing and deleting participant records. |
| **Wi-Fi reading management** | Supports viewing, adding, editing and deleting performance readings. |
| **Time-slot organisation** | Uses configured morning, afternoon and evening periods for grouping and reporting. |
| **Weak-signal identification** | Reports readings below the implemented weak-signal threshold of -75 dBm. |
| **Access-point performance comparison** | Compares access points using average signal, download speed and ping values. |
| **Location-wise performance analysis** | Summarises and compares readings across campus locations. |
| **Reports and analytics** | Provides a catalogue of twelve reports with tables and suitable visual summaries. |
| **Input validation** | Checks required fields, identifiers, numeric bounds, decimal precision and date/time formats. |

---

## 8. Prototype Screens / Application Modules

The application is divided into clear workspace sections.

### Dashboard

Provides the campus overview and charts for signal strength, location activity, role activity, time-slot activity, speed and access-point performance.

<!-- Add Dashboard Screenshot Here -->

### Locations

Provides campus location information and management controls.

<!-- Add Locations Screenshot Here -->

### Access Points

Displays access-point records, associated locations and active or inactive status.

<!-- Add Access Points Screenshot Here -->

### Campus Users

Displays simulated campus participant records by participant code, role and department.

<!-- Add Campus Users Screenshot Here -->

### Wi-Fi Readings

Displays signal, download, upload and latency records and provides add, edit and delete controls.

<!-- Add Wi-Fi Readings Screenshot Here -->

### Reports and Analytics

Displays the analytical report catalogue and generated report tables or charts.

<!-- Add Reports and Analytics Screenshot Here -->

### Add/Edit Form

Uses validated forms for creating or updating application records.

<!-- Add Form Screenshot Here -->

---

## 9. System Architecture

```text
User
  |
  v
Web Application
  |
  v
Backend API
  |
  v
Database
  |
  v
Processed Results
  |
  v
Dashboard and Reports
```

- **Frontend:** HTML, CSS and JavaScript render the interface, manage user interactions and request data from the backend.
- **Backend:** Node.js and Express.js process API requests, validate inputs and communicate with the database.
- **Database:** MySQL stores campus locations, access-point information, participant records, time slots and Wi-Fi readings.
- **Presentation:** Processed information is returned to the dashboard and report modules as tables and visual summaries.

---

## 10. Technology Used

| Technology | Role in the Prototype |
|---|---|
| **HTML** | Defines the structure of the web application and its interface modules. |
| **CSS** | Provides layout, visual styling, responsive behaviour and dashboard presentation. |
| **JavaScript** | Handles navigation, API calls, form interactions, CRUD views and report rendering. |
| **Node.js** | Runs the application backend and server-side JavaScript. |
| **Express.js** | Provides the web server and backend API routes used by the frontend. |
| **MySQL** | Stores the demonstration dataset and supports generated application reports. |

---

## 11. Prototype Implementation

The frontend presents the main modules as a single-page application workspace. Navigation changes the active section without requiring a separate page reload for each module.

Users interact with forms and tables to view, add, update or delete location, access-point, participant and Wi-Fi reading records. Frontend JavaScript sends these actions to the backend API.

The Express.js backend routes requests to the appropriate application operations. It validates submitted values and processes the request before returning a success or error response.

MySQL stores the demonstration records. The backend retrieves and groups the relevant information for the dashboard and twelve report views. The frontend then presents this processed information as charts and tables.

---

## 12. Demonstration Dataset

The prototype includes the following demonstration dataset counts:

| Dataset Element | Count |
|---|---:|
| Campus locations | 12 |
| Access points | 15 |
| Campus participants | 12 |
| Time slots | 3 |
| Wi-Fi readings | 120 |

**Important:** These are **simulated demonstration records**, not actual live measurements from REVA University routers or systems. Participant codes, access-point identifiers and network labels in the prototype are fictional and do not represent real people or REVA network inventory.

---

## 13. Testing and Validation

The existing `node:test` suite validates helper functions used by the prototype. The implemented checks include:

- Required and optional text length validation.
- Student, faculty and staff role selection.
- Positive integer identifier validation.
- Signal and performance measurement ranges.
- Maximum two-decimal-place precision.
- Valid MySQL-compatible date and time formats.

The application modules provide:

- Form validation and appropriate error responses.
- Create, view, update and delete operations for locations.
- Create, view, update and delete operations for access points.
- Create, view, update and delete operations for campus participants.
- Create, view, update and delete operations for Wi-Fi readings.
- Dashboard refresh behaviour and data availability handling.
- Report catalogue navigation and report generation.

The validation performed is prototype-level testing. It does not claim field testing, user surveys or real campus network measurements.

To run the available automated tests:

```powershell
npm test
```

---

## 14. Innovation and Value Proposition

The usefulness of this prototype comes from the way it makes campus Wi-Fi performance information organised and understandable:

- Organises campus-wide Wi-Fi performance information in one application.
- Supports location-based identification of weak-signal areas.
- Enables access-point performance comparisons.
- Provides a central visual representation of signal, speed and latency information.
- Demonstrates how structured data could support more informed campus connectivity discussions.

The prototype does not claim to introduce a completely new networking technology. Its innovation is the application of a centralised, campus-specific mapping and reporting concept to the demonstration dataset.

---

## 15. Benefits

### Demonstrated Prototype Benefits

- Provides a unified view of locations, access points and readings.
- Supports CRUD operations for the main campus Wi-Fi management modules.
- Makes weak-signal and high-latency records easier to identify.
- Allows basic comparison of locations and access points.
- Generates visual summaries and detailed analytical reports.

### Potential Real-World Benefits

With authorised real-world data and appropriate deployment, the concept could help:

- Students identify areas that may require connectivity attention.
- Faculty review connectivity conditions in teaching locations.
- Campus IT administrators organise performance reviews and investigations.
- University infrastructure management prioritise improvements based on evidence.

These are potential benefits of a future deployment, not achievements of the demonstration prototype.

---

## 16. Limitations

- The current readings are **simulated demonstration data**.
- The prototype is not connected to actual REVA University Wi-Fi routers.
- Access-point identifiers and network labels are not official network inventory.
- Real-time monitoring is not currently implemented.
- The dashboard and reports operate on the configured demonstration records.
- The application does not currently provide authentication or role-based access.
- Actual campus deployment would require authorised network access and integration with real measurement sources.
- Campus location data may require field verification before operational use.

---

## 17. Future Scope

The following improvements are proposed as future enhancements:

- Integration with authorised campus Wi-Fi hardware or measurement systems.
- Automatic real-time Wi-Fi data collection.
- An interactive campus heat map using verified location coordinates.
- Historical performance monitoring and trend analysis.
- More advanced analytics for recurring weak-signal patterns.
- Alerts for locations or access points that fall below defined thresholds.
- Authentication and role-based access for students, staff and administrators.
- Mobile-friendly field collection for authorised campus measurements.
- Scheduled report exports and administrator notifications.

These items represent future possibilities and are not completed features of the current prototype.

---

## 18. Learning Outcomes

Through this IDT project, the team can demonstrate learning in:

- Identifying a real-world campus connectivity problem.
- Understanding the needs of different campus stakeholders.
- Applying the Empathize, Define, Ideate, Prototype and Test stages of Design Thinking.
- Structuring an analytical problem statement.
- Generating and evaluating a practical solution idea.
- Developing a working web prototype.
- Integrating frontend, backend and database technologies.
- Organising and validating performance information.
- Testing and improving prototype functionality.
- Presenting a technical solution in a structured, student-friendly format.

---

## 19. Team Members

| Name | SRN | Role |
|---|---|---|
| [Team Member Name] | [SRN] | [Role] |
| [Team Member Name] | [SRN] | [Role] |
| [Team Member Name] | [SRN] | [Role] |

**Faculty Guide:** [Faculty Guide Name]  
**Department:** [Department Name]  
**Institution:** REVA University

---

## 20. Conclusion

The REVA Campus Wi-Fi Mapping System applies the Design Thinking approach to a common campus connectivity problem: the difficulty of organising and understanding Wi-Fi performance across locations. By moving from problem identification to a functional web prototype, the project demonstrates how locations, access points, participants and performance readings can be presented as accessible dashboards and reports.

The current prototype provides a usable demonstration environment for campus-wide performance organisation, weak-signal identification and access-point comparison. It is not a live network monitoring system, and its readings are simulated. Within these boundaries, the project offers a clear foundation for future real-world integration using authorised campus network data.

---

## 21. References

- [HTML: HyperText Markup Language — MDN Web Docs](https://developer.mozilla.org/docs/Web/HTML)
- [CSS — MDN Web Docs](https://developer.mozilla.org/docs/Web/CSS)
- [JavaScript — MDN Web Docs](https://developer.mozilla.org/docs/Web/JavaScript)
- [Node.js Documentation](https://nodejs.org/docs/latest/api/)
- [Express.js Documentation](https://expressjs.com/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Node.js Test Runner Documentation](https://nodejs.org/docs/latest/api/test.html)

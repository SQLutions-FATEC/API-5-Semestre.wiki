📌 Integrated Project-Based Learning (API)

    Semester: 2025-2
    Partner: SIATT
    Period / Course: 5th Semester – Database (Night Shift)

👨‍🏫 Professors

    Professor M2: Eduardo Sakaue
    Professor P2: Juliana Pasquini

🎯 Semester Theme

    Web Application with Dashboard OR 2) Design and Implementation of a Data Warehouse. (The final theme will be maintained based on the fulfillment of the challenge and requirements presented to the students).

🏆 Challenge Title: Synthesi
Analytical Environment for Project Data Centralization and Governance

📖 Challenge Description
The project arises from the need to solve information fragmentation in large engineering/management programs. The challenge consists of:
- Unifying Dispersed Data: Consolidating information currently isolated in different spreadsheets and systems (Purchasing, HR/Hours, and Supplies).
- Analytical Transformation: Converting raw CSV data into a Data Warehouse structure (Facts and Dimensions) that allows for complex performance calculations.
- Management Visibility: Replacing manual information searches with a centralized environment where cost and material status are just a click away.

✅ Project Objective
To build a data intelligence platform focused on project control:
- Integration and Normalization: Create a processing engine that receives dispersed files and organizes them into an integrated relational database.
- Precision Financial Control: Automate the summation of material expenses and labor efforts to generate the actual cost per project (US-1).
- Supply Pipeline Monitoring: Track the lifecycle of materials, from request to receipt, highlighting items that impact the schedule (US-2).
- Hierarchical Navigation: Implement a dashboard that allows managers to switch instantly between macro views (Programs) and micro views (Projects and Tasks) (US-7).
- Tracking Dashboard: Create visual interfaces that demonstrate inventory health, supplier efficiency, and task progress (US-3, US-4, and US-5).

🔹 Functional Requirements
| ID    | Functionality                     | Description                                                                                                                                       | Priority |
| ----- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| RF-1  | Data Import and Normalization     | Allow data to be imported from CSV files and converted into database dimensions and facts.                                                        | High     |
| RF-2  | Total Hours Processing            | Must calculate total hours worked on a project.                                                                                                   | High     |
| RF-3  | Centralized Projects Panel        | List all registered projects and programs on a single screen.                                                                                     | High     |
| RF-4  | Program Filtering                 | The system must allow data on each screen to be filtered by programs in addition to individual projects.                                          | Medium   |
| RF-5  | Project Search                    | The system must feature a search field to locate and search for projects.                                                                         | High     |
| RF-6  | Total Cost per Project            | The system must calculate the value of all materials committed to a project and display it alongside total hours worked.                          | High     |
| RF-7  | Purchasing Pipeline Visualization | The application must display information about the flow of ordered and received materials.                                                        | High     |
| RF-8  | Late Delivery Alerts              | The system must contain information about materials that have exceeded the delivery forecast and have not been received.                          | High     |
| RF-9  | Project Inventory Management      | The application needs to display information on the quantity of materials in stock.                                                               | Medium   |
| RF-10 | Priority Monitoring               | The system must have a filter for "Urgent" or "High" priority orders that have not been delivered.                                                | Low      |
| RF-11 | Task Status List                  | The application must have a display for each project's tasks.                                                                                     | Low      |
| RF-12 | Productivity Indicators           | The system must monitor engineers and provide a productivity percentage by comparing estimated hours with actual hours worked to complete a task. | Low      |
| RF-13 | Supplier Data                     | The application must provide supplier data, such as delivery time, frequent delay history, and price.                                             | Medium   |
| RF-14 | Data Import by Manager            | The system must allow the manager to import .csv files for new projects.                                                                          | Medium   |


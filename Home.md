# BlueJ Telemetry Analytics Extension

## 1. Project Overview

The BlueJ Telemetry Analytics Extension is a Java-based extension designed to collect and analyse user activity within the BlueJ IDE. It records events such as compilation, method execution, project activity, class changes, and editor activity.

The collected information can be used to understand development patterns and generate reports about a programming session.

## 2. Project Purpose

The purpose of this project is to provide a telemetry system that monitors selected activities within BlueJ. It collects useful development information while avoiding the storage of actual source code.

The system is intended to help analyse programming activity, compilation results, errors, and execution behaviour.

## 3. Team Members and Roles

### Samir Hussain
- **Student ID:** 816039218
- **Role:** Telemetry Data Collection
- Responsible for collecting and processing telemetry events from BlueJ, including compilation, execution, project, class, and editor activity.

### Gian Napoles
- **Student ID:** 816042658
- **Role:** Data Formatting, JSON Export and PDF Reporting
- Responsible for formatting collected telemetry data, exporting session information to JSON, and generating PDF reports.

### Aaron Payne
- **Student ID:** 
- **Role:** Unit Testing and Quality Assurance
- Responsible for developing unit tests, checking system functionality, and ensuring the reliability of the extension.

## 4. Project Objectives

The main objectives are to:

1. Collect relevant development activity from the BlueJ IDE.
2. Record compilation attempts, including successful and failed compilations.
3. Capture available compilation error messages and line numbers.
4. Monitor method execution outcomes.
5. Track selected project, class, and editor activities.
6. Record timestamps and relevant session information.
7. Export collected information into a structured JSON file.
8. Generate PDF reports containing useful statistics and charts.
9. Minimise the effect of telemetry collection on BlueJ performance.

## 5. Project Scope

### Included Features

- Compilation event tracking.
- Compilation success and failure counts.
- Available compilation error messages and line numbers.
- Method invocation and execution outcomes.
- Project opening and closing events.
- Class state changes, renaming, and removal events.
- Editor activity tracking without collecting source code.
- Event timestamps and session statistics.
- JSON data export.
- PDF report generation.
- Unit testing and quality assurance.

### Excluded Features

- Recording actual source code or typed content.
- Tracking mouse clicks and debugger activity.
- Capturing full console output.
- Crash recovery and automatic restoration of telemetry data.
- Continuous recording of activities unrelated to the project's objectives.

## 6. Technologies Used

- **Java:** Main programming language.
- **BlueJ Extensions API:** Connects the extension to the BlueJ IDE.
- **Maven:** Project build and dependency management.
- **JUnit:** Unit testing.
- **Gson:** JSON data formatting and serialization.
- **PDFBox:** PDF report generation.

## 7. System Architecture

The extension uses an event-based architecture.

1. **Event Listeners:** Monitor selected activities within BlueJ.
2. **Event Buffer:** Temporarily stores collected events in a thread-safe queue.
3. **Telemetry Worker:** Processes events in the background.
4. **Telemetry Manager:** Stores events and calculates session statistics.
5. **JSON Export:** Saves structured telemetry information.
6. **PDF Reporting:** Presents session statistics and charts in a report.

## 8. Expected Deliverables

The project is expected to produce:

- A functional BlueJ telemetry extension.
- A system for collecting and processing telemetry events.
- A JSON file containing session information and collected metrics.
- A PDF report containing summary statistics and charts.
- Unit tests and quality assurance results.
- Project documentation.

## 9. Conclusion

The BlueJ Telemetry Analytics Extension aims to provide a simple and efficient way to collect and analyse programming activity within BlueJ. By dividing the work between telemetry collection, data export and reporting, and quality assurance, the team can develop and test the system in manageable sections.
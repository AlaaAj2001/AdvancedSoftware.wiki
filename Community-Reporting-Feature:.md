# Overview:
The Community Reporting feature in EcoTrack empowers users to actively contribute to environmental monitoring by reporting various issues such as pollution, deforestation, or wildlife endangerment. This collaborative approach enhances awareness, encourages community engagement, and aids in addressing environmental challenges.

## Key Components:
Reporting System:

Allows users to submit reports about observed environmental issues.
Captures information such as issue description and, optionally, location data.
User Interaction:

Users can view and contribute to a feed of community reports.
Fosters a sense of community engagement and shared responsibility for environmental well-being.
Database Interaction:

Utilizes a 'reports' table in the database to store community reports.
Establishes a foreign key relationship with the 'users' table for user attribution.

### Functionality:
Report Creation:

Users can submit reports detailing environmental issues they observe.
The report includes a detailed description of the issue and, optionally, the location.
Viewing Reports:

Users can access a feed displaying community reports.
Enhances awareness about environmental challenges in the local and global community.
User-Specific Reports:

Users can retrieve reports they have submitted using the system.
Encourages users to track their contributions and stay engaged with ongoing environmental issues.

### Implementation Details:
Database Tables:

'reports' table stores information about community reports.
Includes columns for report description, timestamps, and a foreign key relationship with the 'users' table.
Code Components:

Controller (reportController.js): Manages report-related logic.
Model (reportModel.js): Interacts with the database for report data.
Routes (reportRoutes.js): Defines API routes related to reports.
Database Schema:

'reports' table includes columns for report description, timestamps, and a foreign key relationship with the 'users' table.
Usage:
Community Reporting is accessible to users through the EcoTrack application interface or API. Users can actively contribute to environmental monitoring efforts, view community reports, and stay informed about environmental challenges in their area.

### Troubleshooting:
If users encounter issues with the reporting feature, the following steps can be taken:

Check Payload Format:

Ensure that users are submitting reports with the correct payload format, including required fields.
Review Error Messages:

Investigate error messages to identify any issues during the report creation process.
User Feedback:

Encourage users to provide feedback on their experience with the reporting feature, helping identify potential improvements.


![image](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114437790/032ef46e-192d-4bb7-bf8e-17c0e0a426d0)

![image](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114437790/af761271-5518-4f02-b37a-7bf4e8da0631)


![image](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114437790/c2684a5e-483b-4b76-ab39-919d8797465c)


Welcome to the AdvancedSoftware wiki!
# General Overview
In this project, we created the backend API for the "EcoTrack" environmental monitoring and reporting platform. Users of the site can gather and exchange data about the state of the environment and climate change. Building a solid backend to manage data collecting and reporting is the main goal of this project. We used Node JS as a framework, MySql as a database manger, and knexjs as an SQL query builder

This is the Key Features of EcoTrack:

Data Collection:
Users can submit diverse environmental data (e.g., air quality, temperature, humidity) from multiple sources, including IoT sensors, manual observations, and data uploads.

User Profiles:
Creation and management of user profiles to track individual contributions and environmental interests.
Facilitates connections among users sharing similar environmental concerns or locations.

Environmental Alerts:
Alerting system to notify users about noteworthy changes or trends in environmental data.
Customizable alert thresholds allow users to set alerts based on their specific interests.

Community Reporting:
Enables users to report environmental issues such as pollution, deforestation, and wildlife endangerment, fostering community engagement and awareness.

Sustainability Score:
Development of a scoring system that evaluates users' environmental contributions and sustainability efforts.
Assessment based on user-provided data and their actions within the application.

Educational Resources:
Provision of educational materials, articles, and guides on various environmental topics.
Aims to raise awareness and educate users about sustainable practices and environmental concerns.

Open Data Access:
Provision of APIs for researchers, scientists, and organizations to access aggregated environmental data.
Facilitates data analysis, research, and contributions to the wider environmental community.

These key features collectively empower users to contribute, engage, and learn about environmental issues while fostering a community-driven approach towards sustainability and environmental awareness within the EcoTrack application.

Technologies Used:
1. Backend Framework: Node.js with Express
2. Database: MySql, knex.
3. Xampp
4. postman
5. GitHub

## project structure 
1. *Controllers Folder:*
   The controllers folder contains modules responsible for handling HTTP requests, business logic, and interacting with models. Each controller file corresponds to specific functionalities or features of the EcoTrack application.

2. *Router Folder:*
 The routers folder contains files that define the application's routing. These files configure the endpoints and map them to the appropriate controller methods, facilitating the communication between the client and the server.

3. *Modules Folder:*
 The modules folder houses the model files responsible for defining data structures, interacting with the database, and performing CRUD operations. Each module represents a specific entity or data model within the application.


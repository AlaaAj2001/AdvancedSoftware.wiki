# Overview
The Educational Resources feature in EcoTrack empowers users with access to a curated collection of educational materials related to environmental sustainability. Users can explore a variety of resources, including articles, guides, and multimedia content, to enhance their knowledge.

# Key Components
## Database Schema
The feature utilizes the 'educational_resources' table with columns such as id (Primary Key), title, author, content, url, and timestamps.

# Functionality
## 1. Retrieval of Educational Resources
Users can effortlessly retrieve educational resources based on their preferences through endpoints such as GET / (retrieving all resources) and GET /:resourceId (retrieving a specific resource).

## 2. Resource Management
The feature empowers users to actively contribute to the platform by adding, updating, or removing educational resources. Operations are facilitated through endpoints like POST / (creating a new resource), PUT /:resourceId (updating a resource), and DELETE /:resourceId (deleting a resource).

## 3. Database Operations
The system efficiently interacts with the database, employing methods like getAllResources, getResourceById, createResource, updateResource, and deleteResource to store and retrieve educational resources.

# Usage
Users seamlessly interact with the Educational Resources feature either through the EcoTrack application interface or the API. The feature enables users to explore, contribute, and manage educational resources, fostering a collaborative learning environment.
![add_edu](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114425831/b8924347-a05c-4ec7-b3bf-42a31814763a)
![database](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114425831/2f6c5495-081e-4d1d-90ba-5f93167f67cb)
![view_edu](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114425831/8fccbae3-df2d-43b8-816e-2e8140f632b6)
![delete](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114425831/889ed8a7-03ef-40e2-86fd-93ac2dab40af)
![afterdelete](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114425831/b3fe24a6-0efd-4863-8b59-307b8d2e2d7f)
![update](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114425831/437dae81-3763-4e10-9ffa-484dd5acbef1)
![afterUpdate](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114425831/606bfa3f-0744-4dde-93c0-9d5d43c3b36f)






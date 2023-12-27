# Overview
The User Profiles feature within the EcoTrack platform allows users to create, manage, and personalize their profiles. This functionality enables users to actively monitor their contributions to environmental causes and track their environmental interests. Additionally, it fosters connections between users who share common concerns or geographical locations, promoting a sense of community engagement and collaboration.

# Functionality
* Profile Creation: Users can create their profiles, providing essential information.
![WhatsApp Image 2023-12-27 at 22 07 02_413d74a3](https://github.com/AlaaAj2001/AdvancedSoftware/assets/126013005/4b155efe-d280-48c3-9d09-6d7bb5dbd49d)

* Profile Management: Users have the ability to log in, update, or delete their profiles, allowing them to keep their information current and reflective of their environmental engagements.
![WhatsApp Image 2023-12-27 at 22 07 07_f432da25](https://github.com/AlaaAj2001/AdvancedSoftware/assets/126013005/e54455f5-b6f7-4804-9b81-a83c56b9ffd8)
![image](https://github.com/AlaaAj2001/AdvancedSoftware/assets/126013005/be88afe5-2f8e-4a09-b952-3b90c247b982)
![image](https://github.com/AlaaAj2001/AdvancedSoftware/assets/126013005/e6aaebda-85b1-4e64-9a0f-b5c105a40317)


* Connection Establishment: Users can connect with others who share similar environmental concerns or are located within the same geographical regions. This functionality encourages networking and collaboration among like-minded individuals.
![WhatsApp Image 2023-12-27 at 22 21 40_3b75d15d](https://github.com/AlaaAj2001/AdvancedSoftware/assets/126013005/9723a5fc-73bd-425f-9f2e-a3c6746ec9f3)

## Endpoint Details
* Registration
http://localhost:3000/api/users/register

{
    "username": "alaa",
    "email":"alaaaj2001@gmail.com",
    "password":"12345",
    "gender":"Female",
    "dob":"2001-11-7",
    "location":"Nablus",
    "user_type": "NormalUser"

}

* Log In
http://localhost:3000/api/profile/login

{
    "username": "alaa",
    "password":"12345"
}

* search By Location
http://localhost:3000/api/profile/byLocation/:location

* search By Interest
http://localhost:3000/api/profile/search/:interest

* Update Profile
http://localhost:3000/api/profile/update/:user

* Delete User
http://localhost:3000/api/profile/delete/:user

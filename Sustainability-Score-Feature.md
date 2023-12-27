# Overview
The Sustainability Score feature in EcoTrack provides users with a comprehensive analysis of their environmental impact based on their data contributions. This feature calculates a user's sustainability score and offers insights into their data entry patterns.

# Key Components
## 1. Score Calculation Logic
**Description:** 
       Calculates the sustainability score for each user.

**Components:**
       calculateFinalScoreForAllUsers: Calculates scores for all users.

## 2. Data Analysis
**Description:**
       Analyzes user data to derive insights.

**Components:**
       getEntryCountByUsername: Counts the number of entries made by a user.

       getMostEnteredDataTypeByUsername: Identifies the most frequently entered data type.

## 3. Database Interaction
**Description:** 
       Manages the storage and retrieval of sustainability scores.

**Components:**
       updateOrCreateSustainabilityScore: Updates or creates a sustainability score record.

       getAllSustainabilityScores: Retrieves all sustainability scores.

## 4. User Information Retrieval
**Description:**
       Retrieves user information based on sustainability metrics.

**Components:**
       getUserInfoByMostEnteredDataType: Fetches users with the most entered data type.

# Functionality
## 1. Sustainability Score Calculation
**Description:** 
      Calculates the sustainability score for each user based on their data entries.

**Components:**
      Utilizes entry count and most entered data type.

## 2. User Information Retrieval
**Description:** 
      Retrieves user information based on sustainability metrics.

**Use Case:**
      Helps identify users contributing significantly to specific data types.

## 3. Database Management
**Description:** 
      Manages the storage and retrieval of sustainability scores.

**Use Case:** 
      Enables the update of scores and retrieval for analysis.

# Implementation Details
## 1. Database Tables
**Table:** 'sustainability_scores'

**Columns:** Username, finalScore, mostEnteredDataType, timestamps.

## 2. Code Components
**Controller** (sustainabilityScoreController.js): Manages score-related logic.

**Model** (sustainabilityScoreModel.js): Interacts with the database for score data.

**Routes** (sustainabilityScoreRoutes.js): Defines API routes related to sustainability scores.

# Endpoints
The Sustainability Score feature in the EcoTrack platform provides access to key information through the following endpoint:

### Get All Sustainability Scores:
**Endpoint:** GET /api/scores/all

**Description:** Retrieve sustainability scores for all users in the system and the most entered data type for each user.

# Usage
Users can access their sustainability scores through the EcoTrack application interface or API, gaining insights into their environmental contributions. The feature encourages users to contribute more data and improve their sustainability scores.
![Screenshot 2023-12-27 235409](https://github.com/AlaaAj2001/AdvancedSoftware/assets/114425831/82694f12-9c09-4fc5-b561-0436c79ff597)

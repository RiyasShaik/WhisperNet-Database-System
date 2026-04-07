Mini World Database Project: Phase 4 Implementation

Team Number: 22
Team Name: Cognito

Project Overview
This project implements a relational database system for a fictional spy network known as WhisperNet. It features a 3NF database schema, a populated dataset, and a Python Command Line Interface application connected to a MySQL backend.

The application demonstrates:

Database creation and population using SQL scripts

Python-MySQL connectivity using pymysql

Complex SQL operations using multi-table joins and aggregations

Safe transaction operations including insert, update, and delete

Terminal 1
mysql -u root -p
source schema.sql;
source populate.sql;

Terminal 2
python3 main_app.py



PART A: READ OPERATIONS

Query Agents by Handler
Goal: List agents handled by Varys the Spider including status and risk level.

###MySQL:
SELECT a.AgentID, a.CurrentStatus, a.ExposureRiskLevel, io.Name as Handler
FROM Agent a
JOIN IntelligenceOfficer io ON a.HandlerID = io.OfficerID
WHERE io.Name = 'Varys the Spider';

Python App:
Option: 1
Handler Name: Varys the Spider

Query Mission Details
Goal: Show all ongoing missions and the House they target.

###MySQL:
SELECT m.MissionID, m.MissionObjective, h.HouseName, m.RiskLevel
FROM Mission m
JOIN House h ON m.TargetHouse = h.HouseID
WHERE m.Status = 'Ongoing';

Python App:
Option: 2
Mission Status: Ongoing

Query High Value Intel
Goal: List intel with credibility rating 5 or above.

###MySQL:
SELECT i.IntelligenceID, i.IntelligenceType, i.CredibilityRating, l.LocationName
FROM Intelligence i
JOIN Location l ON i.LocationGathered = l.LocationID
WHERE i.CredibilityRating >= 5
ORDER BY i.CredibilityRating DESC;

Python App:
Option: 3
Minimum Score: 5

Query Embedded Agents
Goal: List deep cover agents and the houses they infiltrated.

###MySQL:
SELECT ea.CoverIdentity, ea.CoverOccupation, h.HouseName, a.CurrentStatus
FROM EmbeddedAgent ea
JOIN Agent a ON ea.AgentID = a.AgentID
JOIN House h ON ea.HouseInfiltrated = h.HouseID;

Python App:
Option: 4
Press Enter

Query House Military Strength
Goal: Show military strength and wealth of each house.

###MySQL:
SELECT HouseName, MilitaryStrength, WealthLevel
FROM House
ORDER BY MilitaryStrength DESC;

Python App:
Option: 5

PART B: WRITE OPERATIONS

INSERT Operation
Goal: Add new intel report.

Scenario: A spy reports dragon sighting at Dragonstone (Location ID 3)

Before (MySQL):
SELECT * FROM Intelligence;

Python App:
Option: 6
Intel Content: Dragons spotted near the coast
Type: Sighting
Credibility: 10
Location ID: 3

After (MySQL):
SELECT * FROM Intelligence ORDER BY IntelligenceID DESC LIMIT 1;

UPDATE Operation
Goal: Update an agent status.

Scenario: Agent 1 has been compromised, update to Burned.

Before (MySQL):
SELECT AgentID, CurrentStatus FROM Agent WHERE AgentID = 1;

Python App:
Option: 7
Agent ID: 1
New Status: Burned

After (MySQL):
SELECT AgentID, CurrentStatus FROM Agent WHERE AgentID = 1;

DELETE Operation
Goal: Delete a mission.

Scenario: Mission 2 (Scout the Wall) is irrelevant.

Before (MySQL):
SELECT * FROM Mission WHERE MissionID = 2;

Python App:
Option: 8
Mission ID: 2
Confirm: yes

After (MySQL):
SELECT * FROM Mission WHERE MissionID = 2;
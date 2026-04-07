# Salesforce-Projects-Using-Apex-
Salesforce Task Tracker using Apex Trigger Automatically fills the completion date when a Task Tracker records status changes to 'completed'. Includes Apex Trigger, Test Class, and field set up instructions for Salesforce orgdeployment.

# Salesforce Task Tracker Project

## Overview
This is a Salesforce project using Apex to automate task tracking. When a Task Tracker record's status changes to "Completed", the Completion Date is automatically filled.

## Components
- Custom Object: Task_Tracker__c
- Fields: Name, Status, Due Date, Completion Date
- Apex Trigger: `Task` (before update)
- Test Class: `TaskTriggerTest`

## How It Works
1. Create a Task Tracker record.
2. Change Status to "Completed".
3. Trigger automatically fills `Completion_Date__c`.

## Deployment
1. Use Salesforce CLI or Developer Console to deploy the trigger and test class.
2. Ensure `Completion_Date__c` field exists on the object.

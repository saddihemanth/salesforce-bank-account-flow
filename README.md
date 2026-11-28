# Bank Account Records Flow (Salesforce)

A Screen Flow that creates a bank account through an external
service and links it to the Salesforce User record.

## Problem it solves
Avoids duplicate bank account records by checking if one
already exists before creating a new one.

## How it works
1. User enters Last Name and Bank Account Type on a screen.
2. An external service action creates the bank account.
3. A decision checks: Bank Account Created or Bank Account Found.
4. If found, the existing ID is assigned to a variable.
5. The User record is updated with the bank account ID.

## Tech used
Flow Builder, External Services, Apex-defined variables,
Decision and Assignment elements, Update Records

## Screenshots
See /screenshots

## What I learned
- Calling external services from a Flow
- Handling duplicate records with decision logic
- Passing data between flow elements using variables

## Setup
1. Create a Developer Edition org
2. Configure the External Service and Named Credential
3. Deploy the flow from /force-app
4. Run the flow from Setup > Flows

## Author
[Saddi Hemanth Reddy] | [Trailhead profile link]# salesforce-bank-account-flow
Salesforce Screen Flow that creates bank accounts via an external service, avoids duplicates, and links the result to the User record.

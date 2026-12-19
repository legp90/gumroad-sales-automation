# Gumroad Sales Automation

## Project Overview
An n8n automation prototype designed to register
digital product sales in Airtable and reduce
manual data entry.

## Business Problem
Manual sales registration can lead to duplicate
records, incorrect data and wasted time.

## Solution
An event-driven workflow that receives, validates
and registers sales automatically.

## Features
- Webhook-based data reception.
- Dynamic JSON data mapping.
- Five data validation rules.
- Basic duplicate prevention.
- Error handling and retry logic.
- Automated Airtable record creation.

## Technologies
- n8n
- Airtable
- PowerShell
- HTTP
- JSON
- Regular Expressions

## Test Results
- Successful sales registration: PASS
- Duplicate prevention: PASS
- Invalid data rejection: PASS
- Controlled technical failure: PASS
- Regression testing: PASS

Final test database:
- 6 sales records.
- 0 duplicate records observed.
- 0 invalid sales registered.
- $187.50 in simulated sales.

## Setup
Import the JSON workflow into n8n.
Configure Airtable credentials, base and table.
Use the webhook test URL to submit sample data.

## Project Status
Functional prototype tested with simulated sales.

Production requirements:
- Real Gumroad integration.
- Webhook authentication.
- Safe handling of formula inputs.
- Concurrent execution testing.
- HTTP response handling.

## Project Screenshots

### Workflow Overview
![Workflow](Screenshots/01-workflow.png)

### Successful Sale Registration
![Successful Sale](Screenshots/02-successful-sale.png)

### Duplicate Prevention
![Duplicate Prevention](Screenshots/03-duplicate-prevention.png)

### Airtable Results
![Airtable Results](Screenshots/04-airtable-results.png)

## Author
Luis G.
Automation Portfolio - Project 01
December 2026

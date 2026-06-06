# Vocallabs Outreach Automation

## Overview

Vocallabs Outreach Automation is a Python-based project that demonstrates an automated outreach workflow. The application accepts a company domain, simulates lead generation and contact discovery, and sends outreach emails using the Brevo Transactional Email API.

## Workflow

1. Input company domain
2. Find lookalike companies
3. Find decision makers
4. Resolve verified work emails
5. Send outreach emails through Brevo

## Features

* Company domain processing
* Lead generation workflow simulation
* Contact discovery workflow simulation
* Transactional email delivery using Brevo API
* Environment variable management using python-dotenv
* Modular service-based architecture

## Technology Stack

* Python
* Git
* GitHub
* REST API Integration
* Brevo Transactional Email API
* Python Dotenv

## Example Run

Input:

ummadidivya.online

Output:

* Found 5 companies
* Found 10 contacts
* Found 8 verified emails
* Email sent successfully

## Project Structure

* main.py
* services/ocean_service.py
* services/prospeo_service.py
* services/eazyreach_service.py
* services/brevo_service.py
* .env

## Integration

### Brevo API

The project uses Brevo's Transactional Email API to send outreach emails. API credentials are stored securely using environment variables and are not committed to the repository.

## Author

Divya Sree Ummadi

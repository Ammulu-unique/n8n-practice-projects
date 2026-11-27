# AI Email Automation using n8n

## Overview

This project automates email generation and delivery using n8n, Airtable, OpenAI, and Gmail.

Whenever a new record is received from Airtable, the workflow sends the available information to an AI model to generate an email message. The generated response is then sent through Gmail automatically.

## Workflow

**Airtable Trigger → OpenAI (Message a Model) → Gmail (Send a Message)**

## Workflow Description

1. **Airtable Trigger:** Detects new records from Airtable.
2. **OpenAI:** Processes the incoming data and generates an email message based on the provided prompt.
3. **Gmail:** Sends the AI-generated email.

## Key Features

- Automatic email generation using AI.
- Airtable integration for retrieving information.
- Gmail integration for sending emails.
- Reduces manual email-writing effort.
- Automated workflow execution.

## Tools Used

- n8n
- Airtable
- OpenAI
- Gmail

## Purpose

The purpose of this project is to explore AI-powered workflow automation and understand how different applications can be connected to automate email communication.
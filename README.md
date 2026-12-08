# YouTube Automation with n8n and AI

An AI-powered YouTube video publishing automation workflow built using n8n.

## Project Overview

This project automates important steps of the YouTube video publishing process. It uses Google Drive, AI, YouTube API, Airtable, and Gmail to reduce manual work.

## Features

- Detects new video files in Google Drive.
- Downloads video files automatically.
- Generates video titles, descriptions, and tags using AI.
- Validates and prepares video metadata.
- Uploads videos to YouTube.
- Saves video information in Airtable.
- Sends Gmail notifications.
- Updates upload status in Airtable.

## Technologies Used

- n8n
- OpenAI
- Google Drive
- YouTube Data API
- Airtable
- Gmail
- JavaScript

## Workflow

Google Drive Trigger → Download Video → Prepare Metadata → AI Metadata Generation → Metadata Validation → Airtable Record → YouTube Upload → Gmail Notification → Update Airtable Status

## Setup Requirements

Before running this workflow, you need:

- A working n8n instance.
- Google Drive credentials.
- OpenAI API credentials.
- YouTube API credentials and OAuth authorization.
- Airtable credentials and a configured base.
- Gmail credentials.

## How to Use

1. Import the sanitized workflow JSON into n8n.
2. Configure your own credentials for each connected service.
3. Select your Google Drive video folder.
4. Configure Airtable fields and Gmail settings.
5. Test the workflow with a sample video.
6. Verify the YouTube upload and Airtable status.

## Important Note

The current demonstration workflow uploads videos with Private visibility. Public publishing requires changing the appropriate YouTube upload settings.

This is a self-developed demonstration project created to showcase n8n and AI automation skills.

## Author

Sardar Shahzaib


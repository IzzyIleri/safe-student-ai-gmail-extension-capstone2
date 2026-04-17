# SafeStudent AI – Gmail Chrome Extension

## Overview

This Chrome extension integrates with Gmail to scan emails and detect phishing risks using the SafeStudent AI backend.

## Features

* Reads Gmail email content
* Sends data to Flask backend
* Displays phishing risk score
* Shows warning flags

## Tech Stack

* JavaScript
* Chrome Extensions API
* HTML/CSS

## How It Works

1. User opens an email in Gmail
2. Extension extracts email content
3. Content is sent to backend API
4. Risk score is displayed on screen

## Permissions

* Gmail access
* Localhost API access

## Installation

1. Go to chrome://extensions
2. Enable Developer Mode
3. Click “Load Unpacked”
4. Select the gmail_extension folder

## Backend Requirement

Make sure Flask server is running:
http://127.0.0.1:5001

## Future Improvements

* Auto-scan all emails
* UI enhancements
* Real-time alerts

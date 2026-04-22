# Explanation

## Overview
This project is a Software as a Service application using Google Cloud Vision API.

## How it works
1. User uploads image from browser
2. Express server receives image using multer
3. Image is sent to Google Cloud Vision API
4. API returns labels + confidence scores
5. Results are rendered using EJS templates

## Files
- app.js → main server
- views/ → frontend pages
- public/ → styling
- app.yaml → deployment config
- package.json → dependencies

## Deployment
Deployed using Google App Engine via:

gcloud app deploy

## Summary
This project demonstrates full SaaS flow:
client → server → cloud API → response
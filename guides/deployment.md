# Deployment Guide

## Staging
Push to the develop branch to trigger a staging deployment via GitHub Actions.

## Production
Create a release tag (e.g. 1.0.0) to trigger a production deployment.

## Environment Variables
None required for basic operation. For future auth support:
`
API_SECRET_KEY=your_secret_here
`

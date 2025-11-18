# Google Cloud Function: Hello World (HTTP Trigger)

This project contains a minimal Python Google Cloud Function that responds to HTTP requests with "Hello World". It is designed for deployment on the GCP free tier.

## Files
- `main.py`: The Cloud Function source code
- `requirements.txt`: Python dependencies (minimal)
- `README.md`: Deployment and usage instructions

## Deployment Guide

### Prerequisites
- Google Cloud account (free tier is sufficient)
- `gcloud` CLI installed and authenticated
- A GCP project created and set as default

### Steps
1. **Enable Cloud Functions API** (if not already enabled):
   ```sh
   gcloud services enable cloudfunctions.googleapis.com
   ```
2. **Deploy the function:**
   ```sh
   gcloud functions deploy hello_world \
     --runtime python310 \
     --trigger-http \
     --allow-unauthenticated \
     --entry-point hello_world
   ```
3. **Test the function:**
   After deployment, the command output will show a URL. Open it in your browser or use curl:
   ```sh
   curl https://REGION-PROJECT_ID.cloudfunctions.net/hello_world
   ```
   You should see:
   ```
   Hello World
   ```

## Free Tier Notes
- The GCP free tier allows limited invocations and compute time for Cloud Functions. This example is well within those limits for basic testing and learning.

---

For more details, see the [GCP Free Tier documentation](https://cloud.google.com/free/docs/free-cloud-features#cloud-functions).

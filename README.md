# YT-DLP Render API


Simple Flask API to extract video info using yt-dlp.


## Endpoints


- GET `/` → Check if API is running.
- POST `/download` → Extract video info
- Body: JSON { "url": "<video_url>" }
- Returns: JSON with title, formats, and webpage URL.


## Deployment


1. Upload this project to GitHub.
2. Connect repository to Render.com.
3. Deploy as Web Service (Free Instance).
# RadioPro Automation API Documentation

## API Overview
RadioPro provides comprehensive REST API for enterprise integrations and custom applications.

## Authentication
```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
GET /api/v1/now-playing
{
  "track": {
    "title": "Song Title",
    "artist": "Artist Name",
    "duration": 180,
    "elapsed": 45,
    "category": "Top 40"
  },
  "station": {
    "name": "Your Station",
    "status": "live"
  }
}
GET /api/v1/schedule/upcoming?hours=4
POST /api/v1/playlist/queue
{
  "track_id": "12345",
  "position": "next",
  "fade_in": true,
  "fade_out": true
}
POST /api/v1/voice-tracks
Content-Type: multipart/form-data
GET /api/v1/system/status
POST /api/v1/system/emergency


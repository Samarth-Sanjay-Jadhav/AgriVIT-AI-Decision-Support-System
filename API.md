# API Documentation

## Overview

AgriVit-Sentinel provides a Flask-based web API for agricultural intelligence tasks. This document describes the available endpoints and their usage.

---

## Base URL

```
http://localhost:5000
```

---

## Endpoints

### 1. Home Page

**Endpoint**: `/`  
**Method**: `GET`  
**Description**: Renders the main landing page

**Response**: HTML page

---

### 2. Pest Detection

**Endpoint**: `/pest-detection`  
**Method**: `GET` / `POST`  
**Description**: Upload pest image and receive classification

**GET Response**: Pest detection form page

**POST Request**:
```bash
curl -X POST http://localhost:5000/pest-detection \
  -F "pest_image=@/path/to/image.jpg"
```

**POST Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| pest_image | File | Yes | JPEG/PNG image of pest |

**POST Response**:
```json
{
  "pest_type": "aphids",
  "confidence": 0.95,
  "treatment": "Apply neem oil spray...",
  "additional_info": {...}
}
```

**Status Codes**:
- `200`: Success
- `400`: Invalid image format
- `500`: Server error

---

### 3. Crop Recommendation

**Endpoint**: `/crop-recommendation`  
**Method**: `GET` / `POST`  
**Description**: Get crop recommendation based on soil and climate data

**GET Response**: Crop recommendation form page

**POST Request**:
```bash
curl -X POST http://localhost:5000/crop-recommendation \
  -H "Content-Type: application/json" \
  -d '{
    "nitrogen": 90,
    "phosphorus": 42,
    "potassium": 43,
    "temperature": 20.87,
    "humidity": 82.00,
    "ph": 6.50,
    "rainfall": 202.93
  }'
```

**POST Parameters**:
| Parameter | Type | Required | Range | Description |
|-----------|------|----------|-------|-------------|
| nitrogen | Float | Yes | 0-140 | Nitrogen content (N) |
| phosphorus | Float | Yes | 5-145 | Phosphorus content (P) |
| potassium | Float | Yes | 5-205 | Potassium content (K) |
| temperature | Float | Yes | 8-44 | Temperature in °C |
| humidity | Float | Yes | 14-100 | Relative humidity (%) |
| ph | Float | Yes | 3.5-9.9 | Soil pH level |
| rainfall | Float | Yes | 20-300 | Annual rainfall (mm) |

**POST Response**:
```json
{
  "recommended_crop": "rice",
  "confidence": 0.98,
  "alternatives": ["wheat", "maize"],
  "reasoning": "Optimal conditions for rice cultivation"
}
```

---

### 4. Fertilizer Recommendation

**Endpoint**: `/fertilizer-recommendation`  
**Method**: `GET` / `POST`  
**Description**: Get fertilizer recommendations based on NPK analysis

**GET Response**: Fertilizer recommendation form page

**POST Request**:
```bash
curl -X POST http://localhost:5000/fertilizer-recommendation \
  -H "Content-Type: application/json" \
  -d '{
    "crop": "rice",
    "nitrogen": 37,
    "phosphorus": 0,
    "potassium": 0
  }'
```

**POST Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| crop | String | Yes | Crop type |
| nitrogen | Integer | Yes | Current N level |
| phosphorus | Integer | Yes | Current P level |
| potassium | Integer | Yes | Current K level |

**POST Response**:
```json
{
  "crop": "rice",
  "deficiency": ["phosphorus", "potassium"],
  "recommendations": {
    "phosphorus": "Apply 40kg DAP per acre",
    "potassium": "Apply 30kg MOP per acre"
  },
  "npk_status": {
    "nitrogen": "sufficient",
    "phosphorus": "deficient",
    "potassium": "deficient"
  }
}
```

---

## Error Responses

All endpoints return consistent error responses:

```json
{
  "error": true,
  "message": "Detailed error description",
  "code": "ERROR_CODE"
}
```

**Common Error Codes**:
- `INVALID_INPUT`: Missing or invalid parameters
- `FILE_TOO_LARGE`: Uploaded file exceeds size limit
- `UNSUPPORTED_FORMAT`: Invalid file type
- `MODEL_ERROR`: ML model prediction failed
- `SERVER_ERROR`: Internal server error

---

## Image Upload Guidelines

### Pest Detection Images

**Supported Formats**: JPEG, PNG  
**Max File Size**: 10MB  
**Recommended Dimensions**: 224x224 to 1024x1024  
**Requirements**:
- Clear, well-lit image
- Pest should be visible and in focus
- Single pest per image preferred
- Minimal background clutter

---

## Rate Limiting

Currently, no rate limiting is enforced. For production use, implement appropriate rate limiting.

**Recommended Limits**:
- 100 requests per hour per IP
- 1000 requests per day per IP

---

## Authentication

Current version does not require authentication. Future versions will implement:
- API key authentication
- OAuth2 support
- JWT tokens for session management

---

## Data Privacy

- Uploaded images are temporarily stored during processing
- No user data is permanently retained
- All predictions are processed locally
- No external data sharing

---

## SDK / Client Libraries

Currently, there are no official SDKs. API is RESTful and can be accessed using:
- Python: `requests` library
- JavaScript: `fetch` API or `axios`
- cURL: Command-line testing

### Python Example

```python
import requests

# Pest Detection
with open('pest_image.jpg', 'rb') as f:
    response = requests.post(
        'http://localhost:5000/pest-detection',
        files={'pest_image': f}
    )
    result = response.json()
    print(result)

# Crop Recommendation
data = {
    'nitrogen': 90,
    'phosphorus': 42,
    'potassium': 43,
    'temperature': 20.87,
    'humidity': 82.00,
    'ph': 6.50,
    'rainfall': 202.93
}
response = requests.post(
    'http://localhost:5000/crop-recommendation',
    json=data
)
print(response.json())
```

---

## Support

For API questions or issues:
- GitHub Issues: [Report a bug](https://github.com/vivekrajsingh04/agrivit-sentinel/issues)
- Documentation: [README.md](README.md)

---

**Last Updated**: February 22, 2026  
**API Version**: 1.0.0

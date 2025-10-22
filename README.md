# Image Processing Service (your-domain.com)

A professional web service for image upload, compression, resizing, and format conversion. Designed for developers, this service allows users to upload images, reduce file size with minimal quality loss, convert between formats like JPG, PNG, WebP, AVIF, and more, all while maintaining full backend control.

## Features

* **Upload & Compress**: Reduce image size instantly with high fidelity
* **Format Conversion**: Convert images between multiple popular formats
* **Smart Resizing**: Maintain aspect ratio or specify custom dimensions
* **Rotation & Optimization**: Rotate images (0°, 90°, 180°, 270°) and optimize quality
* **Batch Processing**: Handle multiple images efficiently
* **Auto Cleanup**: Images automatically removed after a configurable expiry time

## Live Demo

**Public URL:** your-domain.com

## Tech Stack

* **Backend**: Node.js, Sharp (libvips)
* **Frontend**: HTML, JavaScript, TailwindCSS
* **Database**: PostgreSQL
* **Deployment**: Docker Compose, Nginx

## Installation (Local Development)

### Prerequisites

* Docker 20.10+ and Docker Compose
* Node.js 18+
* PostgreSQL 15+
* 2GB+ RAM recommended

### Quick Start

```bash
# Clone repository
git clone https://github.com/yourusername/image-processing-service.git
cd image-processing-service

# Start services
docker-compose up -d

# Access the service
# Frontend: http://localhost:8080
# API: http://localhost:3000
```

## Project Structure

```
image-processing-service/
├── backend/
│   ├── src/index.js       # API server
│   ├── package.json       # Dependencies
│   └── Dockerfile         # Backend container
├── frontend/
│   ├── index.html         # Main interface
│   ├── script.js          # Frontend logic
│   └── Dockerfile         # Frontend container
├── uploads/               # Image storage (auto-created)
├── docker-compose.yml     # Multi-container setup
├── init.sql               # Database initialization
├── deploy.sh              # Production deployment
└── README.md              # Documentation
```

## Environment Variables

Configure in `docker-compose.yml` or `.env` file:

```yaml
POSTGRES_HOST=postgres
POSTGRES_DB=imageprocessor
POSTGRES_USER=admin
POSTGRES_PASSWORD=secure_password123

DEFAULT_WIDTH=850
DEFAULT_HEIGHT=566
IMAGE_EXPIRY_HOURS=4
CLEANUP_INTERVAL_MS=3600000
PORT=3000
NODE_ENV=production
```

## API Documentation

### Base URL

* Development: `http://localhost:3000`
* Production: `https://your-domain.com`

### Endpoints

#### Health Check

```http
GET /api/health
```

**Response:**

```json
{ "status": "ok", "timestamp": "2024-01-15T10:30:00.000Z" }
```

#### Get Supported Formats

```http
GET /api/formats
```

**Response:**

```json
{ "formats": ["jpg","png","webp","tiff","bmp","gif","avif","heif","jp2","jxl"] }
```

#### Process Image

```http
POST /api/process
Content-Type: multipart/form-data
```

**Parameters:**

| Parameter  | Type   | Required | Default | Description                      |
| ---------- | ------ | -------- | ------- | -------------------------------- |
| image      | File   | ✅        | -       | Image file to process (max 50MB) |
| width      | Number | ❌        | 850     | Target width in pixels           |
| height     | Number | ❌        | 566     | Target height in pixels          |
| format     | String | ❌        | jpg     | Output format                    |
| targetSize | Number | ❌        | -       | Target file size in KB           |

**Success Response (200):**

```json
{
  "id":123,
  "url":"/uploads/thumb_123456789.jpg",
  "filename":"thumb_123456789.jpg",
  "format":"jpg",
  "size":87432,
  "width":850,
  "height":566,
  "expiresAt":"2024-10-22T18:35:00.000Z"
}
```

#### Rotate and Process Image

```http
POST /api/rotate
Content-Type: multipart/form-data
```

Same as `/api/process` plus:

| Parameter | Type   | Required | Default | Description                   |
| --------- | ------ | -------- | ------- | ----------------------------- |
| angle     | Number | ✅        | 0       | Rotation angle (0,90,180,270) |

### Example Usage (cURL)

```bash
curl -X POST -F "image=@photo.jpg" -F "width=1200" -F "height=800" -F "format=webp" http://localhost:3000/api/process
```

### Troubleshooting

* Docker: Rebuild with `docker-compose build --no-cache`
* Permissions: `sudo chown -R 1000:1000 ./uploads`
* PostgreSQL connection: `docker-compose exec postgres pg_isready -U admin`
* Large image timeout: adjust Nginx `client_max_body_size` and timeouts

## Contribution

1. Fork the repository
2. Create a feature branch `git checkout -b feature/name`
3. Implement changes
4. Run tests
5. Submit a pull request

## License

MIT License - see LICENSE file for details.

---

**Service is live at:** your-domain.com

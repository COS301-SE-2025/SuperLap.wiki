# Superlap Racing Data API

A comprehensive REST API for managing racing data, tracks, and users in the Superlap racing application. This API provides endpoints for uploading lap data, managing track information, user authentication, and data analytics.

## Table of Contents
- [[Overview](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#overview)](#overview)
- [[Authentication](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#authentication)](#authentication)
- [[Data Models](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#data-models)](#data-models)
- [[User Management](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#user-management)](#user-management)
- [[Track Management](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#track-management)](#track-management)
- [[Racing Data Management](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#racing-data-management)](#racing-data-management)
- [[File Operations](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#file-operations)](#file-operations)
- [[Statistics](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#statistics)](#statistics)
- [[Error Handling](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#error-handling)](#error-handling)
- [[Rate Limits](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#rate-limits)](#rate-limits)
- [[Testing](https://claude.ai/chat/39bfc356-4854-414d-942e-46b009b9eb1f#testing)](#testing)

## Overview

**Base URL:** `https://your-api-domain.com`
**Content-Type:** `application/json`

The Superlap API is built with Node.js, Express, and MongoDB. It supports CSV file uploads up to 100MB for racing telemetry data and provides comprehensive endpoints for data management and analysis.

### Key Features
- User registration and authentication with bcrypt password hashing
- Track management with geographical information
- Racing data upload via CSV files or base64 encoding
- File download and data export capabilities
- Real-time statistics and analytics
- Comprehensive error handling and validation

## Authentication

The API uses password-based authentication. Users must be registered and logged in to access most endpoints.

### Password Security
- Passwords are hashed using bcrypt with 10 salt rounds
- Password hashes are never returned in API responses
- Login returns user data without sensitive information

## Data Models

### User
```json
{
  "_id": "ObjectId",
  "username": "string (required, unique)",
  "email": "string (required)",
  "passwordHash": "string (internal only)",
  "createdAt": "ISO 8601 string",
  "updatedAt": "ISO 8601 string"
}
```

### Track
```json
{
  "_id": "ObjectId",
  "name": "string (required, unique)",
  "type": "string",
  "city": "string",
  "country": "string",
  "location": "string (auto-generated: city, country)",
  "uploadedBy": "string",
  "image": "string (base64 or URL)",
  "description": "string",
  "dateUploaded": "ISO 8601 string"
}
```

### Racing Data
```json
{
  "_id": "ObjectId",
  "trackName": "string",
  "userName": "string",
  "lapTime": "string",
  "vehicleUsed": "string",
  "description": "string",
  "fileName": "string",
  "fileSize": "number (bytes)",
  "csvData": "string (base64 encoded)",
  "dateUploaded": "ISO 8601 string",
  "uploadedBy": "string",
  "lastModified": "ISO 8601 string"
}
```

## User Management

### Create User
**POST** `/users`

Creates a new user account.

**Request Body:**
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "securepassword123"
}
```

**Response:** `201 Created`
```json
{
  "message": "User created successfully"
}
```

**Error Responses:**
- `400` - Username already taken
- `500` - Server error or missing required fields

### Login User
**POST** `/users/login`

Authenticates a user and returns their profile data.

**Request Body:**
```json
{
  "username": "johndoe",
  "password": "securepassword123"
}
```

**Response:** `200 OK`
```json
{
  "_id": "user_id",
  "username": "johndoe",
  "email": "john@example.com",
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-15T10:30:00Z"
}
```

**Error Responses:**
- `400` - Username and password are required
- `401` - Invalid credentials

### Get All Users
**GET** `/users`

Returns a list of all users (excluding password hashes).

**Response:** `200 OK`
```json
[
  {
    "_id": "user_id",
    "username": "johndoe",
    "email": "john@example.com",
    "createdAt": "2024-01-15T10:30:00Z"
  }
]
```

### Get User by Username
**GET** `/users/{username}`

Returns details for a specific user.

**Response:** `200 OK`
```json
{
  "_id": "user_id",
  "username": "johndoe",
  "email": "john@example.com",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

**Error Responses:**
- `404` - User not found

### Update User
**PUT** `/users/{username}`

Updates user information. Password fields are ignored for security.

**Request Body:**
```json
{
  "email": "newemail@example.com"
}
```

**Response:** `200 OK`
```json
{
  "message": "User updated successfully"
}
```

**Error Responses:**
- `404` - User not found

### Delete User
**DELETE** `/users/{username}`

Permanently deletes a user account.

**Response:** `200 OK`
```json
{
  "message": "User deleted successfully"
}
```

**Error Responses:**
- `404` - User not found

## Track Management

### Create Track
**POST** `/tracks`

Creates a new racing track.

**Request Body:**
```json
{
  "name": "silverstone-gp",
  "type": "circuit",
  "city": "Silverstone",
  "country": "United Kingdom",
  "uploadedBy": "johndoe",
  "image": "base64_encoded_image_data",
  "description": "Famous Formula 1 circuit"
}
```

**Response:** `201 Created`
```json
{
  "message": "Track created successfully"
}
```

**Error Responses:**
- `400` - Track already exists

### Get All Tracks
**GET** `/tracks`

Returns all tracks in the database.

**Response:** `200 OK`
```json
[
  {
    "_id": "track_id",
    "name": "silverstone-gp",
    "type": "circuit",
    "city": "Silverstone",
    "country": "United Kingdom",
    "location": "Silverstone, United Kingdom",
    "dateUploaded": "2024-01-15T10:30:00Z"
  }
]
```

### Get Track by Name
**GET** `/tracks/{name}`

Returns details for a specific track.

**Error Responses:**
- `404` - Track not found

### Query Tracks
The API provides several endpoints for querying tracks:

- **GET** `/tracks/type/{type}` - Filter by track type
- **GET** `/tracks/city/{city}` - Filter by city
- **GET** `/tracks/country/{country}` - Filter by country
- **GET** `/tracks/location/{location}` - Filter by location string

All return arrays of track objects matching the criteria.

### Update Track
**PUT** `/tracks/{name}`

Updates track information. The track name cannot be changed.

**Request Body:**
```json
{
  "description": "Updated description",
  "image": "new_base64_image"
}
```

**Response:** `200 OK`
```json
{
  "message": "Track updated successfully"
}
```

### Delete Track
**DELETE** `/tracks/{name}`

Permanently deletes a track.

**Response:** `200 OK`
```json
{
  "message": "Track deleted successfully"
}
```

### Get Track Image
**GET** `/images/{name}`

Returns the base64 encoded image data for a track.

**Response:** `200 OK`
```json
"base64_encoded_image_data"
```

**Error Responses:**
- `404` - Track image not found

## Racing Data Management

### Upload Racing Data (JSON)
**POST** `/racing-data`

Uploads racing data with base64 encoded CSV content.

**Request Body:**
```json
{
  "trackName": "silverstone-gp",
  "userName": "johndoe",
  "lapTime": "1:23.456",
  "vehicleUsed": "Formula 1 Car",
  "description": "Qualifying lap",
  "fileName": "silverstone_q1.csv",
  "csvData": "base64_encoded_csv_data"
}
```

**Response:** `201 Created`
```json
{
  "message": "Racing data created successfully",
  "data": {
    "_id": "racing_data_id",
    "trackName": "silverstone-gp",
    "userName": "johndoe",
    "fileName": "silverstone_q1.csv",
    "fileSize": 2048,
    "dateUploaded": "2024-01-15T10:30:00Z"
  }
}
```

**Error Responses:**
- `400` - CSV data (base64) is required
- `413` - CSV data too large (max 100MB)

### Upload Racing Data (File)
**POST** `/racing-data/upload`

Uploads racing data via multipart file upload.

**Content-Type:** `multipart/form-data`

**Form Fields:**
- `csvFile` (file, required) - CSV file to upload
- `trackName` (string) - Name of the track
- `userName` (string) - Username of uploader
- `vehicleUsed` (string) - Vehicle description
- `description` (string) - Additional notes

**Response:** `201 Created` (same as JSON upload)

**Error Responses:**
- `400` - No CSV file uploaded / Only CSV files allowed
- `413` - File too large (max 100MB)

### Get All Racing Data
**GET** `/racing-data`

Returns all racing data records (csvData excluded for performance).

**Response:** `200 OK`
```json
[
  {
    "_id": "racing_data_id",
    "trackName": "silverstone-gp",
    "userName": "johndoe",
    "lapTime": "1:23.456",
    "fileName": "silverstone_q1.csv",
    "dateUploaded": "2024-01-15T10:30:00Z"
  }
]
```

### Get Racing Data by ID
**GET** `/racing-data/{id}`

Returns complete racing data including CSV content. Supports both ObjectId and string IDs.

**Response:** `200 OK`
```json
{
  "_id": "racing_data_id",
  "trackName": "silverstone-gp",
  "userName": "johndoe",
  "csvData": "base64_encoded_csv_data",
  "dateUploaded": "2024-01-15T10:30:00Z"
}
```

**Error Responses:**
- `404` - Racing data not found

### Query Racing Data
- **GET** `/racing-data/track/{trackName}` - Get all data for a specific track
- **GET** `/racing-data/user/{userName}` - Get all data for a specific user  
- **GET** `/racing-data/user/{userName}/last` - Get the most recent upload by user

All exclude csvData in responses and return arrays except for the `/last` endpoint.

**Error Responses:**
- `404` - No racing data found for user (last endpoint only)

### Update Racing Data
**PUT** `/racing-data/{id}`

Updates racing data metadata. CSV data cannot be modified.

**Allowed Fields:** `trackName`, `userName`, `vehicleUsed`, `description`, `lapTime`

**Request Body:**
```json
{
  "description": "Updated description",
  "lapTime": "1:22.123"
}
```

**Response:** `200 OK`
```json
{
  "message": "Racing data updated successfully"
}
```

**Error Responses:**
- `400` - No valid fields to update
- `404` - Racing data not found

### Delete Racing Data
**DELETE** `/racing-data/{id}`

Permanently deletes racing data.

**Response:** `200 OK`
```json
{
  "message": "Racing data deleted successfully"
}
```

## File Operations

### Download CSV Data
**GET** `/racing-data/{id}/download`

Downloads the original CSV file.

**Response Headers:**
- `Content-Type: text/csv`
- `Content-Disposition: attachment; filename="original_filename.csv"`

**Response:** `200 OK` - CSV file content

**Error Responses:**
- `404` - Racing data not found

## Statistics

### Get Racing Data Statistics
**GET** `/racing-data/stats/summary`

Returns comprehensive statistics about the racing data.

**Response:** `200 OK`
```json
{
  "totalRecords": 150,
  "uniqueTracksCount": 25,
  "uniqueUsersCount": 12,
  "avgFileSizeKB": 45.6,
  "totalDataSizeMB": 6.8
}
```

When no data exists, returns default values (all zeros).

## Error Handling

The API uses standard HTTP status codes and returns consistent error responses:

```json
{
  "message": "Error description"
}
```

### Common Status Codes
- `200` - Success
- `201` - Created
- `400` - Bad Request (validation error, missing required fields)
- `401` - Unauthorized (invalid credentials)
- `404` - Not Found
- `413` - Payload Too Large (file size exceeded)
- `500` - Internal Server Error

### File Upload Errors
File uploads have specific error handling:
- Invalid file types are rejected before processing
- File size limits are enforced (100MB maximum)
- Missing files return appropriate error messages
- Malformed multipart requests are handled gracefully

## Rate Limits

Currently, no specific rate limits are implemented, but the API includes:
- File size restrictions (100MB per upload)
- MongoDB query optimization with projections
- Efficient base64 encoding/decoding for large files

## Testing

The API includes comprehensive test suites:

### Test Categories
- **Unit Tests** - Individual endpoint testing
- **Integration Tests** - Cross-entity workflow testing  
- **Performance Tests** - Load testing with concurrent operations
- **Error Handling Tests** - Edge cases and validation

### Test Coverage
- User management: Authentication, CRUD operations, validation
- Track management: All query types, image handling, updates
- Racing data: File uploads, downloads, metadata operations
- Statistics: Data aggregation and reporting
- File operations: CSV processing, size validation, format checking

### Key Test Scenarios
- Concurrent user creation (50+ simultaneous)
- Large file uploads (multi-MB CSV files)
- Cross-entity data integrity
- Error path validation
- Database consistency checks

The test suite achieves high code coverage across all endpoints and includes race condition prevention with appropriate delays for database operations.

## Development Notes

### Database Design
- MongoDB collections: `users`, `tracks`, `racingData`
- Indexed fields: `username`, `name` (tracks), `userName`, `trackName`
- ObjectId support with fallback to string IDs
- Automatic timestamp generation

### Security Considerations
- Password hashing with bcrypt (10 salt rounds)
- Password fields excluded from all responses
- Input validation on all endpoints
- File type validation for uploads
- Size limits on file operations

### Performance Optimizations
- CSV data excluded from list endpoints
- Database projections to reduce payload size
- Efficient aggregation pipelines for statistics
- Memory-based file processing with multer
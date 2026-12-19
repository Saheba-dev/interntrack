# InternTrack – API Specification

## 1. Overview

This document describes the planned REST API structure for InternTrack, a student internship and skill tracking application.

**Base URL:** `/api`

## 2. Authentication APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a new student |
| POST | `/api/auth/login` | Authenticate a student |
| GET | `/api/auth/profile` | Retrieve student profile |

## 3. Internship APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/internships` | Retrieve internships |
| GET | `/api/internships/:id` | Retrieve internship details |
| POST | `/api/internships` | Add an internship |
| PUT | `/api/internships/:id` | Update internship information |
| DELETE | `/api/internships/:id` | Delete an internship |

## 4. Skill Tracking APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/skills` | Retrieve student skills |
| POST | `/api/skills` | Add a skill |
| PUT | `/api/skills/:id` | Update skill information |
| DELETE | `/api/skills/:id` | Remove a skill |

## 5. Authentication

The planned authentication mechanism uses JSON Web Tokens (JWT).

Protected endpoints will require a valid authentication token.

## 6. Error Handling

The API should use standard HTTP status codes.

| Status Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Bad request |
| 401 | Unauthorized |
| 404 | Resource not found |
| 500 | Internal server error |

## 7. Project Status

These endpoints represent the proposed API design. They will be updated as backend implementation progresses.

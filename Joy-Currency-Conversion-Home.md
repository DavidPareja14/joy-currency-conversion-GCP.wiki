# Currency Conversion Service - Documentation

Welcome to the Currency Conversion Service documentation. This guide provides detailed information about each component of the system.

---

## 📋 Table of Contents

### 1. [API Service](#1-api-service)
Main REST API for currency conversion and favorites management.

### 2. [Worker Service](#2-worker-service)
Background service that monitors thresholds and triggers notifications.

### 3. [Email Function](#3-email-function)
Serverless function that sends email notifications.

### 4. [Local Development](#4-local-development)
Instructions for running the entire system locally with Docker Compose.

---

## 1. API Service

The API Service is the main application that provides REST endpoints for currency conversion and managing favorite conversions.

**Deployment**: Compute Engine (Docker Compose)  
**Port**: 8080

### Documentation Pages

- **[Exchange Rates API Integration](Exchange-Rates-API)** - How we use exchangeratesapi.io, limitations, and rate restrictions
- **[Cloud SQL Configuration](Cloud-SQL-Setup)** - Database setup with private IP and Cloud SQL Proxy configuration
- **[Running the API Service](Running-API-Service)** - Local and production deployment instructions

---

## 2. Worker Service

The Worker Service runs on Cloud Run and periodically checks if currency rates exceed user-defined thresholds.

**Deployment**: Cloud Run  
**Port**: 8081  
**Trigger**: Cloud Scheduler

### Documentation Pages

- **[Worker Architecture](Worker-Architecture)** - How the worker processes favorites and publishes to Pub/Sub
- **[Cloud Run Deployment](Worker-Cloud-Run)** - VPC Connector, environment variables, and deployment process
- **[Pub/Sub Integration](Worker-PubSub)** - Publishing messages to Pub/Sub topic

---

## 3. Email Function

The Email Function receives notifications from Pub/Sub and sends emails via Gmail SMTP.

**Deployment**: Cloud Functions  
**Runtime**: Python 3.12  
**Trigger**: Pub/Sub (Push subscription)

### Documentation Pages

- **[Function Implementation](Function-Implementation)** - Code structure and Pub/Sub message handling
- **[Gmail SMTP Configuration](Gmail-SMTP-Setup)** - Setting up Gmail App Password and SMTP credentials
- **[Cloud Functions Deployment](Function-Deployment)** - Deploying and configuring the function

---

## 4. Local Development

Instructions for running all services together on your local machine.

### Documentation Pages

- **[Docker Compose Setup](Docker-Compose-Setup)** - Running all services (API + Worker + MySQL) locally
- **[Environment Variables](Local-Environment-Variables)** - Configuring .env files for local development
- **[Testing the Full Flow](Testing-Full-Flow)** - End-to-end testing guide

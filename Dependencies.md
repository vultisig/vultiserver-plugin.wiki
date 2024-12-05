# Dependencies Guide

This document outlines the external dependencies required to run the application and provides guidance on setting them up for development and production environments.

## PostgreSQL Database

It is recommended to use postgres 16 or higher.

Postgres migrations are automatically run by vultiserver. No additional migration tasks are needed.

## Redis

Redis is used to run the worker-queue system using [asynq](https://github.com/hibiken/asynq). Both the server process and the worker process must be able to connect to the same redis instance.

It is important to ensure that only one vultiserver/pluginserver is using a single redis db at any given moment to avoid clobbering each others' tasks. A single redis instance supports 16 redis databases.

## S3-Compatible Object Storage

The application requires S3-compatible object storage. For development, we recommend using MinIO, an open-source S3-compatible storage server.

In the event that you do not wish to run minio locally, consider a few hosted options:
   - AWS S3
   - Google Cloud Storage (with S3 compatibility)
   - DigitalOcean Spaces
   - Backblaze B2

## Additional Services

### Email Service (Mandrill)
- Sign up for a Mandrill account
- Generate API key
- Update email_server configuration

It is typically possible to do development for plugins without setting up mandrill

## Docker Development Environment

A docker-compose.yaml is available, providing redis and minio.
# Serverless Weather Data System

## 1. Introduction and Overview

This project implements a **Serverless Weather Data System**, a cloud-hosted solution designed for the continuous collection, secure storage, comprehensive processing, and insightful visualization of forecasted, real-time and historical weather data. The core idea is to build a modern, scalable, and cost-effective platform that leverages the power of AWS serverless technologies to provide deep analytical capabilities for environmental data. It serves as a foundation for understanding weather patterns and can be extended for various data-driven applications.

### High-Level Architecture

![System Architecture Diagram](Screenshot%202025-06-23%20at%2017.29.15.jpg)

### Services Overview

* **AWS Lambda:** Serverless compute for data fetching and processing.
* **Amazon API Gateway:** Exposes a RESTful endpoint for different types of weather data.
* **Amazon EventBridge:** Schedules periodic data collection.
* **OpenWeather API:** External source for weather data.
* **Amazon CloudWatch:** Monitoring, logging, and alarming.
* **Amazon SNS:** Email notifications for alarms.
* **Amazon S3:** Object storage for raw and processed data.
* **Amazon DynamoDB:** NoSQL database for real-time data access.
* **AWS Glue:** ETL service for data cataloging.
* **Amazon Athena:** Interactive query service for S3 data.
* **Amazon QuickSight:** Business intelligence for data visualization.

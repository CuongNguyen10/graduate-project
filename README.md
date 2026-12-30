# Auto Dealer Management System

A full-stack graduation project for managing an automotive dealership across customer-facing web and mobile apps and an internal administration portal.

## Overview

The system brings dealership operations into one platform. Customers can browse vehicles and accessories, place orders, and manage their account. Admins and staff can manage inventory, review orders, handle contracts and payments, and monitor the application.

The repository contains four application components:

- **Backend** — REST API and business logic
- **Frontend** — administration portal for admins, managers, and staff
- **WebClient** — customer-facing website
- **Mobile** — customer mobile app built with React Native and Expo

## Features

- Manage vehicle inventory and customer vehicle orders
- Manage accessory catalog, stock, and order status workflows
- Create and manage contracts, including approval, customer signing, and payment records
- Enforce role-based permissions and Mandatory Access Control (MAC) policies
- Record audit events for important operations
- Monitor system and database health with configurable alert thresholds and alert history
- Create and restore database backups through admin-only controls
- Manage customer profiles and avatars with file type and storage quota checks

## Technology Stack

| Component | Technologies |
| --- | --- |
| Backend | Node.js, Express.js, PostgreSQL, JWT |
| Admin portal | React, Vite, Redux Toolkit, Tailwind CSS |
| Customer website | React, Vite |
| Mobile app | React Native, Expo |

## Repository Structure

| Path | Description |
| --- | --- |
| Backend/ | REST API, database schema, and backend documentation |
| Frontend/ | Internal administration portal |
| WebClient/ | Customer-facing website |
| Mobile/ | Customer mobile application |
| SETUP.md | Environment and run instructions |

## Getting Started

1. Install the current Node.js LTS release and npm.
2. Clone this repository and install dependencies in the application you want to run.
3. Configure the required environment variables for that application. Ask the project maintainer for real credentials; do not commit secret values.
4. Follow the detailed commands and local URLs in [SETUP.md](SETUP.md).

The backend is configured to use a deployed API by default. You only need to run it locally when working on backend code.

## Documentation

- [Setup and run instructions](SETUP.md)
- [Backend API documentation](Backend/API_DOCUMENTATION.md)
- [MAC access policy](Backend/MAC_POLICY.md)
- [Backup and recovery](Backend/BACKUP_RECOVERY.md)

## Security

Environment files contain credentials and service keys. Keep them private and never commit them to the repository. The project ignores local 
environment files through Git.

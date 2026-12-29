Umoja Community Platform

Project Description

Umoja Community is a community platform built with NestJS. It allows users to create, search, and view communities.

Technologies Used

- Node.js
- NestJS
- TypeScript
- GitHub

Features

- View all communities.
- Search communities by name.
- View a community by ID.
- Create new communities.
- Return a 404 error when a community is not found.

API Endpoints

Method| Endpoint| Description
GET| /api/communities| Get all communities
GET| /api/communities?search=name| Search communities
GET| /api/communities/:id| Get community by ID
POST| /api/communities| Create a community

Project Structure

- "docs/design.md" - Project design document.
- "src/main.ts" - Application entry point.
- "src/core/communities" - Communities module, controller, service and interface.

Author

Hani Mohamed Hassan

Project Status

Week 1 Assignment - Design Document and First Module.

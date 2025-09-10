# Matchmaking Paychat Platform

This repository contains a microservice-based matchmaking platform with pay-to-chat functionality.

## Microservices

- user-service: User registration and profile management.
- auth-service: OTP and authentication flows (JWT).
- dashboard-service: Search and display profiles for matchmaking.
- chat-service: Encrypted chat, talk requests.
- payment-service: ₹20 pay-to-unlock-chat functionality.

## Tech Stack
- Backend: Java 17+, Spring Boot, MySQL
- Frontend: HTML/JavaScript (basic demo)
- API: REST

## Getting Started
1. Clone this repo.
2. Set up MySQL, update application.properties for each service.
3. Build and run each Spring Boot service.
4. Open frontend/ for basic UI.

## License
MIT
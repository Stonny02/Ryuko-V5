# Ryuko V5 - Facebook Messenger Bot

## Overview
Ryuko V5 is a Facebook Messenger bot application built with Node.js and Express. It provides a web interface for managing Facebook bots with features like command handling, event processing, and a user management system.

## Project Structure
- `index.js` - Entry point that spawns the main process
- `main.js` - Core application server (Express on port 5000)
- `main/` - Core system files
  - `system/` - Bot system controllers, database, and handlers
  - `utility/` - Configuration, logging, and utilities
  - `config/` - Environment configuration
- `script/` - Bot commands and events
  - `commands/` - Bot command implementations
  - `events/` - Event handlers (join, leave)
- `public/` - Static web files
  - `main/` - Main web interface
- `states/` - Bot appstate JSON files
- `botdata/` - SQLite database storage
- `config.json` - Main configuration file
- `bots.json` - Bot configuration and credentials

## Technology Stack
- **Runtime**: Node.js 20
- **Framework**: Express.js
- **Database**: SQLite with Sequelize ORM
- **Authentication**: JSON Web Tokens (JWT)

## Key Features
- Multi-bot support
- Web-based bot management interface
- Command system with permission levels
- Premium command features
- Event-driven message handling
- Auto-post functionality

## Configuration
- `config.json` - Main settings (language, approval, operators, etc.)
- `bots.json` - Individual bot configurations
- `main/config/envconfig.json` - Environment-specific settings

## Running the Application
The application runs via the "Start application" workflow which executes `node index.js`.

## Recent Changes
- Configured for Replit environment with port 5000
- Added deployment configuration for VM target

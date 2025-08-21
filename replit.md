# Discord Milestone Bot Project

## Overview

A minimal Discord bot that tracks Roblox game statistics for "Vixen Hood [UPDATE]" (https://www.roblox.com/games/125760703264498/Vixen-Hood-UPDATE). Sends exactly 3 types of messages: start confirmation, stop confirmation, and milestone data every 30 seconds. Built with discord.py and web scraping for live game statistics.

## User Preferences

- Preferred communication style: Simple, everyday language
- Only 3 message types allowed: start, stop, milestone data
- No automated status messages, no extra notifications
- Commands: !startmilestone and !stopmilestone

## Recent Changes (August 2025)

- Complete rebuild: Deleted all complex architecture and created simple single-file bot
- Only sends 3 message types: "milestone bot started - made by PAWINCEE-", "milestone bot stopped.", and milestone data
- Direct web scraping of game page for live player count and visits
- Milestone system: 50/50 chance between adding 100 or 150 visits when goal reached
- Custom message format with dashes and specific emojis as requested
- Eliminated ALL extra messages, notifications, and automated status updates

## System Architecture

### Core Architecture
The application follows a modular Python architecture with clear separation of concerns:

- **Entry Point (`main.py`)**: Handles application startup, logging configuration, and error management
- **Bot Logic (`bot.py`)**: Contains the main Discord bot class with event handlers, commands, and automated messaging loops
- **Configuration (`config.py`)**: Manages environment variables, validation, and bot settings

### Bot Framework
Uses discord.py as the primary framework for Discord API interaction. The bot is configured with:
- Command prefix system for user commands
- Message content intents for reading messages
- Async/await patterns for non-blocking operations
- Signal handling for graceful shutdown

### Messaging System
Implements automated periodic messaging with:
- Configurable time intervals between messages
- Customizable message pools (default and user-defined)
- Random message selection from available pool
- Message counting and logging capabilities

### Configuration Management
Environment-based configuration system using:
- `.env` file support via python-dotenv
- Required vs optional configuration validation
- Default fallback values for non-critical settings
- Runtime configuration validation on startup

### Error Handling
Comprehensive error handling including:
- Configuration validation on startup
- Signal handlers for graceful shutdown (SIGINT, SIGTERM)
- Logging to both file and console outputs
- Exception handling with proper exit codes

### Logging System
Structured logging implementation featuring:
- Multiple output handlers (file and console)
- Timestamped log entries with severity levels
- Component-specific loggers for better traceability
- Persistent log storage in `bot.log` file

## External Dependencies

### Core Libraries
- **discord.py**: Primary Discord API library for bot functionality
- **python-dotenv**: Environment variable management from .env files

### Runtime Environment
- **Python 3.7+**: Required for async/await syntax and discord.py compatibility
- **Discord Bot Token**: Required authentication credential from Discord Developer Portal
- **Discord Server Permissions**: Bot needs appropriate permissions to send messages in target channels

### Optional Integrations
- **Environment Variables**: For production deployment configuration
- **Process Managers**: Compatible with systemd, Docker, or other process management systems
- **Log Aggregation**: Log files can be integrated with external monitoring systems
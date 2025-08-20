# Unified Discord Quest & Leaderboard Bot

A comprehensive Discord bot that merges quest management and leaderboard functionality into one unified system. Perfect for Discord servers that want to gamify member participation through quests while maintaining real-time leaderboards.

## Features

### Quest System
- **Quest Creation**: Admins can create quests with custom requirements and rewards
- **Quest Management**: Full workflow from acceptance to approval
- **Role Requirements**: Quests can require specific Discord roles
- **Proof Submission**: Users submit text and image proofs for quest completion
- **Admin Approval**: Staff can approve or reject quest submissions

### Leaderboard System
- **Real-time Updates**: Leaderboards update automatically when points change
- **Interactive UI**: Pagination, user stats, and refresh functionality
- **Rank Calculation**: Dynamic ranks based on contribution points and Discord roles
- **Guild Statistics**: Comprehensive server-wide statistics

### Role Rewards
- **Automatic Distribution**: Award points to users based on their Discord roles
- **Configurable Intervals**: Set custom reward frequencies
- **Promotion Notifications**: Celebrate rank advancements

### Unified Features
- **Slash Commands**: Modern Discord slash command interface
- **Real-time Sync**: Quest rewards automatically update leaderboard
- **Multi-guild Support**: Works across multiple Discord servers
- **PostgreSQL Database**: Reliable data persistence

## Quick Start

### Prerequisites
- Python 3.8+
- PostgreSQL database
- Discord Bot Token

### Installation

1. **Clone and Setup**
   ```bash
   git clone <repository-url>
   cd unified-discord-bot
   pip install -r requirements.txt
   ```

2. **Environment Configuration**
   ```bash
   cp .env.example .env
   # Edit .env with your Discord token and database URL
   ```

3. **Database Setup**
   The bot automatically creates all necessary tables on first run.

4. **Run the Bot**
   ```bash
   python main.py
   ```

### Essential Commands

#### Setup Commands
- `/setup_channels` - Configure quest and notification channels
- `/assignrolepoints role_id points` - Award points to all users with a role

#### Quest Commands
- `/create_quest` - Create a new quest (Admin only)
- `/accept_quest quest_id` - Accept an available quest
- `/submit_quest quest_id proof` - Submit quest completion proof
- `/approve_quest quest_id user` - Approve a completed quest (Admin only)

#### Leaderboard Commands
- `/leaderboard` - Display interactive server leaderboard
- `/mystats` - View your personal statistics
- `/addpoints user points` - Manually add points to a user (Admin only)

## Configuration

### Required Environment Variables
```env
DISCORD_TOKEN=your_discord_bot_token
DATABASE_URL=postgresql://user:pass@host:port/dbname
```

### Channel Setup
Use `/setup_channels` to configure:
- **Quest List Channel**: Where new quests are posted
- **Quest Accept Channel**: Where users accept quests
- **Quest Submit Channel**: Where users submit completions
- **Quest Approval Channel**: Where staff review submissions
- **Notification Channel**: General announcements

### Role-Based Ranks
The bot includes a sophisticated ranking system:
- **Special Roles**: Demon God, Heavenly Demon, Guardian, etc.
- **Point-Based Ranks**: Servant (0-9), Outer Disciple (10-349), Inner Disciple (350-749), Core Disciple (750+)
- **Role Requirements**: Higher ranks require both points AND specific Discord roles

## Database Schema

### Core Tables
- `quests` - Quest definitions and metadata
- `quest_progress` - User quest tracking
- `leaderboard` - Points and rankings
- `user_stats` - Quest completion statistics
- `channel_config` - Guild channel settings

## Technical Architecture

### Key Components
- **SQLDatabase**: Unified PostgreSQL interface
- **QuestManager**: Quest workflow management
- **LeaderboardManager**: Real-time point tracking
- **RoleRewardManager**: Automatic role-based rewards
- **UnifiedCommands**: Merged command interface

### Real-time Features
- Auto-updating leaderboard views
- Instant rank promotion notifications
- Live quest progress tracking
- Dynamic role-based rank calculation

## Permissions

### Admin Commands
Require Administrator permission or specific staff roles:
- Quest creation and management
- Point manipulation
- Role reward configuration
- Channel setup

### User Commands
Available to all server members:
- Quest acceptance and submission
- Personal statistics viewing
- Leaderboard browsing

## Support

### Logging
The bot includes comprehensive logging:
- Application logs: `bot.log`
- Console output with timestamps
- Error tracking and debugging

### Error Handling
- Graceful command failure handling
- Database connection resilience
- User-friendly error messages

## License

This project is licensed under the MIT License - see the LICENSE file for details.
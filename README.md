# Nibiru TimeLogger Bot

Production-ready Discord bot for tracking moderator shifts, tasks, and performance.

## Features
- Clock In/Out System with timestamps
- Interactive Checklist with button toggles
- Performance Reports for mod analytics
- Message Tracking for quality chat evaluation
- XP Rotation weekly reminders
- Multi-channel Notifications

## Commands
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup` | Configure channels, roles, tasks | Admin |
| `/clockin` | Start a shift | Mod Role |
| `/clockout` | End shift with notes | Mod Role |
| `/modreport` | Generate performance report | Mod Role |
| `/taskadd` | Add checklist task | Admin |
| `/taskremove` | Remove task | Admin |
| `/tasklist` | View all tasks | Anyone |
| `/xpcheck` | Check XP rotation | Anyone |
| `/listsettings` | View config | Anyone |

## Deploy to Fly.io
```bash
fly secrets set DISCORD_TOKEN=your_token
fly deploy
```

## Local Development
```bash
pip install -r requirements.txt
python bot_universal.py
```

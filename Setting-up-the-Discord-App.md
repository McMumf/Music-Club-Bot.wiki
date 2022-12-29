# Prerequisites

- Your Discord User has "Manage Server" Permissions for the intended server
- Cloned repository with `config.json` file created from the `README`

# Steps

- [Creating the Discord Application](#Creating-the-Discord-Application)
- [Getting the Guild ID](#Getting-the-Guild-ID)
- [Getting the Playlist ID](#Getting-the-Playlist-ID)

# Creating the Discord Application

1. Navigate to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application" in the top right
3. Enter a Name
4. In the "Bot" tab on the left, click "Add Bot"
5. Copy the token and paste it in `config.json` in the `token` field
6. Navigate to the "OAuth2" tab and click "URL Generator"
7. Select "bot" in the scopes box
8. In the "Permissions" box, select the following:
    - Read Messages/View Channels
    - Send Messages
    - Create Public Threads
    - Create Private Threads
    - Send Messages in Threads
    - Embed Links
    - Attach Files
    - Add Reactions
    - User Slash Commands
9. Copy the URL below the Permissions box and paste it into your web browser
10. Choose a server to invite the bot to and click "Authorize"

# Getting the Guild ID

1. Go to "User Settings"
2. Go to "Advanced" and enable "Developer Mode"
3. Exit out of settings
4. Right click on the intended server and click "Copy ID"
BetterRanks Plugin for Minecraft
Overview
BetterRanks is a versatile Minecraft plugin designed to enhance server management, especially in the realm of user ranks and permissions. It offers robust features for rank management, automated rank expiry, and a sophisticated command handling system.

Features
Rank Management: Dynamically manage user ranks with time-based expiry.
Command Handling: Includes a comprehensive command handler for user interactions.
Configurable: Fully customizable settings via a configuration manager.
Logging: Integrated logging system for tracking plugin activities.
Promo Codes: Generate and manage promo codes for user ranks.
Installation
Download the BetterRanks plugin .jar file.
Place it into your Minecraft server's plugins directory.
Restart the server, or load the plugin dynamically if your server supports it.
Configuration
The plugin is highly configurable through the config.yml file. You can set logging levels, default ranks, and other important settings.

Sample Configuration:

yaml
Copy code
log_level:
  - INFO
  - WARNING
  - ERROR
# Additional configurations
Usage
Commands
/br info: Displays plugin information.
/br add [player] [rank] [time] [unit]: Adds or updates a rank for a player.
/br delete [player]: Removes a rank from a player.
More commands...
Rank Expiry Check
The plugin automatically checks for rank expiries at configurable intervals and updates accordingly.

Classes Description
BetterRanks: The main class for initializing and managing the plugin.
BetterRanksCommandHandler: Handles all the commands issued by the players.
ConfigManager: Manages the plugin's configurations.
PluginLogger: Takes care of logging all the operations and errors.
DataManager: Manages player data, including rank information and promo codes.
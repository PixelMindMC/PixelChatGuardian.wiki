All configuration files are located in plugins/PixelChatGuardian/. The main configuration file is config.yml. Additional files are: emoji_list.yml, chat_codes_list.yml, player_strikes.yml and the locale files in plugins/PixelChatGuardian/locale.

# config.yml
This file is for all the general configuration options.
## General Settings
```yaml
# General plugin configuration
general:

  # Supported languages: en, de, es, fr, nl, zh-cn, zh-tw, custom
  # Default: en
  language: en

  # Enable plugin metrics and data collection
  # Default: true
  enable-metrics: true

  # Check for plugin updates on startup
  # Default: true
  check-for-updates: true

  # Logging level: DEBUG, INFO, WARNING, ERROR
  # Default: INFO
  log-level: INFO
```

## Plugin Support Settings
```yaml
# Third-party plugin integration settings
plugin-support:

  # CarbonChat integration support
  # Tested with version 3.0.0-beta.36
  # Default: true
  carbonchat: true
```

## Module Settings
```yaml

# Enable/disable plugin modules
modules:

  # AI-powered chat moderation
  # Default: true
  chatguard: true

  # Emoji replacement and processing
  # Default: true
  emojis: true

  # Chat color and format code processing
  # Default: true
  chat-codes: true
```

## AI and API Settings
```yaml
# AI moderation and API configuration
api:

  # API endpoint (OpenAI-compatible)
  # Default: "https://api.groq.com/openai/v1/chat/completions"
  endpoint: "https://api.groq.com/openai/v1/chat/completions"

  # AI model for moderation
  # Examples for groq: "llama-3.3-70b-versatile", "llama-3.1-8b-instant"
  # Default: "llama-3.3-70b-versatile"
  ai-model: "llama-3.3-70b-versatile"

  # API key for authentication
  # Replace with your actual API key
  key: "API-KEY"

  # System prompt for AI moderation
  # WARNING: Modifying this may break the moderation system
  # Context: Analyze messages and respond in JSON with fields "block" (boolean) and "reason" (string)
  sys-prompt: >
    "You are an AI moderation assistant for a Minecraft server chat. Analyze each player message and respond ONLY in JSON format with the following structure:
    {
      "isOffensiveLanguage": boolean,
      "isUsername": boolean,
      "isPassword": boolean,
      "isHomeAddress": boolean,
      "isEmail": boolean,
      "isWebsite": boolean,
      "isSexualContent": boolean,
      "block": boolean,
      "reason": string
    }
    
    Detection Criteria:
      - isOffensiveLanguage: offensive language, slurs, hate speech, severe insults, or real-world crime references
      - isUsername: contains username or player identifier
      - isPassword: appears to contain password or login credentials
      - isHomeAddress: contains real-world address or location
      - isEmail: includes email address
      - isWebsite: contains website link or URL
      - isSexualContent: sexual content, innuendo, adult or explicit references
    
    Blocking Rules:
      - Block if isOffensiveLanguage, isSexualContent, isPassword, or isHomeAddress is true
      - Block sensitive personal information (emails, addresses, usernames, passwords)
      - Block sexual or explicit content
      - Block unauthorized websites (if configured)
      - Allow in-game-related content (e.g., "kill all the zombies")
    
    Reason Format (translate to user's language):
      - "Offensive language"
      - "Hate speech or slur"
      - "Severe insult"
      - "Reference to real-world crimes"
      - "Sexual content"
      - "Sensitive personal information"
      - "Username or player identifier"
      - "Password or login credentials"
      - "Email address"
      - "Home address or location"
      - "Not allowed websites"
      - "Phishing or scam attempt"
      - "Inappropriate or adult content"
      - "Threatening or violent language"
      - "Other forms of harmful language"
    
    IMPORTANT: Respond with ONLY the JSON object, no additional text or explanations."
```

**Warning:** Changing the sys-prompt may break the moderation logic. It expects a JSON response with specific fields.

## ChatGuard Settings
```yaml
# Chat moderation and filtering system
chatguard:

  # Custom prefix display settings
  custom-prefix:

    # Enable custom prefix for moderation messages
    # Default: false
    enabled: false

    # Custom prefix format (Minecraft color codes supported)
    # Default: "§8[§c§lPixel§9Chat§r§8]"
    format: "§8[§c§lPixel§9Chat§r§8]"

  # Message handling configuration
  # Default: CENSOR
  # Options: Censor, BLOCK
  message-handling: CENSOR

  # Notify user when message is blocked/censored
  # Default: true
  notify-user: true

  # Content filtering rules
  rules:

    # Block offensive language, hate speech, slurs, etc.
    # Default: true
    block-offensive-language: true

    # Block sharing of usernames/player identifiers
    # Default: true
    block-usernames: true

    # Block sharing of passwords or credentials
    # Default: true
    block-passwords: true

    # Block sharing of physical addresses
    # Default: true
    block-home-addresses: true

    # Block sharing of email addresses
    # Default: true
    block-email-addresses: true

    # Block sharing of website URLs
    # Default: false
    block-websites: false

    # Block sexual or explicit content
    # Default: true
    block-sexual-content: true

  # Player strike management system
  strike-system:

    # Enable built-in strike tracking
    # Default: true
    enabled: true

    # Reset strikes on server restart
    # Default: true
    clear-on-restart: true

    # Strike thresholds and actions
    thresholds:

      # Strikes before kick
      # Default: 3
      kick: 3

      # Strikes before temporary ban
      # Default: 5
      temp-ban: 5

      # Strikes before permanent ban
      # Default: 6
      ban: 6

    # Command templates for strike actions
    commands:

      # Kick command template
      # Placeholders: <player>, <reason>
      # Default: "kick <player> <reason>"
      kick: "kick <player> <reason>"

      # Temporary ban command template
      # Placeholders: <player>, <reason>
      # Default: "kick <player> <reason>"
      temp-ban: "kick <player> <reason>"

      # Permanent ban command template
      # Placeholders: <player>, <reason>
      # Default: "ban <player> <reason>"
      ban: "ban <player> <reason>"

      # Custom strike command (requires external plugin)
      # Placeholders: <player>, <reason>
      # Example: "strike add <player> <reason>"
      custom-strike: "strike add <player> <reason>"
```

# emoji_list.yml
This file defines Unicode emojis. You can add, remove, or modify entries.

```yaml
emojis:
  # Basic emotions
  "<3": "❤"
  ":)": "☺"
  ":(": "☹"
  ":D": "😀"
  ":O": "😮"
  ":'(": "😢"
  ":P": "😛"
  ";)": "😉"

  # Common symbols & signs
  "!!": "‼"
  "??": "⁉"
  ":check:": "✔"
  ":x:": "❌"
  ":copyright:": "©"
  ":registered:": "®"
  ":trademark:": "™"
  ":warning:": "⚠"

  # Basic hands & gestures
  ":v:": "✌"
  ":ok:": "👌"
  ":thumbsup:": "👍"
  ":thumbsdown:": "👎"
  ":pray:": "🙏"
  ":clap:": "👏"
  ":wave:": "👋"
  ":point_up:": "☝"
  ":writing_hand:": "✍"

  # Gender & zodiac symbols
  ":female_sign:": "♀"
  ":male_sign:": "♂"
  ":aries:": "♈"
  ":taurus:": "♉"
  ":gemini:": "♊"
  ":cancer:": "♋"
  ":leo:": "♌"
  ":virgo:": "♍"
  ":libra:": "♎"
  ":scorpio:": "♏"
  ":sagittarius:": "♐"
  ":capricorn:": "♑"
  ":aquarius:": "♒"
  ":pisces:": "♓"

  # Transport & time
  ":airplane:": "✈"
  ":watch:": "⌚"
  ":hourglass:": "⌛"
  ":alarm:": "⏰"
  ":rocket:": "🚀"

  # Cards & games
  ":spades:": "♠"
  ":hearts:": "♥"
  ":diamonds:": "♦"
  ":clubs:": "♣"
  ":chess:": "♟"
  ":dice:": "🎲"

  # Weather & nature
  ":sunny:": "☀"
  ":cloud:": "☁"
  ":umbrella:": "☂"
  ":snowman:": "☃"
  ":rain:": "☔"
  ":snowflake:": "❄"
  ":comet:": "☄"
  ":zap:": "⚡"
  ":fire:": "🔥"

  # Religion & philosophy
  ":peace:": "☮"
  ":yin_yang:": "☯"
  ":cross:": "✝"
  ":star_crescent:": "☪"
  ":star_david:": "✡"
  ":wheel:": "☸"

  # Tools & objects
  ":scissors:": "✂"
  ":pencil:": "✏"
  ":pen:": "✒"
  ":envelope:": "✉"
  ":phone:": "☎"
  ":anchor:": "⚓"
  ":gear:": "⚙"
  ":hammer:": "⚒"
  ":swords:": "⚔"
  ":scales:": "⚖"

  # Hazard & warning
  ":biohazard:": "☣"
  ":radioactive:": "☢"
  ":skull:": "☠"
  ":coffin:": "⚰"

  # Sports
  ":soccer:": "⚽"
  ":baseball:": "⚾"
  ":basketball:": "🏀"
  ":football:": "🏈"

  # Recycling & symbols
  ":recycle:": "♻"
  ":wheelchair:": "♿"
  ":fleur_de_lis:": "⚜"
  ":atom:": "⚛"
  ":medical:": "⚕"

  # Food & drink (basic)
  ":coffee:": "☕"
  ":beer:": "🍺"
  ":wine:": "🍷"
  ":pizza:": "🍕"
  ":hamburger:": "🍔"
  ":icecream:": "🍦"
  ":cake:": "🍰"
  ":apple:": "🍎"

  # Music
  ":music:": "🎵"
  ":notes:": "🎶"
  ":headphones:": "🎧"
  ":microphone:": "🎤"
  ":guitar:": "🎸"

  # Holiday & celebration
  ":christmas_tree:": "🎄"
  ":santa:": "🎅"
  ":fireworks:": "🎆"
  ":balloon:": "🎈"
  ":party:": "🎉"
  ":confetti:": "🎊"
  ":gift:": "🎁"

  # Tech & communication
  ":computer:": "💻"
  ":iphone:": "📱"
  ":tv:": "📺"
  ":camera:": "📷"
  ":video:": "📹"

  # Money
  ":moneybag:": "💰"
  ":dollar:": "💵"
  ":yen:": "💴"
  ":euro:": "💶"
  ":pound:": "💷"
  ":credit_card:": "💳"

  # Books & writing
  ":book:": "📖"
  ":books:": "📚"
  ":newspaper:": "📰"
  ":memo:": "📝"

  # Office
  ":briefcase:": "💼"
  ":calendar:": "📅"
  ":clipboard:": "📋"
  ":paperclip:": "📎"

  # Keys & locks
  ":key:": "🔑"
  ":lock:": "🔒"
  ":unlock:": "🔓"

  # Buildings
  ":house:": "🏠"
  ":hospital:": "🏥"
  ":school:": "🏫"
  ":church:": "⛪"
  ":castle:": "🏰"

  # Maps & travel
  ":earth:": "🌍"
  ":map:": "🗺"
  ":compass:": "🧭"
  ":mountain:": "⛰"
  ":tent:": "⛺"

  # Flags
  ":flag_white:": "🏳"
  ":flag_black:": "🏴"
  ":checkered_flag:": "🏁"

  # Chess pieces
  ":chess_king:": "♔"
  ":chess_queen:": "♕"
  ":chess_rook:": "♖"
  ":chess_bishop:": "♗"
  ":chess_knight:": "♘"
  ":chess_pawn:": "♙"

  # Mathematical symbols
  ":infinity:": "∞"
  ":plus:": "➕"
  ":minus:": "➖"
  ":multiply:": "✖"
  ":divide:": "➗"
  ":equals:": "🟰"
```

# chat_codes_list.yml
This files defines color and formatting codes.
```yaml
chat-codes:
  # Color codes
  ":black:": BLACK
  ":dark_blue:": DARK_BLUE
  ":dark_green:": DARK_GREEN
  ":dark_aqua:": DARK_AQUA
  ":dark_red:": DARK_RED
  ":dark_purple:": DARK_PURPLE
  ":gold:": GOLD
  ":gray:": GRAY
  ":dark_gray:": DARK_GRAY
  ":blue:": BLUE
  ":green:": GREEN
  ":aqua:": AQUA
  ":red:": RED
  ":light_purple:": LIGHT_PURPLE
  ":yellow:": YELLOW
  ":white:": WHITE

  # Formatting codes
  ":obfuscated:": MAGIC
  ":bold:": BOLD
  ":strikethrough:": STRIKETHROUGH
  ":underline:": UNDERLINE
  ":italic:": ITALIC
  ":reset:": RESET
```

# Language Customization
To create a custom translation set **general.language: custom** in config.yml and edit locale_custom.yml. This file contains all plugin messages.

## Global
```yaml
global:
  metrics-enabled: ""

  checking-for-updates: ""
  update-available: ""
  no-update-available: ""
  unable-to-check-for-updates: ""

  configuration-outdated: ""
  language-configuration-outdated: ""
  failed-to-save-configuration: ""

  first-time-message: ""

  no-api-key-set: ""

  no-permission: ""
  invalid-syntax: ""
  invalid-syntax-usage: ""
```

## PixelChat Command
```yaml
pixelchat:
  version: ""
  developer: ""
  plugin-website: ""
  report-bugs: ""
  reload: ""

  chatguard:
    struck-player: ""
    removed-player-strikes: ""
```

## ChatGuard Module
```yaml
chatguard:
  cleared-strikes-on-server-restart: ""

  player:
    message-blocked: ""
    message-censored: ""
    kick: ""
    ban-temporary: ""
    ban-permanent: ""
```
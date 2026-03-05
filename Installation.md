# 📦 Installation

1. **Download**: Get the latest version from [Modrinth](https://modrinth.com/plugin/pixelchatguardian/) or one of our
   other
   distribution platforms
2. **Install**: Place the `.jar` file in your server's `plugins/` folder
3. **Configure**: Open the `config.yml` file located in the `plugins/PixelChatGuardian/` directory
   ```yaml
   api:
     endpoint: "https://api.groq.com/openai/v1/chat/completions" # Optionally, specify a different API endpoint
     ai-model: "llama-3.3-70b-versatile" #  Optionally, specify a different AI model
     key: "API-KEY" # Add your API key
   ```
4. **Restart**: Restart your server

# ⚡ Quick Start for using Groq

1. Sign up for a free account at [Groq Cloud](https://console.groq.com/)
2. Navigate to API Keys section
3. Create a new API key
4. Add it to your `config.yml`
5. Restart your server
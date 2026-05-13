# Email Writer - Setup Instructions

## ⚠️ Security Notice

This project requires a Google Gemini API key. **NEVER** commit sensitive information like API keys to version control!

## Setup Steps

1. **Get your Gemini API Key**
   - Visit: https://makersuite.google.com/app/apikey
   - Create or copy your API key

2. **Configure the Application**
   ```bash
   # Copy the example properties file
   cp application.properties.example src/main/resources/application.properties
   
   # Edit the file and add your API key
   # OR set the environment variable
   export GEMINI_API_KEY=your_actual_api_key_here
   ```

3. **Using Environment Variables (Recommended)**
   ```bash
   export GEMINI_API_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-flash-latest:generateContent
   export GEMINI_API_KEY=your_api_key_here
   ```

4. **Run the Application**
   ```bash
   ./mvnw spring-boot:run
   ```

## File Structure

- `application.properties.example` - Example configuration (safe to commit)
- `src/main/resources/application.properties` - Your actual configuration (.gitignored)

## Important

- `application.properties` is listed in `.gitignore` and will NOT be committed
- Always use `application.properties.example` as a template
- Never share your API keys in git or public repositories


## GitHub OAuth App Setup

To enable GitHub authentication for Ziit, you need to create a GitHub OAuth App:

1. **Go to GitHub Developer Settings:**
   Navigate to [GitHub Developer Settings](https://github.com/settings/developers) and click on "New OAuth App"

2. **Register Your OAuth App:**
   - Application name: Ziit (or your preferred name)
   - Homepage URL: Your Ziit instance URL (e.g., https://ziit.example.com)
   - Authorization callback URL: Your callback URL (e.g., https://ziit.example.com/api/auth/github/callback)

3. **Get Your Credentials:**
   After registration, you'll receive a Client ID and can generate a Client Secret
   - Save these values for your Ziit configuration
   - Note: Keep your Client Secret secure and never expose it publicly

## Docker Compose Setup

The easiest way to run Ziit is using [Docker Compose](https://github.com/0PandaDEV/Ziit/blob/main/docker-compose.yml).

1. **Configure Docker Compose:**
   Edit the environment variables in the `docker-compose.yml` file to set your configuration values:

   | Environment Variable      | Description                          | Example                                            |
   | ------------------------- | ------------------------------------ | -------------------------------------------------- |
   | NUXT_DATABASE_URL         | Database connection string           | postgresql://postgres:root@postgres:5432/ziit      |
   | NUXT_JWT_SECRET           | Random string for JWT authentication | (Generate with `openssl rand --hex 64`)            |
   | NUXT_GITHUB_CLIENT_ID     | GitHub OAuth client ID               | your_github_client_id                              |
   | NUXT_GITHUB_CLIENT_SECRET | GitHub OAuth client secret           | your_github_client_secret                          |
   | NUXT_GITHUB_REDIRECT_URI  | GitHub OAuth redirect URL            | https://ziit.exmaple.com/api/auth/github/callback  |
   | NUXT_HOST                 | Domain where Ziit will be hosted     | ziit.exmaple.com                                   |
   | NUXT_DISABLE_REGISTRATION | Disable user registration            | false                                              |

2. **Build and Start Containers:**

   ```bash
   docker compose up -d
   ```

   The application will be available at `http://localhost:3000` (or your configured host/port).

3. **Stop Containers:**

   ```bash
   docker compose down
   ```

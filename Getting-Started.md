# Getting Started

## Prerequisites

- **Go 1.25+** (see `go.mod` for the exact version)
- **Google OAuth credentials** -- Client ID and Client Secret from the [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
- **Zendesk account** with API access (subdomain, agent email, API key)
- **Slack app** with Bot Token and App-Level Token (Socket Mode enabled)

## Installation

### Clone the repository

```bash
git clone https://github.com/TylerConlee/TicketPulse.git
cd TicketPulse
```

### Create a `.env` file

Copy the example file and fill in your values:

```bash
cp .env.example .env
```

At minimum, set these required variables:

```env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
DB_FILEPATH=ticketpulse.db
```

For local development, you can also set:

```env
SESSION_KEY=a-random-base64-key
BASE_URL=http://localhost:8080
DEBUG_AREAS=all
```

See [[Configuration]] for the full list of environment variables.

### Run the application

```bash
go run .
```

The server starts on `http://localhost:8080`.

### Build a binary

```bash
go build -o ticketpulse .
./ticketpulse
```

## First-Run Setup

### 1. Google OAuth Login

Navigate to `http://localhost:8080` and click "Sign in with Google". The first user to sign in is automatically granted the **admin** role. Subsequent users must be pre-created by an admin before they can log in; otherwise they are redirected to an "Unauthorized" page.

### 2. Setup Wizard

After initial login, you are redirected to the setup wizard at `/setup`. The wizard walks through configuring:

1. **Zendesk credentials** -- subdomain, agent email, API key. Use the "Test Connection" button to verify.
2. **Slack credentials** -- Bot Token (`xoxb-...`) and App-Level Token (`xapp-...`). Use the "Test Connection" button to verify.

Once both integrations are tested and saved, the setup wizard marks configuration as complete and redirects to the dashboard.

### 3. Services Start Automatically

After Zendesk and Slack credentials are configured, TicketPulse automatically:

- Connects to Slack via Socket Mode
- Starts polling Zendesk every 5 minutes
- Starts the scheduler for daily summaries and tag cache refresh

No restart is required. The application watches for configuration changes and initializes services as soon as credentials are available.

### 4. Create Users

As the admin, navigate to **Admin > User Management** to add other users who should have access. Users need to be created before they can log in via Google OAuth.

### 5. Configure Alerts

Each user can set up their own tag alert rules at the **Alerts** page:

- Select a Zendesk tag to watch
- Choose a Slack channel for notifications
- Pick an alert type: new ticket, ticket update, SLA reply, or SLA resolution

See [[Alert System]] for details on how alerts work.

## Google OAuth Setup

To create Google OAuth credentials:

1. Go to the [Google Cloud Console](https://console.cloud.google.com/)
2. Create a project (or select an existing one)
3. Navigate to **APIs & Services > Credentials**
4. Click **Create Credentials > OAuth client ID**
5. Select **Web application** as the application type
6. Add `http://localhost:8080/auth/google/callback` as an **Authorized redirect URI** (replace with your production URL)
7. Copy the **Client ID** and **Client Secret** into your `.env` file

## Slack App Setup

See [[Slack Integration]] for detailed instructions on creating and configuring a Slack app.

## Zendesk API Setup

See [[Zendesk Integration]] for details on generating a Zendesk API token and the required permissions.

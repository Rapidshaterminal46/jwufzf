> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# phoenix.aayushsahu.com (aka Accumulator)

Accumulator is a personal productivity and data tracking application built with Elixir/Phoenix. It brings together various personal utilities and data collection services in one platform.

## Features

### Dashboard
- Track website and blog visitor statistics in real time
- Show current page viewers with Phoenix Presence
- Sort and organize blog analytics data
- Monitor page view counts across [my website](https://aayushsahu.com)

### Notes System
- Create and organize notes in workspaces
- Share notes publicly or privately
- Markdown support
- Search functionality
- Date-based organization

### Paste Bin
- Create private text snippets/pastes
- Set expiration times
- File attachment support
- Automatically clean up expired pastes

### Spotify Integration
- Display the currently playing track
- Show top tracks and artists
- Auto-refresh data on scheduled intervals

### Plant Management
- Track houseplant watering schedules
- Get notifications for plants that need watering
- Store plant details and care instructions

### Authentication
- Secure user authentication system
- Protected routes for private data

## Architecture

- Built with Elixir and Phoenix LiveView
- PostgreSQL for data persistence
- Phoenix PubSub for real-time updates
- Phoenix Presence for tracking active users
- Scheduled jobs using periodic workers
- Distributed Elixir clustering with libcluster

## Local Setup

Requires: Elixir, PostgreSQL.

This application uses PostgreSQL. You can install it manually or through Docker. If the port is different, update the `config/dev.exs` file.

To start your Phoenix server:

- Clone the repo
- Create a `.env` file with the necessary environment variables (see `.env.example` if available)
- Run `mix setup` to install and set up dependencies
- Start the Phoenix endpoint with `mix phx.server`, or inside IEx with `iex -S mix phx.server`

You can now visit [`localhost:4000`](http://localhost:4000) from your browser.

## Deployment

This application is configured for deployment on Fly.io using the included `fly.toml` and `Dockerfile`.

## System Architecture

The application uses Phoenix PubSub and Presence for real-time features:

1. **Data Collection**: Various endpoints collect data (website visits, Spotify plays, etc.).
2. **Storage**: Data is stored in PostgreSQL.
3. **Real-time Updates**: When data changes, PubSub messages notify the relevant components.
4. **LiveView**: Phoenix LiveView keeps the UI in sync with the latest data.
5. **Scheduled Updates**: Background jobs regularly refresh external data (Spotify, etc.).

### Dashboard Flow

All data is stored in Postgres. The first render shows dummy data. As soon as a LiveView connection is established, we fetch data from Postgres and the current user count (using Presence) and update the client. LiveView also subscribes (through Phoenix PubSub) to a particular topic (with the "update:" prefix) to receive updates.

Whenever data is updated (for example, when a new user visits my website/blog), we send a PubSub message to that "update:<topic>" topic. The LiveView receives a message on this topic, fetches the latest data from Postgres and the Presence count, and updates the LiveView.

High-level overview of how everything fits together:

![Illustration](dashboard-working.png)

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)

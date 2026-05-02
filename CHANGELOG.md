# Changelog

All notable changes to FlareApps will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Communication panel** in Personal and Business workspaces — real-time conversations alongside your work
  - Channels for topic-based team chat, Direct Messages for one-on-one and small groups, and topical Threads
  - Live typing indicators and read receipts via WebSocket
  - Member list with role badges (Owner, Moderator, Member, Viewer, Guest, Aria)
  - Workspace-aware: each workspace has its own conversation context
  - Privacy: conversations marked Private stay between members; your personal conversations stay personal even if your organization pays for the workspace
  - Existing workspaces can opt in via the "Upgrade to template v5" action in the workspace switcher
- **Security tab** in Account Profiles — manage your account security in one place
  - Two-factor authentication (TOTP) with QR code setup wizard and backup codes
  - View and revoke active sessions across devices
  - Manage trusted devices for MFA skip
  - Security event timeline with category filters and suspicious activity highlighting
- **Data & Privacy tab** in Account Profiles — control your personal data
  - Export all your data as a JSON file (GDPR data portability)
  - Request account deletion with 30-day grace period and cancellation option
- Public feedback repository for issue tracking and feature requests
- GitHub Discussions for community engagement

---

## [1.0.0] - Coming Soon

Initial public release of FlareApps.

### Features
- Personal space (Individual)
- Social space (Collaboration)
- Economic space (Business)
- Multi-user session management
- Real-time notifications
- Offline support

---

<sub>For detailed release notes, see each version's discussion in [Releases](https://github.com/FlareAgency/flareapps/discussions/categories/announcements).</sub>

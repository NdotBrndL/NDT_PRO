# Discord for Developers Documentation

This repo contains the official Discord for Developers documentation, which can be viewed online [HERE](https://docs.discord.com/developers/intro). Before submitting pull-requests, please remember to _fully_ read the [Contributing](CONTRIBUTING.md) guidelines.

This repository reflects the Discord Developer Platform as it is meant to be accessed by third-party applications. It omits features and capabilities that are not generally available, or are not fully supported for third-party usage.

We welcome your contributions!

-   Issue tracker: [Discord API bugs](https://github.com/discord/discord-api-docs/issues)
-   Discussions: [Discord API feature and improvement requests](https://github.com/discord/discord-api-docs/discussions/categories/api-feature-requests-ideas)
-   Pull Requests: See [Contributing.md](https://github.com/discord/discord-api-docs/blob/main/CONTRIBUTING.md) for types of changes accepted and specific markdown syntax used in the documentation.

### Local Preview

Install the [Mintlify CLI](https://www.npmjs.com/package/mintlify) to preview the documentation changes locally. To install, use the following command

```
npm i -g mintlify
```

Run the `mintlify dev` in the root directory to see your changes locally.

```
mintlify dev
```

Your local browser should open automatically to the correct page, but if not, navigate to:

```
http://localhost:3000/developers/intro
```

## Need some help?

Here are some Discord servers that can help you out with everything Discord API:

The [Official Discord Developers server](https://discord.gg/discord-developers) has plenty of help channels with knowledgeable people and Discord's developers to get you help with something you need, and get updates straight from the developers. However do keep in mind this is a purely on-topic server. If you are looking for a community, join the server below.

The [Unofficial Discord API server](https://discord.gg/discord-api) is a common hangout for library and bot developers alike. It's a great starting point for those looking to dive in and learn bot-creation with the Discord API.

## License

Except as otherwise noted, the Discord API Documentation and other content in this repository is licensed under the Creative Commons Attribution-ShareAlike 4.0 License (see [LICENSE](https://github.com/discord/discord-api-docs/blob/main/LICENSE)), and code samples in this repository are licensed under the MIT License (see [LICENSE-CODE](https://github.com/discord/discord-api-docs/blob/main/LICENSE-CODE)). These licenses do not grant you rights to use any of Discord’s trademarks or other brand features. Please see the [Discord Developer Terms of Service](https://support-dev.discord.com/hc/articles/8562894815383-Discord-Developer-Terms-of-Service) for more information about use of Discord’s brand features and APIs.

# NDT PRO — Technical Project Documentation

**Portfolio Owner:** BOT_RobloxDeveloper  
**Project:** NDT PRO  
**Classification:** Independent Roblox Technology Project  
**Project Scope:** Multi-system Roblox development ecosystem  
**Affiliation:** Independent — Not affiliated with or endorsed by Roblox Corporation.

---

## 1. Project Vision

NDT PRO is an independent technology ecosystem designed to develop reusable Roblox systems, improve player experiences, and provide tools for creators and developers.

The project aims to demonstrate technical innovation, maintainability, compatibility, and practical application within Roblox experiences.

## 2. Core Architecture

### Module A — NDT PRO Ultimate Avatar Catalog Creator

Planned capabilities:
- Marketplace catalog search.
- Asset ID and keyword search.
- Avatar item preview and try-on.
- Clothing, accessories, heads, faces and animations.
- Outfit customization.
- Favorites and history.
- Mobile and desktop interface.

### Module B — NDT PRO Universal Identity System

Planned capabilities:
- Centralized identity records.
- Developer and owner role management.
- Cross-experience identity verification.
- Experience and Universe identification.
- Secure API communication.
- Audit logs and permission validation.

### Module C — NDT PRO Developer Tools

Planned capabilities:
- Developer management interface.
- Role and permission controls.
- Configuration management.
- Diagnostic utilities.
- System status monitoring.

### Module D — NDT PRO Avatar Fitting

Planned capabilities:
- Avatar preview.
- Body and accessory fitting.
- Scale configuration.
- Outfit customization.
- Compatibility testing.

## 3. Technical Architecture

**Client Layer**
- Roblox LocalScripts.
- ScreenGui interfaces.
- Local user interaction.
- Client-side previews.

**Server Layer**
- ServerScriptService.
- RemoteEvent and RemoteFunction validation.
- Server-side authorization.
- DataStore integration.

**Backend Layer**
- Node.js / Express.
- PostgreSQL database.
- API authentication.
- Rate limiting.
- Audit logging.

**Data Layer**
- User identity records.
- Staff and permission records.
- Titles and role definitions.
- Audit history.
- Persistent configuration.

## 4. Security Principles

1. Never trust client-submitted administrator roles.
2. Validate every privileged action on the server.
3. Keep API credentials outside LocalScripts.
4. Use HTTPS for external API communication.
5. Apply rate limits and permission checks.
6. Maintain auditable records of privileged changes.

## 5. Development Status

Status labels must reflect actual testing.

| Component | Initial status |
|---|---|
| Universal Identity backend | Prototype / integration |
| PostgreSQL database | Created |
| Backend health endpoint | Previously tested successfully |
| Avatar Catalog Creator | Development |
| Avatar Fitting | Development |
| Developer Tools | Development |
| Cross-experience integration | Requires testing |

These are preliminary portfolio records, not independent proof of production readiness.

## 6. Project Deliverables

- Technical documentation.
- Source code repository.
- Architecture diagrams.
- UI screenshots.
- Demonstration videos.
- Test reports.
- Version history.
- Public project presentation.

## 7. Project Mission

To independently develop and document innovative Roblox technologies, demonstrate practical engineering capabilities, and contribute positively to the Roblox developer ecosystem.

# Soln

Soln is a platform for building and running business applications on your own infrastructure.

Soln leaves industry-specific business rules to each organization. It provides tools for data modeling, application development, workflow automation, analytics, AI agents, and system integration.

Teams define their own data models, business logic, and application features to match how they organize people and manage work. They can extend those applications as their needs change.

[Live Demo](https://150.158.155.76) · [Documentation](https://help.solncn.com/en/docs/start/overview) · [Full-size diagram](./architecture-en.png) · [简体中文](./README.md)

| Demo email | Password |
| --- | --- |
| `demo@solncn.com` | `Demo123123` |

## Soln architecture

![Soln architecture showing the business platform, AI agents, access controls, extensions, and self-hosted infrastructure](./architecture-en.png)

The six layers in the center show how people and external systems connect to Soln, how applications are built and run, and where data is stored. Access control and development tools support all six layers.

| Layer | Responsibilities |
| --- | --- |
| **Access** | Team members use a desktop or mobile browser, invited guests follow invitation links, and website visitors can start a live chat. External agents use the command line (CLI). External systems exchange data through APIs and webhooks. |
| **Apps and plugins** | Built-in apps handle approvals, reminders, email, files, data processing, database connections, and AI assistance. Optional plugins include WeCom, Feishu, DingTalk, WeChat Mini Programs, WhatsApp, and a knowledge base. |
| **Business platform** | Teams model data with forms, fields, and relationships. They use that data to design pages, configure approvals and automated tasks, build reports across forms, and synchronize records with other systems. |
| **AI agents** | Agents use authorized commands to model data, build applications, run workflows, analyze records, and connect systems. Administrators can require confirmation before execution and review command logs. |
| **Core services** | NGINX routes requests, business services handle API calls and commands, Temporal orchestrates workflows, and background workers run asynchronous tasks. |
| **Infrastructure** | Docker Compose runs the services on a local machine or an organization’s server. PostgreSQL stores business data, and S3-compatible object storage holds files. |

### Identity and access control

Administrators manage members and departments and assign roles. Permissions determine which forms, buttons, and records people can access and which fields they can view or edit.

### Development and extensions

Teams implement custom interactions and business rules with pages and server-side scripts. Developers can extend Soln through APIs, webhooks, the SDK, the CLI, and plugins that run in separate containers.

## License

Copyright © 2026 Ningbo Soling Technology Co., Ltd. All rights reserved.

Soln is proprietary commercial software. This repository is for product demonstrations and documentation only. It contains no source code and grants no license to use Soln.

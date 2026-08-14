# Enver Platform

Enver is a secure secrets management platform designed for developers and teams who need to manage environment variables and secrets securely across different environments (development, staging, production).

## Overview

This repository serves as the coordination hub for the Enver platform, containing documentation, contribution guidelines, and architectural decisions. The actual implementation is split across multiple repositories:

- �� 🔐 **[enver-backend](https://github.com/your-org/enver-backend)** - API server, database, authentication
- �� 🎨 **[enver-frontend](https://github.com/your-org/enver-frontend)** - Next.js web dashboard
- �� 🛠��️ **[enver-cli](https://github.com/your-org/enver-cli)** - Command-line interface
- �� 📋 **[enver-platform](https://github.com/your-org/enver-platform)** - This repository (documentation & coordination)

## Features

- �� 🔒 Zero-knowledge architecture using Shamir's Secret Sharing
- �� 🛡��️ Role-based access control with token scopes (`read:secrets`, `write:secrets`, `admin`)
- �� 🌐 IP-binding for API tokens to prevent token theft
- �� ⚡ Rate limiting to protect against brute force attacks
- �� 📋 Comprehensive audit logging for all secret operations
- �� 🧩 Modular design with separate backend, frontend, and CLI components

## Getting Started

To get a local development environment running:

1. **Clone all repositories**:

    ```bash
    git clone https://github.com/your-org/enver-backend.git
    git clone https://github.com/your-org/enver-frontend.git
    git clone https://github.com/your-org/enver-cli.git
    git clone https://github.com/your-org/enver-platform.git
    ```

2. **Install dependencies** in each repository:

    ```bash
    # In each directory
    npm install
    ```

3. **Set up environment variables**:
    - Copy `.env.example` to `.env` in each service and configure as needed
    - Required variables include `DATABASE_URI`, `PORT`, `NODE_ENV`, etc.

4. **Start the services**:
    ```bash
    # In each directory, in separate terminals:
    npm run dev
    ```

## Documentation

- [Architecture Overview](./docs/ARCHITECTURE.md)
- [Security Design](./docs/SECURITY.md)
- [API Reference](./docs/API_REFERENCE.md)
- [Deployment Guide](./docs/DEPLOYMENT.md)
- [Contributing Guidelines](./CONTRIBUTING.md)

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

## Support

For support, please open an issue in the appropriate repository or contact the maintainers.

---

_Built with �� ❤��️ for secure secrets management_

# n8n Multi-User Server

A comprehensive guide for deploying isolated n8n instances for multiple users on a single AWS Lightsail server using Docker and CloudPanel.

## Overview

This repository provides a complete setup guide for creating a multi-tenant n8n environment where each user gets their own:
- Secure subdomain (user.yourdomain.com)
- Isolated Docker container
- Independent n8n instance with full functionality
- SSL certificates and proper reverse proxy configuration

## Architecture

- **Server**: AWS Lightsail (4GB RAM, $20/month)
- **Management**: CloudPanel for site and proxy management
- **Containerization**: Docker with user-specific containers
- **Isolation**: Each user operates in a separate container with dedicated storage

## Features

- **Cost Effective**: Multiple users on a single server instance
- **Scalable**: Add new users without affecting existing instances
- **Secure**: Complete isolation between user environments
- **Professional**: SSL certificates and custom subdomains
- **Maintainable**: Easy updates and backup procedures

## Quick Start

1. Review the complete setup guide: [`n8n_server_setup.md`](./n8n_server_setup.md)
2. Provision your AWS Lightsail instance
3. Install CloudPanel and Docker
4. Follow the user provisioning steps for each team member

## Requirements

- AWS Lightsail account
- Domain name with DNS control
- Basic Linux command line knowledge
- Docker familiarity (helpful but not required)

## Cost Breakdown

- **Server**: $20/month (AWS Lightsail 4GB)
- **Domain**: ~$10-15/year (varies by registrar)
- **SSL**: Free (via CloudPanel/Let's Encrypt)
- **Per-user cost**: $0 (unlimited users on fixed server cost)

## Use Cases

- Development teams needing individual n8n instances
- Training environments for automation workshops
- Agencies managing multiple client workflows
- Organizations wanting self-hosted automation without per-user licensing

## Support

This is a community resource. Please review the troubleshooting section in the setup guide for common issues. For n8n-specific questions, refer to the [official n8n documentation](https://docs.n8n.io/).

## License

MIT License - feel free to use, modify, and distribute.

# Terraform Demo

Infrastructure as Code demonstration using Terraform and Azure.

## Project Structure

```
terraform-demo/
├── .github/                    # GitHub configuration and AI instructions
├── environments/               # Environment-specific configurations
│   └── dev/                   # Demo environment
└── .gitignore                 # Git ignore rules for Terraform projects
```

## Quick Start

1. Navigate to the demo environment:
   ```bash
   cd environments/dev
   ```

2. Follow the instructions in `environments/dev/README.md`

## Security

- **Never commit sensitive data**: `.tfvars` files are excluded via `.gitignore`
- **State files are ignored**: Terraform state contains sensitive infrastructure data
- **Provider binaries are ignored**: `.terraform/` directory is excluded from version control

# Terraform Demo - Development Environment

This directory contains the Terraform configuration for deploying Azure infrastructure resources in the development environment.

## Resources Created

1. **Resource Group** (`azurerm_resource_group`)
   - Root container for all Azure resources
   - Named: `{environment}-{project}-rg`

2. **Virtual Network + Subnet** (`azurerm_virtual_network`, `azurerm_subnet`)
   - Virtual network with configurable address space
   - Single subnet for internal communication
   - Default: 10.0.0.0/16 VNet, 10.0.1.0/24 subnet

3. **Network Security Group** (`azurerm_network_security_group`)
   - Firewall rules for network access control
   - Allows SSH (22), HTTP (80), HTTPS (443) inbound
   - Associated with both subnet and network interface

4. **Public IP + Network Interface** (`azurerm_public_ip`, `azurerm_network_interface`)
   - Static public IP for external connectivity
   - Network interface linking subnet and public IP

5. **Storage Account** (`azurerm_storage_account`)
   - Azure Blob Storage for data persistence
   - Globally unique naming with security settings
   - TLS 1.2 minimum, HTTPS-only traffic

## Prerequisites

1. **Azure CLI** - Install and login
   ```bash
   az login
   az account set --subscription "your-subscription-id"
   ```

2. **Terraform** - Version 1.0 or higher
   ```bash
   terraform version
   ```

## Deployment Instructions

1. **Initialize Terraform**
   ```bash
   cd environments/dev
   terraform init
   ```

2. **Create terraform.tfvars**
   ```bash
   cp terraform.tfvars.example terraform.tfvars
   # Edit terraform.tfvars with your specific values
   ```

3. **Plan the deployment**
   ```bash
   terraform plan
   ```

4. **Apply the configuration**
   ```bash
   terraform apply
   ```

5. **View outputs**
   ```bash
   terraform output
   ```

## Cleanup

To destroy all resources:
```bash
terraform destroy
```

## Security Notes

- The example configuration allows SSH access from anywhere (0.0.0.0/0)
- Storage account has default network access for simplicity
- In production, restrict access to specific IP ranges
- Consider using Azure Key Vault for sensitive values

## Customization

Modify `terraform.tfvars` to customize:
- Resource naming and location
- Network address spaces
- Security group rules
- Storage account settings

## Troubleshooting

- Ensure Azure CLI is authenticated: `az account show`
- Check resource name conflicts in Azure portal
- Verify subscription permissions for resource creation
- Use `terraform plan` to preview changes before applying
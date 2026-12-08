# Lab 03 · Modernizing the database tier and securing secrets in Azure

### Watch me build this lab!
🎬 [Watch the video walkthrough on Loom](https://www.loom.com/share/2f0bb075edff4ade8725f223c7d91e56)

**Portfolio write-up by Pablo Molina Chemali** | Based on *Modernizing to PaaS & Securing Secrets*.

In Lab 02, a private Ubuntu VM represented the database tier. In Lab 03, I focused on two questions: Who maintains the database host? How should the web server obtain a credential? The design keeps the web VM, replaces the database VM with Azure SQL Database, and gives the web VM an identity that can read a password from Azure Key Vault.

Azure handles the database engine patching and automated backups. The application owner still chooses who can connect, what each identity can do, and whether the backup and recovery settings meet the workload’s needs.

## Architecture

```mermaid
flowchart TD
    subgraph old["Lab 02 resource group"]
        vm["vm-web-01 · system-assigned identity"]
    end
    subgraph newrg["Lab 03 resource group"]
        kv["Key Vault · SqlAdminPassword"]
        sql["Logical SQL server · sqldb-app"]
    end
    entra["Microsoft Entra ID"]
    monitor["Azure Monitor · database metrics"]
    vm -->|"Request token for Key Vault"| entra
    entra -->|"Issue access token"| vm
    vm -.->|"Read secret over HTTPS using token"| kv
    vm -.->|"Connect using SQL credentials and TLS"| sql
    sql -->|"Publish utilization metrics"| monitor
```

The dotted arrows show the intended application flow. The VM identity authenticates to the vault. SQL authentication is a separate step that uses the database login and password. The lab checks configuration and database metrics. A successful secret read and SQL query require separate runtime tests.

## Reproduce the lab

**Prerequisites.** Use an Azure subscription, the running Lab 02 web VM, permission to create SQL and Key Vault resources, and permission to assign Azure roles at the vault. Keep both resource groups in view. Replace `<suffix>` with your own short, unique lowercase suffix.

| Resource | Name or setting |
|---|---|
| Existing group and web VM | `rg-lab02-<suffix>` / `vm-web-01` |
| New resource group | `rg-lab03-<suffix>` |
| Logical SQL server and database | `sql-server-<suffix>` / `sqldb-app` |
| Vault and secret | `kv-lab03-<suffix>` / `SqlAdminPassword` |
| Preferred region | East US, or a supported region for your subscription |

### 1. Retire the disposable database VM

In the Lab 02 resource group, open `vm-db-01` and identify its attached OS disk and network interface. For this empty lab tier, delete the DB VM and its dedicated disk and interface. Review the deletion summary and refresh the group to check for leftover resources. Keep the VNet and `vm-web-01` for the next steps. For a database with real records, migrate and validate the data and test rollback before retiring the source.

### 2. Create the managed database

In **SQL databases → Create**, select the Lab 03 group, enter `sqldb-app`, and create the logical server. Choose **SQL authentication**, set the login to `sqladmin`, and generate a unique password. Keep it in a password manager for the vault step.

Select **Basic** under the DTU purchasing model, **locally redundant** backup storage, and an empty database. Review the estimated charge before deployment. If you use the serverless free offer, record that tier and use the CPU metric in step 5.

In **Networking**, select the public endpoint, add your current client IP, enable the lab’s **Allow Azure services and resources to access this server** option, and use TLS 1.2 or higher. That exception admits connection attempts from Azure resources across subscriptions. SQL still requires authentication. Create the database and confirm its name and tier on **Overview**.

### 3. Store the SQL credential

Create a **Standard** Key Vault in the Lab 03 group. Choose **Azure role-based access control (RBAC)**. The exercise uses public access from all networks. On the vault’s **Access control (IAM)** page, confirm your setup account has secret-write permission. The handout assigns Key Vault Administrator. **Key Vault Secrets Officer** at this vault is sufficient for the secret-management step.

Open **Objects → Secrets → Generate/Import**. Create an enabled secret named `SqlAdminPassword` containing the password used for `sqladmin`. Confirm that its name and enabled status appear. Keep the value out of source control, screenshots and terminal output.

### 4. Grant the web VM read access

On **vm-web-01 → Identity → System assigned**, turn the identity **On** and save. On the **vault → Access control (IAM) → Add role assignment**, choose **Key Vault Secrets User**. Select **Managed identity → Virtual machine → vm-web-01** and assign the role. Verify the member, role and vault scope. This vault-scoped grant permits reading secret values throughout the vault, so use a dedicated lab vault.

### 5. Check database utilization

Open **sqldb-app → Monitoring → Metrics**. Select **DTU percentage** for Basic or **CPU percentage** for serverless, choose **Max**, and inspect a recent time window. Read a point alongside its timestamp. A low value is consistent with an idle lab. If the chart is empty, confirm the database scope and time range, then allow time for samples to arrive.

## What the evidence shows

| Evidence to capture | What it establishes |
|---|---|
| Lab 02 resource list and SQL database Overview | The old DB host has been retired and the managed database is provisioned. |
| Enabled secret and vault IAM entry for the VM | The credential exists and the intended principal has a role that permits reads. |
| Timestamped utilization chart | Azure Monitor received database telemetry during that interval. |
| Optional runtime check from the web VM | A successful secret read tests vault access. An authenticated query tests the SQL connection. |

For an additional vault check, run the following **on vm-web-01** with Azure CLI installed. Replace the vault name. The final command retrieves the secret and prints only its name. Avoid debug logging.

```bash
az login --identity --allow-no-subscriptions --output none
az keyvault secret show --vault-name 'kv-lab03-REPLACE' \
  --name SqlAdminPassword --query name --output tsv
```

Expected output is `SqlAdminPassword`. For end-to-end validation, a follow-up application test can retrieve the value in memory, open an encrypted connection to `sqldb-app`, and execute `SELECT DB_NAME();`. Expect `sqldb-app`.

## What I would change for production

- **Remove the application’s dependency on the SQL administrator password.** Configure Microsoft Entra authentication for SQL, create a database user for the web VM’s identity, and grant only the operations the application needs. A web-tier compromise would then be limited by those database permissions.
- **Narrow network access.** Configure private endpoints and private DNS for SQL and Key Vault, verify name resolution and connectivity from the VM, then disable public access. This removes the broad Azure-services firewall exception while adding DNS configuration and endpoint costs.
- **Test recovery before cutover.** Restore a backup into a separate database and run a representative query. For a live migration, use that evidence alongside data validation and a rollback plan before retiring the old host.

## Troubleshooting and cleanup

If a vault read returns **403**, check which identity signed in, the role’s scope, the vault’s network configuration, and whether a recent assignment has propagated. If the SQL connection fails, check DNS and firewall reachability before checking the database name and SQL credentials. Changing a secret value alone does not update the SQL login password.

After collecting evidence, review and delete the dedicated Lab 03 resource group to release its resources. A deleted vault remains recoverable during its soft-delete retention period. Keep Lab 02 if the next exercise reuses the web VM.

## References

- [Microsoft Learn · Key Vault data access with Azure RBAC](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
- [Microsoft Learn · Azure SQL firewall rules](https://learn.microsoft.com/en-us/azure/azure-sql/database/firewall-configure?view=azuresql)
- [Microsoft Learn · Monitor Azure SQL Database with metrics](https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-metrics-alerts?view=azuresql)

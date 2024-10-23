
# Debugging SIEM Issues

## 1. When SIEM Goes Down

### Steps to Debug:
1. **Get access to AWS** and go to the compliance instance.
2. **SSH Access**:
   - A. Go to the S3 bucket.
   - B. Search for "root" or "stack".
   - C. Find the compliance key.
   - D. Download the key file.
3. Edit the file permissions to `400`:
   ```bash
   chmod 400 {downloaded_key_file}
   ```
4. Connect to the environment's OpenVPN.
   - Ensure the OpenVPN port is whitelisted in the compliance security group.
5. SSH into the compliance instance:
   ```bash
   ssh -i {downloaded_key_file} username@{private_ip_of_siem_instance}
   ```
6. Once inside the compliance instance, run the following commands:
   - A. Switch to root user:
     ```bash
     sudo su
     ```
   - B. List Docker containers:
     ```bash
     docker ps
     ```
   - C. Access the Wazuh container:
     ```bash
     docker exec -it {wazuh_container_id} bash
     ```
   - D. Start the Docker services:
     ```bash
     docker-compose up -d
     ```
   - Now, the SIEM should be up.

## 2. When Compliance Service Goes Down

1. RDP to the Duplo master.
2. Navigate to:
   ```
   C:\Windows\SysWOW64\config\systemprofile\AppData\Local
   ```
3. Open the `Duplo.ComplianceManager` latest file.
4. Check the recent logs for troubleshooting the compliance service issue.

## 3. Delete SIEM Agent Registered with IP

1. Go to the **Wazuh dashboard**.
2. If you see two agents registered with the same IP (one with IP, one with domain), follow these steps:
   - Go to **Administrator** > **Tenants** > **Compliance Tenant** > **Security Group**.
   - Delete port `1515` from the security group.
   - Go to **Wazuh dashboard** > **Agents** > search for the IP.
   - Open the dev tools in a new tab and run the following command:
     ```bash
     DELETE /agents?agents_list={agent_id}&status-all&older_than=0
     ```
   - Activate the agent registered with the domain name.
   - Go to **Security** > **Agents (Deprecated)** > search for the IP > **Repair Agent**.
   - The agent should now be active.

## 4. If Any Host is Not Connected

1. Copy the IP of the host.
2. Go to **Security** > **Agents (Deprecated)** > **Repair the Agent**.
3. The agent should now be available.

## 5. Register a New Agent Manually

1. Go to the **Wazuh dashboard** > **Agents** tab.
2. Find the host and get the agent ID:
   ```bash
   GET /agents/{AGENT_ID}/key
   ```
3. Copy the key.
4. On the host, run the following command to register the new agent:
   ```bash
   echo "Y" | sudo /var/ossec/bin/manage_agents -i {managerAuthKey}
   sudo service wazuh-agent restart
   ```

## 6. Wazuh is Installed but in an Inactive State

1. SSH into the compliance instance.
2. Navigate to:
   ```
   /var/ossec/etc/ossec.config
   ```
3. Add the SIEM manager IP:
   ```xml
   <ossec_config>
     <client>
       <server>
         <address>{siem_manager_ip}</address>
         <port>1514</port>
         <protocol>tcp</protocol>
       </server>
     </client>
   </ossec_config>
   ```

## 7. If Wazuh Service is Not Supported in OS

1. Go to any **Wazuh dashboard** > **Agents** > **Deploy New Agent**.
2. Choose the OS, architecture, and private IP of the compliance instance, and assign it to the **compliance** group.
3. Copy the provided commands and run them on your SIEM instance.
4. To register the new agent, run:
   ```bash
   echo "Y" | sudo /var/ossec/bin/manage_agents -i {managerAuthKey}
   ```
5. Find `managerAuthKey` using dev tools:
   ```bash
   GET /agent/{agent_id}/key
   ```
6. Restart the Wazuh agent:
   ```bash
   sudo service wazuh-agent restart
   ```
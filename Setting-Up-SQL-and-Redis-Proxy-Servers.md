

# Setting Up SQL and Redis Proxy Servers

## SQL Proxy Server Setup

### Steps:
1. **Create a Virtual Machine (VM):**
   - Launch a new Proxy VM instance within the same VPC where we have SQL instance.


2. **SSH into the VM:**
   - Use SSH to connect to the created VM

3. **Install a SQL Proxy Tool**
   - Update the package list:
     ```bash
     sudo apt-get update
     ```
   - Install the SQL proxy tool (e.g., Cloud SQL Proxy):
     ```bash
     sudo apt-get install google-cloud-sdk-cloud-sql-proxy -y
     ```

8. **Set Up the SQL Proxy as a Service**
   - Create a systemd service file for the SQL proxy:
     ```bash
     sudo nano /etc/systemd/system/cloud-sql-proxy.service
     ```
     Add the following content:
     ```ini
       [Install]
       WantedBy-multi-user.target
       Description Google Cloud Compute Engine SQL Proxy
       Requires-network.target
       After-network.target

       [Service]
       User=root
       Type-simple
       Working Directory=/usr/local/bin
       ExecStart=/usr/local/bin/cloud-sql-proxy {Sql-server endpoint} -p {Give port where u want to run the proxy} --private-ip 
       address {private ip of vm instance}
       Restart always
       StandardOutput-journal
     ```

9. **Start and Enable the SQL Proxy Service**
   - Start the service:
     ```bash
     sudo systemctl start cloud-sql-proxy
     ```
   - Enable the service to start on boot:
     ```bash
     sudo systemctl enable cloud-sql-proxy
     ```

## Redis Proxy Server Setup

**Set Up the SSH Tunnel**
   - Use the `gcloud compute ssh` command to create an SSH tunnel from your local machine through the Compute Engine VM to the Redis instance.

   Run the following command (replace placeholders with your specific details):

   ```bash
   gcloud compute ssh test-instance --zone=us-central1-a --ssh-flag="-N -L 6379:<privateRedisInstanceIp>:6379"
  ```

- test-instance: Replace with the name of your VM.
- us-central1-a: Replace with the zone of your VM.
- privateRedisInstanceIp: Replace with the private IP address of your Redis instance.



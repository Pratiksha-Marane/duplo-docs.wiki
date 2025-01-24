

# Setting Up SQL and Redis Proxy Servers

## SQL Proxy Server Setup

### Steps:
1. **Create a Virtual Machine (VM):**
   - Launch a new VM instance within the Non-Prod VPC Named as Nonprod-Proxy.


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
       ExecStart=/usr/local/bin/cloud-sql-proxy duplo-non-prod-434116:us-west2:verb-cluster-dev01 -p 30001 --private-ip 
       address 10.6.0.8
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

### Steps:
1. **Create a Virtual Machine (VM):**
   - Launch a new VM instance within the desired VPC.

2. **SSH into the VM:**
   - Use SSH to connect to the newly created VM:
     ```bash
     ssh <username>@<vm-ip-address>
     ```

3. **Install Nutcracker for Redis:**
   - First, update the package list:
     ```bash
     sudo apt-get update
     ```
   - Then, install Nutcracker:
     ```bash
     sudo apt-get install nutcracker
     ```

4. **Update the Nutcracker Configuration File:**
   - Navigate to the location where the `nutcracker.yml` file is stored.
   - Update the file with the following configuration:

     ```yaml
     redis-dev:
       listen: {private-ip-of-redis-dev}:40001
       redis: true
       servers:
         - 10.56.173.27:6379:1

     redis-staging:
       listen: {private-ip-of-redis-staging}:40002
       redis: true
       servers:
         - 10.173.94.219:6379:1
     ```

5. **Save the File:**
   - Ensure the `nutcracker.yml` file is saved after editing.

6. **Locate the Nutcracker Installation Directory:**
   - Run the following command to find where Nutcracker is installed:
     ```bash
     whereis nutcracker
     ```

7. **Navigate to the Systemd Directory:**
   - Go to the systemd directory to manage the Nutcracker service:
     ```bash
     cd /etc/systemd/system
     ```

8. **Create the Nutcracker Service File:**
   - Create a file named `nutcracker.service` with the following content:

     ```ini
     [Service]
     User=root
     WorkingDirectory=/usr/sbin
     ExecStart=/usr/sbin/nutcracker -conf-file /opt/nutcracker.yaml
     # Optional items below
     Restart=always
     RestartSec=3

     [Install]
     WantedBy=multi-user.target
     ```

   - Save the file after adding the configuration.

9. **Start the Nutcracker Service:**
   - Use the following commands to start and check the status of the Nutcracker service:
     ```bash
     systemctl start nutcracker.service
     systemctl status nutcracker.service
     ```

---



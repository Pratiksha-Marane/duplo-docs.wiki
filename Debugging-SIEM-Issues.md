
# Debugging SIEM Issues

## 1. When SIEM Gets Down

### Steps to Debug

1. **Get access to AWS**
2. **Go to the Compliance Instance**

   To access the instance, follow these steps:

   - **SSH Access:**
     - A. Navigate to the S3 bucket.
     - B. Search for `root` or `stack`.
     - C. Find the `compliance` key.
     - D. Download the key file.

   - **Edit the permissions of the key file:**
     ```bash
     chmod 400 {downloaded-key-file}
     ```

3. **Connect OpenVPN**  
   Ensure you are connected to the OpenVPN of the respective environment.

   - Make sure the OpenVPN port is whitelisted in the compliance security settings.

4. **SSH into the Compliance Instance**  
   Use the following command to SSH into the instance:
   ```bash
   ssh -i {downloaded-key-file} username@{private-ip-of-siem-instance}
   ```

5. **Commands to Run After Accessing the Instance:**
   - A. Switch to the root user:
     ```bash
     sudo su
     ```
   - B. List running Docker containers:
     ```bash
     docker ps
     ```
   - C. Access the Wazuh container:
     ```bash
     docker exec -it {wazuh-container-id} bash
     ```
   - D. Restart the services:
     ```bash
     docker-compose up -d
     ```

6. **Verification**  
   After executing these commands, the SIEM should now be up and running.



## 2. When Compliance Service Gets Down

1. **RDP to Duplo Master**
2. **Navigate to the Following Path:**
   ```
   C:\Windows\SysWOW64\config\systemprofile\AppData\Local
   ```

3. **Open the `Duplo.ComplianceManager` Latest File**
   - In this file, you can see the recent logs of the compliance service.
   - Analyze the logs to understand the issue and take appropriate steps to resolve it.





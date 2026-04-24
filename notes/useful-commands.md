````md
# Useful Commands

This file contains the CLI commands and shell commands used during the AWS Infrastructure and Services Lab.

---

## 1. SSH into Bastion Host

```bash
ssh -i public-httpd-server.pem ec2-user@<bastion-public-ip>
````

---

## 2. Copy PEM File to Bastion Host

```bash
scp -i public-httpd-server.pem public-httpd-server.pem ec2-user@<bastion-public-ip>:/home/ec2-user/
```

---

## 3. SSH from Bastion to Private EC2

```bash
ssh -i public-httpd-server.pem ec2-user@<private-ec2-private-ip>
```

---

## 4. Fix Key Permissions

```bash
chmod 400 public-httpd-server.pem
```

---

## 5. Install Apache on Amazon Linux

```bash
sudo dnf install -y httpd
sudo systemctl enable httpd
sudo systemctl start httpd
```

---

## 6. Create Sample index.html Page

### Public EC2

```bash
echo "<h1>Hello from Public EC2</h1>" | sudo tee /var/www/html/index.html
```

### Private EC2

```bash
echo "<h1>Hello from Private EC2</h1>" | sudo tee /var/www/html/index.html
```

### Sydney Region

```bash
echo "<h1>Hello from Sydney</h1>" | sudo tee /var/www/html/index.html
```

### Mumbai Region

```bash
echo "<h1>Hello from Mumbai</h1>" | sudo tee /var/www/html/index.html
```

---

## 7. Verify Web Server Locally

```bash
curl localhost
```

---

## 8. Check Hostname

```bash
hostname
```

---

## 9. Install Stress Tool

```bash
sudo dnf install -y stress
```

---

## 10. Generate CPU Load with stress

```bash
stress --cpu 2 --timeout 600
```

---

## 11. Generate CPU Load with yes

```bash
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &
```

---

## 12. Stop CPU Load

### Stop yes processes

```bash
pkill yes
```

### Stop stress

```bash
pkill stress
```

---

## 13. Check Running Processes

```bash
ps -ef | grep yes
```

```bash
ps -ef | grep stress
```

---

## 14. Monitor CPU Utilization

```bash
top
```

---

## 15. Check Package Processes

```bash
ps aux | grep -E 'dnf|yum|rpm'
```

---

## 16. Kill a Stuck Package Process

```bash
sudo kill -9 <pid>
```

---

## 17. Test Connectivity to Peer VPC Instance

```bash
ping <peer-ec2-private-ip>
```

---

## 18. Retrieve SSM Parameter

### Normal parameter

```bash
aws ssm get-parameter --name "/lab/app/environment"
```

### Secure parameter without decryption

```bash
aws ssm get-parameter --name "/lab/db/password"
```

### Secure parameter with decryption

```bash
aws ssm get-parameter --name "/lab/db/password" --with-decryption
```

---

## 19. Retrieve Secret from Secrets Manager

```bash
aws secretsmanager get-secret-value --secret-id "lab/app/secret"
```

---

## 20. Route 53 DNS Testing

### Using default resolver

```bash
nslookup app.bonniewalker.fashion
```

### Using Google DNS

```bash
nslookup app.bonniewalker.fashion 8.8.8.8
```

---

## 21. Lambda Logging Example Code

```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    logger.info("Lambda function started")
    logger.info(f"Received event: {json.dumps(event)}")

    name = event.get("name", "User")
    message = f"Hello, {name}. Logging from Lambda to CloudWatch works."

    logger.info(f"Generated message: {message}")

    return {
        "statusCode": 200,
        "body": json.dumps({
            "message": message
        })
    }
```

---

## 22. Git Commands for Pushing Project to GitHub

```bash
git init
git add .
git commit -m "Initial commit - AWS infrastructure services lab"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

---

## Notes

* Replace placeholder values like `<bastion-public-ip>` and `<private-ec2-private-ip>` with actual values from your AWS environment.
* Some commands were run from the local machine, some from the bastion host, and some from private EC2 instances.
* AWS CLI commands were tested in CloudShell.

```
```

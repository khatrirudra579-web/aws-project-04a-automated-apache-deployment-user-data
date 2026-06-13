# AWS Project 04A - Automated Apache Deployment Using User Data

## Objective

Automate the deployment of an Apache web server on an Amazon EC2 instance using EC2 User Data scripts.

## Services Used

* Amazon EC2
* User Data
* Apache HTTP Server (httpd)

## Project Steps

1. Launched an Amazon Linux EC2 instance.
2. Added a User Data script during instance creation.
3. Automated Apache installation using the script.
4. Started and enabled the Apache service automatically.
5. Created a custom web page during boot.
6. Verified successful deployment using the instance public IP.

## User Data Script

```bash
#!/bin/bash
yum update -y
yum install httpd -y
systemctl start httpd
systemctl enable httpd

cat <<EOF > /var/www/html/index.html
<h1>Project 04A - Automated Apache Deployment</h1>
<h2>Created by Rudra</h2>
EOF
```

## Screenshots

* user-data-script.png
* instance-running.png
* instance-details.png
* website-working.png

## Outcome

Successfully automated web server provisioning and website deployment using EC2 User Data without manual server configuration.

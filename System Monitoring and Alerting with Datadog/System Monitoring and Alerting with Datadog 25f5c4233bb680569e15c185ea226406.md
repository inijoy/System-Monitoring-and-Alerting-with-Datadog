# System Monitoring and Alerting with Datadog

## Project Overview

This project demonstrates how to set up monitoring, logging, and alerting for an Ubuntu server using **Datadog**, integrated with **Slack and Email,** for proactive notifications. It showcases essential DevOps practices for ensuring server reliability, performance visibility, and secure system administration.

---

## Objectives

- Deploy and monitor an Ubuntu server using MobaXterm.
- Implement CPU and memory stress tests to evaluate performance.
- Configure Datadog for system monitoring and logging.
- Set up processor and network monitoring in Datadog.
- Integrate alerting with Slack and Email
- Document personal challenges, lessons learned, and technical troubleshooting.

---

## Architecture & Tools

### Tools Used:

- **Ubuntu Server** – Target system for monitoring.
- **MobaXterm** – SSH client for secure server access.
- **Datadog Agent** – Monitoring and logging tool.
- **Slack, Email**– Notification channels.
- **Stress & Sysstat tools** – For resource load testing.

## Architectural Diagram

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image.png)

## Steps & Implementation

### 1. Launching Ubuntu Instance

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%201.png)

### 2. Accessing the Instance via MobaXterm

- Open MobaXterm
- Configure SSH session with **public IP** and **key pair**
- Login as `ubuntu@<server-ip>`

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%202.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%203.png)

## 3. Updating and Upgrading The Server

- sudo apt update
- sudo apt list — upgradable
- sudo apt upgrade

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%204.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%205.png)

### 4. Setting Up and Monitoring with Datadog

- Sign up at Datadog

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%206.png)

## 5. Installing & Configuring Datadog Agent

- DD_API_KEY=<your_api_key> DD_SITE="[datadoghq.com](http://datadoghq.com/)" bash -c "$(curl -L [https://s3.amazonaws.com/dd-agent/scripts/install_script.sh](https://s3.amazonaws.com/dd-agent/scripts/install_script.sh))"

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%207.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%208.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%209.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2010.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2011.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2012.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2013.png)

### 6. Configuring Network Monitoring

- sudo nano /etc/datadog-agent ===system-prob.yaml.example
- sudo mv system-prob.yaml
- sudo nano system-prob.yaml
- network config== enable true
- ctrl O to save
- stop datadog-agent-sysprob ==sudo systemctl stop datadog-agent
- sudo systemctl start datadog-agent

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2014.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2015.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2016.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2017.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2018.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2019.png)

### 7. Configuring Processor Monitoring

- Edit Datadog agent config file
- cd/etc/datadog-agent/===datadog.yaml
- sudo nano datadog.yaml
- copy and paste  process_config: enable:true==click yes
- stop datadog-agent-sysprob ==sudo systemctl stop
- sudo systemctl start datadog-agent

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2020.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2021.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2022.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2023.png)

### 8. Integrating Alerting on Slack

- On the Datadog dashboard, click Monitor
- Select all priority alerts
- Click on notification icon=⇒ Other channels =⇒ Select Slack
- Click on channel=⇒ select channel of choice
- Hover the mouse over the Test icon and click to test run the notification

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2024.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2025.png)

### 9. Integrating Alerting on Email

- Go to **Datadog → Monitors → Browse template**
- Configure alert condition (CPU > 80% or Memory > 90%)
- In the **Notify** section, add email addresses
- Example notification email setup:
- On configure Notification & Automations ⇒ on recipient Summary Box ⇒ click create rule
- Select integration, fill in the prompt ⇒ create
- Refresh page ⇒ Test for Notification

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2026.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2027.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2028.png)

### Testing Notifications

- Install Stress on the server ⇒ sudo apt install stress

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2029.png)

---

- Trigger CPU/Memory stress ⇒ stress —cpu 4
- Validate alerts on Slack, Email

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2030.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2031.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2032.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2033.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2034.png)

![image.png](System%20Monitoring%20and%20Alerting%20with%20Datadog%2025f5c4233bb680569e15c185ea226406/image%2035.png)

## Security Best Practices

- Always use **SSH keys** instead of passwords.
- Regularly update server packages (sudo apt update & sudo apt upgrade).
- Restrict access using **firewalls (UFW/Security Groups)**.
- Avoid hardcoding secrets in configs—use **environment variables** or a **secrets manager**.
- Limit IAM permissions for cloud instances.

---

## Challenges Encountered

- Datadog agent initially failed due to missing dependencies.
- CPU stress test caused temporary SSH lag.

---

## Lessons Learned

- Importance of gradual stress testing to prevent downtime.
- Properly configuring integrations saves debugging time.
- Monitoring is most effective when coupled with **alert automation**.
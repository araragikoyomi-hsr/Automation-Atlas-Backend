<p align="center">
  <a href="http://nestjs.com/" target="_blank">
    <img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" />
  </a>
</p>

<h3 align="center">Automation Notifier Backend</h3>
<p align="center">
  A <strong>NestJS backend</strong> for managing webhook generation and deployment status notifications for your CI/CD pipelines.
</p>

---

## 🛠️ Features
- Generate <strong>personalized webhooks</strong> for deployment pipelines.  
- Integrate <strong>webhooks into YAML files</strong> for CI/CD pipelines.  
- Real-time deployment status notifications via <strong>Slack</strong> or other channels.  
- Secure authentication using <strong>Auth0</strong>.  
- Scalable architecture built with <strong>NestJS</strong> and <strong>TypeScript</strong>.

---

## 📦 Project Setup
Clone the repository and install dependencies:

```bash
git clone <your-repo-url>
cd automation-notifier-backend
npm install
```
# Start development server
```
npm run start:dev
```

# Start production server
```
npm run start:prod
```
🔑 Authentication

Uses <strong>Auth0</strong> for secure user authentication.

Every webhook is tied to a specific authenticated user.

## ENV
AUTH0_DOMAIN="your-auth0-domain" 
<br>
AUTH0_CLIENT_ID="your-auth0-client-id"
<br>
SLACK_WEBHOOK_URL="your-slack-webhook-url"


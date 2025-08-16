# SaaS-Subscription-Payment-API


# 💳 SaaS Subscription Payment API (Rails + Stripe)

This is an API-only Ruby on Rails application that supports user registration, subscription to pricing plans, and billing history via Stripe.

## 🚀 Features

- User signup/login using JWT
- View and subscribe to Stripe plans
- Webhook listener for billing events
- Billing history per user
- Swagger documentation (`rswag`)
- CI-ready, production deployable

---

## ⚙️ Tech Stack

- Ruby on Rails (API mode)
- PostgreSQL
- Devise + JWT
- Stripe API
- Swagger Docs (`rswag`)
- RSpec
- Deployed on Fly.io

---

## 📦 Setup

```bash
git clone https://github.com/yourusername/saas-subscription-api.git
cd saas-subscription-api
bundle install
cp .env.example .env # Add your Stripe keys
rails db:create db:migrate

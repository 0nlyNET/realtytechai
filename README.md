# RealtyTechAI

**AI-powered automation platform for real estate professionals.** I am the founder and technical lead. RealtyTechAI is a live production system, currently preparing to onboard its first clients.

The production codebase is private (it handles client data and messaging infrastructure), so this page is the public overview. I am happy to walk through the architecture in conversation.

## The problem
Real estate agents lose leads to slow follow-up. Leads come in from forms and ads at all hours, and most are never answered fast enough, or at all.

## What it does
- Lead capture and CRM: every lead lands in one pipeline with status tracking
- AI responses: new leads get an immediate, on-brand reply by SMS and email
- Automated follow-up: sequences keep working leads who do not answer the first time
- Booking: prospects can book appointments directly, synced to the calendar
- Dashboards: agents see their pipeline, conversations, and activity in one place
- Billing: subscription billing with straightforward suspension and restoration tied to payment status

## Architecture and stack
- TypeScript application deployed on Railway
- Stripe for subscription billing and webhooks
- Twilio for SMS, SendGrid for email
- Multi-tenant design with strict tenant isolation, so each client's data and messaging stay separate
- Centralized messaging administration with consent and opt-out controls
- Automated backups and health monitoring

## My role
Founder and technical project lead: product decisions, architecture, deployment, billing operations, and production support. I run this like an operations job, not a demo: production safety first, tenant isolation always, and changes verified end to end before they ship.

## Status
In production. Preparing for Client #1 onboarding. Business site: https://realtytechai.app

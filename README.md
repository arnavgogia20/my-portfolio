# Arnav Gogia — Full-Stack Developer Portfolio

---

## Overview

This repository contains the source code for my production portfolio.

It is designed as a systems artifact rather than a typical developer landing page.

The focus is on:

- Clean full-stack architecture with real-time capabilities
- Component-driven React interfaces with TypeScript
- Cloud-native infrastructure and container orchestration
- Deterministic UI behavior with GSAP-driven motion
- Practical system integration and deployment practices

The goal is to communicate engineering maturity through execution.

---

## Architecture

The project is built as a modern Single Page Application:

- **Vite + React + TypeScript**
- **GSAP** for controlled motion
- **CSS variable-based theme system**
- **Vercel** for deployment
- **Serverless functions** for backend logic

There is no monolithic backend server.

All server-side logic is isolated into Vercel serverless functions.

---

## Email Pipeline (Contact Form)

The contact form is production-wired using a secure serverless flow:

- Frontend validates and submits via `POST /api/send`
- Vercel serverless function processes the request
- Resend API delivers the email to `arnavgogia404@gmail.com`
- Honeypot field prevents automated spam submissions

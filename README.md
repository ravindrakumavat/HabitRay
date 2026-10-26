# HabitForge

A small, invite-only habit tracker built from the existing HabitForge HTML interface. Vite serves the app, Supabase Auth handles sign-in, and Supabase Postgres stores one private JSONB document per user with Row Level Security.

Read [SETUP.md](SETUP.md) before running or deploying. Authentication and cloud sync are **not configured** until you provide Supabase environment variables, run the SQL schema, create invited users, and test the deployment.

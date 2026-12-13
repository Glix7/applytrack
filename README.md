# ApplyTrack

## Problem Statement
Students and job seekers apply to dozens of companies and end up tracking
them across notes, spreadsheets and memory. Applications get forgotten,
follow-ups are missed, and there is no clear picture of which applications
are actually getting responses. ApplyTrack is a backend API that stores every
application, tracks its status from wishlist to offer, and shows statistics
on what is working.

## Features
- User registration and login with JWT authentication
- Add, update, search, filter and delete job applications
- Status pipeline: wishlist, applied, online assessment, interview, offer or rejected
- Status history, so you can see when each application changed stage
- Stats endpoint: applications per status, response rate, average days to first response
- Each user can only see their own data

## Tech Stack
Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, pytest, Docker, GitHub Actions
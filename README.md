# My DevOps Journey

Hi, I'm Uzondu Eche Williams (Zondus Tech). I'm learning DevOps by building.

## Project 1: Server Health Checker
A Bash script that checks disk, memory and uptime, runs hourly
with cron and keeps a log.
Code: https://github.com/uzowilliams/health-checker

## Projects 2 and 3: Portfolio on Nginx and Docker
Served my portfolio with Nginx, packaged it with Docker,
and deployed it on an AWS EC2 Ubuntu server over SSH.
Code: https://github.com/uzowilliams/williams-portfolio

## Problems I solved
- Cron said "bad day-of-week": I fixed the five time fields.
- Site refused to connect: the container had been built
  but never started. I checked with `docker ps -a` and ran it.

## Project 4: Automatic deployment (CI/CD)
Built a GitHub Actions workflow that connects to my AWS server
over SSH, rebuilds the Docker image and restarts the container
on every push to main. SSH key and server IP are stored as
GitHub secrets.

## Next
Terraform.

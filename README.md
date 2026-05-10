# Jenkins EC2 Agent Pipeline Labs

This repository contains 3 Jenkins hands-on pipeline labs:

## Labs

### Lab 1: Build on EC2 Agent
- Jenkins Master connects to EC2 Agent using SSH
- Pipeline runs on remote EC2 agent
- Runs npm install and npm test

### Lab 2: Environment Variables Pipeline
- Uses Jenkins environment variables
- Tracks app version using BUILD_NUMBER

### Lab 3: Parameters and Manual Approval
- Uses parameters
- Supports staging and production
- Adds manual approval before production deployment

## Tools Used

- Jenkins
- AWS EC2 Ubuntu
- Java 21
- Node.js 24
- NVM
- GitHub
- npm

## Agent Label

```text
node-agent
Repository Used in Labs
https://github.com/AbdelrhmanEzzat/digi-jenkins.git

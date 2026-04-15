# Local Tourism Promotion Website

A collaborative static website project showcasing tourist attractions and travel information for a selected region.

## Project Structure

```
tourism-website/
|
|-- .gitignore
|-- .dockerignore
|-- Dockerfile
|-- package.json
|-- README.md
|-- src/
|   |-- index.html
|   |-- destination.html
|   |-- packages.html
|   |-- gallery.html
|   |-- contact.html
|-- styles/
|   -- style.css
|-- dist/     (generated automatically after build)
```

## Team Roles

- **Team Lead**: Creates project structure, manages repository, final Docker image
- **Member 1**: destination.html - Shows university and team introduction
- **Member 2**: packages.html - Lists 3-5 sample events with dates and details
- **Member 3**: gallery.html - Displays images from past events
- **Member 4**: contact.html - Contact form and social media links

## Development Setup

1. Clone the repository
2. Install Parcel globally: `npm install -g parcel`
3. Install dependencies: `npm install`
4. Start development server: `npm run start`
5. Build for production: `npm run build`

## Docker Usage

All team members use the shared Dockerfile:

```bash
# Build image
docker build -t <username>/tourism-website:v1 .

# Run container
docker run -p 8080:80 <username>/tourism-website:v1
```

## Branch Strategy

- `main`: Protected branch for production releases
- `develop`: Integration branch for feature development
- `feature/<page-name>`: Individual feature branches

## Workflow

1. Create feature branch from develop
2. Implement assigned page
3. Build and test locally
4. Create Docker image and test
5. Push to Docker Hub
6. Submit Pull Request to develop
7. After approval and merge, create PR to main

## Requirements

- Static website using HTML/CSS
- Built with Parcel
- Containerized with Docker
- Collaborative Git workflow with PRs and approvals
- Public Docker Hub repositories for each team member

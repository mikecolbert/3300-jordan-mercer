# 3300-jordan-mercer

A simple static personal landing page.

## Project Structure

- `index.html` - The main (and only) HTML page
- `.github/workflows/` - GitHub Actions CI/CD for Azure Static Web Apps (not used in Replit)

## Running the Project

The project is served using Python's built-in HTTP server:

```
python3 -m http.server 5000 --bind 0.0.0.0
```

This serves the static `index.html` on port 5000.

## Deployment

Configured as a static site deployment with `publicDir: "."`.

# Stonehaven Amateur Swimming Club website

The official public website for Stonehaven Amateur Swimming Club, designed in Figma and built in React. It gives swimmers, parents and the committee one place for club news, coaching information, sponsors and how to join.

**Live site:** [stonehavenasc.co.uk](https://www.stonehavenasc.co.uk)

**Tech:** React 18 · React Router · MUI · React Slick · AWS S3 · GitHub Actions · GitHub Pages

<img src="https://sel-dev-bucket.s3.us-east-1.amazonaws.com/SASC/home.png" alt="Stonehaven ASC home page" width="800">

## What I built

- A 7-page React site (Home, About, Events/News, People, Supporters, Links, Contact) with React Router, a sidebar and top navigation built with MUI icons, and a photo carousel
- Data-driven pages, such as supporter cards and grouped links, rendered from arrays, so the committee's updates are quick to make
- Contact cards with a "Copy email address" button, so parents can reach the right person in one click
- Images and sponsor logos served from AWS S3
- A GitHub Actions workflow that installs, builds and deploys the site to GitHub Pages on a custom domain on every push to `main`

## Decisions and trade-offs

**Replacing the contact form.** The site originally had a contact form, which at different points used a small Node/Express backend with the Gmail API and a third-party email service. It depended on accounts linked to one person, needed ongoing maintenance and wasn't reliably delivering messages. I asked what the club actually needed: parents just need to reach the right person. Two clear contact cards do that, with nothing to break and no cost for a volunteer-run club.

## Working with the club

I work with the club committee to gather requirements, design pages in Figma and add features as the club's needs change, most recently a Supporters page thanking local sponsors.

## What's next

- Fix the 404 that appears when refreshing a page such as `/about` on GitHub Pages
- Write tests with React Testing Library and add a test step to the deploy pipeline
- Update the workflow to current Node and action versions

## Run it locally

```bash
npm install
npm start
```

Then open http://localhost:3000.

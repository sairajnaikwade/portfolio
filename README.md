<h1 align="center">Sairaj Naikwade · NightDesk</h1>

<p align="center">
  An interactive 3D portfolio about software engineering, cybersecurity and IoT.
</p>

<p align="center">
  <strong><a href="https://sairajnaikwade.vercel.app/">Explore the desk</a></strong>
  &nbsp; · &nbsp; <a href="https://sairajnaikwade.vercel.app/resume.pdf">View résumé</a>
  &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/sairaj-naikwade-08a223283/">LinkedIn</a>
  &nbsp; · &nbsp; <a href="mailto:naikwadesairaj@gmail.com">Email</a>
</p>

<a href="https://sairajnaikwade.vercel.app/">
  <img src="./nightdesk/og-image.png" width="100%" alt="Sairaj’s portfolio with a warmly lit 3D desk, a monitor showing code, a bookshelf and a hanging light cord">
</a>

## Take a look around

Start with the **bookshelf**. Each of the six books opens a different part of my story, from my first projects to the tools I use today.

- **Pull the light cord** to dim the room and open the navigation menu.
- **Scroll toward the monitor** or select **Résumé** to read and download my CV.
- **Click the screen** to play *Debug Run*. Use the arrow keys to move and Space to jump.
- **Visit the contact desk** to move the objects, copy my email or open my profiles.

On a phone, the résumé opens full screen. If WebGL is unavailable, the site displays a still image of the desk and keeps the books, project details and résumé accessible.

## Selected work

[**Try SOC CoPilot Orbit**](https://sairajnaikwade.vercel.app/#soc) in the Work section. Replay a simulated incident from detection to response. Choose **Explore dashboard** to browse four read-only prototype screenshots.

I’m a final-year Computer Engineering student at Sanjivani College of Engineering, Kopargaon. My work on flood monitoring got me interested in a question I’m now exploring in cybersecurity too. **What does someone need to know before acting on an alert?**

| Project | What it does | Tools |
| --- | --- | --- |
| [SOC CoPilot](https://github.com/sairajnaikwade/adaptive-soc-copilot/tree/dev) | Ranks security alerts and explains the evidence behind each score. | Python, Node.js, PostgreSQL, React, Docker |
| [SafeWaters](https://github.com/sairajnaikwade/Flood-Monitoring-System-IoT) | Combines water-level readings and weather forecasts to show changing flood risk. | IoT sensors, weather APIs |
| [Repair Desk](https://github.com/sairajnaikwade/repair-desk) | Tracks customer requests, repair jobs and parts for a tractor workshop in Rahata. | React, Node.js, MySQL |
| [Zero Hunger](https://github.com/sairajnaikwade/Zero-Hunger) | Connects people donating surplus food with NGOs and recipients. | PHP, JavaScript, CSS |

## How the desk works

React and TypeScript handle the interface. Three.js and React Three Fiber render the desk and its interactive objects. GSAP and Lenis coordinate the camera movement and scrolling. Vite builds the static files that Vercel serves.

### Preview the published version

Run these commands with Git and Python 3 installed.

```sh
git clone https://github.com/sairajnaikwade/portfolio.git
cd portfolio
python -m http.server 8000 --bind 127.0.0.1 --directory nightdesk
```

Open [localhost:8000](http://localhost:8000). On Windows, use `py` if `python` is unavailable.

<details>
<summary><strong>Repository layout and release process</strong></summary>

| Path | Purpose |
| --- | --- |
| [`nightdesk/`](./nightdesk/) | Compiled site, 3D model, project images and résumé |
| [`vercel.json`](./vercel.json) | Configures Vercel to serve `nightdesk/` directly |
| [`src/`](./src/) and [`public/`](./public/) | Earlier portfolio, retained for reference |

To update NightDesk, run `npm ci`, `npm run lint` and `npm run build` in the private project. Replace the contents of `nightdesk/` with the new build from `dist/`. Preview the release locally and check the résumé, books and mobile layout before merging into `main`.

</details>

## Copyright

© 2026 Sairaj Naikwade. All rights reserved.

This notice covers my original writing and contributions to this portfolio.

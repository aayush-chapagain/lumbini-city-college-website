<div align="center">

# Lumbini City College – Official Website (2023–2025)

**The official website of Lumbini City College, Butwal, Nepal, designed, developed and maintained by [Aayush Chapagain](https://www.linkedin.com/in/aayushchapagain/).**

![Status](https://img.shields.io/badge/status-archived-lightgrey)
![Served](https://img.shields.io/badge/in%20production-Aug%202023%20%E2%80%93%20Jul%202025-0F1E35)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-red)

![Lumbini City College homepage](docs/screenshots/homepage.png)

</div>

---

## Overview

This repository is the archived source code of the official **Lumbini City College (LCC)** website. LCC is a Tribhuvan University–affiliated college in Tilottama-4, Butwal, Rupandehi, offering **BSc CSIT, BCA and BIM** programmes.

I built the website and kept it running as a part-time web developer while studying. It served as the college's official website for two years, from **August 2023 to July 2025**. Students and staff gave it positive feedback for its clean interface and ease of use. In 2025 the college moved to a new website built by another company. This repository keeps the original work as part of my professional portfolio.

> **Note:** This is an archived portfolio copy. It is **not** the college's current official website. For the official website, visit [lcc.edu.np](http://lcc.edu.np/).

## My Role

| | |
|---|---|
| **Role** | Web Developer (Part-time) |
| **Organisation** | Lumbini City College, Butwal, Rupandehi, Nepal |
| **Duration** | August 2023 – July 2025 (2 years) |
| **Responsibilities** | UI/UX, front-end development, content updates, hosting, DNS and deployment, ongoing maintenance |

## What I Delivered

- **Complete multi-page website** covering the college profile, programmes, admissions, resources, notices, gallery and contact information
- **Responsive, user-friendly layout** that works on desktop, tablet and mobile
- **Programme pages** for BSc CSIT, BCA and BIM, each with its coordinator's contact details
- **Admissions section** covering eligibility, the admission process, scholarships and how to apply
- **Notices and resources** sections, with downloadable documents for students
- **Photo gallery** of campus life and events, and a video background on the homepage
- **Hosting, domain and DNS configuration**, and management of production deployments
- **Two years of ongoing maintenance**: content updates, page changes and new feature requests from the college

## Pages

| Page | File | Purpose |
|---|---|---|
| Home | `index.html` | Introduction, highlights and quick links |
| About | `about.html` | College history, mission and leadership |
| Programs | `programs.html` | Overview of all bachelor's programmes |
| BSc CSIT | `bsc-csit.html` | BSc Computer Science and Information Technology |
| BCA | `bca.html` | Bachelor of Computer Applications |
| BIM | `bim.html` | Bachelor of Information Management |
| Eligibility | `eligibility.html` | Entry requirements |
| Admission Process | `admission-process.html` | Step-by-step admission guide |
| Scholarships | `scholarships.html` | Scholarship information |
| Apply | `apply.html` | How to apply |
| Resources | `resources.html` | Downloadable student resources |
| Notices | `notice.html` | College notices and announcements |
| Gallery | `gallery.html` | Campus and event photos |
| Contact | `contact.html` | Address, phone, email and map |

## Technology Stack

| Area | Technology |
|---|---|
| Markup and styling | HTML5, CSS3 |
| Scripting | JavaScript, jQuery, jQuery UI |
| Icons and fonts | Font Awesome 4.7, Elegant Icons |
| Media | HTML5 video, image gallery |
| Hosting and deployment | cPanel web hosting, domain and DNS management |
| Version control | Git, GitHub |

The layout is built on a customised version of the **Kingster** education theme by GoodLayers. I converted it into a static website, renamed its style system with an `lcc-` prefix, and adapted it with the college's own pages, content, branding and features.

## Project Structure

```
lumbini-city-college-website/
├── index.html              # Homepage
├── *.html                  # 13 further content pages
├── css/                    # Stylesheets (theme core, page builder, custom LCC styles)
├── js/                     # Site scripts and jQuery UI components
├── fonts/                  # Icon fonts and web fonts
├── images/                 # Banners, gallery, staff and programme images
├── upload/                 # Logos, page titles and section backgrounds
├── video/                  # Homepage background video
├── pdf/                    # Downloadable student resources
└── docs/screenshots/       # Screenshots for this README
```

## View It Locally

No build step is needed, because it's a static website.

```bash
git clone https://github.com/aayush-chapagain/lumbini-city-college-website.git
cd lumbini-city-college-website
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

> Server-side configuration, credentials and database settings from the live hosting environment are not included in this repository.

## Copyright and Licence

**Copyright © 2023–2025 Aayush Chapagain. All rights reserved.**

This repository is published **for viewing only**, as part of my professional portfolio. You may not copy, reuse, modify, redistribute or deploy any part of it, in whole or in part, without my prior written permission. See [LICENSE](LICENSE) for the full terms.

The Lumbini City College name, logo, photographs and written content belong to **Lumbini City College**. Third-party components (the Kingster theme by GoodLayers, jQuery, Font Awesome, Elegant Icons and lightGallery) remain the property of their respective owners and are covered by their own licences.

## Author

**Aayush Chapagain**: Network & System Administrator

- Website: [aayushchapagain.com](https://aayushchapagain.com)
- LinkedIn: [in/aayushchapagain](https://www.linkedin.com/in/aayushchapagain/)
- GitHub: [@aayush-chapagain](https://github.com/aayush-chapagain)
- Email: smtp.aayush@gmail.com

<div align="center">

# Lumbini City College – Official Website (2023–2025)

**The official website of Lumbini City College, Butwal, Nepal, designed, developed and maintained by [Aayush Chapagain](https://www.linkedin.com/in/aayushchapagain/).**

![Status](https://img.shields.io/badge/status-archived-lightgrey)
![Served](https://img.shields.io/badge/in%20production-Aug%202023%20%E2%80%93%20Jul%202025-0F1E35)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-red)

[![Website](https://img.shields.io/badge/Website-aayushchapagain.com-0F1E35)](https://aayushchapagain.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-aayushchapagain-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aayushchapagain/)
[![GitHub](https://img.shields.io/badge/GitHub-aayush--chapagain-181717?logo=github&logoColor=white)](https://github.com/aayush-chapagain)
[![YouTube](https://img.shields.io/badge/YouTube-@yt.aayushchapagain-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@yt.aayushchapagain)

![Lumbini City College homepage](docs/screenshots/homepage.jpg)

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

## Screenshots

Screenshots of the live website, taken while it was in production.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/home-intro.png" alt="Homepage introduction"><br><sub><b>Homepage</b>: college introduction</sub></td>
    <td width="50%"><img src="docs/screenshots/home-programs.jpg" alt="Homepage programme and admission cards"><br><sub><b>Homepage</b>: programmes and admissions</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/about.jpg" alt="About Us page"><br><sub><b>About Us</b>: college history</sub></td>
    <td><img src="docs/screenshots/programs.jpg" alt="Programs page"><br><sub><b>Programs</b>: BSc CSIT, BCA and BIM</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/bsc-csit.png" alt="BSc CSIT programme page"><br><sub><b>BSc CSIT</b>: programme details and coordinator</sub></td>
    <td><img src="docs/screenshots/bsc-csit-cta.png" alt="BSc CSIT apply and brochure section"><br><sub><b>BSc CSIT</b>: apply and brochure download</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/admission-process.jpg" alt="Admission Process page"><br><sub><b>Admission Process</b>: how to apply</sub></td>
    <td><img src="docs/screenshots/application-steps.png" alt="Six-step application process"><br><sub><b>Admission Process</b>: six-step application guide</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/resources.jpg" alt="Resources page"><br><sub><b>Resources</b>: downloadable PDFs</sub></td>
    <td><img src="docs/screenshots/footer.png" alt="Site footer"><br><sub><b>Footer</b>: contact details, links and developer credit</sub></td>
  </tr>
</table>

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

Designed, developed and maintained this website from August 2023 to July 2025. The live site carried the credit *"Developed by Aayush Chapagain"* in its footer throughout that time.

| | |
|---|---|
| **Website** | [aayushchapagain.com](https://aayushchapagain.com) |
| **LinkedIn** | [linkedin.com/in/aayushchapagain](https://www.linkedin.com/in/aayushchapagain/) |
| **GitHub** | [github.com/aayush-chapagain](https://github.com/aayush-chapagain) |
| **YouTube** | [@yt.aayushchapagain](https://www.youtube.com/@yt.aayushchapagain) |
| **Instagram** | [@insta.aayushchapagain](https://www.instagram.com/insta.aayushchapagain/) |
| **Facebook** | [facebook.aayushchapagain](https://www.facebook.com/facebook.aayushchapagain) |
| **Email** | [smtp.aayush@gmail.com](mailto:smtp.aayush@gmail.com) |

For permission to use any part of this repository, or for web development enquiries, please get in touch by email.

---

<div align="center"><sub>© 2023–2025 Aayush Chapagain · All rights reserved · Built for Lumbini City College, Butwal, Nepal</sub></div>

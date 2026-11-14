# Career History

Draft (English) of the 職務経歴書. Snapshot of the Google Doc
"Career History (職務経歴書)" as of 2026-11-11.
The Google Doc is the working copy; this file is a backup.

As of November 11, 2026
Cristian Valdez

## Career Summary

IT support technician turned English teacher, now returning to IT in support and cloud and network infrastructure, with hands-on full stack development experience. At California State University, San Bernardino I spent two years managing macOS lab computers with JAMF, resolving hardware issues, and assisting university staff with various IT tasks and problems. Since 2023 I have worked in Japan on the JET Programme in a Japanese-language workplace. Alongside that job I run the website of National AJET (5,000+ members) as volunteer webmaster, and I built and operate takkotaco.com, an English study website and town guide on Cloudflare that is used by students and teachers across Japan every school day. I hold the AWS Certified Solutions Architect – Associate (SAA-C03), the CCNA and JLPT N2.

## Work History

### JET Programme (Takko, Aomori)

**January 2023 to present**
Assistant Language Teacher (ALT), full-time contract

Duties:

- Team-teach English at 3 public schools
- Plan lessons and make teaching materials together with Japanese teachers
- Help run school events and English activities
- Work, attend meetings and coordinate with staff in Japanese every day

Results:

- Built takkotaco.com, an English guide to Takko plus classroom games and tools (see Personal Projects). It is now used in my classes and by teachers across Japan.

### National AJET (Association for Japan Exchange and Teaching)

**April 2025 to present**
Webmaster (volunteer)

National AJET is the national support organization for JET participants, with 5,000+ members. I am responsible for its WordPress website and backend.

Results:

- Security: locked down server and admin access on ajet.net and connect.ajet.net
- Cleanup and speed: removed over 60% of the plugins and over 10 unused domains and databases, cut the site from 13 GB to 2 GB, and cut page load time from about 4 seconds to about 1
- Reliability: set up backups, stopped intermittent 500 errors, and fixed outgoing email so the newsletter works again
- Design and content: built a shared design system in the block editor, moved all custom CSS into one stylesheet, and rebuilt the homepage and mobile menu
- Migration (in progress): moving a partner organization's website into ajet.net
- Coordinate technical changes with the AJET board

### oRo Miyazaki (JET Programme Internship)

**September 2026 (1 week)**
Intern

- Learned the company's software design process: wrote a requirements spec in Japanese, built a small app from it, and presented it to the team and the branch president

### California State University, San Bernardino, IT Department

**January 2021 to January 2023**
IT Technician (part-time, while a student)

Supported several computer labs and the staff of one of the university's colleges.

Duties:

- Managed and deployed macOS computers with JAMF: imaging, configuration, software distribution and replacing end-of-life machines
- Resolved incidents from walk-ups and tickets: OS problems, account and permission issues, peripheral failures, software installs
- Diagnosed hardware, software and network problems in the labs

## Personal Projects

### takkotaco.com, English town guide and classroom platform for Takko

2024 to present. Built and run alone.

- Over 1,000 visits on a typical school day (October 2026), about 90% from Japan and mostly from school Chromebooks
- Real-time multiplayer classroom games with WebSocket game rooms on Durable Objects. Stack: TypeScript, Astro, Cloudflare Workers, D1, KV, automatic deploys on push to main
- Town guide with 19 restaurants and 4 local shrines, and a 1,810-entry dictionary of the local dialect, transcribed from a local book
- A school web filter blocked the game server's workers.dev address and broke a class mid-lesson. Fixed it by routing the game servers through the site's own domain.
- Open game rooms kept their servers awake all night and used up the free plan's daily limit. Traced it with Cloudflare usage data and moved the rooms to the WebSocket hibernation API.

### bloggydoggy.com, multilingual blog

- Edge-first blog with its own REST API on Cloudflare Workers and D1 for likes and quizzes
- Custom Web Components with no framework, and a translation system for English, Simple English and Japanese
- Pre-publish checker that blocks posts with missing translations, oversized images or GPS location data left in photos

## Technical Skills

| Area | Skills |
| :- | :- |
| Cloud | AWS (SAA certified), Cloudflare Workers, D1, KV, Durable Objects, Pages |
| Networking | TCP/IP, routing, switching, VLANs (CCNA) |
| Systems and support | macOS endpoint management with JAMF, Linux, troubleshooting hardware, OS and accounts |
| Development | TypeScript, JavaScript, Bash, Git, GitHub Actions, REST APIs, WebSockets, Astro, WordPress, AI-assisted development (Claude Code) |
| Languages | English (native), Japanese (business level, JLPT N2), Spanish (conversational) |

## Certifications

- November 2023: Japanese driver's license (ordinary)
- January 2026: JLPT N2
- May 2026: Cisco Certified Network Associate (CCNA)
- November 2026: [AWS Certified Solutions Architect – Associate (SAA-C03)](https://www.credly.com/badges/f98afd0c-5dce-4653-a194-0990de8504fa)

## Self-PR

**I fix the root cause, not just the symptom.** In university IT, in the AJET website and in my own platform, I make quick fixes when needed, but I always find and fix the main cause. On the AJET site, the plugins had stopped being updated because updates sometimes broke the site, which left it hard to maintain and open to security problems. I removed over 60% of the plugins, brought the rest up to date, and set up proper backups, so the site can now be updated safely. On takkotaco.com, when my users complained about inconsistent images and vocabulary, I didn't just fix those games. I unified all my vocabulary and images into an easy-to-update library that affects every game and tool at once.

**I build and run real systems, not filler projects.** takkotaco.com has real users every school day. I handle deployments, outages, costs and user feedback myself, and I enjoy that work because these are projects I care about.

**I can work in Japanese.** I have spent nearly four years in a Japanese-language workplace and can explain technical problems to non-technical staff in Japanese or English.

I want to bring this habit of finding root causes, and running systems end to end, to an infrastructure, support or development team.

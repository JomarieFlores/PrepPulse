PROJECT PrepPulse — Centralized Disaster Preparedness and Awareness Platform for Butuan City



“Feel the Pulse. Beat the Risk. Be Disaster-Ready.”

PrepPulse is a student-built, accessible disaster preparedness website and classroom alert simulation designed for households in Butuan City, Agusan del Norte. Created in partial fulfillment of ITE 10 – Introduction to Computing (BSCS EMGW1, Academic Year 2026–2027, First Semester) at Caraga State University – Main Campus, it consolidates emergency contacts, five hazard guides, evacuation steps, a printable go-bag checklist, and fictional barangay alerts into one fast, zero-JavaScript web application.



Group Members



• Ian Y. Palado — Project Leader and Requirement Analyst

• Jomarie D. Flores — HTML and Content Developer

• Diether C. Pagtalunan — CSS and UI / UX Developer

• Chevy C. Resurrecion — Responsive Design and Accessibility Developer

• Mushi P. Nohara — Testing and Documentation Lead



Website Purpose



Situated along the Agusan River basin, Butuan City regularly experiences heavy rainfall, localized flooding, and tropical cyclones. During emergencies, vital announcements, weather advisories, and contact numbers are often fragmented across multiple social media pages, delaying critical decisions.

PrepPulse solves this problem by bringing essential preparedness resources together across seven interconnected pages:

• Home (index.html): Features a four-photo hero slideshow, scrolling BXU Bulletin ticker, top priority alert previews, and family planning quick links.

• Barangay Alerts (alerts.html): Classroom simulation dashboard displaying six fictional local reports across Butuan City barangays (San Vicente, Doongan, Baan Riverside, Bancasi, Libertad, and Ampayon) classified into Critical (2), Warning (1), Advisory (1), and Unknown (2) with actionable safety steps and Google Maps barangay search links.

• Disaster Guide (disasters.html): Practical preparedness and response steps for five hazards—Flood, Earthquake, Typhoon, House Fire, and Landslide.

• Evacuation (evacuation.html): Step-by-step guidance on planning routes, setting a family meeting point, and evacuating safely.

• Survival Kit (survival.html): Interactive go-bag checklist organized by Food and water, Health and communication, and Documents and personal needs, formatted for clean printing (Ctrl + P).

• Emergency Hotlines (hotlines.html): National emergency line and Butuan CDRRMD (0921 768 7287) contact directory. (Disclaimer: Do not place test calls to emergency numbers.)

• About (about.html): Explains the classroom simulation labels, source citations, and project credits.



Instructions for Opening the Website



1\. Online via GitHub Pages: Open the Live Website URL listed below in any modern desktop or mobile browser.

2\. Locally on Your Computer:

&#x09;• Clone or download this repository (git clone https://github.com/JomarieFlores/PrepPulse.git).

&#x09;• Extract all files and open the folder containing index.html in Visual Studio Code.

&#x09;• Double-click index.html to open it directly in Chrome (or any browser), or right-click index.html and select Open with Live Server. No external libraries, frameworks, or build tools are required.



Technologies Used



• HTML5: Seven semantic webpages (index.html, alerts.html, disasters.html, evacuation.html, survival.html, hotlines.html, about.html) utilizing native <details>/<summary> keyboard-operable disclosures, interactive checkboxes, and skip-to-content navigation.

• CSS3 (style.css): Custom CSS design tokens, high-contrast dark theme palette, responsive Flexbox and CSS Grid layouts tested at 375px, 768px, and 1280px breakpoints, :focus-visible outlines, severity status badges, and @media print rules for printing the survival checklist.

• Pure CSS Motion (motion.css): Zero-JavaScript animations including a 24-second four-slide hero cross-dissolve (flood.jpeg, earthquake.jpeg, fire.jpeg, landslide.jpeg), staggered heading reveals, an infinite BXU Bulletin ticker, pulsing Critical status dots, scroll-driven animation-timeline: view() card entrances, cross-document @view-transition page transitions, prefers-reduced-motion support, and a CSS-only #pause checkbox toggle in the top utility bar.

• Git \& GitHub Pages: Version control, collaborative workflow, and static web hosting.



Live Website URL



• Live Website: https://jomarieflores.github.io/PrepPulse/

• GitHub Repository: https://github.com/JomarieFlores/PrepPulse



Acknowledgments and References



• Academic \& Course Credit: Submitted to Mr. John Binze Escol for ITE 10 – Introduction to Computing (BSCS EMGW1), Caraga State University – Main Campus (December 2026). This independent student project is unaffiliated with the Butuan City Government.

• Official \& Educational Sources:

&#x09;• Butuan City Government — CDRRMD Hotline Notice (August 2024) \& City Announcements

&#x09;• PAGASA — Flood Preparedness \& Weather Advisories

&#x09;• National Telecommunications Commission (NTC) — Emergency Services Guidelines

&#x09;• American Red Cross — Earthquake Safety, Fire Guidance, Family Emergency Plans \& Emergency Supplies

&#x09;• U.S. Geological Survey (USGS) — Landslide Guidance

• AI \& Media Credits: AI tools (Claude and Gemini) assisted in structuring HTML/CSS, refining pure CSS motion transitions, and drafting content. Visual assets stored in images/ (flood.jpeg, earthquake.jpeg, fire.jpeg, landslide.jpeg, family.jpeg) illustrate local scenery and preparedness concepts only and do not depict live incidents or designated evacuation centers.


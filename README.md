# Mazhar Guftar

I study artificial intelligence at the Ghulam Ishaq Khan Institute of Engineering Sciences and Technology (GIKI) in Pakistan. I built FindKin for cross-age face matching, Schedulr for GPU scheduling experiments, and UniPath for university admissions. For AADA Discovery, I helped bring a Finnish archaeology catalogue online.

Open to AI and machine learning internships.

[LinkedIn](https://www.linkedin.com/in/mazhar-ghuftar-7229a2298)

## Projects I built independently, end to end

### [FindKin](https://github.com/findkin-ai/FindKin) · Cross-age face verification

How well can a model match a childhood photo to one taken years later? I built the matching app, deployed it on AWS and evaluated it on **53,440 held-out image pairs**. Overall accuracy reached **95.81%**. The hardest age group exposed a gap: the model recognized only **53.13% of genuine matches** between early childhood (ages 0–5) and adulthood. [Open FindKin](https://findkin.dev/) · [Model card](https://github.com/findkin-ai/FindKin/blob/main/docs/MODEL_CARD.md) · [Baseline choice](https://github.com/findkin-ai/FindKin/pull/13) · [Recall correction](https://github.com/findkin-ai/FindKin/pull/12)

### Schedulr · GPU scheduling · [View source on GitHub](https://github.com/mazharguftar/Schedulr)

I implemented scheduling policies in a Python simulator and built a React dashboard to replay their decisions. On one simulated trace of **1,000 devices**, adding DQN scoring and load-aware placement to the deadline policy reduced mean GPU fragmentation from **11.29% to 6.07%**. The trace overlaps the training interval, so performance on new workloads remains an open question. [Experiment and results](https://github.com/mazharguftar/Schedulr#final-experiment-deadline--dqn--ma-lhto) · [Dashboard CI](https://github.com/mazharguftar/Schedulr/commit/0a6ed4dcd33a26d9dd6b656e506c30f9de4c961d)

### [UniPath](https://github.com/mazharguftar/UniPath) · University admissions

I designed the PostgreSQL database, implemented merit calculations in Flask and built the Next.js student dashboard. Students can compare their weighted aggregate with historical admission cutoffs and filter scholarships. [Try the live app](https://v0-unipath-dun.vercel.app/) · [Scholarship filter code](https://github.com/mazharguftar/UniPath/commit/5fada312601b194cfa3df16d7814178dbbbfe031)

## My contributions to team projects

### [AADA Discovery](https://github.com/UrooshMaryam06/aada-kg-finnish-artefacts) · Knowledge graphs

I connected a public catalogue of **33,660 Finnish archaeological records** to its API and deployed it on Cloudflare. I also worked on the offline interface, checked what the ontology could infer using Protégé and HermiT, and documented the modeling decisions in our report. [Explore the live catalogue](https://aada-discovery.pages.dev/) · [My merged contribution](https://github.com/UrooshMaryam06/aada-kg-finnish-artefacts/pull/1)

- **[Hostel Management System](https://github.com/Atta-Ur-Rahman-Sheikh/First-Sem-CS-Project#readme)** · I researched student notification workflows and handled C++ file storage for announcements, parcel alerts and complaints.
- **[Smart Eco City](https://github.com/Atta-Ur-Rahman-Sheikh/SmartEcoCity-OOP-CS112#readme)** · I contributed to a team-built C++17 city simulation for our object-oriented programming course.
- **Data Structures and Algorithms** · Talal Iqbal and I worked on the ARP table that maps IP addresses to MAC addresses.

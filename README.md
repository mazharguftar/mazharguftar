# Mazhar Guftar

**Artificial intelligence student at GIKI, Pakistan · Open to AI and machine learning internships**

I like finding out where a model falls short. I independently built three projects end to end: FindKin for cross-age face matching, Schedulr for GPU scheduling experiments, and UniPath for students comparing university admissions options.

[Email me](mailto:mazharguftar0@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mazhar-ghuftar-7229a2298)

## Selected projects

### [FindKin](https://github.com/findkin-ai/FindKin) · Computer vision

I built FindKin and tested its cross-age face verification on **53,440 held-out pairs**. The model reached **95.81% overall accuracy**, but recall for matches between ages 0–5 and adulthood was **53.13%**. I documented the baseline choice and corrected how I reported recall for the youngest group. [Model card](https://github.com/findkin-ai/FindKin/blob/main/docs/MODEL_CARD.md) · [My baseline analysis](https://github.com/findkin-ai/FindKin/pull/13) · [Reporting correction](https://github.com/findkin-ai/FindKin/pull/12)

### [Schedulr](https://github.com/mazharguftar/Schedulr) · ML systems

I built the Python simulator and React dashboard to replay CPU and GPU scheduling decisions. On one simulated trace of **1,000 devices**, adding DQN scoring and load-aware placement to the deadline policy reduced mean GPU fragmentation from **11.29% to 6.07%**. The trace overlaps the training interval, so performance on new workloads is still an open question. [Experiment and results](https://github.com/mazharguftar/Schedulr#final-experiment-deadline--dqn--ma-lhto)

### [AADA Discovery](https://github.com/UrooshMaryam06/aada-kg-finnish-artefacts) · Knowledge graphs

Explore **33,660 Finnish archaeological records** by object, period or find site. The public catalogue connects artefact photographs, find sites and RDF records. [Explore a stone adze and its find site](https://aada-discovery.pages.dev/artefacts/KM_347) · [My merged contribution](https://github.com/UrooshMaryam06/aada-kg-finnish-artefacts/pull/1)

### [UniPath](https://github.com/mazharguftar/UniPath) · Full-stack development

A student comparing admissions options can calculate a weighted aggregate, compare it with historical closing merit and browse scholarships. I built the Next.js interface, Flask API and PostgreSQL database behind this workflow. [Try the live admissions app](https://v0-unipath-dun.vercel.app/) · [Scholarship filtering implementation](https://github.com/mazharguftar/UniPath/commit/5fada312601b194cfa3df16d7814178dbbbfe031)

## Other work

- [Hostel Management System](https://github.com/Atta-Ur-Rahman-Sheikh/First-Sem-CS-Project#readme) · I handled C++ file storage for notifications, parcel alerts and complaints.
- [Smart Eco City](https://github.com/Atta-Ur-Rahman-Sheikh/SmartEcoCity-OOP-CS112#readme) · A team-built C++17 city simulation for our object-oriented programming course.

## My contributions

| Project | What I worked on |
| --- | --- |
| FindKin | I built the face-matching application, evaluated its model across age groups and deployed it on AWS. I documented the [baseline choice](https://github.com/findkin-ai/FindKin/pull/13) and [corrected the recall figures](https://github.com/findkin-ai/FindKin/pull/12) for the youngest age group. |
| Schedulr | I implemented the scheduling policies, built the simulator and dashboard, and ran the comparison experiments. I added a [CI build for the dashboard](https://github.com/mazharguftar/Schedulr/commit/0a6ed4dcd33a26d9dd6b656e506c30f9de4c961d) and [documented the scheduling experiment](https://github.com/mazharguftar/Schedulr/commit/aaed078a64e4a134586354cd80a9f18cdb34f912), including GPU allocation and fragmentation. |
| AADA Discovery | I worked on the offline interface and public catalogue, integrated the API and hosted the site on Cloudflare. I also checked the ontology in Protégé with HermiT and wrote sections of the report. [Team credits](https://github.com/UrooshMaryam06/aada-kg-finnish-artefacts#readme) |
| UniPath | I designed and built the admissions app, from the database and merit calculations to the student dashboard and [scholarship browsing page](https://github.com/mazharguftar/UniPath/commit/5fada312601b194cfa3df16d7814178dbbbfe031), including filtering and displaying matching scholarships. |
| Hostel Management System | I researched student notification workflows and worked on C++ file handling for announcements, parcel alerts and complaints. [Team roles](https://github.com/Atta-Ur-Rahman-Sheikh/First-Sem-CS-Project#readme) |
| Smart Eco City | I contributed as a member of the C++17 city simulation team for our object-oriented programming course. [Team credits](https://github.com/Atta-Ur-Rahman-Sheikh/SmartEcoCity-OOP-CS112#readme) |
| Data Structures and Algorithms | I worked with Talal Iqbal on the ARP table, updating the list that maps IP addresses to MAC addresses. |

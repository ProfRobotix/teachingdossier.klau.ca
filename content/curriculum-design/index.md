---
title: "Curriculum Design: Active Learning & Authentic Assessment"
menu:
  main:
    weight: 2
---

In alignment with my core teaching philosophy of preparing engineering students to supervise AI as they would a junior engineer, I structured courses across four years of undergraduate teaching to build technical maturity in stages:

- **Year 1 (Foundations & Study Discipline):** Instilled core study discipline, independent problem-solving habits, and foundational physical intuition.
- **Year 2 (Visual & Experimental Reasoning):** Strengthened graphical intuition and accessible, hands-on experimental reasoning.
- **Year 3 (Physical AI & Engineering Accountability):** Introduced hardware–software integration, Physical AI, and rigorous verification accountability.
- **Year 4 (Autonomous Robotics & Industry Execution):** Culminated in autonomous robotics and industry-grade project governance, preparing graduating students to supervise and validate AI-assisted workflows.

## Progressive Active Learning Across the Undergraduate Arc

- **First-Year Foundations & Cohort Adaptation (MEC110 Mechanics):** I initially modelled MEC110 on the University of Toronto's CIV100 (Statics) and MIE100 (Dynamics) courses. After reviewing student performance and feedback, I adapted the course to better serve Seneca's applied cohort by reducing the emphasis on abstract proofs and prioritizing worked real-world problems, laboratory exercises, and live tutorials. During tutorials, I use an interactive digital whiteboard to solve problems collaboratively with students. Publishing these whiteboard notes online led to no decline in attendance, confirming that students stay invested when class time is driven by active participation and delivers value.
  - Syllabus: [MEC110 Winter 2025 (PDF)](syllabus-mec110.pdf)

- **Hands-On Hardware Literacy (SES250 Electromagnetics):** Building on these foundations, I developed weekly laboratories for SES250 that align directly with lecture topics, progressing from lab safety (see Figure 1) and instrumentation to building and analysing RLC resonance circuits. I implemented mandatory pre-lab circuit calculations to ensure students arrive prepared, freeing lab time for circuit construction, testing, and real-time troubleshooting. To verify technical readiness before students advance in the curriculum, I also introduced hands-on practical assessments at both the midterm and final stages.
  - Syllabus: [SES250 Winter 2025 (PDF)](syllabus-ses250.pdf) | Open-Access Lab Manual: [seneca-bsa.github.io/bsa/ses250/](https://seneca-bsa.github.io/bsa/ses250/)

<figure class="dossier-figure dossier-figure-single">
  <img src="ses250-lab-safety.png" alt="Screenshot of the SES250 lab manual showing the first part of Lab 1 focusing on laboratory safety">
  <figcaption><strong>Figure 1:</strong> Screenshot of the SES250 lab manual showing the first part of Lab 1, which focuses on laboratory safety.</figcaption>
</figure>

- **Accessible Experimental Inquiry (SES300 Optics):** With core study habits established by second year, I designed SES300 to shift toward visual, diagram-rich lectures that unpack optical theory graphically. When COVID-19 forced remote delivery, I preserved hands-on inquiry through low-cost, at-home experiments: students paired narrow-beam paper slits with inexpensive prisms to test reflection, transmission, and refraction, and built pinhole cameras along with magnifying glasses to explore projection and lens behaviour from first principles. Instead of traditional lab reports, deliverables use a "photo-story" format—requiring annotated photographs of setups, experiments, and observation tables to document findings.

- **Physical AI, Industry 4.0 & "Demo or Die" (SEH500 Microprocessors & SEP600 Embedded Systems):** For third-year students, I designed SEH500 and SEP600 as two sequential courses so they can integrate hardware and software for the first time. Drawing on my industry and doctoral work, I require students to implement at least one AI component (via cloud model APIs or local edge inference) in their projects. Integrating embedded and Physical AI produced an immediate increase in student engagement, making a traditional embedded systems course feel directly relevant and valuable to software-oriented cohorts. It also gives students firsthand experience with AI deployment and training—requiring them to define clearly what they want the AI to accomplish, curate appropriate training datasets, and iteratively refine their models to achieve the end goal. Alongside this, I introduce Industry 4.0 concepts such as IoT and digital twins and require students to address human-centred challenges, ranging from assistive devices for people with disabilities to the United Nations Sustainable Development Goals. Teams must also defend a viable business case under a "demo or die" standard that rewards working physical prototypes over polished slide decks.
  - Syllabi: [SEH500 Fall 2026 (PDF)](syllabus-seh500.pdf) | [SEP600 Winter 2026 (PDF)](syllabus-sep600.pdf)
  - Open-Access Lab Manuals: [SEH500](https://seneca-bsa.github.io/bsa/seh500/) | [SEP600](https://seneca-bsa.github.io/bsa/sep600/)

- **Applied Robotics & Reinforcement Learning (SEA700 Robotics):** I designed this course for fourth-year software engineering students with no prior dynamics background. SEA700 first establishes essential dynamics, sensor, electronics, and kinematics fundamentals using a pre-built mobile robot platform. From there, the course progresses into core autonomy: local navigation, obstacle avoidance, pathfinding, localization, computer vision, and reinforcement learning. Every topic connects conceptual theory directly to worked mathematical derivations and live code implementation. For instance, when teaching Q-learning (demonstrated in Figure 2), I pair the formal mathematical model with a step-by-step walkthrough of the algorithm in action to solidify understanding. I also align the software stack—ROS and Gazebo—with industry tools for mobile robotics development so students recognize the relevance of the coursework and build career-ready skills after course completion.
  - Syllabus: [SEA700 Fall 2025 (PDF)](syllabus-sea700.pdf) | Open-Access Lab Manual: [seneca-bsa.github.io/bsa/sea700/](https://seneca-bsa.github.io/bsa/sea700/) | Student Project Video (Fall 2024): [youtu.be/CDnHluBXz-c](https://youtu.be/CDnHluBXz-c)

<figure class="dossier-figure">
  <div class="dossier-figure-pair">
    <img src="sea700-q-learning-math.png" alt="SEA700 Q-learning mathematical formulation slide">
    <img src="sea700-q-learning-walkthrough.png" alt="SEA700 Q-learning step-by-step grid walkthrough slide">
  </div>
  <figcaption><strong>Figure 2:</strong> An example from SEA700 on Q-learning: pairing the formal mathematical model with a step-by-step walkthrough of the algorithm in action to solidify understanding.</figcaption>
</figure>

## Authentic Assessment: Training Students to Supervise AI

Training engineers to supervise AI as they would a junior engineer means scaling both AI access and verification expectations as students mature:

- **Early Feedback & Study Discipline (Year 1):** In MEC110 and SES250, I discourage the use of AI tools so students build solid physics fundamentals and independent study habits. To reinforce independent problem-solving over AI reliance in MEC110, I replaced weekly take-home problem sets with weekly quizzes (paired with optional problem sets to top up marks) and two term tests. Though heavier to administer, this cadence gives first-year students early, frequent feedback when academic habits matter most.

- **Individual Hardware Verification (Year 1):** In SES250, two individual practical lab exams require every student to wire, measure, and troubleshoot breadboard circuits solo. This ensures lab partnerships never mask gaps in individual competence and further discourages students from relying on AI to complete coursework.

- **AI Citation, Oral Audits & Verification (Year 3):** By their third year in SEH500 and SEP600, students are permitted to use AI freely provided they cite it transparently. Credit is granted only for original work, verified through targeted oral code defences on specific design choices (such as why a variable was initialized to `100`). Directly applying my SoTL study (*Cultural Shift – AI as a Junior Engineer*), I also present AI-generated solutions in class examples, tests, and exams, requiring students to critique and verify them from first principles before submitting their own solutions for credit. Figure 3 shows an example exam question from SEP600 (Winter 2026) where I provided an AI-generated solution for students to evaluate before drafting their own—mirroring the exact workflow they will encounter in industry after graduation.

<figure class="dossier-figure dossier-figure-single">
  <img src="seh600-ai-verification.png" alt="Example exam question from SEP600 Winter 2026 featuring an AI-generated solution for student verification">
  <figcaption><strong>Figure 3:</strong> Example exam question from SEP600 (Winter 2026) where students can either verify and trust an AI-generated solution or disregard it and write their own.</figcaption>
</figure>

- **Industry-Ready AI Workflows (Year 4):** In SEA700, unrestricted practical AI use prepares graduating students to supervise, debug, and validate AI-assisted robotics code under conditions mirroring industry. I permit students full use of AI on their projects, shifting the focus from raw coding mechanics to integrating hardware and software into a cohesive Physical AI system.

- **Competency-Based Assessment and Gamification:** Informed by a pedagogical workshop from a recent conference, I redesigned MEC115 (formerly MEC110) around a competency-based evaluation framework launching in January 2027 to assess mastery against clear, industry-aligned skill benchmarks. This ongoing initiative aims to boost student engagement and pass rates without compromising academic rigour. Looking ahead to September 2027 and beyond, I am also designing a new course to potentially replace MEC115 that gamifies first-year engineering physics: students take on the role of a survivor who must master foundational physics principles to rebuild civilization in a post-apocalyptic world. Figure 4 shows two slides from a potential implementation of this concept.

<figure class="dossier-figure">
  <div class="dossier-figure-pair">
    <img src="atm105-after-the-fall-1.png" alt="After the Fall gamified physics title slide">
    <img src="atm105-after-the-fall-2.png" alt="After the Fall gamified physics Week 1 orientation narrative slide">
  </div>
  <figcaption><strong>Figure 4:</strong> Example of potential gamification of a first-year physics course to increase student engagement with engineering concepts.</figcaption>
</figure>

- **Scaling Active Verification to Large Cohorts:** While I currently deliver these assessments independently across cohorts of 10–40 students, I intentionally design every verification tool to be modular and scalable for large university classes supported by Teaching Assistant teams. By pairing automated or pre-lab theoretical checks with standardized practical lab rubrics and structured 3-to-5-minute oral audit checklists, TAs can reliably verify student understanding and code provenance across multi-section laboratories without sacrificing consistency or rigour.

## Industry-Aligned Rigour and Capstone Supervision

I structure upper-year courses and project supervision to mirror the accountability of professional engineering teams:

- **Client-Style Project Governance:** In SEA700, I manage term projects as both an industry client and supervisor. Teams track their own schedules, submit biweekly progress reports detailing achievements, obstacles, and action plans, and propose recovery strategies whenever milestones slip. Across upper-year labs, structured design reviews enforce traceability, documented trade-offs, and thorough testing logs.
- **Pragmatic Capstone Supervision:** When guiding capstone teams, I consistently urge students to keep their scopes realistic and feasible, requiring them to research existing market solutions and prior art before committing to a build. Rather than reinventing solved problems or creating prototypes that might gather dust after graduation, I push them to focus on practical, targeted novelty they can leverage as a career launchpad into industry or entrepreneurship.

## Online Lectures & Open-Access Digital Courseware

To support flexible, hybrid learning and ensure students arrive at physical laboratories prepared to build and troubleshoot, I deliver online lectures alongside modular, open-access digital courseware:

- **Online Lecture Delivery (SEA700 & SEP600):** Beginning in **Fall 2025** and **Winter 2026**, respectively, I transitioned the lecture portions of two upper-year courses—**SEA700 (Robotics)** and **SEP600 (Embedded Systems)**—to online delivery. Targeting upper-year cohorts who have already built strong independent study habits allowed me to preserve in-person contact hours for hands-on hardware integration, prototyping, and live troubleshooting.
- **Open-Access Lab Manuals (SES250, SEH500, SEP600, SEA700):** I authored and maintain version-controlled, open-access laboratory manuals hosted on GitHub across four hardware and robotics courses, eliminating textbook paywalls while providing structured pre-lab theory, circuit schematics, and reference architectures. Hosting the manuals on GitHub Pages also demonstrates how easily students can publish their own free technical websites, encouraging personal projects and portfolio building outside the classroom:
  - SES250: [seneca-bsa.github.io/bsa/ses250/](https://seneca-bsa.github.io/bsa/ses250/)
  - SEH500: [seneca-bsa.github.io/bsa/seh500/](https://seneca-bsa.github.io/bsa/seh500/)
  - SEP600: [seneca-bsa.github.io/bsa/sep600/](https://seneca-bsa.github.io/bsa/sep600/)
  - SEA700: [seneca-bsa.github.io/bsa/sea700/](https://seneca-bsa.github.io/bsa/sea700/)
- **Instructional Lab Walkthrough Videos:** I produce targeted [YouTube video tutorials](https://www.youtube.com/@profrobotix) demonstrating bench instrumentation, circuit debugging, and embedded workflows so students can preview physical setups before lab sessions and troubleshoot independently.
- **Published Digital Whiteboard Notes & Captioned Recordings:** In MEC110 and SES250, I publish annotated digital whiteboard notes alongside selected captioned lecture recordings so students can review step-by-step derivations and problem-solving workflows asynchronously with full accessibility support.
- **Remote-Delivery Optics Laboratories (SES300):** I designed and delivered remote-ready, at-home optics laboratory modules that preserved experimental rigour, data analysis, and physical intuition outside a traditional bench environment.

## Graduate-Level Teaching & Curriculum Readiness

Beyond undergraduate engineering foundations, I bring direct graduate-level teaching experience and graduate curriculum development readiness across **Applied Robotics, Embedded Physical AI, Mechatronics, and Smart Manufacturing & Automation**:

- **Artificial Intelligence Graduate Certificate Instruction (AIG240 Robotics):** I developed and taught **AIG240** at the post-graduate certificate level, introducing core robotics, sensing, and Physical AI principles to non-engineering graduate learners from diverse academic backgrounds. Rather than simply repurposing undergraduate material from SEA700, I designed the course around what graduate-level learners value most and the prior preparation they bring—distilling complex engineering concepts into clear, accessible explanations without sacrificing the technical relevance and practical insight needed by students pursuing AI-related career paths.
- **Graduate Engineering Curriculum Collaboration (ECE516):** As a Teaching Assistant for **ECE516 (Intelligent Image Processing)** at the University of Toronto, I worked closely with the course professor to develop new, relevant course content bridging foundational computer vision with modern applied workflows.
- **MEng Supervision & Industry Alignment:** Combining my UofT doctoral research with seven years of engineering management at Bombardier Aerospace and Canada Robotix, I am well positioned to teach advanced technical electives, supervise applied Master of Engineering (MEng) capstone projects, and guide graduate students in connecting algorithmic theory with industrial deployment, quality control, and regulatory governance.

## Supporting Artifacts & Course Syllabi

- **Syllabi:** [MEC110](syllabus-mec110.pdf) | [SES250](syllabus-ses250.pdf) | [SEH500](syllabus-seh500.pdf) | [SEP600](syllabus-sep600.pdf) | [SEA700](syllabus-sea700.pdf)
- **Sample Materials:** [SEP600 Term Project Handout (PDF)](sep600-project.pdf) | [Transparent AI Policy Slide (PNG)](sep600-ai-policy-slide.png) | [SEP600 AI-Verification Exam Questions (PDF)](sep600-exam-ai-questions.pdf) | [SEA700 Q-Learning Slides (PDF)](sea700-q-learning-slides.pdf)
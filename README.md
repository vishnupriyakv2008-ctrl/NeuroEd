# NeuroEd — Neuroscience Learning Studio

> Learn the brain by exploring it. NeuroEd is an interactive, self-paced neuroscience learning website that brings structured lessons, visual explanations, simulations, practice activities, and progress tracking into one study space.

**Live website:** https://neuroed-vishnupriyakv2008-ctrl.vercel.app  
**Repository:** https://github.com/vishnupriyakv2008-ctrl/NeuroEd

---

## Overview

NeuroEd helps students study neuroscience as a connected subject rather than as a collection of disconnected facts. Its curriculum is organised into five learning pillars, progressing from foundational concepts to cognition, disorders, behaviour, and computational models.

The learning experience combines topic-based lessons with interactive checkpoints, virtual labs, short drills, visual mind maps, animated flowcharts, and a student dashboard. The interface adapts to desktop, tablet, and mobile screens and includes adjustable accessibility preferences.

## Curriculum

### 1. Neurobiology
Explore the cellular and molecular foundations of the nervous system.

- Neurons and glial cells
- Dendritic reception and axon hillock integration
- Resting membrane potential and action potentials
- Depolarisation, repolarisation, and saltatory conduction
- Synaptic transmission and neurotransmitter release
- Neurotransmitters, receptors, ionotropic channels, and GPCR signalling
- Neural circuits and synaptic plasticity
- NMDA/AMPA mechanisms and plasticity

### 2. Cognitive Neuroscience
Understand the neural systems behind mental processes.

- Sensory processing and perception
- Visual processing and cortical streams
- Attention and executive control
- Top-down attention and conflict monitoring
- Memory systems, hippocampal function, and consolidation
- Learning and neuroplasticity
- Prediction errors and retrieval practice
- Decision-making, reward, and evidence accumulation

### 3. Neurological Disorders
Study neurological conditions, their underlying mechanisms, and emerging approaches to intervention.

- Neurodegenerative diseases and proteinopathies
- Epilepsy and seizure networks
- Excitation/inhibition imbalance and closed-loop responsive neurostimulation
- Stroke and neurovascular injury
- Core/penumbra concepts and recovery-related plasticity
- Mood, anxiety, and neurodevelopmental conditions
- Fronto-limbic circuits and synaptic resilience
- Therapeutics, deep brain stimulation (DBS), and brain-computer interfaces (BCIs)

### 4. Behavioral Neuroscience
Connect brain function with behaviour and everyday experience.

- Brain–behaviour relationships and functional localisation
- Language networks
- Limbic system and integration
- Sleep, circadian rhythms, and arousal
- Suprachiasmatic nucleus and sleep architecture
- Stress, the HPA axis, and homeostasis
- Motivation, emotion, and social behaviour
- Neuroethology and behavioural genetics
- Epigenetic influences on behaviour

### 5. Computational Neuroscience
Use mathematical and computational ideas to understand neural systems.

- Leaky integrate-and-fire (LIF) and Hodgkin–Huxley models
- RC membrane models and integrate-and-fire neurons
- Rate coding and temporal coding
- Sensory tuning and millisecond precision
- Hebbian plasticity and spike-timing-dependent plasticity (STDP)
- Homeostatic plasticity
- Recurrent and attractor networks
- Pattern completion
- Brain-inspired AI and neural decoding
- Neuromorphic computing concepts

Each pillar contains focused subtopics with summaries, key concepts, learning steps, and knowledge checks.

## Learning features

### Structured curriculum
- Browse lessons by pillar and subtopic.
- Follow a guided learning sequence.
- Review key points and lesson summaries.
- Track completed topics and bookmark useful material.
- Add personal notes to lessons.

### Interactive media and checkpoints
- Step through visual learning sequences.
- Answer embedded knowledge checks as you progress.
- Receive immediate feedback and explanations.
- Use interactive learning activities to reinforce concepts.

### Virtual neuroscience labs
- **Neuron simulator:** explore neuronal activity and membrane models, including LIF and Hodgkin–Huxley modes.
- **Synapse lab:** practise matching neurotransmitter/receptor interactions with an interactive drag-and-drop or selection activity.
- **Stroop lab:** experience a classic cognitive-interference task and examine response performance.

### Bite-sized drills
Practise with varied activities designed for retrieval and reinforcement:

- Flip-style flashcards
- Term-matching exercises
- Speaking and listening prompts, with typed alternatives
- Scenario-based questions
- Optional timing controls
- Difficulty that builds through repeated practice

### Brain atlas, mind maps, and flowcharts
- Explore selected brain regions and their functional roles through an interactive brain atlas.
- Navigate topic mind maps to see how concepts connect.
- Search and select map nodes to focus on specific ideas.
- Follow step-by-step process flowcharts, with controls to move through or animate the sequence.
- Zoom in and out of maps for comfortable viewing.

### Student dashboard and motivation
- View lesson completion and learning progress.
- Track XP, daily streaks, quiz performance, and earned badges.
- Review areas that may need more practice.
- Explore member and leaderboard views.
- Use optional competition settings; rankings and timers can be disabled.

### Accessibility and comfort
NeuroEd includes controls intended to make studying more comfortable and accessible:

- Adjustable text size and reading spacing
- High-contrast display mode
- Reduced-motion setting
- Caption preference controls
- Keyboard-accessible controls and visible focus styles
- Skip-to-content link and screen-reader announcements
- Speech prompts with a typed response alternative

The website also respects the operating system's reduced-motion preference for its loading animation.

## Getting started

NeuroEd is currently a lightweight, browser-based website served from the main HTML file.

1. Open the live website or clone the repository.
2. If running locally, open index.html in a modern browser, or serve the folder with a local static web server.
3. Create or use a demo member account to explore the learning areas.
4. Start with **Curriculum**, then explore **Labs**, **Drills**, **Maps**, and **Dashboard**.

### Demo accounts

On a fresh browser profile, the app seeds sample accounts for demonstration:

| Role | Email | Password |
|---|---|---|
| Student | aarav@neuroed.edu | neuro123 |
| Teacher | meera@neuroed.edu | teach123 |
| Student | maya@neuroed.edu | maya123 |

These are public demo credentials for trying the prototype only. Do not reuse them or enter real personal information.

## Run locally

No build step or package installation is required for the current static version.

    git clone https://github.com/vishnupriyakv2008-ctrl/NeuroEd.git
    cd NeuroEd

Open index.html in a browser, or start a simple local server:

    python -m http.server 8000

Then visit http://localhost:8000.

## Technology

- **HTML5** for the application structure
- **CSS3** and **Tailwind CSS CDN** for responsive styling and visual design
- **Vanilla JavaScript** for navigation, curriculum rendering, interactions, simulations, and progress logic
- **Lucide** for interface icons
- **Canvas Confetti** for celebratory feedback
- **Google Fonts** — Inter, Instrument Serif, and JetBrains Mono
- **Browser localStorage** for demo accounts, session state, accessibility preferences, and learning progress
- **Vercel** for hosting and deployment

The current project is a static, client-side application. User data is stored in the browser where the app is used; it is not synchronised to a remote database or shared automatically between devices.

## Project structure

    NeuroEd/
    ├── index.html     # Application markup, styles, curriculum data, and JavaScript
    └── README.md      # Project documentation

## Accessibility and privacy notes

- Accessibility controls are available from the header.
- Keyboard navigation and focus indicators are provided for key interactions.
- Speech recognition depends on browser support and microphone permission; typing remains available as an alternative.
- Progress and demo account data are stored locally in the browser. Clearing site data or changing browsers/devices may remove or make that data unavailable.
- The included accounts are sample data. This prototype should not be used to store sensitive personal information.

## Deployment

The project is connected to Vercel and configured for deployment from the GitHub repository's main branch. New commits pushed to main can trigger a production deployment.

**Vercel project:** https://vercel.com/vishnupriyakv2008-ctrl/neuroed

## Future improvements

Potential next steps for NeuroEd include:

- Add a secure backend for cross-device accounts and progress synchronisation.
- Expand lesson content with reviewed references, diagrams, captions, and downloadable study notes.
- Add teacher-created classes, assignments, and progress summaries.
- Improve simulation depth and provide more guided experiments.
- Add multilingual content and more assistive-technology testing.
- Introduce curated assessments and spaced-repetition study plans.

## Educational disclaimer

NeuroEd is a learning resource and is not a diagnostic tool or a substitute for professional medical advice. Information about neurological and mental health conditions is presented for educational purposes.

---

**NeuroEd — Explore the brain. Understand the mind.**

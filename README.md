# Nikhil Pundir — Full Stack Portfolio

This is a premium, highly responsive developer portfolio built with Next.js, React, Tailwind CSS, Framer Motion, and serverless API integration.

---

## 🚀 Key Features

* 📟 **Terminal Mockup:** Interactive terminal emulator showing custom log traces.
* 🏆 **Live LeetCode Activity:** Client-side integration fetching live problem-solving stats and rendering an SVG donut progress chart and custom contributions heatmap grid.
* ⏱️ **Live WakaTime Metrics:** A secure serverless API proxy (`/api/wakatime`) retrieving daily coding hours and language statistics.
* 🔊 **Background Music (BGM):** A floating controller with a CSS-animated sound wave visualizer and browser autoplay fallback routines.
* 🎚️ **Viewport Animations:** Viewport entry animation wrappers optimized with reduced-motion accessibility checks.

---

## 🗺️ System Architecture & Component Reference

### Component Render Tree
This single-page application (SPA) mounts layout layers and sections as modular components. Below is the structural hierarchy mapping parent elements to nested UI components:

```mermaid
graph TD
    RootLayout[RootLayout<br/>app/layout.tsx] --> Home[Home Page<br/>app/page.tsx]
    
    Home --> Navbar[Navbar<br/>components/Navbar.tsx]
    Home --> MainContainer[main Container]
    Home --> Footer[Footer<br/>components/Footer.tsx]
    Home --> BgmButton[BgmButton<br/>components/BgmButton.tsx]
    
    MainContainer --> Reveal1[RevealOnScroll] --> Hero[Hero<br/>components/Hero.tsx]
    MainContainer --> Reveal2[RevealOnScroll] --> StatsBar[StatsBar<br/>components/StatsBar.tsx]
    MainContainer --> Reveal3[RevealOnScroll] --> About[About<br/>components/About.tsx]
    MainContainer --> Reveal4[RevealOnScroll] --> StackLayers[StackLayers<br/>components/StackLayers.tsx]
    MainContainer --> Reveal5[RevealOnScroll] --> ProjectsGrid[ProjectsGrid<br/>components/ProjectsGrid.tsx]
    MainContainer --> RelativeDiv[relative div]
    
    RelativeDiv --> Reveal6[RevealOnScroll] --> ExperienceTimeline[ExperienceTimeline<br/>components/ExperienceTimeline.tsx]
    RelativeDiv --> Reveal7[RevealOnScroll] --> Certifications[Certifications<br/>components/Certifications.tsx]
    
    MainContainer --> Reveal8[RevealOnScroll] --> ActivitySection[section#activity]
    
    ActivitySection --> LeetCodeCard[LeetCodeCard<br/>components/LeetCodeCard.tsx]
    ActivitySection --> WakaTimeCard[WakaTimeCard<br/>components/WakaTimeCard.tsx]
    
    MainContainer --> Reveal9[RevealOnScroll] --> ContactCTA[ContactCTA<br/>components/ContactCTA.tsx]
    
    ProjectsGrid --> ProjectCard[ProjectCard<br/>components/ProjectCard.tsx]
    About --> SectionHead1[SectionHead]
    StackLayers --> SectionHead2[SectionHead]
    StackLayers --> Chip[Chip]
    ProjectsGrid --> SectionHead3[SectionHead]
    ExperienceTimeline --> SectionHead4[SectionHead]
    Certifications --> SectionHead5[SectionHead]
    
    subgraph Data & Assets
        DATA[lib/data.ts]
        BGM_AUDIO[public/bgm/bgm.mpeg]
    end
    
    Hero -.-> DATA
    StatsBar -.-> DATA
    About -.-> DATA
    StackLayers -.-> DATA
    ProjectsGrid -.-> DATA
    ExperienceTimeline -.-> DATA
    Certifications -.-> DATA
    WakaTimeCard -.-> DATA
    ContactCTA -.-> DATA
    Footer -.-> DATA
    Navbar -.-> DATA
    BgmButton -.-> BGM_AUDIO
```

### Dynamic Integration & Data Flow
The dynamic activity widgets (LeetCode and WakaTime cards) fetch live telemetry to display real-time progress. The diagram below documents the client-to-API network sequences and serverless proxy logic:

```mermaid
sequenceDiagram
    autonumber
    actor User as Client Browser
    participant LCC as LeetCodeCard
    participant WTC as WakaTimeCard
    participant WTR as /api/wakatime (Next.js Route)
    participant LCA as LeetCode Stats API
    participant WTA as WakaTime API
    
    Note over User,LCA: LeetCode Stats Data Flow
    User->>LCC: Mount component
    activate LCC
    LCC->>LCA: HTTP GET to https://leetcode-stats.tashif.codes/0Zkzn6hU3j
    activate LCA
    LCA-->>LCC: JSON Response (totalSolved, acceptanceRate, ranking, etc.)
    deactivate LCA
    LCC->>LCC: Parse, compute SVG donut arcs & calendar grid
    LCC-->>User: Render live LeetCode stats & contributions map
    deactivate LCC
    
    Note over User,WTA: WakaTime Stats Data Flow
    User->>WTC: Mount component
    activate WTC
    WTC->>WTR: HTTP GET /api/wakatime
    activate WTR
    Note right of WTR: Read WAKATIME_API_KEY from process.env
    WTR->>WTA: HTTP GET wakatime.com/.../stats/last_7_days (Basic Auth Header)
    activate WTA
    WTA-->>WTR: JSON Response (languages, editors, OS)
    deactivate WTA
    WTR-->>WTC: JSON Response (Cached via CDN for 1 hour)
    deactivate WTR
    WTC->>WTC: Map API data, fall back to sample data if error
    WTC-->>User: Render weekly coding hours, language breakdown bar charts
    deactivate WTC
```

---

### 📦 Detailed Component Breakdown

#### 1. Core Layout & Pages
* **[RootLayout](file:///c:/Users/Nikhil/Desktop/portfolio/app/layout.tsx):** Configures global styling, integrates Vercel Web Analytics, and registers optimization layers for custom Google Fonts (`Space Grotesk`, `Inter`, `JetBrains Mono`). Defines global metadata configurations for SEO and social graph visualizers.
* **[Home](file:///c:/Users/Nikhil/Desktop/portfolio/app/page.tsx):** The main entry point page. Chains layout blocks, wraps them with scroll-animation listeners (`RevealOnScroll`), and handles the structural arrangement of grid modules.

#### 2. Navigation & Shell
* **[Navbar](file:///c:/Users/Nikhil/Desktop/portfolio/components/Navbar.tsx):** Fixed-to-top header featuring blur-glass background configurations. Displays the brand identity alongside responsive desktop links, drop-down menu animations, hover highlights, and a mobile navigation toggle drawer.
* **[Footer](file:///c:/Users/Nikhil/Desktop/portfolio/components/Footer.tsx):** Bottom status element displaying copyright text and social redirects mapped from global dataset arrays.

#### 3. Content Modules & Presentation Sections
* **[Hero](file:///c:/Users/Nikhil/Desktop/portfolio/components/Hero.tsx):** Displays name titles, summaries, action buttons, and portrait assets complete with a terminal emulator executing mock diagnostic console logs.
* **[StatsBar](file:///c:/Users/Nikhil/Desktop/portfolio/components/StatsBar.tsx):** Displays metrics (CGPA, juniors mentored, shipped projects, hackathon participants led) styled inside responsive flex blocks.
* **[About](file:///c:/Users/Nikhil/Desktop/portfolio/components/About.tsx):** Presents biography text adjacent to a mock code card visualizing a TypeScript developer object.
* **[StackLayers](file:///c:/Users/Nikhil/Desktop/portfolio/components/StackLayers.tsx):** Displays skills categorized into structural stacks (AI, Frontend, Backend, Auth, Data, Cloud) tied to a custom visual vertical path grid.
* **[ProjectsGrid](file:///c:/Users/Nikhil/Desktop/portfolio/components/ProjectsGrid.tsx) & [ProjectCard](file:///c:/Users/Nikhil/Desktop/portfolio/components/ProjectCard.tsx):** Displays development projects. Supports interactive hover states that switch thumbnail images to looped video playbacks, along with external source code and live links.
* **[ExperienceTimeline](file:///c:/Users/Nikhil/Desktop/portfolio/components/ExperienceTimeline.tsx):** Generates a structural timeline mimicking code commit rails to represent roles and accomplishments.
* **[Certifications](file:///c:/Users/Nikhil/Desktop/portfolio/components/Certifications.tsx):** Renders badges and links to verified proofs of certification.
* **[ContactCTA](file:///c:/Users/Nikhil/Desktop/portfolio/components/ContactCTA.tsx):** Contains call-to-action blocks with interactive glow backgrounds routing emails and calls.

#### 4. Live Activity Cards
* **[LeetCodeCard](file:///c:/Users/Nikhil/Desktop/portfolio/components/LeetCodeCard.tsx):** Displays live LeetCode achievements. Utilizes custom trigonometric functions on SVGs to calculate segment arcs representing solved difficulties:
  $$\text{circumference} = 2 \cdot \pi \cdot r$$
  Includes an interactive contributions heatmap grid representing submissions over the past 52 weeks.
* **[WakaTimeCard](file:///c:/Users/Nikhil/Desktop/portfolio/components/WakaTimeCard.tsx):** Visualizes editor telemetry metrics, weekly developer hours, and coding language distributions using clean CSS bar chart components.
* **[WakaTime Proxy Route](file:///c:/Users/Nikhil/Desktop/portfolio/app/api/wakatime/route.ts):** Server-side route handler fetching stats from `wakatime.com` using base64 credentials, securing backend API keys and establishing cache controls.

#### 5. Utilities & UI Hooks
* **[BgmButton](file:///c:/Users/Nikhil/Desktop/portfolio/components/BgmButton.tsx):** Floats on the bottom-right corner to control ambient background music. Utilizes a React state hook and client ref to control native HTML Audio elements, manage mute states, expand hover badges, and toggle a CSS sound wave visualizer.
* **[RevealOnScroll](file:///c:/Users/Nikhil/Desktop/portfolio/components/ui/RevealOnScroll.tsx):** Views-listener that animates element entry hooks. Listens to browser accessibility requirements to suppress transitions if users prefer reduced motion.
* **[SectionHead](file:///c:/Users/Nikhil/Desktop/portfolio/components/ui/SectionHead.tsx):** Text header utility rendering unified index indicators, titles, and rule separator styling.
* **[Chip](file:///c:/Users/Nikhil/Desktop/portfolio/components/ui/Chip.tsx):** Generates clean badge boxes for listing skills.

---

## 🛠️ Tech Stack

* **Framework:** Next.js 14 (App Router)
* **Language:** TypeScript
* **Styles:** Tailwind CSS
* **Animations:** Framer Motion & CSS keyframe animations
* **Telemetry:** Vercel Web Analytics

---

## ⚙️ Environment Configuration

To enable live WakaTime coding telemetry, create a `.env.local` file in the root directory and configure your private API key:

```env
WAKATIME_API_KEY=waka_your_api_key_here
```

If the key is not defined, the portfolio will automatically and gracefully fall back to sample dataset values defined in [data.ts](file:///c:/Users/Nikhil/Desktop/portfolio/lib/data.ts).

---

## 💻 Running Locally

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Run Development Server:**
   ```bash
   npm run dev
   ```

3. **Open local application:**
   Navigate to [http://localhost:3000](http://localhost:3000) inside your web browser.

4. **Build Production Bundle:**
   ```bash
   npm run build
   ```


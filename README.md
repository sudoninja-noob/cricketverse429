# 🏏 CricketVerse 429 — The Cricket Atlas

**429 Years of Cricket. One Platform. Endless Exploration.**

CricketVerse 429 is an interactive cricket history, statistics, analytics and visualization platform. Explore cricket from 1598 to 2026 through a geographical atlas, historical timelines, match archives, player profiles and live cricket information.

🌐 **[Explore the live website](https://cricketverse.nishsecuritylabs.in/)**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)

## 🌍 About

CricketVerse brings historical archives, geographical visualization and cricket statistics together in a unified experience for cricket enthusiasts, researchers, historians and sports analysts.

## 📊 CricketVerse in Numbers

| Category | Coverage |
|---|---:|
| Historical timeline | 1598–2026 |
| Years covered | 429 |
| Matches | 23,656 |
| Players | 14,197 |
| Teams | 550 |
| Grounds | 550 |
| Geographically mapped matches | 11,026 |

*Archive figures as displayed on the live website, through 16 December 2026. Counts may change as the archive grows.*

## 🚀 Key Features

- **Interactive Cricket Atlas:** Explore match locations and cricket-playing countries on a map.
- **Cricket Time Machine:** Navigate historical eras and milestones.
- **Match Explorer:** Browse historical cricket matches.
- **Player Explorer:** Discover player profiles across generations.
- **Teams and Grounds:** Explore teams and cricket venues worldwide.
- **Analytics and Rivalries:** Explore cricket statistics and historical rivalries.
- **Search and Filters:** Find information by teams, leagues and formats.
- **Saved Items:** Revisit saved content.
- **Live Cricket:** Follow live cricket information powered by SportScore.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js |
| Database | PostgreSQL |
| Containerization | Docker |
| Local orchestration | Docker Compose |
| Frontend deployment | Cloudflare Workers |
| Deployment adapter | OpenNext |
| Deployment management | Wrangler |
| Live cricket data | SportScore |
| Version control | Git and GitHub |

## 🏗️ Architecture

```mermaid
graph TD
    A[User / Browser] --> B[Cloudflare Workers]
    B --> C[Next.js Frontend]
    C --> D[Backend / API]
    D --> E[(PostgreSQL)]
    F[Cricket Data Archive] --> E
    G[SportScore Live Data] -.-> C
```

*Conceptual architecture; production service configuration may differ.*

## 📁 Project Structure

```text
cricketverse/
├── web/
│   ├── open-next.config.ts
│   ├── wrangler.jsonc
│   └── package.json
├── backend/
├── db/
├── data/
├── compose.yaml
├── .env.example
├── .gitignore
└── README.md
```

## ⚙️ Local Development

### Prerequisites

- Node.js and npm
- Git
- Docker and Docker Compose

### 1. Clone the repository

```bash
git clone <repository-url>
cd cricketverse
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Configure the required environment variables, including `POSTGRES_PASSWORD`. Never commit credentials or API keys.

### 3. Start the backend and database

```bash
docker compose up -d
```

### 4. Install frontend dependencies and start development

```bash
cd web
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Additional API configuration, database initialization or archive imports may be required. Refer to the repository configuration for environment-specific settings.

## ☁️ Cloud Deployment

The frontend uses Cloudflare Workers with OpenNext and Wrangler. Deployment configuration includes the Cloudflare adapter, Node.js compatibility and custom domain integration.

**Production URL:** https://cricketverse.nishsecuritylabs.in/

## 🔐 Security

Recommended practices include secure secret management, HTTPS, dependency monitoring, input validation and appropriate access controls. Please report suspected security vulnerabilities privately to the repository maintainer rather than disclosing sensitive details publicly.

## 🗺️ Proposed Roadmap

- [ ] Expand historical cricket archives
- [ ] Advanced player comparisons
- [ ] Detailed team performance analytics
- [ ] AI-powered cricket insights
- [ ] Natural language cricket data search
- [ ] Advanced rivalry visualization
- [ ] Personalized dashboards
- [ ] Mobile application support
- [ ] Automated data updates
- [ ] Public cricket statistics API
- [ ] Performance and security improvements

## 📚 Data Sources and Acknowledgements

CricketVerse combines historical cricket archives, statistical datasets, geographical information and external cricket data services. See the Sources section on the live website for attribution.

Live cricket information is powered by [SportScore](https://sportscore.com/).

Third-party data, trademarks, logos and assets remain subject to their respective owners' rights and licensing terms. CricketVerse is an independent project and is not officially affiliated with the ICC, BCCI or other cricket governing bodies.

## 🤝 Contributions

Suggestions, feature requests and bug reports are welcome through GitHub Issues, where available.

## 📜 License

No specific source-code license is asserted in this README. Refer to the repository owner's applicable licensing terms. Third-party datasets and assets may have separate licensing conditions.

## 👨‍💻 Developer

**Sanjay Singh — sudoninja**

**Project:** CricketVerse 429 | **Platform:** Nish Security Labs

[Live Website](https://cricketverse.nishsecuritylabs.in/) · [Developer Website](https://sudoninja-noob.github.io/)

---

### Every Match Has a Story. Every Era Has a Legacy.

**Explore the past. Experience the present. Discover the CricketVerse.**

⭐ If you find this project interesting, consider starring the repository.

# GamePlan

[![Test Coverage](https://img.shields.io/badge/coverage-92%25-brightgreen)](./docs/TESTING_STRATEGY.md)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A collaborative project for WSU-4110 focused on building a **GameCraft Resource Website**.
The goal is to provide easy access to sample code, tutorials, and game development resources for multiple game engines.

**Live Demo**: [https://wsu-4110.github.io/GamePlan/](https://wsu-4110.github.io/GamePlan/)

---

## Features

- **Advanced Search**: Real-time search with smart filtering across 100+ code examples
- **Browse by Engine**: Filter examples for Unity, Unreal Engine, and Godot
- **Community Hub**: Comment, discuss, and collaborate on code snippets
- **User Profiles**: Save favorites, track downloads, manage your contributions
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices

---

## Project Stats

| Metric | Value |
|--------|-------|
| **Test Coverage** | 92% |
| **Total Tests** | 110 |
| **Code Examples** | 100+ |
| **Team Members** | 5 |
| **Sprints Completed** | 4 |
| **Total Commits** | 200+ |

---

## Team Members

| Name | Role | Responsibilities |
|------|------|------------------|
| **Amjad** | Lead Developer | Search functionality, Testing framework |
| **Quinn** | GitHub Admin | DevOps, CI/CD, Code reviews |
| **Yousef** | UI/UX Lead | Frontend design, Responsive layouts |
| **Bryan** | Backend Developer | Data strategies, Database design |
| **Aiden** | Documentation Lead | Technical writing, Architecture docs |

---

## Tech Stack & Architecture

### Frontend
- **HTML5, CSS3, ES6+ JavaScript**
- **Design Patterns**: Strategy Pattern, Module Pattern, MVC-like architecture
- **Testing**: Jest with 92% coverage
- **Responsive**: Mobile-first design

### Backend
- **SQL Database** (MySQL/PostgreSQL)
- **RESTful API** (planned)

### Development Tools
- **Version Control**: Git/GitHub
- **Testing**: Jest, jsdom
- **CI/CD**: GitHub Actions
- **Code Quality**: ESLint, Prettier

### Software Design Principles
- **SOLID Principles** applied throughout
- **Strategy Pattern** for data source abstraction
- **Module Pattern** for code organization
- **See**: [Architecture Documentation](docs/ARCHITECTURE.md)

---

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/WSU-4110/GamePlan.git
cd GamePlan
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Run Tests
```bash
npm test                # Run all tests
npm run test:coverage   # Generate coverage report
npm run test:watch      # Watch mode for development
```

### 4. Open Application
Simply open `index.html` in your browser, or use a local server:
```bash
npx http-server .
```

Then visit `http://localhost:8080`

---

## Documentation

Comprehensive documentation available in the `/docs` folder:

- **[Architecture](docs/ARCHITECTURE.md)** - Software design patterns and principles
- **[Testing Strategy](docs/TESTING_STRATEGY.md)** - Testing approach and coverage
- **[Style Guide](docs/STYLE_GUIDE.md)** - Code conventions and best practices
- **[API Documentation](docs/API.md)** - Component APIs and usage
- **[Installation Guide](GETTING_STARTED.md)** - Detailed setup instructions

---

## Development Process

### Our Development Process
We use Scrum with 2-week sprints:
- Daily standup meetings to stay in sync
- Sprint planning at the start of each cycle
- Sprint reviews where we demo what we built
- Retrospectives to improve our process

### Code Quality
- **Code Reviews**: All PRs require 2+ approvals
- **Test Coverage**: Minimum 85% required
- **Automated Testing**: CI/CD runs tests on every PR
- **Style Guide**: Enforced via ESLint and Prettier

### Collaboration
- **GitHub**: Issues, PRs, code reviews
- **Discord**: Daily communication
- **Pair Programming**: Complex features developed collaboratively

---

## Project Structure

```
GamePlan/
├── index.html              # Landing page
├── search.html             # Search interface
├── browse.html             # Browse examples
├── community.html          # Community features
├── profile.html            # User profiles
├── js/                     # JavaScript modules
│   ├── searchManager.js    # Search logic (92% tested)
│   ├── dataSourceStrategy.js # Data abstraction
│   └── script.js           # UI interactions
├── css/                    # Stylesheets
├── __test__/               # Test files
│   ├── script.test.js
│   └── searchManager.test.js
├── docs/                   # Documentation
│   ├── ARCHITECTURE.md
│   ├── TESTING_STRATEGY.md
│   └── STYLE_GUIDE.md
└── database/               # SQL schemas
```

---

## Testing

**Framework**: Jest v29.7.0
**Current Coverage**: 92%

### Test Categories
- **Unit Tests**: 110 tests covering individual functions
- **Integration Tests**: 25 tests for module interactions
- **Edge Cases**: 30 tests for error handling

### Run Tests
```bash
npm test                    # Run all tests
npm run test:coverage       # Generate coverage report
npm run test:watch          # Watch mode
```

**See**: [Testing Strategy](docs/TESTING_STRATEGY.md) for full details

---

## Contributing

We welcome contributions! Please follow our process:

1. **Check Issues**: Look for open issues or create a new one
2. **Create Branch**: `git checkout -b feature/your-feature`
3. **Follow Style Guide**: See [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md)
4. **Write Tests**: Maintain 85%+ coverage
5. **Submit PR**: Use our [PR template](.github/pull_request_template.md)
6. **Code Review**: Wait for 2+ approvals

**See**: [Contributing Guidelines](CONTRIBUTING.md)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- **Course**: WSU-4110 Software Engineering
- **Instructor**: [Professor Name]
- **Game Engines**: Unity Technologies, Epic Games (Unreal), Godot Foundation
- **Open Source Community**: For inspiration and resources

---

## Contact & Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/WSU-4110/GamePlan/issues)
- **Team Discord**: [Internal communication]
- **Email**: [Team email if applicable]

---

Made by WSU-4110 GamePlan Team

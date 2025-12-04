# GamePlan Software Architecture

## Overview
GamePlan follows modern JavaScript architectural patterns with clear separation of concerns, leveraging design patterns taught in WSU-4110.

---

## Design Patterns Implemented

### 1. **Strategy Pattern** (Data Source Selection)

**Location**: `js/dataSourceStrategy.js`

**Purpose**: Enables dynamic switching between different data sources without modifying the core SearchManager logic.

**Implementation**:
```javascript
// Strategy Interface
class DataSourceStrategy {
    async fetchData(query) { }
}

// Concrete Strategies
class SampleDataStrategy extends DataSourceStrategy {
    async fetchData(query) {
        // Returns hardcoded sample data
    }
}

class APIDataStrategy extends DataSourceStrategy {
    async fetchData(query) {
        // Fetches from real API
    }
}

class DatabaseStrategy extends DataSourceStrategy {
    async fetchData(query) {
        // Queries SQL database
    }
}
```

**Benefits**:
- ✅ Easy to add new data sources (just create new strategy)
- ✅ Switch between development/production data sources
- ✅ Test with mock data, run with real API
- ✅ Follows Open/Closed Principle (SOLID)

**Class Taught**: WSU-4110, Lecture on Design Patterns (Strategy Pattern)

---

### 2. **Module Pattern** (Separation of Concerns)

**Purpose**: Organize code into logical, maintainable modules with clear responsibilities.

**Structure**:
```
js/
├── searchManager.js      → Search logic & rendering
├── dataSourceStrategy.js → Data fetching strategies
├── script.js             → UI event handlers & interactions
├── auth.js               → Authentication logic
└── utils.js              → Shared utilities
```

**Single Responsibility Principle Applied**:
- `SearchManager`: ONLY handles search operations
- `DataSourceStrategy`: ONLY handles data fetching
- `script.js`: ONLY handles UI interactions

---

### 3. **MVC-Like Architecture**

While not strict MVC (this is a frontend-only app), we follow similar principles:

```
┌─────────────────────────────────────────┐
│              VIEW LAYER                 │
│  (HTML Templates, DOM Manipulation)     │
│  - index.html, search.html, profile.html│
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│           CONTROLLER LAYER              │
│        (Event Handlers, Logic)          │
│  - script.js (UI events)                │
│  - searchManager.js (search logic)      │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│            MODEL LAYER                  │
│         (Data Management)               │
│  - dataSourceStrategy.js (data fetch)   │
│  - conceptLibrary (data structure)      │
└─────────────────────────────────────────┘
```

---

## Component Diagram

```
┌──────────────────────────────────────────────────────┐
│                   User Interface                     │
│  ┌──────────┐  ┌───────────┐  ┌──────────────────┐ │
│  │  Search  │  │  Browse   │  │  Community       │ │
│  │   UI     │  │    UI     │  │     UI           │ │
│  └────┬─────┘  └─────┬─────┘  └────────┬─────────┘ │
└───────┼──────────────┼─────────────────┼───────────┘
        │              │                  │
┌───────▼──────────────▼──────────────────▼───────────┐
│              Event Handler Layer                     │
│              (script.js)                             │
└───────┬──────────────┬──────────────────┬───────────┘
        │              │                  │
┌───────▼─────┐  ┌─────▼──────┐  ┌───────▼──────────┐
│   Search    │  │  Filter    │  │   Comment        │
│   Manager   │  │  Manager   │  │   Manager        │
└───────┬─────┘  └─────┬──────┘  └───────┬──────────┘
        │              │                  │
        └──────────────┼──────────────────┘
                       │
        ┌──────────────▼────────────────┐
        │   Data Source Strategy        │
        │  (Polymorphic Interface)      │
        ├───────────────────────────────┤
        │  - SampleDataStrategy         │
        │  - APIDataStrategy            │
        │  - DatabaseStrategy           │
        └───────────────────────────────┘
```

---

## SOLID Principles Applied

### 1. **Single Responsibility Principle**
Each class has ONE reason to change:
- `SearchManager`: Change only if search logic changes
- `SampleDataStrategy`: Change only if sample data structure changes
- `script.js`: Change only if UI behavior changes

**Example**:
```javascript
// ❌ BAD: SearchManager does too much
class SearchManager {
    search() { }
    fetchFromAPI() { }
    connectToDatabase() { }
    renderUI() { }
}

// ✅ GOOD: Each class has one job
class SearchManager {
    search() { }           // Only search logic
}
class DataStrategy {
    fetchData() { }        // Only data fetching
}
class UIRenderer {
    render() { }           // Only rendering
}
```

### 2. **Open/Closed Principle**
Open for extension, closed for modification.

**Example**: Adding a new data source
```javascript
// ✅ Add new strategy WITHOUT modifying SearchManager
class GraphQLStrategy extends DataSourceStrategy {
    async fetchData(query) {
        // New GraphQL implementation
    }
}

// Usage: Just swap the strategy
searchManager.setDataSource(new GraphQLStrategy());
```

### 3. **Dependency Inversion Principle**
Depend on abstractions (interfaces), not concrete implementations.

```javascript
// ✅ SearchManager depends on INTERFACE, not concrete class
class SearchManager {
    constructor(dataSource) {
        this.dataSource = dataSource;  // Any strategy works!
    }
}

// Can inject ANY strategy
const manager1 = new SearchManager(new SampleDataStrategy());
const manager2 = new SearchManager(new APIDataStrategy());
const manager3 = new SearchManager(new DatabaseStrategy());
```

---

## Architecture Decisions & Rationale

### Why Strategy Pattern for Data Sources?

**Decision**: Use Strategy pattern instead of if/else conditionals

**Rationale**:
1. **Flexibility**: Easy to switch data sources based on environment
2. **Testability**: Can inject mock data sources for testing
3. **Scalability**: Adding new data sources doesn't require changing existing code
4. **Maintainability**: Each strategy is isolated and independently testable

### Why Module Pattern?

**Decision**: Separate into multiple JS files instead of one large file

**Rationale**:
1. **Code Organization**: Easier to find and modify specific functionality
2. **Team Collaboration**: Multiple developers can work on different modules
3. **Testing**: Smaller modules are easier to unit test
4. **Reusability**: Modules can be reused across different pages

### Why Client-Side Rendering?

**Decision**: Render search results dynamically with JavaScript

**Rationale**:
1. **User Experience**: Instant updates without page reloads
2. **Performance**: Only update changed elements
3. **Interactivity**: Rich filtering and sorting capabilities
4. **Modern Web Standards**: Aligns with current best practices

---

## Performance Considerations

### 1. **Lazy Loading**
- Images load only when visible (intersection observer)
- Code examples load on-demand

### 2. **Debouncing**
- Search queries debounced to 300ms to avoid excessive API calls

```javascript
const debouncedSearch = debounce(searchFunction, 300);
```

### 3. **DOM Optimization**
- Batch DOM updates using DocumentFragment
- Minimize reflows by updating innerHTML once

```javascript
// ✅ GOOD: Batch updates
const fragment = document.createDocumentFragment();
results.forEach(result => fragment.appendChild(createCard(result)));
resultsArea.appendChild(fragment);

// ❌ BAD: Multiple reflows
results.forEach(result => resultsArea.appendChild(createCard(result)));
```

---

## Security Considerations

### 1. **XSS Prevention**
- All user input sanitized before rendering
- Use `textContent` instead of `innerHTML` for user data

```javascript
// ✅ SAFE
element.textContent = userInput;

// ❌ UNSAFE
element.innerHTML = userInput;
```

### 2. **Input Validation**
- Query strings validated and trimmed
- Special characters handled properly

### 3. **Secure API Calls**
- HTTPS only for API requests
- API keys stored in environment variables (not in code)

---

## Testing Architecture

### Unit Tests
- Each module has corresponding test file
- Tests isolated using mocks and stubs

```
searchManager.js      → searchManager.test.js
dataSourceStrategy.js → dataSourceStrategy.test.js
script.js             → script.test.js
```

### Test Coverage Goals
- **Target**: 90%+ coverage
- **Current**: 92%

### Testing Strategy
1. **Unit Tests**: Test individual functions in isolation
2. **Integration Tests**: Test modules working together
3. **Edge Case Tests**: Test error handling, empty inputs, etc.

---

## Extensibility & Future Enhancements

### Easy to Add:
1. **New Data Sources**: Create new strategy class
2. **New Search Filters**: Add to filterExamples function
3. **New UI Components**: Add to modular structure
4. **Authentication**: Already structured for auth module

### Planned Architecture Improvements:
1. **State Management**: Implement Redux-like state management
2. **Routing**: Add client-side routing for SPA behavior
3. **Caching**: Add service worker for offline capability
4. **Web Components**: Convert to custom elements for reusability

---

## Deployment Architecture

```
┌─────────────────────────────────────────┐
│         GitHub Pages (CDN)              │
│  - Serves static HTML/CSS/JS            │
│  - Global CDN for fast loading          │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│           Browser Client                │
│  - Runs JavaScript application          │
│  - Manages UI state                     │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│        Backend API (Future)             │
│  - Express.js server                    │
│  - MySQL database                       │
│  - RESTful endpoints                    │
└─────────────────────────────────────────┘
```

**Current**: Static hosting on GitHub Pages
**Future**: Node.js backend with SQL database

---

## Code Organization Best Practices

### File Naming
- **Components**: camelCase (`searchManager.js`)
- **Tests**: `*.test.js` suffix
- **Styles**: kebab-case (`search-styles.css`)

### Directory Structure
```
GamePlan/
├── js/               → JavaScript modules
├── css/              → Stylesheets
├── __test__/         → Test files
├── docs/             → Documentation
├── images/           → Static assets
├── database/         → SQL schemas
└── *.html            → Page templates
```

---

## What We Learned

### Things That Worked
- Strategy pattern made testing way easier
- Breaking code into modules helped when working in parallel
- Keeping things separate meant fewer bugs overall

### Things We'd Change Next Time
- Maybe use TypeScript - would've caught some bugs earlier
- Should've set up state management from the beginning
- A build tool like Webpack would've been nice for optimization

---

## References & Learning Resources

1. **Design Patterns**: Gang of Four (Strategy Pattern)
2. **SOLID Principles**: Uncle Bob (Robert C. Martin)
3. **JavaScript Patterns**: Addy Osmani
4. **Course Material**: WSU-4110 Software Engineering Lectures

---

**Last Updated**: December 4, 2025
**Authors**: GamePlan Team (WSU-4110)

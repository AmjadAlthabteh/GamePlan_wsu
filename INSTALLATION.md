# GamePlan Installation Guide

## System Requirements

### Minimum Requirements
- **Node.js**: 16.0 or higher
- **npm**: 8.0 or higher
- **Browser**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **RAM**: 2GB
- **Storage**: 500MB free space

### Recommended
- **Node.js**: 18.0 or higher
- **npm**: 9.0 or higher
- **Browser**: Latest version of Chrome or Firefox
- **RAM**: 4GB
- **Storage**: 1GB free space

---

## Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/WSU-4110/GamePlan.git
cd GamePlan
```

**Verify**: You should see the project files in your directory
```bash
ls
# Expected output: index.html, package.json, js/, css/, etc.
```

### Step 2: Install Node.js Dependencies

```bash
npm install
```

**What this does**: Installs all dependencies listed in `package.json`:
- Jest (testing framework)
- jsdom (DOM testing)
- ESLint (code quality)
- Prettier (code formatting)

**Expected output**:
```
added 847 packages in 45s
```

### Step 3: Verify Installation

Run the test suite to ensure everything is working:

```bash
npm test
```

**Expected output**:
```
PASS  js/searchManager.test.js
PASS  __test__/script.test.js

Test Suites: 2 passed, 2 total
Tests:       110 passed, 110 total
Time:        8.347s
```

### Step 4: Open the Application

#### Option A: Direct Browser Access (Simplest)
Just open `index.html` in your browser:
- **Windows**: Double-click `index.html`
- **Mac**: Right-click → Open With → Browser
- **Linux**: `xdg-open index.html`

#### Option B: Local Web Server (Recommended)
Use a local server to avoid CORS issues:

```bash
npx http-server .
```

Then visit: `http://localhost:8080`

**Alternative servers**:
```bash
# Python 3
python -m http.server 8080

# Python 2
python -m SimpleHTTPServer 8080

# Node.js (if http-server is installed globally)
http-server
```

---

## Troubleshooting

### Issue: `npm install` fails

**Symptom**:
```
npm ERR! code EACCES
npm ERR! permission denied
```

**Solution**:
```bash
# Option 1: Use sudo (Mac/Linux)
sudo npm install

# Option 2: Fix npm permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
```

---

### Issue: Tests failing

**Symptom**:
```
FAIL  js/searchManager.test.js
ReferenceError: require is not defined
```

**Solution 1**: Ensure Node.js version is 16+
```bash
node --version  # Should be v16.0.0 or higher
```

**Solution 2**: Clear cache and reinstall
```bash
rm -rf node_modules package-lock.json
npm install
npm test
```

---

### Issue: Browser shows blank page

**Symptom**: Opening `index.html` shows nothing

**Possible Causes & Solutions**:

1. **JavaScript not loading** (Check browser console)
   - Press F12 → Console tab
   - Look for errors like "Failed to load resource"

2. **File path issues**
   - Use a local server instead of opening directly
   - Run: `npx http-server .`

3. **Ad blockers/extensions** interfering
   - Try in incognito/private mode
   - Disable browser extensions

---

### Issue: Search not working

**Symptom**: Search returns no results

**Solution**:
1. Check browser console for errors (F12)
2. Verify `js/dataSourceStrategy.js` is loaded
3. Clear browser cache (Ctrl+Shift+R or Cmd+Shift+R)

---

### Issue: Styles not applying

**Symptom**: Page looks unstyled

**Solution**:
1. Check that `css/styles.css` exists
2. Verify correct path in HTML:
   ```html
   <link rel="stylesheet" href="css/styles.css">
   ```
3. Hard refresh browser (Ctrl+Shift+R)

---

## Development Setup

### Install Development Tools

#### ESLint (Code Linting)
```bash
npm install --save-dev eslint
npx eslint --init
```

#### Prettier (Code Formatting)
```bash
npm install --save-dev prettier
```

Create `.prettierrc`:
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2
}
```

### Run Development Commands

```bash
# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage

# Lint code
npm run lint

# Format code
npm run format
```

---

## Database Setup (Optional)

If you want to use the SQL database instead of sample data:

### Step 1: Install MySQL/PostgreSQL

**Windows**: Download from [mysql.com](https://dev.mysql.com/downloads/)
**Mac**: `brew install mysql`
**Linux**: `sudo apt-get install mysql-server`

### Step 2: Create Database

```bash
mysql -u root -p

CREATE DATABASE gameplan;
USE gameplan;
```

### Step 3: Import Schema

```bash
mysql -u root -p gameplan < database/schema.sql
```

### Step 4: Configure Connection

Create `.env` file:
```
DB_HOST=localhost
DB_USER=root
DB_PASS=your_password
DB_NAME=gameplan
```

---

## CI/CD Setup (For Contributors)

### GitHub Actions

Tests run automatically on every push/PR. No setup needed!

View workflows in: `.github/workflows/test.yml`

### Local Pre-commit Hooks

Install Husky for automatic code checks:

```bash
npm install --save-dev husky
npx husky install
npx husky add .husky/pre-commit "npm test"
```

Now tests run automatically before every commit!

---

## Platform-Specific Instructions

### Windows

1. **Install Node.js**: Download from [nodejs.org](https://nodejs.org/)
2. **Install Git**: Download from [git-scm.com](https://git-scm.com/)
3. Use **PowerShell** or **Git Bash** for commands

**Common Issues**:
- Path issues: Use forward slashes `/` or escape backslashes `\\`
- Permissions: Run PowerShell as Administrator if needed

### macOS

1. **Install Homebrew** (if not installed):
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install Node.js**:
   ```bash
   brew install node
   ```

3. **Install Git** (usually pre-installed, but update if needed):
   ```bash
   brew install git
   ```

### Linux (Ubuntu/Debian)

```bash
# Update package list
sudo apt-get update

# Install Node.js and npm
sudo apt-get install nodejs npm

# Install Git
sudo apt-get install git

# Verify installations
node --version
npm --version
git --version
```

---

## IDE Setup

### Visual Studio Code (Recommended)

1. **Install VSCode**: [code.visualstudio.com](https://code.visualstudio.com/)

2. **Install Extensions**:
   - ESLint
   - Prettier
   - Jest Runner
   - Live Server

3. **Configure Settings** (`.vscode/settings.json`):
   ```json
   {
     "editor.formatOnSave": true,
     "editor.defaultFormatter": "esbenp.prettier-vscode",
     "[javascript]": {
       "editor.defaultFormatter": "esbenp.prettier-vscode"
     }
   }
   ```

---

## Verification Checklist

After installation, verify everything works:

- [ ] `npm test` runs successfully (110 tests pass)
- [ ] `npm run test:coverage` shows 85%+ coverage
- [ ] `index.html` opens and displays correctly
- [ ] Search functionality works
- [ ] Browse page displays code examples
- [ ] No errors in browser console (F12)

---

## Getting Help

### Documentation
- **Architecture**: See `docs/ARCHITECTURE.md`
- **Testing**: See `docs/TESTING_STRATEGY.md`
- **Style Guide**: See `docs/STYLE_GUIDE.md`

### Support Channels
- **GitHub Issues**: [Report bugs](https://github.com/WSU-4110/GamePlan/issues)
- **Team Discord**: Internal communication
- **Email**: Contact team members

### Common Questions

**Q: Do I need to install a database?**
A: No, the app works with sample data by default. Database is optional.

**Q: Can I use Yarn instead of npm?**
A: Yes! Just run `yarn install` instead of `npm install`

**Q: How do I update dependencies?**
A: Run `npm update` to update all packages

**Q: Tests are slow, how can I speed them up?**
A: Run specific test files: `npm test -- searchManager.test.js`

---

## Next Steps

After successful installation:

1. **Read Documentation**: Start with `docs/ARCHITECTURE.md`
2. **Explore Code**: Check out `js/searchManager.js` as an example
3. **Run Tests**: See `npm run test:watch` for development
4. **Make Changes**: Follow our [Contributing Guide](CONTRIBUTING.md)

---

**Installation Issues?** [Open an issue](https://github.com/WSU-4110/GamePlan/issues) and we'll help!

**Last Updated**: December 4, 2025

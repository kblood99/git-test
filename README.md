# git-test

A sample project for practising Git workflows including branching, commits, and pull requests.

## 🚀 Getting Started

### Prerequisites
- Node.js v12 or higher
- npm v6

### Installation

1. Clone the repository:
```bash
   git clone https://github.com/kblood99/git-test.git
   cd git-test
```

2. Install dependencies:
```bash
   npm install
```

3. Copy the environment config:
```bash
   cp .env.example .env
```

4. Start the development server:
```bash
   npm run dev
```

## 📁 Project Structure
```
git-test/
├── src/
│   └── index.js
├── .env.example
├── package.json
└── README.md
```

## 🛠 Built With

- Node.js v12
- npm

## 🚢 Deployment

Deploy using Heroku:
```bash
heroku create
git push heroku main
```

## 📝 Notes

- Uses the `request` npm package for HTTP calls
- Tested on Node.js v12 LTS

## 📄 License

MIT

# SK MCP Learning HQ

> A beginner-friendly, open-source learning companion for the [Panaversity Learn MCP](https://github.com/panaversity/learn-mcp) bootcamp. Understand Model Context Protocol through plain-language explanations, practical tasks and everyday business examples.

[![Curriculum](https://img.shields.io/badge/Curriculum-Panaversity-9BCB83)](https://github.com/panaversity/learn-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Responsive](https://img.shields.io/badge/UI-Responsive-4B8B68)](#features)

## What is MCP?

MCP (Model Context Protocol) is a standard way for AI applications to connect to external tools and information. Think of it as a **USB-C connection for AI**: rather than building a custom connection for every AI app and service, MCP provides a common way for them to communicate.

**Real-life example:** A shop owner asks an AI assistant, “Which products are low in stock?” The assistant can call an MCP tool connected to the shop's inventory system. The tool returns current stock data, and the assistant explains what needs reordering. The AI does not magically know the inventory — the connected tool supplies the data.

SK MCP Learning HQ is an independent learning companion. It is not an official Panaversity product and does not replace official course instructions or graded submissions.

## Features

- 22 guided steps, from readiness check (00) through final review (21)
- Beginner-friendly explanations, practical tasks and real-life business examples
- Search lessons and filter by learning stage
- Mark lessons complete and track overall progress
- Personal notes saved automatically in your browser
- Daily study goal and manual study-time log
- Export/import JSON backup to move progress between browsers
- Responsive desktop, tablet and mobile layout
- No API key, login or paid service required

## Start the curriculum

1. Open the [official Learn MCP repository](https://github.com/panaversity/learn-mcp).
2. Read the [online course book](https://agentfactory.panaversity.org/).
3. Begin with [Step 00 — Readiness Check](https://github.com/panaversity/learn-mcp/tree/main/step-00-readiness-check).
4. Use this dashboard to track your study, notes and practice.
5. Follow the official [submission instructions](https://github.com/panaversity/learn-mcp/blob/main/SUBMITTING.md) for graded work.

The dashboard's lesson summaries and time estimates are learning aids. The official repository remains the source of truth for course content, grading, tools and deadlines.

## Run locally

### Requirements

- Node.js 24 or a current supported Node.js release
- npm
- Git

### Install and start

```bash
git clone https://github.com/suhailahmedaamro786-cmd/SK-MCP-Learning-HQ.git
cd SK-MCP-Learning-HQ
npm install
npm run dev
```

Open the local address printed by Vite (normally `http://localhost:5173`).

### Production build

```bash
npm run build
npm run preview
```

The production-ready static site is generated in `dist/`.

## Deploy

### Cloudflare Pages

1. Push this repository to GitHub.
2. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
3. Select `SK-MCP-Learning-HQ`.
4. Set the build command to `npm run build`.
5. Set the build output directory to `dist`.
6. Deploy.

### Vercel

1. Import this GitHub repository into Vercel.
2. Select the Vite framework preset.
3. Use `npm run build` as the build command and `dist` as the output directory.
4. Deploy.

## Progress, notes and privacy

This version stores progress, notes, goals and study time in the browser's `localStorage`.

- Data stays in the browser and device where you used the dashboard.
- It does not automatically sync across devices or browsers.
- Clearing browser site data may erase it.
- Use **Export backup** regularly and keep the JSON file somewhere safe.
- This version has no backend and does not send your learning data to a project server.

A future version could add optional accounts and cloud sync. Do not put passwords, API keys or confidential business information in personal notes.

## Project structure

```
SK-MCP-Learning-HQ/
├── src/
│   ├── App.tsx          # Dashboard, curriculum, notes and progress
│   ├── index.css        # Responsive visual design
│   └── main.tsx         # React entry point
├── tests/
│   └── tests.json       # End-to-end acceptance scenarios
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
├── README.md
└── LICENSE
```

## Recommended learning method

For every lesson:

1. **Understand** the concept in your own words.
2. **Connect** it to the real-life example.
3. **Build** the small practical task.
4. **Explain** what you built without copying the explanation.
5. **Mark complete** only when you can explain it.

## Contributing

Contributions are welcome:

1. Fork this repository.
2. Create a branch: `git checkout -b feature/your-improvement`.
3. Make your change and test it with `npm run build`.
4. Commit: `git commit -m "Add your improvement"`.
5. Push and open a Pull Request.

Please keep explanations beginner-friendly, verify technical claims against official documentation, and avoid adding paid dependencies without a clear reason.

## Credits

- Curriculum: [Panaversity Learn MCP](https://github.com/panaversity/learn-mcp)
- Course book: [Agent Factory](https://agentfactory.panaversity.org/)

## License

Released under the MIT License. See [LICENSE](LICENSE).

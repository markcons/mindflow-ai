# ◈ MindFlow AI — Multi-Agent Mind Mapping

An AI-powered interactive mind mapping canvas that deploys 5 specialized agents to help brainstorm, organize, and connect ideas. MiMo V2.5 drives the semantic understanding behind node expansion, clustering, and cross-linking.

![MindFlow AI Dashboard](screenshots/01_dashboard.png)

## ✨ Features

- **Interactive Canvas** — Pan, zoom, drag nodes freely
- **5 AI Agents** — Generator, Organizer, Connector, Insight, Summarizer
- **Real-time Suggestions** — AI-powered idea expansion
- **Auto-Connect** — Detect relationships between nodes
- **SVG Connections** — Curved bezier paths between nodes
- **Node Types** — Ideas, Groups, Actions, Insights, Questions
- **Stats Panel** — Node count, depth, cluster metrics

## 🤖 Agent Architecture

| Agent | Role | Function |
|-------|------|----------|
| Idea Generator | Topic expansion | Breaks topics into subtopics using semantic analysis |
| Organizer | Clustering | Groups related nodes, manages hierarchy |
| Connector | Cross-linking | Finds relationships between unrelated clusters |
| Insight Agent | Gap detection | Identifies missing topics, suggests improvements |
| Summarizer | Condensing | Creates actionable summaries from complex branches |

## 🚀 Getting Started

```bash
git clone https://github.com/markcons/mindflow-ai.git
open index.html
# Or serve with any HTTP server
python3 -m http.server 8080
```

## 🛠️ Built With

- HTML5 + CSS3 + Vanilla JavaScript
- SVG for connection lines
- CSS Grid for responsive layout
- Zero dependencies — powered by MiMo V2.5

## 🎹 Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Tab | Add child node |
| Enter | Add sibling node |
| Del | Delete selected node |
| Space | AI expand selected |
| Drag | Pan canvas |

## 📝 License

MIT License

## 🤖 Built with MiMo V2.5

Showcasing MiMo V2.5 multi-agent architecture for intelligent brainstorming and mind mapping.

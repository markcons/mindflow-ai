MindFlow AI — MiMo V2.5 Multi-Agent Mind Mapping

Pain point: Brainstorming tools are passive — users manually create, connect, and organize every node. Complex ideas get lost in rigid structures, and cross-topic connections are missed.

Solution: MindFlow AI deploys 5 specialized agents powered by MiMo V2.5, actively assisting brainstorming:
1. Idea Generator — expands topics into subtopics via semantic understanding
2. Organizer — clusters related nodes, manages hierarchy automatically
3. Connector — finds relationships between unrelated idea clusters
4. Insight Agent — identifies gaps, missing topics, suggests improvements
5. Summarizer — condenses complex branches into actionable summaries

Architecture: Topic Input → MiMo V2.5 intent parsing → Orchestrator dispatches to 5 agents → Parallel expansion + clustering → Cross-link detection → Interactive canvas with SVG connections, pan/zoom, node types.

Tech: MiMo V2.5 API (orchestrator + 5 sub-agents), static HTML/CSS/JS (zero deps), SVG bezier connections, CSS Grid layout, Canvas pan/zoom controls.

Built to solve passive brainstorming — 5 agents, real-time suggestions, zero missed connections.

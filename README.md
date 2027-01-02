# 🧊 Awesome AI Agent 3D Tools - Text-to-3D, CAD and MCP Tools for AI Agents

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/amardeeplakshkar/awesome-ai-agent-3d-tools/pulls) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](https://github.com/amardeeplakshkar/awesome-ai-agent-3d-tools/blob/main/LICENSE) [![Entries](https://img.shields.io/badge/Entries-50-blue.svg)](https://github.com/amardeeplakshkar/awesome-ai-agent-3d-tools)

AI agent 3D tools: a curated list of 50 text-to-3D, CAD and MCP tools that let AI agents build 3D models - Sculta, MCP for Blender, Meshy, text-to-cad and more. Entries are verified before listing, one clean line each.

## Why This List

AI agents can write code, but building a real 3D model takes a tool the agent can drive: a 3D engine, an MCP server, a text-to-3D generator, or a CAD library it can write code for. This list keeps it simple: 50 AI agent 3D tools, covering agent 3D engines and CAD skills, MCP servers and connectors, text and image to 3D generators, and code CAD libraries agents write. Research papers on 3D generation do not fit this list. Each entry is one line: name, what it does, and link.

## Contents

- [Agent 3D Engines and CAD Skills](#agent-3d-engines-and-cad-skills) (18)
- [MCP Servers and Connectors](#mcp-servers-and-connectors) (19)
- [Text and Image to 3D Generators](#text-and-image-to-3d-generators) (9)
- [Code CAD Libraries Agents Write](#code-cad-libraries-agents-write) (4)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

## Agent 3D Engines and CAD Skills

| Tool | What it does |
| --- | --- |
| [Sculta](https://github.com/wrong-nebula/sculta) | Pure-Rust headless 3D modelling engine built for AI agents, with CLI and MCP entry points. |
| [text-to-cad](https://github.com/earthtojake/text-to-cad) | Agent skills that generate 3D models and CAD parts as STEP, GLB and STL files. |
| [forge3d](https://github.com/chaudharyvivek1/forge3d) | MCP server and agent skill for 3D model creation across several geometry engines. |
| [Amagine3D](https://github.com/amagine-ai/Amagine3D) | Turns hardware requirements into editable 3D designs with STEP and STL output. |
| [img2threejs](https://github.com/img2threejs/img2threejs) | Rebuilds an object from a reference image as a code-only procedural Three.js model. |
| [CADground](https://cadground.ai/) | AI agent workspace that navigates point cloud and mesh scans to measure, inspect and reconstruct editable CAD as STEP or STL. |
| [Aircad](https://aircad.com) | Browser CAD for 2D drafting and 3D solid modelling with an AI agent and MCP server, so external agents can draft edits you approve. |
| [3DCraft](https://github.com/johancoppens/3dcraft) | Free open-source parametric CAD modeller built for AI agents, with checked commands, an MCP server and STEP and STL export. |
| [Crucible](https://github.com/codepawl/crucible) | Free open-source realtime 3D engine for the web with an MCP server that lets agents build, review and render live scenes. |
| [Zoo Design Studio](https://zoo.dev/zookeeper) | AI-native CAD platform with Zookeeper, a conversational agent that creates editable 3D models from one prompt. |
| [Serpentine3D](https://github.com/chisomobanzi/Serpentine3D) | Free open-source NURBS surface modeller on OpenCASCADE with an assistant and MCP integration for AI agents. |
| [viczx-sculpt](https://github.com/viczx1/viczx-sculpt) | Text-to-3D modelling engine for AI agents with an MCP server, no GPU needed, scripts become textured, rigged glTF models. |
| [Ink Build](https://ink.build/) | Free open-source MIT CAD kernel with a built-in MCP server for Claude Code, Codex and Cursor, with simulation, checks and a 33,000-part catalog. |
| [MartLLM 3D skill](https://github.com/AL-Global-Org/martllm-claude-plugin/tree/main/plugins/martllm/skills/martllm-generate-3d) | Agent skill that makes a 3D model from text, a picture or several views of one object, or retextures, remeshes or rigs a model, through one prepaid MartLLM API key, with the price shown before each job. |
| [blender-anything](https://github.com/TiElixir/blender-anything) | Free open-source MIT agent skill that rebuilds a filmed place in Blender at real size from video or photos, for Claude Code and other coding agents. |
| [Open Maker](https://github.com/afterlight-engineering/open-maker) | Free open-source AGPL text-to-CAD app that turns a description into a parametric 3D-printable design with STL, 3MF and STEP export, running locally with Claude Code, Codex or Cursor, in beta. |
| [Bob](https://github.com/Bndrwe/bob) | Free open-source MIT 3D modelling, lighting and rendering engine built for AI agents, with a CLI and MCP server, script-driven models and self-checks that report geometry errors back to the agent. |
| [Meebits Kit](https://github.com/MeebCo/meebits-kit) | Open-source MIT toolkit with 122 UE5-mannequin motion clips, offline QA, GLB batch baking, Blender/Unreal importers, and AGENTS.md for coding agents. Character artwork licensed separately. |

## MCP Servers and Connectors

| Tool | What it does |
| --- | --- |
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | MCP plugin that lets an AI assistant control Blender for 3D modelling and scenes. |
| [MCP for Unity](https://github.com/CoplayDev/unity-mcp) | Free open-source MCP bridge that lets AI assistants control the Unity Editor to build scenes, edit scripts and manage assets. |
| [Seele MCP](https://www.seeles.ai/mcp) | Remote MCP server for creating 3D characters and props from a coding agent. |
| [Meshy MCP](https://github.com/meshy-dev/meshy-mcp-server) | MCP server for agents to create, manage and download Meshy 3D models and textures. |
| [FreeCAD MCP](https://github.com/neka-nat/freecad-mcp) | MCP server to control FreeCAD from MCP clients and create or edit CAD models. |
| [Autodesk Fusion Connector](https://claude.com/marketplace/connectors/autodesk-fusion) | Connector linking Claude to Fusion to create, modify and inspect CAD models. |
| [SketchUp Connector](https://claude.com/marketplace/connectors/sketchup) | Trimble connector that turns a conversation into a 3D model for SketchUp. |
| [Scenario Skills](https://github.com/scenario-labs/skills) | Agent skills that create 3D meshes and other assets through the Scenario MCP server. |
| [Mesh Editor](https://github.com/peer2p/mesheditor) | Free open-source 3D modeling studio with a live MCP server that lets agents drive the viewport |
| [RobotCAD](https://github.com/drfenixion/freecad.robotcad) | FreeCAD robotics workbench with an AI generator and MCP agent that builds ROS2 robot description packages |
| [Tripo Studio MCP](https://github.com/Tripo-Developer/Tripo-Studio-MCP) | Official MCP server and skill that lets agents generate, refine, rig, animate and export Tripo 3D models. |
| [Baku](https://github.com/anomalyco/baku) | Agent-first headless Blender with a warm daemon, CLI and MCP server that lets agents build and render scenes. |
| [rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Free open-source Apache-2.0 MCP server that lets AI agents drive Blender through 21 typed tools, with transactions, undo and fast renders. |
| [BlendRelay MCP](https://github.com/shefq/blendrelay-mcp) | Free open-source Blender AI add-on and MCP server for prompt-based 3D modelling, scene generation, Edit Mode changes, reference images and viewport sketches. |
| [Blender MCP](https://github.com/sandraschi/blender-mcp) | Free open-source headless Blender automation via FastMCP with 48+ tools for mesh, VSE, Grease Pencil, VRM and Gaussian splats, with an optional live bridge and dashboard. |
| [Blender MCP Server](https://github.com/djeada/blender-mcp-server) | Free open-source MIT MCP server that lets an AI assistant model, sculpt, texture, rig, animate and render in Blender through typed tools, with 83 reviewed recipes. |
| [davinci3d](https://github.com/lordamdal/davinci3d) | Free open-source MCP server and Blender add-on for precise measured CAD parts in millimetres, with typed commands, parametric rebuilds and numeric checks before it says done, macOS Apple Silicon only tested so far. |
| [blenderwright](https://github.com/HoldMyBeer-gg/blenderwright) | Free open-source MIT MCP server for Blender with 279 tools across 32 modules for modelling, materials, rendering and more, over a signed local socket, for Blender 5.2 LTS. |
| [Walter](https://github.com/MeebCo/walter-public) | Open-source MIT local-first, voice-first 3D agent body with live MeebMouth lip sync, multi-brain LLM support, and a zero-dependency stdio MCP server (6 tools). Character artwork licensed separately. |

## Text and Image to 3D Generators

| Tool | What it does |
| --- | --- |
| [Meshy](https://www.meshy.ai/) | AI 3D model generator that creates 3D models from text and images. |
| [Seele AI](https://www.seeles.ai/3d-generator) | Generates textured game props and characters from text or images with an adjustable polygon budget. |
| [Tripo](https://www.tripo3d.ai/) | AI 3D model generator that creates 3D models from text and images. |
| [Hyper3D Rodin](https://hyper3d.ai/) | AI 3D model generator that creates detailed 3D assets from text and images. |
| [Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) | Open 3D generation system that turns images and text into textured 3D assets. |
| [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) | Open image-to-3D model that generates textured 3D assets from a single image. |
| [Stable Fast 3D](https://github.com/Stability-AI/stable-fast-3d) | Open model for fast 3D mesh reconstruction from a single image. |
| [Dust](https://huggingface.co/collections/Sandflow/dust) | Open-weight models that write editable 3D objects as Sand3D programs for Blender, from text or images - non-commercial licence. |
| [Modly](https://github.com/lightningpixel/modly) | Free open-source desktop app that turns photos or text prompts into 3D meshes offline on your own GPU, with a CLI for agent-driven generation. |

## Code CAD Libraries Agents Write

| Tool | What it does |
| --- | --- |
| [CadQuery](https://github.com/CadQuery/cadquery) | Python parametric CAD scripting framework that exports STEP, STL and other formats. |
| [build123d](https://github.com/gumyr/build123d) | Python parametric modelling framework for 2D and 3D CAD design. |
| [OpenSCAD](https://github.com/openscad/openscad) | Script-based software for creating solid 3D CAD objects from code. |
| [Arc](https://github.com/Archee-Studio/arc) | Text language for mechanical parts that checks units, fits and rules and exports drawings, STEP and STL, with a CLI and MCP server. |

## Related Lists

- [awesome-ai-game-agents](https://github.com/amardeeplakshkar/awesome-ai-game-agents) - 31 AI game agents that build playable games from a prompt
- [awesome-ai-agents](https://github.com/amardeeplakshkar/awesome-ai-agents) - 52 AI coding agents that plan, build and ship code
- [awesome-claude-code-agent-skills](https://github.com/amardeeplakshkar/awesome-claude-code-agent-skills) - 79 agent skills for Claude Code, Codex and Cursor
- [awesome-agent-browser-tools](https://github.com/amardeeplakshkar/awesome-agent-browser-tools) - 50 browser tools and MCP servers for AI agents
- [awesome-generative-ui-for-agents](https://github.com/amardeeplakshkar/awesome-generative-ui-for-agents) - 27 generative UI tools for AI agents
- [awesome-ai-image-editing-tools](https://github.com/amardeeplakshkar/awesome-ai-image-editing-tools) - 28 AI image editing models and tools
- [awesome-coding-agent-video-tools](https://github.com/amardeeplakshkar/awesome-coding-agent-video-tools) - 67 tools that let coding agents make and edit videos
- [awesome-cursor-coding-plugins](https://github.com/amardeeplakshkar/awesome-cursor-coding-plugins) - 39 Cursor plugins for AI coding agents
- [awesome-remote-coding-agents](https://github.com/amardeeplakshkar/awesome-remote-coding-agents) - 63 tools to control coding agents from your phone
- [awesome-free-ai-tools](https://github.com/amardeeplakshkar/awesome-free-ai-tools) - 67 free AI tools that are not chatbots

## Contributing

Contributions are welcome. Please add one clean line per entry, use a real link that loads, and keep descriptions short. Use hyphen - instead of em dash. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC0-1.0](LICENSE)


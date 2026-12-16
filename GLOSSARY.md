# Glossary

Each entry names a source file. “Words to avoid” lists only wording the source explicitly rules out; when it names none, the entry says so.

## Design systems

### Agent Chat UI
A theme for chat surfaces such as a docked panel, sidebar or popup. It themes a chat framework’s components rather than replacing them.

- Words to avoid: “I” for the assistant’s voice.
- Source: [agent-chat-ui/README.md](agent-chat-ui/README.md)

### Documents
A design system for reports, decks, briefs and reading them on screen. Its building blocks include page furniture, slide masters and screen viewers.

- Words to avoid: “web UI kit” as a description of this system.
- Source: [documents/README.md](documents/README.md)

### Material Agent Chat
A Material 3 design system for a staff tool with an assistant beside data-heavy screens. It combines Material 3 structure with this repository’s palette, type families and icon set.

- Words to avoid: “I” for the assistant’s voice.
- Source: [material-agent-chat/README.md](material-agent-chat/README.md)

### Product UI
A UI system for product dashboards, work queues and public service websites. It expresses its rules through tokens and reusable components.

- Words to avoid: error codes in error and empty-state copy; the source calls for plain language without blame.
- Source: [product-ui/README.md](product-ui/README.md)

### Risk Register UI
A UI system for a risk register workspace, including a register table, guided entry, setup wizard and chat panel. It has three styles and supports left-to-right and right-to-left languages.

- Words to avoid: “I” for the assistant’s voice.
- Source: [risk-register-ui/README.md](risk-register-ui/README.md)

## Shared terms

### Tokens
CSS custom properties hold design values such as colour, type, spacing, radius and motion. In Product UI and Documents, components use named roles rather than palette steps.

- Words to avoid: none specified in the sources.
- Source: [README.md](README.md), [product-ui/README.md](product-ui/README.md), [documents/README.md](documents/README.md)

### Guidelines
Each system’s `guidelines.md` contains visual and content rules; the root README describes these as part of the system’s files.

- Words to avoid: none specified in the source.
- Source: [README.md](README.md)

### Motion
Where included, motion files hold animation hooks or transitions, while token files can define motion values and reduced-motion behavior. The systems describe different motion rules.

- Words to avoid: none specified in the sources.
- Source: [README.md](README.md), [agent-chat-ui/README.md](agent-chat-ui/README.md), [documents/README.md](documents/README.md), [product-ui/README.md](product-ui/README.md)

### Patterns
The patterns file records reusable UX patterns for data-heavy dashboards, including patterns worth reusing and patterns to avoid. The root README describes it as avoiding product and vendor names.

- Words to avoid: product or vendor names.
- Source: [patterns/ux-patterns.md](patterns/ux-patterns.md), [README.md](README.md)

### Preview
Where included, a preview page shows the whole system on one page.

- Words to avoid: none specified in the source.
- Source: [README.md](README.md)

## How the parts relate

The root README describes five systems. Each system’s README explains its purpose and files; tokens provide design values, guidelines explain the rules, and a preview shows a system where one is included. Patterns and decision cards are separate repository resources.

## Open questions

The files do not state whether terms such as “tokens” and “guidelines” have one binding definition across all five systems or are used separately by each system.

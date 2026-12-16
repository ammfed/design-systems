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

- Words to avoid: “redesigned” for the chat framework’s own parts and slots.
- Source: [material-agent-chat/README.md](material-agent-chat/README.md)

### Product UI
A UI system for product dashboards, work queues and public service websites. It expresses its rules through tokens and reusable components.

- Words to avoid: none specified in the source.
- Source: [product-ui/README.md](product-ui/README.md)

### Risk Register UI
A UI system for a risk register workspace, including a register table, guided entry, setup wizard and chat panel. It has three styles and supports left-to-right and right-to-left languages.

- Words to avoid: none specified in the source.
- Source: [risk-register-ui/README.md](risk-register-ui/README.md)

## Shared terms

### Tokens
CSS custom properties hold design values such as colour, type, spacing, radius and motion. Components use named roles rather than palette steps.

- Words to avoid: “palette steps” for component styling.
- Source: [README.md](README.md), [product-ui/README.md](product-ui/README.md)

### Guidelines
Each system’s guidelines file collects its detailed rules, including visual roles, components and states. The exact topics vary by system.

- Words to avoid: none specified in the source.
- Source: [README.md](README.md)

### Motion
Motion files provide animation hooks or transitions where a system includes them; token files hold motion values and reduced-motion behavior. The exact behavior differs between systems.

- Words to avoid: “decorative” motion.
- Source: [README.md](README.md), [agent-chat-ui/README.md](agent-chat-ui/README.md), [documents/README.md](documents/README.md), [product-ui/README.md](product-ui/README.md)

### Patterns
The patterns file records reusable UX patterns for data-heavy dashboards, including patterns worth reusing and patterns to avoid. It presents them independently of any specific product.

- Words to avoid: product or vendor names in the patterns document.
- Source: [patterns/ux-patterns.md](patterns/ux-patterns.md)

### Preview
A system’s preview page shows its tokens and components together; the pages link to stylesheets beside them and fetch nothing else.

- Words to avoid: none specified in the source.
- Source: [README.md](README.md)

## How the parts relate

The root README describes five systems. Each system’s README explains its purpose and files; tokens provide design values, guidelines explain the rules, and a preview shows a system where one is included. Patterns and decision cards are separate repository resources.

## Open questions

The files do not state whether terms such as “tokens” and “guidelines” have one binding definition across all five systems or are used separately by each system.

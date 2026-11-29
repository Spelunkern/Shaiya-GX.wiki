# Game packets

> Generated from Go source by `tools/generate_server_reference.py`; do not edit by hand.

This reference covers **334 GX opcodes** in **15 families**, from login through live world traffic.
Each entry describes the packet’s purpose in GX and links the code for its payload, processing and client behavior. The same numeric opcode can have separate request and response bodies or different meanings in different session phases.

- [Complete numeric index](Server-Opcodes) for lookup by hexadecimal opcode or source name.
- [Wire conventions and session phases](Server-Protocol) for framing, byte order, encryption boundaries and stack-width rules.
- [Shared codec appendix](Server-Codecs) for nested records and shared readers.

## Packet families

| Family | Opcodes |
|---|---:|
| [Characters and account selection](Protocol-Characters) | 13 |
| [Character actions and transport](Protocol-Actions) | 28 |
| [Targets, ground objects and world time](Protocol-Targets) | 12 |
| [Combat, skills and character resources](Protocol-Combat) | 39 |
| [Monsters and NPCs](Protocol-Mobs) | 18 |
| [Shops, storage and blacksmith](Protocol-Services) | 12 |
| [Quest lifecycle](Protocol-Quests) | 8 |
| [Player exchange and personal markets](Protocol-Trade) | 24 |
| [Party, raid and group resources](Protocol-Groups) | 34 |
| [Guilds and guild storage](Protocol-Guilds) | 35 |
| [Chat and legacy administration](Protocol-Chat) | 16 |
| [Relics, friends and PvP rewards](Protocol-Social) | 37 |
| [Item Mall and account points](Protocol-Mall) | 6 |
| [GX protocol extensions](Protocol-Extensions) | 45 |
| [Login and world handshakes](Protocol-Authentication) | 7 |

## Reading an entry

The purpose describes how GX uses the opcode. The endpoint links distinguish request handling, server emission and client processing. Payload excerpts retain branches, repeated rows and delegated parsing. The ordered wire operations provide a quick scan of field names and primitive widths where the source supplies them.

A declared legacy opcode can have no GX endpoint. In that case the entry identifies the declaration and any available compatibility evidence. Consult the linked source for dynamically selected response opcodes and variants.

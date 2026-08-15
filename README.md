![Godot 4 GDScript Pitfalls Banner](banner.png)

# Godot 4 GDScript Pitfalls

**Godot 4 GDScript 开发避坑指南**

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/Kim-FengLei/godot4-gdscript-pitfalls.svg)](https://github.com/Kim-FengLei/godot4-gdscript-pitfalls)

> A field-tested collection of Godot 4 GDScript pitfalls — type traps, API changes, constant renames, syntax gotchas, and debugging tips, distilled from real project development.
>
> 一套经过真实项目检验的 Godot 4 GDScript 避坑合集——类型陷阱、API 变更、常量改名、语法坑与调试技巧。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M13 2 L3 14 h7 l-1 8 10-12 h-7z"/></svg> What Is It

**是什么**

Every wrong example in this guide is a **real compile error** we hit during Godot 4.x development. Every right example is the **fix we shipped**. No theory, no speculation — only pitfalls that actually cost time, and the corrections that actually worked.

- Type system traps (custom classes as `const`, abstract classes, missing types)
- Constant changes between Godot 3 and 4
- API changes (`get_world_3d()`, `Array.pop_front()`)
- Syntax gotchas (indentation, list comprehensions)
- Singleton and static method pitfalls
- Debugging tips and a common-error quick reference
- Version pinning and CI validation guidance

> 指南里的每个错误示例都是我们在 Godot 4.x 开发中真实踩过的编译错误，每个正确示例都是实际生效的修复方案。没有理论空谈，只有真正浪费过时间的坑和真正管用的解法。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 3h18v18H3z"/><path d="M8 8h8M8 12h8M8 16h5"/></svg> What's Inside

**内容一览**

| Section | Topic |
|---|---|
| 0. Version Note | Pin your Godot 4 minor version, avoid version drift |
| 1. Type System Traps | `const` with custom classes, abstract classes, missing types |
| 2. Constant Changes | Label autowrap, BoxContainer alignment, ray query flags |
| 3. API Changes | `get_world_3d()` location, `Array.pop_front()` removal |
| 4. Syntax Gotchas | Tab indentation, list comprehension parser issues |
| 5. Class Names & Singletons | `class_name` on autoloads, type-check alternatives |
| 6. Static Method Calls | Return type pitfalls |
| 7. File Editing Notes | File locking while the editor runs |
| 8. Debugging Tips | Cache clearing, bracket matching, headless CI parse |
| 9. Common Error Quick Reference | Error message → cause → solution |
| 10. Development Checklist | Version pin, named enums, pre-commit checks |

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 2 L11 13"/><path d="M22 2 L15 22 L11 13 L2 9z"/></svg> Quick Start

**怎么用**

1. Read `SKILL.md` — each pitfall has a Wrong / Right pair
2. Bookmark the quick reference table (Section 9) for runtime errors
3. Pin your Godot 4 minor version (Section 0) before starting a migration
4. Run the checklist (Section 10) before every commit
5. Install `SKILL.md` as your agent's skill to keep these lessons in every future Godot task

> 阅读 SKILL.md——每条坑都有错误/正确对照。把速查表（第 9 节）存为运行时错误对照工具。迁移前先锁定 Godot 4 次要版本（第 0 节）。每次提交前过一遍 checklist（第 10 节）。把 SKILL.md 安装为 Agent 技能，让这些经验沉淀到未来的每一次 Godot 开发中。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg> License

MIT © 2026 Fenglei · 风雷益

---

## Contact

Technical exchange: **kimsunjian@vip.qq.com**

> 技术交流：kimsunjian@vip.qq.com

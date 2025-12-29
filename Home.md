# Unity Tips & Tools

<a href="https://wallstop.github.io/unity-tips/"><img src="https://img.shields.io/badge/docs-GitHub%20Pages-blue?style=for-the-badge" alt="Documentation"></a>
<a href="https://github.com/wallstop/unity-tips/wiki"><img src="https://img.shields.io/badge/wiki-GitHub%20Wiki-green?style=for-the-badge" alt="Wiki"></a>

> Battle-tested practices and tools to build better Unity games faster. From beginner to expert.

**[View the full documentation site](https://wallstop.github.io/unity-tips)** - Best viewed on
GitHub Pages with search, dark mode, and organized navigation.

---

> **AI-Assisted Documentation**
>
> This documentation was created with AI assistance. All asset recommendations, tips, and
> architectural patterns are sourced and driven by [wallstop](https://github.com/wallstop) based on
> real-world Unity development experience. AI (Claude) has been used to help generate code samples,
> format documents, create examples, and audit content for accuracy. All content has been reviewed
> for correctness.

---

> **⚠️ PAID ASSETS WARNING**
>
> This repository includes recommendations for 3rd party paid assets (unaffiliated). These assets
> are valuable tools that solve specific problems, but they **cost money** and sometimes have free
> alternatives.
>
> **Do NOT purchase these assets unless:**
>
> - You have personally experienced the problem they solve
> - You have exhausted all free alternatives
> - The time saved justifies the cost for your specific project
>
> Start with the free tools and best practices first. Only invest in paid tools when you hit their
> specific pain points.

---

## 🎯 What Problem Does This Solve?

**The Problem:** Unity is powerful but has hidden pitfalls—`is null` fails silently,
`GetComponent()` in `Update()` kills performance, physics in `Update()` causes jitter, and memory
leaks are easy to create.

**This Repository:**

- **Prevents common bugs** before you write them (lifecycle order, null checks, serialization)
- **Speeds up development** with tools that eliminate recompiles and manual formatting
- **Optimizes performance** from day one with pooling, caching, and allocation tracking
- **Scales with your team** through automation, standards, and architecture patterns

Start with [[Best-Practices|Best Practices]] to avoid 80% of Unity bugs, then add
[[Development-Tooling|Development Tooling]] to automate your workflow.

---

## 🚀 Quick Start

### **New to Unity?** → Start Here (15 min)

1. [[Best-Practices|Best Practices]] – Prevent 80% of bugs (lifecycle, null checks)
2. [[Development-Tooling|Development Tooling]] – Auto-format code, catch allocations

### **2D Game?** → Add Polish (30 min)

1. [[Animancer|Animancer]] – Code-driven animation (no Animator spaghetti)
2. [[Feel|Feel]] – Screen shake, particles, juice
3. [[PrimeTween|PrimeTween]] – Zero-allocation tweens

### **Performance Issues?** → Optimize (1 hour)

1. [[Graphy|Graphy]] – Real-time FPS/memory graphs (FREE)
2. [[Heap-Allocation-Viewer|Heap Allocation Viewer]] – Catch GC spikes in IDE
3. [[Object-Pooling|Object Pooling]] – Eliminate spawn stutters

### **Large Team/Project?** → Scale Up (2 hours)

1. [[Assembly-Definitions|Assembly Definitions]] – Cut compile time by 10-100x
2. [[Development-Tooling|CSharpier + EditorConfig]] – Enforce formatting automatically
3. [[Odin-Inspector|Odin Inspector]] – Serialize dictionaries, powerful editors

---

## 📚 All Tools by Problem

### **Foundation** (Start Here)

| Tool                                                                  | Problem It Solves                             | Cost |
| --------------------------------------------------------------------- | --------------------------------------------- | ---- |
| [[Best-Practices|Best Practices]]                     | Avoid Unity's hidden bugs & pitfalls          | FREE |
| [[CSharpier|CSharpier]]                           | Stop debating code style, auto-format on save | FREE |
| [[EditorConfig|EditorConfig]]                     | Enforce naming conventions across team        | FREE |
| [[Heap-Allocation-Viewer|Heap Allocation Viewer]] | Catch GC allocations before they ship         | FREE |

### **Workflow & Speed**

| Tool                                                          | Problem It Solves                               | Cost   |
| ------------------------------------------------------------- | ----------------------------------------------- | ------ |
| [[Hot-Reload|Hot Reload]]                     | Stop waiting for recompiles (2-3 hrs/day saved) | $10/mo |
| [[Assembly-Definitions|Assembly Definitions]] | Cut compile time by 10-100x                     | FREE   |
| [[NuGet-for-Unity|NuGet For Unity]]       | Use .NET packages in Unity projects             | FREE   |
| [[Unity-Helpers|Unity Helpers]]               | Eliminate boilerplate (auto-wiring, pooling)    | FREE   |

### **Animation & Polish**

| Tool                                      | Problem It Solves                               | Cost |
| ----------------------------------------- | ----------------------------------------------- | ---- |
| [[Animancer|Animancer]]   | Replace Animator Controller spaghetti with code | ~$75 |
| [[PrimeTween|PrimeTween]] | Zero-allocation tweens & sequences              | FREE |
| [[Feel|Feel]]             | Add screen shake, particles, juice fast         | €46  |

### **Performance & Debugging**

| Tool                                                        | Problem It Solves                         | Cost |
| ----------------------------------------------------------- | ----------------------------------------- | ---- |
| [[Graphy|Graphy]]                           | Monitor FPS/memory/audio in real-time     | FREE |
| [[Better-Build-Info|Better Build Info PRO]] | Find what's bloating your build size      | ~$30 |
| [[Asset-Usage-Finder|Asset Usage Finder]]   | See where assets are used before deleting | ~$20 |

### **Architecture & Scale**

| Tool                                                                  | Problem It Solves                                            | Cost |
| --------------------------------------------------------------------- | ------------------------------------------------------------ | ---- |
| [[Event-Systems|Event Systems Comparison]] | ScriptableObject events vs DxMessaging (DxMessaging wins)    | FREE |
| [[DxMessaging|DxMessaging]]                           | Type-safe messaging without memory leaks (superior approach) | FREE |
| [[Odin-Inspector|Odin Inspector]]                               | Serialize dictionaries, custom editors                       | ~$55 |
| [[Input-System|Input System]]                         | Modern input with rebinding support                          | FREE |

## 🎯 Recommended Tool Stacks

Choose based on your target platform and team size:

| Use Case          | Essential Tools                              | Why                                         |
| ----------------- | -------------------------------------------- | ------------------------------------------- |
| **Learning/Solo** | Best Practices + CSharpier + Graphy          | Build solid fundamentals, catch bugs early  |
| **Mobile**        | Add: Heap Allocation Viewer + Object Pooling | Performance is critical on mobile           |
| **2D Game**       | Add: Animancer + Feel + PrimeTween           | Animation control + juice + smooth movement |
| **Large Team**    | Add: EditorConfig + Assembly Definitions     | Enforce standards, manage compile time      |
| **Production**    | Add: Hot Reload + Odin + DxMessaging         | Speed up iteration, scale architecture      |

## 📖 Learning Path

### **Week 1-2: Foundation** (4 hours)

Start here regardless of experience level:

1. [[Lifecycle-Methods|Lifecycle Methods]] – When code runs (15 min)
2. [[Null-Checks|Null Checks]] – Unity's "fake null" (10 min)
3. [[Component-Access|Component Access]] – Cache, don't call repeatedly
   (15 min)
4. [[CSharpier|CSharpier]] – Auto-format on save (10 min)
5. **Practice:** Build a character controller

### **Month 1: Core Patterns** (10 hours)

Add essential Unity patterns:

- [[Coroutines|Coroutines]] – Time-based operations (20 min)
- [[Physics|Physics]] – FixedUpdate and forces (18 min)
- [[Serialization|Serialization]] – Inspector fields (12 min)
- [[Heap-Allocation-Viewer|Heap Allocation Viewer]] – Catch GC spikes (15 min)
- **Practice:** 2D platformer or top-down shooter

### **Month 2-3: Advanced** (20+ hours)

Master architecture and optimization:

- [[Event-Systems|Event Systems]] – ScriptableObject events vs
  DxMessaging (30 min)
- [[ScriptableObjects|ScriptableObjects]] – Data-driven design (25 min)
- [[Object-Pooling|Object Pooling]] – Eliminate spawn lag (18 min)
- [[Assembly-Definitions|Assembly Definitions]] – Slash compile times
- [[Animancer|Animancer]] or [[Odin-Inspector|Odin]] – Based on needs
- **Practice:** Complete game with performance requirements

---

## 🤝 Contributing

Found a mistake or want to add a tool? Open an issue or PR. This is a living document that grows
with Unity's ecosystem.

---

**Ready to start?** → [[Best-Practices|Best Practices Guide]]

**Want automation?** → [[Development-Tooling|Development Tooling]]

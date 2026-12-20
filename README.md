## How do you tell what a program is doing?

I’m interested in how small details in code change a program’s behavior. I built two tools to explore that question, one for comparing Python runs and one for inspecting compiled files.

### [TraceLens](https://github.com/tld09/TraceLens) · Python, TypeScript, React

Why would clearing a shopping cart erase a receipt? In my [checkout example](https://github.com/tld09/TraceLens#why-did-clearing-the-cart-erase-the-receipt), two versions of the code produce identical receipts at first. The [reference graph](https://github.com/tld09/TraceLens/blob/main/docs/images/references.png) reveals that one version shares a list between the cart and the receipt. TraceLens lines up both executions to show where the values first differ.

[Try the debugger](https://github.com/tld09/TraceLens#try-it) · [Design decisions](https://github.com/tld09/TraceLens/blob/main/docs/decisions.md) · [Cross-platform tests](https://github.com/tld09/TraceLens/actions/workflows/test.yml)

### [Binary Atlas](https://github.com/tld09/Binary-Atlas) · C#, .NET, Ghidra

Binary Atlas is a Windows workspace for inspecting programs and firmware without running them. You can follow a string from its file offset to the code that references it, then compare the disassembly with Ghidra’s pseudocode. I included a [searchable guide](https://github.com/tld09/Binary-Atlas/blob/main/Guide.md) for people reading a binary for the first time.

---

**I build tools that make the invisible parts of software visible.**

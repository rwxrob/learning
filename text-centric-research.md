# Text-Centric Development: From Unix Pipes to LLMs

Research notes for a YouTube video. Compiled 2026-12-20.

**Thesis to test:** The Unix/Bell Labs tradition of treating text as the universal
interface (McIlroy, Kernighan, Pike, and others) was ahead of its time, because large
language models depend entirely on words and text.

> Status note: Most of this was gathered through web search summaries, not by reading
> every primary source in full. Anything in quotation marks that is not marked
> "verified" should be checked against the original before it goes on screen.

---

## 1. Talking Points (the summary)

### The hook
- Fifty years ago, a small group at Bell Labs bet that **text** was the right interface
  between programs and between programs and people.
- Today the most capable AI systems in the world read text, write text, and are driven by text.
- Was that a lucky coincidence, or did they see something real?

### The core claims
1. **McIlroy (1978):** programs should handle text streams because text is a universal
   interface. This is the origin of the idea. The famous three-part wording ("do one
   thing well / work together / handle text streams") may be Peter Salus's 1994 summary
   of McIlroy, so credit both carefully.
2. **Kernighan & Pike (1983/84):** small programs connected by pipes beat big programs
   that do everything. The paper "Program Design in the UNIX Environment" and the book
   *The UNIX Programming Environment* made this the mainstream way to think.
3. **Pike's own contribution goes further than "use text."** In "Structural Regular
   Expressions" (1987) he argued Unix tools were too tied to *lines*. His fix was text
   with structure described by regular expressions. That became the `sam` editor.
4. **Acme (Pike, 1994):** a programmer's environment where text is the interface for
   everything: window system, shell, and editor in one. Any text on screen can be
   executed or used as input.
5. **Raymond (*The Art of Unix Programming*):** the Rule of Composition. Programs should
   be designed to connect with other programs, and plain text I/O is what made that work.
6. **Hunt & Thomas (*The Pragmatic Programmer*):** "The Power of Plain Text." Plain text
   lets you work with knowledge by hand or by program, and protects against obsolescence.
7. **Stephenson (1999):** *In the Beginning... Was the Command Line* argued that words
   are the easiest form for computers to handle, and that GUIs bury explicit words
   under visual metaphors.

### The LLM connection
- **Karpathy (Jan 2023):** "The hottest new programming language is English."
- LLMs work in tokens of text. Every tool that already spoke text became usable by
  an AI agent with little or no adaptation: shells, `grep`, `sed`, `awk`, `git`,
  config files, logs, Markdown.
- Tools built around GUIs and binary formats needed new integration work.
- Plain-text formats (Markdown, JSON, YAML, source code) are exactly what these
  models read and write best.

### The honest counterpoints (include these to be credible)
- **Dan Luu:** saying "text" is a universal format is like saying "binary" is a
  universal format. It says little unless the structure is specified.
- **Pike himself** criticized line-oriented text tools. The lesson from his work is
  *structured* text, not just any text.
- **None of these authors were predicting LLMs.** Saying they were "ahead of their time"
  is your interpretation. Frame it as "they were right for reasons that turned out to
  matter even more later."
- **Marcus and others** dispute that programming in English is as simple as the
  Karpathy line suggests.

### Suggested video arc
1. Hook: LLMs only understand text. Where did that come from?
2. 1978: McIlroy and the text stream.
3. 1984: Kernighan & Pike make it a way of working.
4. Pike's twist: structure, `sam`, and Acme.
5. The broader chorus: Raymond, Hunt & Thomas, Stephenson.
6. 2023: Karpathy and the arrival of English as a programming language.
7. Why text-first tools suit AI agents today.
8. Counterarguments: "text" is not magic, structure is.
9. Conclusion: what you want the viewer to take away.

---

## 2. Primary Sources

### Doug McIlroy, Bell System Technical Journal (1978)
- Origin of the text-streams-as-universal-interface idea.
- Later summarized by Peter H. Salus in *A Quarter-Century of Unix* (1994). The
  "Write programs to handle text streams, because that is a universal interface"
  phrasing is commonly attributed through that summary.
- Links:
  - https://cscie2x.dce.harvard.edu/hw/ch01s06.html
  - https://en.wikiquote.org/wiki/Doug_McIlroy
  - https://www.nokia.com/bell-labs/unix-history/philosophy.html

### Kernighan & Pike, "Program Design in the UNIX Environment" (1983/84)
- Sources disagree on the date (1983 vs. October 1984). Verify before citing.
- Argues pipes are a natural outgrowth of I/O redirection, which the shell handles
  uniformly, so each program does not need its own pre- and post-processing.
- Links:
  - https://www.ratfactor.com/papers/unix_prog_design.pdf
  - https://www.freecodecamp.org/news/program-design-in-the-unix-environment-a-summary-cadcb8816dcf/
  - https://collaborate.princeton.edu/en/publications/the-unix-system-program-design-in-the-unix-environment/

### Kernighan & Pike, *The UNIX Programming Environment* (1984)
- Book-length treatment of the same philosophy.
- Link: https://en.wikipedia.org/wiki/The_UNIX_Programming_Environment

### Rob Pike, "Structural Regular Expressions" (EUUG Spring 1987)
- Argues the built-in concept of a line weakens Unix text tools. Proposes regular
  expressions to describe the structure of a file. Realized in the `sam` editor.
- Modern implementations include `sregx` (Go) and `srek`.
- Links:
  - https://plan9.io/sources/contrib/steve/other-docs/struct-regex.pdf
  - https://bangbangcon.recurse.com/blog/62-paper-of-the-week-structural-regular-expressions
  - https://pkg.go.dev/github.com/zyedidia/sregx

### Rob Pike, "Acme: A User Interface for Programmers" (USENIX Winter 1994)
- Described as a hybrid of window system, shell, and editor that gives
  text-oriented applications a clean, expressive, and consistent style of interaction.
- Links:
  - https://usenix.org/legacy/publications/library/proceedings/sf94/full_papers/pike.pdf
  - https://plan9.io/sources/plan9/sys/doc/acme/acme.html
  - https://research.swtch.com/acme (A Tour of Acme)

### Rob Pike, "Systems Software Research is Irrelevant" (2000)
- Context on his views of the field. Not primarily about text, so use sparingly.
- Link: https://inf.ufes.br/~raulh/ufes/teaching/courses/sc/texts/utah200.pdf

---

## 3. Other Voices

### Eric S. Raymond, *The Art of Unix Programming*
- Rule of Composition: design programs to be connected with other programs.
- Free online: https://www.catb.org/esr/writings/taoup/html/
- Summary: https://linfo.org/rule_of_composition.html

### Andrew Hunt & David Thomas, *The Pragmatic Programmer*, Topic 16
- "The Power of Plain Text." Plain text is the best persistent format for knowledge.
  Formats like HTML, JSON, and YAML count as plain text.
- Link: https://www.oreilly.com/library/view/the-pragmatic-programmer/9780135956977/f_0035.xhtml

### Neal Stephenson, *In the Beginning... Was the Command Line* (1999)
- Favors the command line over GUIs. Argues written language is the easiest form
  for computers to handle.
- Links:
  - https://www.mit.edu/~yandros/doc/command.txt
  - https://thesephist.com/posts/stephenson-command-line/

---

## 4. The LLM Side

### Andrej Karpathy, "The hottest new programming language is English"
- Posted on X, 24 January 2023 (confirmed by Quote Investigator).
- He later coined "vibe coding" (early 2025).
- Links:
  - https://quoteinvestigator.com/2024/10/20/hottest-program/
  - https://www.techradar.com/pro/quote-of-the-day-by-openai-co-founder-andrej-karpathy-the-hottest-new-programming-language-is-english-signalling-the-shift-to-natural-language-dominance-in-the-ai-era

### Critique
- Gary Marcus: https://garymarcus.substack.com/p/the-hottest-new-programming-language

---

## 5. Counterarguments

- **Dan Luu, "CLI complexity":** "text" as a universal format is as vague as "binary"
  as a universal format. https://danluu.com/cli-complexity/
- **Brian Cantrill,** on Pike's systems research essay (different topic, but useful if
  you cover Pike's broader positions): https://bcantrill.dtrace.org/2004/07/13/whither-systems-research/

---

## 6. Things to Verify Before Publishing

- [ ] Exact wording and date of McIlroy's 1978 passage (read the BSTJ original).
- [ ] Whether the three-part "do one thing / compose / text streams" wording is McIlroy's or Salus's.
- [ ] Date of "Program Design in the UNIX Environment" (1983 vs. 1984).
- [ ] Any direct Pike quote you plan to show on screen. This research found few
      direct quotes from Pike himself saying "everything should be text." His case is
      made through his tools (`sam`, Acme, Plan 9) and papers, so say that plainly.
- [ ] Plan 9 "everything is a file" and UTF-8 history (not yet researched; would
      strengthen the Pike section).
- [ ] Any claim that LLM agents work better with text tools. This is a reasonable
      inference but this research did not find a benchmark, so present it as opinion
      or find evidence.

## 7. Gaps in This Research

- No direct, verified Pike quotation about text-centrism. Be careful not to put
  words in his mouth.
- Secondary summaries were used in several places.
- Not yet covered: Plan 9 papers, UTF-8 (Pike & Thompson), Go's `gofmt`, Pike's
  talks and interviews, modern writing on LLM agents and the shell.

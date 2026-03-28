# libra-core

Open-source LaTeX document generation engine. Give it content + a document type, and it produces a professionally formatted PDF — powered by LaTeX templates, any LLM, and a compilation feedback loop.

## Why

LLMs are terrible at writing LaTeX from scratch. They hallucinate packages, break nesting, forget braces. But give them a **working template** as context and they produce clean output — even cheap models. libra-core turns document generation from a hard generation problem into an easy retrieval + adaptation problem.

## How it works

```
Content + document type
  → Template retrieved from registry
  → LLM adapts template with your content
  → pdflatex compiles → PDF
  → If compilation fails → error fed back to LLM → retry
  → Success
```

## Quick start

```bash
npm install @libra/core
```

```typescript
import { TexRAG, GroqAdapter } from '@libra/core';

const engine = new TexRAG({
  llm: new GroqAdapter({ apiKey: process.env.GROQ_API_KEY }),
  templatesDir: './templates',
  outputDir: './output',
});

const result = await engine.generate({
  extractedText: 'Newton\'s Laws of Motion...',
  formData: {
    title: 'Physics Unit Test',
    subject: 'Physics',
    className: 'Class 9',
    topic: 'Forces and Motion',
    dueDate: '',
    additionalInstructions: '',
    questionTypes: [
      { id: '1', type: 'mcq', label: 'MCQs', numberOfQuestions: 5, marksPerQuestion: 1 },
      { id: '2', type: 'short', label: 'Short Answers', numberOfQuestions: 3, marksPerQuestion: 2 },
    ],
  },
}, 'doc-001');

// result.pdfPath  → path to generated PDF
// result.latex    → the LaTeX source
// result.sections → structured question data
```

## Requirements

- **Node.js** 18+
- **pdflatex** (TeX Live) installed on your system
- An LLM API key (Groq, OpenAI, Anthropic, or any provider)

### Install TeX Live

```bash
# Ubuntu/Debian
sudo apt install texlive-base texlive-latex-extra texlive-fonts-recommended

# macOS
brew install --cask mactex-no-gui

# Windows
# Install MiKTeX from https://miktex.org/
```

## Model-agnostic

libra-core works with any LLM. Implement the `LLMAdapter` interface:

```typescript
import type { LLMAdapter } from '@libra/core';

class MyAdapter implements LLMAdapter {
  async generateJSON(prompt: string): Promise<string> {
    // Call your LLM, return JSON string
  }
  async generateText(prompt: string, temperature?: number): Promise<string> {
    // Call your LLM, return text
  }
}
```

Built-in adapters:
- `GroqAdapter` — Groq API (LLaMA models, fast inference)

## Templates

Templates live in directories with a `template.tex` and `meta.json`:

```
templates/
  questionpaper/
    template.tex    # LaTeX source with macros
    meta.json       # { name, type, tags, description, fields, packages }
  icse-english-literature/
    template.tex
    meta.json
  community/        # Community-contributed templates
    ...
```

### Contributing templates

1. Create a directory under `templates/`
2. Add your `template.tex` (must compile standalone with pdflatex)
3. Add `meta.json` with metadata
4. Submit a PR — CI will verify it compiles

## API

### `TexRAG`

```typescript
const engine = new TexRAG({ llm, templatesDir, outputDir });

// High-level: content → PDF
await engine.generate(input, documentId);

// Low-level
engine.validate(texString);      // Pre-compilation validation
engine.autoFix(texString);       // Deterministic auto-fix
await engine.compile(tex, id);   // Compile to PDF
engine.templates.list();         // List available templates
engine.templates.get('name');    // Get template source + meta
```

### Types

```typescript
import type {
  LLMAdapter,
  GenerateInput,
  GenerateResult,
  TemplateMeta,
  TemplateInfo,
  ValidationResult,
  QuestionSection,
  Question,
} from '@libra/core';
```

## Roadmap

- [ ] RAG layer — vector similarity search over templates
- [ ] Compilation memory — learn from successes/failures
- [ ] CLI tool — `libra-core generate --type resume --input content.yaml`
- [ ] More document types — resumes, research papers, invoices, theses, Beamer slides
- [ ] More LLM adapters — OpenAI, Anthropic, Ollama

## License

MIT

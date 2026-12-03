### Raphael — AI engineering × finance

Engineering student at **Centrale Lille**, also studying applied economics at **Paris Dauphine-PSL**.
I build AI systems for finance, and I treat model output as something to **measure, not trust**:
figures traced to their source page, pipelines scored on an evaluation set, answers costed.

Looking for a gap-year internship (**Sept 2027 – Aug 2028**) in markets, forward-deployed engineering
or AI applied to finance.

#### Featured work

| Project | What it shows |
|---|---|
| [**finrag**](https://github.com/rapha55555-gif/finrag) | RAG over CAC 40 annual reports. Answers cite the exact page (Claude API native citations), say *"not in the report"* instead of guessing, and are scored by a deterministic eval harness: accuracy, hallucination rate, citation accuracy, cost, latency |
| [**obsidian-agent-vault**](https://github.com/rapha55555-gif/obsidian-agent-vault) | Five specialised LLM agents maintain a project's decisions and hypotheses under human approval, with a tested Python audit of the governance rules |
| [**pokemon-card-detector**](https://github.com/rapha55555-gif/pokemon-card-detector) | Counterfeit detection by transfer learning (EfficientNet-B0) in both Keras and PyTorch, with Grad-CAM explainability |
| [**calqueai**](https://github.com/rapha55555-gif/calqueai) | Full-stack SaaS on the Anthropic API: Next.js, Supabase auth, Stripe billing, unit and integration tests |

#### How I work with AI

- **Evaluate before trusting.** Deterministic graders, unanswerable questions to measure hallucinations,
  hand-checked ground truth. A demo that works once is not a result.
- **Ground every claim.** Retrieval with page-level citations; the model abstains when the source is silent.
- **Pick the model for the job.** Frontier models where quality matters, local models (Ollama) where cost
  or privacy matters, with cost per answer tracked so the trade-off is explicit.
- **Ship with coding agents, keep the engineering.** I build with Claude Code and Codex
  (sub-agents, skills, MCP) and keep tests and CI on what ships.

#### Stack

Python · PyTorch · Keras · Claude API · Ollama · RAG · NumPy · SQL · TypeScript / Next.js · Supabase · Git · GitHub Actions

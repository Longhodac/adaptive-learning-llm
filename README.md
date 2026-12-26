# Fine-Tuned LLM for Adaptive Learning

**Project 2 of 3 · Long HoDac**

**User problem** — Can someone explain this at my level and check my understanding?

**Engineering focus** — Dataset creation, fine-tuning and evaluation

**Status** — Planning. Nothing here is built yet.

Train and evaluate the model that turns a source passage into a lesson and quiz at the learner’s level.

**Stack** — Python, PyTorch, Hugging Face Transformers, Datasets, PEFT, QLoRA and TRL.

## Build

1. Establish a baseline by prompting a small open-weight instruction model with a source passage, learner level and recent quiz mistakes. Request a lesson, example, quiz, answer, rationale and source ID.
2. Prepare training examples from permitted source material. Generate beginner and advanced versions, check that each answer follows from the evidence and manually audit a sample. Split by source document before creating variants.
3. Run supervised fine-tuning (SFT) with QLoRA adapters. Teach the model how to explain concepts and adjust difficulty. Supply recent facts from retrieved sources at generation time.
4. Collect preference pairs for the same prompt. Favor clear, supported explanations over plausible answers with unsupported claims. Try direct preference optimization (DPO) only after the SFT baseline works.
5. Reject malformed quizzes, missing citations and questions with multiple defensible answers. Return the source passage when evidence is insufficient.

## Evaluate

Run the prompted model, SFT model and optional SFT + DPO model on identical unseen sources. Hold the retrieved context and generation settings constant. Blind reviewers to the model name.

- **Factual support** — Share of reviewed factual claims supported by the cited passage.
- **Quiz validity** — Share of questions with one correct, evidence-backed answer and a matching rationale.
- **Teaching quality** — Reviewer preference for clarity, useful examples and appropriate difficulty.
- **Learning outcome** — Compare delayed quiz results when enough real sessions exist. Keep this separate from model quality.

**Demo milestone** — Give the same technical article to a beginner and an experienced reader. Show how the lesson changes after a wrong answer and compare the result with the original prompted model.

## How it connects to the other projects

- [Project 1: Personalized Technology Recommendation System](https://github.com/Longhodac/tech-recommendation-system)
- [Project 3: GPU-Accelerated LLM Inference Engine](https://github.com/Longhodac/llm-inference-engine)

~~~text
Official docs, GitHub releases, arXiv, blogs and RSS
                      |
          Ingest, deduplicate and version
                      |
           PostgreSQL + source passages
                /                 \
        Project 1              Project 2
     Retrieve and rank       Train lesson model
             |                     |
             |                 Project 3
             |              Serve lesson model
             |                     |
             +---- FastAPI + cached cards
                         |
                 Next.js mobile app
                         |
              Saves, skips, quiz results
                         |
              Ranking and difficulty updates
~~~

**Needs** — Source passages, learner level and recent quiz mistakes from Project 1.

**Provides** — A versioned model and adapter for Project 3 to serve, plus the quality checks Project 3 reruns after quantization.

**Starting on its own** — Use a small set of permitted articles saved by hand, with made-up learner levels and quiz mistakes. Learning outcomes have to wait for real sessions in Project 1.

## API

This project defines what a generated lesson contains. Project 1’s API returns it and Project 3 generates it.

| Endpoint | Responsibility |
| --- | --- |
| POST /lessons | Return a cached lesson or enqueue generation |

## Build order

- [ ] **Adaptive lessons** — Add source-grounded generation, review examples, train QLoRA adapters and compare against the prompted baseline.
- [ ] **Portfolio** — Record one end-to-end demo. Publish a reproducible benchmark, limitations and one experiment that failed for each project.

## Budget

Start locally with a single API and PostgreSQL. Use prepared cards while developing the UI. Run training and GPU benchmarks in short sessions on available hardware or an approved university GPU allocation. Hosted notebooks may have usage limits. Continuous GPU hosting is optional and may cost money.

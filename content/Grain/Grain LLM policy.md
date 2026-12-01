---
publish: "true"
Author: Spotandjake
---
> A prototype grain llm policy, following my opinions and general thoughts on tooling and generative ai.

# LLM Usage Policy

Grain permits the use of generative AI (AI) as a development tool. We recognize that these tools are becoming commonplace in people's workflows and can improve developer productivity, particularly in areas such as documentation, debugging, research, testing, and code generation.

However, AI use must not replace developer understanding, engineering judgment, or contributor responsibility.

The following requirements apply to all contributions to the Grain org.

### 1. Agent-driven development

Direct agent driven programming is not permitted within the main Grain compiler repository. 

Agent driven programming may be used when working with our direct dependencies, but must be approached with proper care, guidance, and oversight.

AI may be used interactively as a development assistant, but developers must remain actively involved in the implementation, review, and validation of all changes.

### 2. Human-driven communication

All project communication must remain primarily human driven.

This includes pull requests, issues, code reviews, commit messages, and other project discussions.

AI generated communication should not replace meaningful developer participation or the presentation of original ideas. We expect project communication to primarily reflect the contributor's own thinking, reasoning, and understanding.

### 3. Developer understanding and licensing

Contributors are responsible for understanding every change they submit, regardless of whether AI was involved in producing it.

All contributions must comply with Grain's existing licensing requirements and applicable third party licensing restrictions.

Using AI does not exempt contributors from these responsibilities.

### 4. Disclosure and provenance

Any use of AI in producing a contribution must be disclosed in the associated pull request.

Contributors should provide as much relevant information as reasonably possible, including:
- Which models and tools were used.
- What tasks they were used for.
- Which portions of the contribution were substantially generated or modified with AI assistance.
- Relevant conversation logs, prompts, or other provenance information where available.

This information should allow maintainers to understand how a contribution was produced and help establish its provenance both during review and in the future during audits.

### 5. Engineering standards

AI assisted contributions must meet the same engineering standards as any other contribution.

In particular:
- Correctness must be demonstrated through appropriate testing and validation.
- Changes must be appropriately scoped and localized.
- New abstractions must be justified and thoughtfully designed.
- Existing project conventions and architectural decisions must be respected.
- Contributors must be able to independently explain and defend their implementation decisions.

AI assistance does not lower the bar for code quality, reviewability, or maintainability. If anything, it warrants greater scrutiny. Contributions involving substantial AI-generated code may be subject to a higher standard of demonstrated understanding and correctness, and are more likely to be rejected when contributors cannot adequately explain, justify, or validate their implementations.

The use of AI is not itself grounds for rejection, but neither should it be grounds for leniency.

### 6. Human code review

All contributions must receive at least one complete, human driven review before merging and must be reviewed by the contributor before submission. Larger contributions, particularly those involving substantial agent assisted development, should receive at least two independent human reviews.

Reviewers are expected to independently understand the changes they approve and take responsibility for their review. AI assisted review must not be used as a substitute for human review or as a means of delegating review responsibilities to an AI.

### 7. Stewardship of Grain

Grain is a hobby project that we build because we enjoy building it. Over time, we have developed a well organized and thoughtfully designed codebase, and we expect contributions to preserve and build upon that work.

While AI can be a useful tool for accelerating development, we consider the code itself to be part of the product, not merely an artifact whose sole purpose is to produce behavior.

We value readable, maintainable, and thoughtfully designed implementations. Functional correctness alone is not sufficient justification for a contribution. We expect contributors to consider the broader implications of their changes, including their impact on the architecture, consistency, and long-term maintainability of the project.

Ultimately, we want to continue building software that we enjoy working on, understanding, and maintaining.
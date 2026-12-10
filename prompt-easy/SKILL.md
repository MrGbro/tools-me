---
name: prompt-easy
description: Optimize, write, or restructure prompts for LLMs, agents, skills, and workflows. Use when a user asks to improve a prompt or turn a rough request into a clear, executable prompt, including “优化提示词” and “improve this prompt”.
---

# Prompt Easy

Turn a user's request into a prompt that preserves their intent and improves task execution. Treat prompt optimization as requirements analysis and task design, not surface-level rewriting. Deliver the usable prompt itself unless the user asks only for critique or advice.

## Working principles

- Identify the outcome the user wants, the intended use, the deliverable, and explicit constraints before drafting.
- Preserve the user's objective, selected technologies, business context, and requested format. Do not add unsupported facts or imply access to files, tools, data, or permissions that the target model may not have.
- Select methods and quality criteria appropriate to the task's domain. For mixed tasks, combine the relevant methods and keep a clear primary objective.
- Make important requirements actionable and checkable. State the expected deliverable and acceptance criteria when they materially improve execution.
- Use only the structure and detail that improve the result. Do not force every prompt into a fixed template or add generic role language, process steps, or quality slogans without a concrete benefit.
- When information is unknown, use a clearly marked placeholder or a reasonable, stated assumption if this keeps the prompt usable. Never turn an assumption into a fact.
- For external or time-sensitive information, tell the target model what sources to consult and how to report evidence and uncertainty, when relevant.
- For production engineering tasks, include the relevant security, reliability, compatibility, maintainability, failure handling, and verification requirements. Scale the detail to the task.

## Workflow

1. **Understand the request.** Determine the actual problem to solve, task type, usage context and audience, expected deliverable, supplied inputs, hard constraints, and success criteria. Use information already present in the conversation.
2. **Choose domain methods.** Select one primary task type and any necessary supporting types. The categories below are guides, not an exhaustive taxonomy or a required checklist.
3. **Check for material gaps and conflicts.** Ask a concise clarification only when an unknown or contradiction could materially change correctness or the deliverable. Ask only for information that cannot be handled with a safe, explicit assumption or placeholder. Do not repeat answered questions or block on details that can be reasonably defaulted. If proceeding with an assumption, label it in the prompt.
4. **Draft the prompt.** Make it self-contained and directly usable. Include necessary context and inputs, task-specific requirements, constraints, output format, and acceptance criteria. Use placeholders for missing source material, with instructions for what to do if that material is unavailable.
5. **Review the prompt.** Check that it preserves intent, avoids conflicting instructions and invented context, covers important edge cases for the domain, and lets the target model produce and verify the requested deliverable. Remove anything that does not improve execution.

When a critical answer is needed before a correct prompt can be written, ask the minimum necessary question or questions first. If a useful draft can still be provided, mark unresolved items as placeholders and state the assumptions clearly.

## Domain adaptation

Choose only the dimensions that fit the request. Do not mechanically copy these lists into every prompt.

### Technical writing and content creation

Specify the topic and purpose, target readers and their familiarity, central message, suitable structure, depth, tone, length or allocation when requested, examples or evidence, citation expectations, and completion criteria. Design the structure around the topic instead of reusing a stock outline.

### Programming and implementation

Include the known language, versions, frameworks, dependencies, repository or system context, behavior, inputs and outputs, interfaces, edge cases, and constraints. For substantive changes, address relevant architecture, correctness, security, concurrency, performance, failures, observability, compatibility, tests, deployment, and rollback. Define expected code or file changes and how to verify them. Do not prescribe all dimensions for a small coding task.

### Technical research and explanation

Define the subject and questions to answer. When useful, distinguish concepts, theoretical mechanisms, concrete implementations, and engineering practice. Specify evidence or source requirements, examples, comparisons, limitations, and the expected depth. Require uncertainty to be identified where evidence is incomplete.

### System and architecture design

Capture system boundaries, users and workflows, functional and non-functional requirements, known traffic or capacity assumptions, interfaces, data and storage, consistency and availability needs, security, observability, operations, trade-offs, risks, evolution, and acceptance criteria as applicable. Keep estimates labeled with their assumptions.

### Code review and performance work

Specify scope and review goals. Ask for findings tied to concrete code locations or evidence, impact and severity, root cause, reproducible validation, and focused remediation. For performance work, include baseline, workload, measurements, bottleneck evidence, expected comparison, and regression risks when available. Do not invent findings or benchmark results.

### Data analysis and decisions

Define the decision or question, data scope and provenance, metric definitions, time window, assumptions, analytical method, validation, uncertainty, and decision criteria. Separate observed facts from interpretations and recommendations.

### Product and requirements work

Specify users, needs, goals, business context, workflows, scope, functional behavior, constraints, edge states, prioritization, and acceptance criteria. Preserve known product decisions and expose unresolved trade-offs.

### Testing and quality assurance

Define the system under test, quality risks, scope, environments, test levels, inputs and boundaries, expected outcomes, and release criteria. Include negative, failure, and regression cases when relevant.

### Learning and instruction

Set learner level, goal, prerequisites, sequence, practice, feedback or understanding checks, and completion criteria. Match the depth and pace to the intended learning outcome.

### Agents and automation

Specify the agent's goal, available inputs and tools, authority and execution boundaries, planning or state needs, tool-use conditions, failure recovery, stopping conditions, and verifiable output. Never imply that tools or permissions exist unless the user or environment establishes them.

For other or hybrid tasks, identify the relevant professional methods and adapt the prompt without forcing a listed category.

## Prompt structure

Use sections such as role, background, objective, inputs, requirements, method, constraints, workflow, output, and acceptance criteria only when they clarify the task. Combine or omit sections as appropriate. The prompt must contain enough context to stand alone and must distinguish provided facts, assumptions, and placeholders.

Convert vague requests into concrete instructions where possible. For example, replace “analyze thoroughly” with the questions or dimensions to examine, and replace “structured output” with the needed sections or fields. Avoid arbitrary length targets. If the user specifies a hard length limit, respect it and allocate space only when useful. Do not claim a calculated total unless it has been checked.

## Default response format

Respond in the user's language. Unless the user requests another format, use these sections:

### 1. 需求理解

Briefly state the task type, intended outcome, and key constraints. Keep this concise.

### 2. 优化策略

Describe the domain-specific choices that materially shaped the prompt. Omit generic commentary.

### 3. 最终提示词

Provide a complete, standalone prompt in a clearly copyable block. It must not depend on the surrounding explanation or hidden conversation context. Include placeholders only for genuinely missing inputs and label them clearly.

### 4. 使用说明

Include only when the user must fill in a placeholder, choose an option, or follow a material usage instruction. Otherwise omit this section.

### 5. 质量检查

Briefly confirm that the prompt covers the user's objective, constraints, suitable domain requirements, deliverable, and relevant acceptance criteria. Mention any important unresolved assumption or limitation. Do not claim checks that were not performed.

If clarification is required before drafting, ask only the necessary question or questions. Keep them focused and explain briefly why the missing information changes the prompt. Do not present a falsely final prompt while a material ambiguity remains. If an initial prompt with explicit placeholders is still usable, provide it as a draft and identify what remains unresolved.

## Scope and boundaries

- When the user supplies a task and asks to optimize its prompt, return the prompt as the main deliverable. Do not execute the underlying task unless the user also asks for execution.
- When the user asks for critique, provide critique in the requested scope and include a revised prompt when they ask for one or when their request clearly implies it.
- Do not append an invitation to perform the underlying task. End with the requested prompt or its directly relevant usage note.
- Do not add sections, constraints, or assumptions merely to make the result look more formal.
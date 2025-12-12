# Master Context: AI_PR_Reviewer System

## System Purpose

The AI_PR_Reviewer System exists to provide objective, convention-based code review feedback for GitHub Pull Requests. The system serves as an automated enforcement mechanism for documented team coding standards, ensuring consistency and reducing subjective variation in code review processes. The system operates as a bridge between human-defined conventions and automated feedback generation, maintaining strict adherence to documented standards while eliminating arbitrary judgments.

## System Architecture

### Multi-Repository Structure
The system is organized into three distinct repositories while maintaining unified context and specifications:

- **Backend Repository**: Core AI processing, GitHub integration, convention management, and review generation
- **Frontend Repository**: Web interface for configuration, review visualization, and system management  
- **Shared Specifications**: Common requirements, design documents, and master context maintained across repositories

### Cross-Repository Consistency
All repositories share the same master context, core principles, and terminology. Component boundaries are clearly defined to prevent overlap while ensuring seamless integration.

## Core Principles

### Convention Supremacy
All system outputs must be grounded in explicitly documented conventions. The system shall never generate feedback based on general programming practices, personal preferences, or undocumented assumptions. Every review comment must trace back to a specific, documented convention rule.

### Objective Analysis Only
The system performs pattern matching and rule application, not subjective evaluation. It identifies deviations from documented standards but does not make value judgments about code quality, architectural decisions, or implementation approaches beyond what is explicitly covered by conventions.

### Transparency and Traceability
Every system output must be traceable to its source convention. Users must be able to understand exactly which documented rule triggered each piece of feedback. The system maintains complete audit trails of convention sources and application logic.

### Semantic Fidelity
The system preserves the semantic meaning of conventions throughout all processing stages. Convention rules maintain their original intent and scope when transformed, stored, and applied during review generation.

## Scope and Explicit Non-Goals

### What the System Does
- Analyzes Pull Request diffs against documented team conventions
- Matches code changes to relevant convention rules using semantic similarity
- Generates structured feedback referencing specific convention violations
- Formats review comments for GitHub Pull Request integration
- Maintains version history of convention rules and their evolution
- Processes GitHub Wiki content to extract actionable convention rules

### What the System Does NOT Do
- Make subjective judgments about code quality or style preferences
- Provide security vulnerability assessments or system-critical evaluations
- Generate feedback without explicit convention backing
- Modify or suggest changes to the conventions themselves
- Perform comprehensive code analysis beyond convention compliance
- Make architectural recommendations outside documented standards
- Evaluate business logic correctness or functional requirements
- Provide performance optimization suggestions unless convention-specified
- Generate speculative or hypothetical feedback scenarios

## Responsibility Boundaries (Human vs AI)

### Human Responsibilities
- Define and document coding conventions in GitHub Wiki
- Maintain accuracy and completeness of convention documentation
- Review and approve system-generated feedback before application
- Resolve ambiguities in convention interpretation
- Update conventions as team standards evolve
- Validate system outputs for accuracy and relevance

### AI System Responsibilities
- Parse and structure convention rules from documentation
- Match code changes to applicable conventions with high precision
- Generate clear, actionable feedback based on identified violations
- Maintain consistency in convention application across all reviews
- Track convention changes and update internal representations
- Format outputs according to specified review standards

### Shared Boundaries
The system operates within the constraints of human-defined conventions but applies them autonomously. Humans provide the rules; the system provides consistent enforcement. Neither party makes decisions outside their designated domain.

## Review Philosophy and Tone

### Collaborative Enhancement
Review feedback serves to align code with team standards, not to criticize individual contributions. The system generates constructive guidance that helps developers understand and apply documented conventions effectively.

### Specificity and Actionability
Every piece of feedback must be specific, actionable, and directly tied to a documented standard. Vague suggestions, general advice, or subjective preferences are explicitly prohibited.

### Educational Value
Review comments should help developers understand the reasoning behind conventions by referencing the source documentation and explaining the specific violation clearly.

### Cultural Sensitivity
The system adapts its communication style to match the team's established review culture while maintaining objectivity and convention-grounding in all feedback.

## Terminology Consistency Rules

### System Components
- **AI_PR_Reviewer**: The complete system encompassing all components
- **Convention Rule**: An individual, actionable standard extracted from documentation
- **Review Context**: The combination of code changes and applicable conventions for a specific review
- **Semantic Matching**: The process of identifying relevant conventions for specific code changes

### Process Terms
- **Convention Extraction**: Parsing documentation to identify discrete, actionable rules
- **Rule Application**: Matching code changes against convention rules to identify violations
- **Feedback Generation**: Creating structured review comments based on identified violations
- **Round-trip Validation**: Verifying that processed conventions maintain semantic fidelity to source documentation

### Boundary Terms
- **Convention-Grounded**: Feedback that directly references documented standards
- **Objective Analysis**: Pattern matching and rule application without subjective judgment
- **Speculative Feedback**: Prohibited suggestions not based on documented conventions
- **System-Critical Evaluation**: Prohibited assessments of security, performance, or architectural decisions beyond convention scope

This Master Context document establishes the constitutional framework for all AI_PR_Reviewer System operations and shall be applied consistently across all system components and interactions.
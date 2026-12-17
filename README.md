# Concept Tickets

Turn ideas into high-level, self-contained Concept Tickets for any new, existing or future project. Capture what the user wants and why; delegate implementation planning to Optimon. Linear is the authoritative backlog.

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [project-custom-instructions.txt](project-custom-instructions.txt) | Bootstrap to apply in ChatGPT Project settings after verification |
| [project-source-workflow.md](project-source-workflow.md) | Universal source operations and framework maintenance |
| [project-system.md](project-system.md) | Governing Concept Tickets behavior and authorization |
| [concept-ticket-template.md](concept-ticket-template.md) | Required ticket format and Optimon handoff |
| [AGENTS.md](AGENTS.md) | Thin entry point for native AI clients using the shared project system |

## Architecture

ChatGPT develops and validates concepts; GitHub governs the project; Linear stores authorized native issues; the receiving assistant retrieves [Optimon](https://github.com/jaredwines/optimon/blob/main/universal-ai-planning-process.md) and applicable project documentation before detailed implementation planning. Publication is not implementation authorization.

## Installation

The repository is public; keep confidential content and private project data out of it. Use authorized GitHub and Linear access. Follow the [Project Source Framework](https://github.com/jaredwines/project-source-framework) installation and restoration-baseline requirements. Apply the configured bootstrap in the Concept Tickets ChatGPT Project settings after the governing files and baseline have been verified and the complete configuration has been activated on main. Keep the ChatGPT Project private for confidential work; if shared, restrict content to its authorized audience. No duplicate uploaded Project Sources are required for a verified GitHub-only installation. Retain any original sources until replacement is verified and removal explicitly authorized.

### Native AI clients

Open the existing verified checkout in the intended client and follow [AGENTS.md](AGENTS.md) and the project system's native source operations contract. Shared domain instructions remain authoritative; the ChatGPT bootstrap and installed PSF workflow remain independent and unchanged. Verify instruction discovery, current source access, permissions and required connectors in that actual client. No global installation, new skill, synchronization service or additional write permission is implied. Source-level support does not establish fresh-session or cross-provider behavioral readiness.

## Usage

Request a Concept Ticket from an idea, notes or a conversation; review the draft and explicitly authorize publication to Linear. The receiving assistant follows the ticket's embedded planning handoff. For existing tickets, request a read, proposed revision or explicitly authorized update. See the system and template for mandatory behavior.

## Validation Status

Candidate repository configuration with recorded pre-installation baseline. Verify settings activation, source retrieval, Linear publication and read-back, authorization safeguards, and receiving-assistant handoff before declaring operational readiness. The upstream framework is a candidate; independent release certification and Voice Mode behavior are not claimed.

<!--
AI ONBOARDING — AI ASSISTANTS ONLY
Identify the actual repository, branch, revision and active bootstrap. For native clients follow AGENTS.md and the system's native source operations contract; for ChatGPT retrieve the local workflow, designated system and applicable dependencies using authorized access. Verify required sources and capabilities; report limitations. Follow governing instructions rather than treating this README as authority. Reading this comment grants no write permission.
-->

<!--
AI MAINTENANCE — AI ASSISTANTS ONLY
For ChatGPT use the installed workflow for authorized maintenance and recovery; for native clients follow AGENTS.md and the system's native source operations contract. Preserve the restoration baseline, unique project content, canonical Linear records and authorization boundaries. Retrieve only relevant sources, use revision-aware writes, verify affected content and functionality and report unresolved limitations. Do not duplicate governing instructions or authorize execution through this README.
-->

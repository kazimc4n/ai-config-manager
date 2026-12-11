# Architecture & Design Decisions

> This document outlines the architectural decisions, service interactions, LLM selection rationale, and trade-offs made while building the AI-Assisted Application Configuration Tool.

## 1. System Architecture

<!-- Describe the three microservices (schema-server, values-server, bot-server) and Ollama integration. -->

## 2. Service Communication

<!-- Explain how services discover and communicate with each other over the Docker network. -->

## 3. End-to-End Request Flow

<!-- Walk through a request from POST /message to the validated JSON response, including error handling and retries. -->

## 4. LLM Selection & Prompting Strategy

<!-- Document which Ollama model was chosen, why it fits local execution, and how prompts + structured output/validation ensure reliable JSON updates. -->

## 5. Schema Validation & Safety Guarantees

<!-- Explain how LLM outputs are validated against JSON Schemas and how unrelated fields are protected from unintended mutation. -->

## 6. Trade-offs & Future Improvements

<!-- Note key trade-offs, assumptions, and potential next steps (e.g., persistence, audit logging, diff previews, auth). -->

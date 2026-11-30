# PIGSP — Atlantis Project Management Platform

PIGSP (Plataforma Integral de Gestión y Seguimiento de Proyectos) supports the lifecycle of entrepreneurial projects at Atlantis: applications, evaluation, pre-incubation, incubation, and graduation.

**My role:** Current developer and contributor, working on an existing platform originally developed by Bautista Sobenko. I develop features, maintain workflows, investigate bugs, and support release validation in coordination with the server administrator.

**Stack:** PHP 8.3, Laravel 11, Livewire 3 Volt, MySQL, Tailwind CSS, Mary UI, DaisyUI, and Pest.

This repository is a public portfolio case study. The application source repository is private; this repository contains documentation only.

## Product context

Entrepreneurs submit projects and supporting documents. Staff manage calls for applications, evaluate submissions, assign responsibilities, and track project progress. Different roles need access to the appropriate records and actions throughout that lifecycle.

```mermaid
flowchart LR
    A[Application] --> B[Evaluation]
    B --> C[Pre-incubation]
    C --> D[Incubation]
    D --> E[Graduation]
```

## My contributions

### Application and evaluation workflows

I have worked on application editing, document previews and access, project information, and navigation between project records and their related applications. These changes help staff and applicants work with the same project information across different stages.

### Historical project imports

Existing project records needed to coexist with historical information without overwriting recent work or creating duplicates. I implemented import services and an administrative workflow with dry-run previews, conflict detection, database transactions, audit records, and repeat-run protection.

The approach separates checking a proposed import from applying it. Conflicts stop the operation before partial changes are committed, and regression tests exercise rollback and retry behavior. The administrative workflow lets authorized staff manage historical loads separately from application deployment.

### Access control and maintenance

I have worked on role switching, assignment-based access, document authorization, password recovery, and navigation. I use targeted regression tests and the full test suite to check changes that affect existing behavior.

### Release validation and incident diagnosis

I prepare and validate application changes and coordinate deployment with the server administrator. My work includes reproducing failures locally, checking HTTP responses, and documenting findings and validation limits. For permission-related incidents, validation must include a fresh web request under the application's runtime access conditions, in addition to successful console commands.

## Historical import walkthrough

```mermaid
flowchart TD
    A[Reviewed historical source] --> B[Dry-run preview]
    B --> C{Identity or structure conflicts?}
    C -->|Yes| D[Stop and review conflicts]
    C -->|No| E[Authorized staff apply the load]
    E --> F[Database transaction]
    F --> G{All operations succeed?}
    G -->|No| H[Rollback]
    G -->|Yes| I[Commit records and audit trail]
```

The diagrams describe the application's lifecycle and an import workflow I implemented. They are technical illustrations, not application screenshots. No private interface captures or project records are published here.

## Engineering approach

- Livewire Volt pages handle interaction; services contain business rules and repositories handle database access.
- Database transactions protect operations that must succeed or fail together.
- Regression tests exercise real workflow boundaries, including authorization and import failures.
- Daily work logs record decisions, validation, and what has been deployed versus what remains local.

## Outcomes and lessons

The work extends an existing production platform while preserving its project history and role-based workflows. Historical imports gained an administrative process with preview and audit support, and maintenance changes received regression coverage.

Two recurring lessons are to make data changes safe to retry and to verify application behavior through HTTP after maintenance commands. Local tests and successful deployment commands provide different evidence from production validation.

## About this portfolio

This case study describes my contributions to an existing team project; it does not claim original authorship of the whole platform. It includes no application source code, production records, internal logs, or credentials.

[Juan Cruz Saladino — GitHub](https://github.com/SaladinoJC) · [LinkedIn](https://www.linkedin.com/in/saladinojc/)

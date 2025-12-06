# School of Solana Season 8 – Tasks

This repository contains all tasks completed as part of **School of Solana Season 8**, organized per assignment and implemented using Rust, Solana, and the Anchor framework.

## Repository structure

At the root there is a `program-DeepakParaste` folder with multiple task subdirectories:

- `task1-DeepakParaste` – Introductory Solana program in Rust (basic instructions, accounts, and state handling).
- `task2-DeepakParaste` – Second Solana program exercise focusing on more advanced instruction logic and data validation.
- `task3-DeepakParaste` – Anchor-based Solana program with on-chain program logic (includes `migrations/`, `programs/`, and `tests/`).
- `task4-DeepakParaste` – Additional Anchor program building on previous tasks (further PDAs, instructions, and testing).
- `task5-DeepakParaste` – Final Rust/Anchor task consolidating concepts from earlier assignments.

There is also a `voting_dapp` folder that contains:

- `frontend` – Client-side application for interacting with the voting program.
- `voting_dapp` – On-chain Solana program source plus documentation (`example_project_description.md`, `PROJECT_DESCRIPTION.md`, and `README.md`).

Each task folder is self-contained with its own `src` or `programs` directory, `Cargo.toml`, and supporting configuration files.

## Tech stack

- Solana blockchain and on-chain programs
- Rust programming language
- Anchor framework for Solana programs
- TypeScript/JavaScript for tests and client code
- Frontend stack (for the voting dApp) such as modern web tooling and libraries

## How to run

To work with any specific task:

1. Change into the corresponding task directory (for example, `cd program-DeepakParaste/task3-DeepakParaste`).
2. Install dependencies as described in that task’s own README or configuration files.
3. Build and test using the standard Solana and Anchor CLI commands for that project.

The voting dApp can be explored by opening the `voting_dapp` folder and following instructions in its documentation.

## Author

Deepak Paraste  
All tasks completed as part of **School of Solana Season 8**.

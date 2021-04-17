# trade-provider-engine

An integrated system for managing merchant provider accounts, calculating margins, and verifying financial order consistency across various trading platforms.

This engine acts as the central hub for managing merchant provider data, performing detailed financial calculations (margin management), and ensuring the integrity and accuracy of financial orders processed through integrated systems. It serves as a backend system for tracking provider performance, verifying data integrity, and orchestrating interactions with external providers.

## Features

*   **Merchant Provider Management:** Integrated system for managing accounts and data for merchant providers.
*   **Margin Calculation:** Core capability to accurately calculate complex margin requirements and provider fees.
*   **Financial Order Consistency:** Verifies the internal and external consistency of financial orders linked to provider data.
*   **Data Synchronization:** Management of synchronization methods (e.g., with Coinbase items) for up-to-date market data.
*   **API Consistency Verification:** Dedicated module for checking the consistency of data provided by external APIs.
*   **Feature Management:** A robust system for organizing and managing provider or system features.
*   **Performance and Benchmarking:** Tools for benchmarking operations and tracking performance metrics related to trade execution and provider interactions.
*   **Data Integrity:** Extensive testing protocols ensure the reliability and accuracy of calculations and imported data.

## System Modules

The engine is built upon a functional architecture providing the following key modules:

**Core & Provider Management:** Manages the fundamental objects and providers.
*   Handles the representation and state of merchant provider accounts.
*   Implements the core logic for feature management and workflow rules.

**Data & Database Management:** Focuses on persisting and synchronizing provider and order data.
*   Handles synchronization logic for external financial item data.
*   Provides MongoDB specification models for robust data persistence.

**Financial Operations:** Responsible for critical calculations and order integrity checks.
*   Algorithms for accurate margin calculation and reporting.
*   Verification layer to ensure financial orders are globally consistent.

**External Integration:** Facilitates interaction with external services.
*   Adapters (e.g., Pstore adapter) for external network communication.

## Setup and Usage

This project implements a comprehensive backend system written in Ruby, designed for system orchestration and financial data analysis.

### Prerequisites

*   Ruby runtime environment

### Running the Engine

The functionality of the trade-provider-engine is accessed primarily through running the main application (`src/application.rb`) and utilizing the dedicated calculation and verification modules residing within the `src/core`, `src/db`, and `src/api` directories.

The test suite (`tests/`) is provided to ensure the functional correctness of provider management, margin calculations, and data consistency checks.

### Key Operational Functions

Users interact with the system to:
1.  Load and manage merchant provider accounts.
2.  Calculate dynamic margins based on provided inputs.
3.  Verify if recorded financial orders align with known provider policies and external data sources.
4.  Synchronize and validate market data feeds.
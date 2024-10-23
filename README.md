# workspace-agent-platform

A full-stack application integrating real-time presence, data indexing, AI agents, and collaborative workspace tools.

This platform is designed to serve as a unified environment for collaborative work, leveraging real-time communication, robust data indexing, intelligent AI agents, and dynamic workspace manipulation. It bridges the gap between raw data and actionable intelligence within a shared environment.

## ✨ Features

*   **Real-Time Collaboration & Presence:** Features real-time presence tracking and synchronization tools to manage collaborative work seamlessly.
*   **AI Agent Integration:** Incorporates sophisticated AI agents for data analysis, indexing, and automated task execution, including memory systems for long-term context.
*   **Data Indexing and Scraping:** Includes mechanisms for generic data scraping, fractional indexing, and detailed data storage managed by a flexible database schema.
*   **Dynamic Workspace Management:** Provides tools for manipulating the workspace layout, including canvas projection and repositioning features.
*   **Document and Data Handling:** Implements strategies for document uploads and robust data management operations.
*   **Backend Services:** Built upon a scalable architecture featuring broadcast servers and gateway rendering for efficient inter-service communication.

## 🚀 Setup and Installation

The `workspace-agent-platform` is a full-stack application, and setup involves environment configuration and service initialization.

### Prerequisites

*   Node.js and npm/yarn
*   A running database instance (details depend on `database_types.ts` and `db_operations.ts`)
*   Access to necessary API keys and environment variables (e.g., for AWS KMS provider configuration).

### Installation Steps

1.  **Clone the repository:**
    ```bash
    git clone [repository-url]
    cd workspace-agent-platform
    ```

2.  **Install Dependencies:**
    Install project dependencies using your package manager.
    ```bash
    npm install
    # or
    yarn install
    ```

3.  **Environment Configuration:**
    Configure environment variables as required by the service files (e.g., database connections, API keys, and service endpoints).

4.  **Run the Application:**
    Start the backend services and the frontend application.
    ```bash
    # Example command (actual execution depends on project configuration)
    npm run dev
    ```

## ⚙️ Architecture and Core Components

The platform is structured around several interconnected services focusing on real-time data flow and agent-driven operations:

### Data and Indexing Layer
This layer handles the persistence and retrieval of workspace data.
*   **Data Indexing:** Implemented through systems like `fractional_indexer.ts` and `generic_scraper.ts` for efficiently indexing external and internal data.
*   **Database Operations:** Manages all CRUD and complex operations via `db_operations.ts` and defined structures in `database_types.ts`.
*   **Security:** Includes security testing utilities (`ssrf_test.ts`, `security_audit.ts`).

### Agent and Presence Layer
This layer manages the intelligence and real-time interaction aspects of the platform.
*   **AI Agents:** Features the core reasoning and memory systems (`rag_agent.ts`, `opencode_mnemory.ts`).
*   **Real-Time Presence:** Manages user presence and collaborative state via `realtime_presence.ts`.
*   **Workspace Control:** Provides specific tools for managing user interaction and blocking (`use_blocker.ts`, `waitpoint_action.ts`).

### Frontend and UI Layer
The user-facing components provide the collaborative workspace experience.
*   **Components:** Frontend logic is handled by Svelte/TSX components (`modal.svelte`, `calendar.tsx`, `home_component.tsx`, etc.).
*   **Canvas Tools:** Implements dynamic workspace elements and manipulation tools (`canvas_reposition_tool.tsx`, `skeleton_components.tsx`).

## 🛠️ Technology Stack

The platform utilizes a full-stack approach, combining modern frontend frameworks with robust backend services and specialized data handling tools.

*   **Frontend:** Svelte, TypeScript (Svelte components, JSX documentation)
*   **Backend/Services:** Node.js/TypeScript, Broadcast Servers, Istio Gateway
*   **Data Management:** Custom indexing systems, Database Operations
*   **AI/ML:** Retrieval-Augmented Generation (RAG) implementation
*   **Testing & Security:** Playwright, specialized security audit tools.
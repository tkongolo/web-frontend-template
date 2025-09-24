# React Frontend Template (Vite + Deno)

This is a personal frontend template for building React applications with a Deno backend. It's configured to use Vite for a fast development experience.

## Tech Stack

*   **Frontend:**
    *   [React](https://react.dev/)
    *   [TypeScript](https://www.typescriptlang.org/)
    *   [Vite](https://vitejs.dev/)
*   **Backend:**
    *   [Deno](https://deno.land/)
    *   [Oak](https://oakserver.github.io/oak/) (A middleware framework for Deno)
*   **Linting:**
    *   [ESLint](https://eslint.org/)

## Getting Started

### Prerequisites

Make sure you have [Deno](https://deno.land/manual/getting_started/installation) installed on your system.

### Installation & Running the Development Server

1.  Clone the repository:
    ```bash
    git clone <repository-url>
    ```
2.  Navigate to the project directory:
    ```bash
    cd web-frontend
    ```
3.  Start the development server:
    ```bash
    deno task dev
    ```
    This will start the Vite development server on `http://localhost:3000` and the Deno API server on `http://localhost:8000`. The Vite server is configured to proxy API requests to the Deno server.

## Available Scripts

This template uses Deno's task runner for scripts.

*   `deno task dev`: Starts the Vite and Deno servers in development mode with hot-reloading.
*   `deno task build`: Builds the React application for production.
*   `deno task server:start`: Starts the Deno API server with a file watcher.
*   `deno task serve`: Builds the application and then starts the production server.

## API

A simple Deno API server is included in the `api` directory. It uses Oak to create a few example endpoints that serve data from a JSON file.

*   `GET /api/dinosaurs`: Returns a list of all dinosaurs.
*   `GET /api/dinosaurs/:dinosaur`: Returns a specific dinosaur by name.
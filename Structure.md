
### Structure in angular

core
- footer
- header
- page-not-found

features
- creator
- home
- main

shared
- api
  - connector
  - capgemini-api
  - helper-api
  - mock-api
- datatype

## Stucture Design 

This Angular project structure follows a feature-based modular architecture, in order to enable scalability, maintainability, and a separation of concerns:

#### Core

Contains application-wide singleton services and UI components that are initialized once, such as:

    footer and header: Global layout components.

    page-not-found: A fallback route component for undefined paths.

#### Features

Encapsulates major functional modules of the application:

    creator, home, and main: Each represents a self-contained feature module with its own components, services, and routing if needed. This supports lazy loading and clearer domain boundaries.

#### Shared

Holds reusable elements used across features:

    api: Groups all backend interaction logic.

        connector: Centralized service for HTTP calls.

        capgemini-api, helper-api, mock-api: Submodules for different API targets or environments (real vs mock).

    datatype: Contains TypeScript interfaces and models shared across the whole app for consistent typing.

This structure enforces clean separation between global elements, feature-specific logic, and shared utilities.
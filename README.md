# admin-dashboard

A responsive admin dashboard layout built using __CSS Grid as the primary layout system__, with Flexbox used selectively for alignment and internal components.

This project was created as part of __The Odin Project – Intermediate HTML & CSS curriculum__, with the goal of practicing real-world grid composition, nested layouts, and scalable UI structure rather than pixel-perfect replication.

## Live Demo
[View on GitHub Pages](https://sai-eshwar-supreet.github.io/admin-dashboard/)

## Design Goal
The dashboard follows the familiar admin layout pattern:
- Persistent sidebar navigation
- Global header with tools and user context
- Main content area with project cards
- Secondary column for announcements and trending items

The visual design is intentionally customized instead of cloning the reference exactly, in line with the assignment’s guidelines.

![Admin Dashboard design reference](https://raw.githubusercontent.com/TheOdinProject/curriculum/43cc6ab69fdfbef40d431a65677d2144668930ac/intermediate_html_css/grid/project_admin_dashboard/imgs/dashboard-project.png)

## Preview
<table>
  <tr>
    <td><img src="./assets/Images/preview/preview-light.png"></td>
    <td><img src="./assets/Images/preview/preview-dark.png"></td>
  </tr>
</table>


## Features
- __CSS Grid–driven layout__
    - Top-level layout built entirely with Grid
    - Nested grids used for content organization
    - Responsive column behavior using `minmax()` and `auto-fill`
- __Modular layout structure__
    - Sidebar, header, and content areas clearly separated
    - Reusable card components for projects, announcements, and trending items
- __Dark mode support__
    - Automatic theme switching using `prefers-color-scheme`
    - Centralized color tokens for surfaces, text, and accents
- __Responsive adjustments__
    - Sidebar collapses on smaller screens
    - Content shifts to a single-column layout when space is limited

## What I Practiced
- Designing complex layouts using CSS Grid
- Combining Grid and Flexbox depending on requirement
- Creating reusable UI components (cards, navigation items)
- Structuring a scalable CSS variable (design token) system
- Managing layout complexity without overusing media queries
- Using modern CSS features like `subgrid`

## Technical Notes
- __Layout__
    - The root `<main>` element defines the primary grid:
        - Fixed-width sidebar
        - Flexible content column
    - The header spans the full grid width and uses `subgrid` for internal alignment
    - The project section uses the following declaration to create a fluid, responsive card layout:
    ```
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    ```
- __Styling__
    - A centralized CSS variable system defines:
        - Neutral and accent color scales
        - Surface and text roles
    - Roles use scales to define usable colors to maintain consistency in color scheme

## Limitations & Trade-offs
- The dashboard is layout-focused and not backed by real data
- No JavaScript interactivity or state management is included
- Accessibility is considered at a basic structural level but not exhaustively audited
- `subgrid` support depends on modern browsers

These trade-offs were intentional to stay aligned with the assignment scope.

## Acknowledgements
- Custom font (**[Inter](https://fonts.google.com/share?selection.family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900)**) loaded via Google Fonts
- Images in this project were generated using **[ChatGPT (OpenAI)](https://openai.com/)**
- This project was completed as part of **[The Odin Project – Intermediate HTML & CSS Course](https://www.theodinproject.com/)**
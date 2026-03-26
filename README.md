# Personal Tech Blog (Ghost CMS)

This repository contains the development environment and custom theme files for my personal tech blog. It is built using the **Ghost CMS** ecosystem, designed for high performance and a clean reading experience.

## Project Overview

  * **Platform:** Ghost CMS
  * **Environment:** Local Development (Ghost-CLI)
  * **Architecture:** Node.js backend with a Handlebars-based frontend.

-----

## Getting Started

### Prerequisites

Before running this project locally, ensure you have the following installed:

  * **Node.js** (Supported versions: 18.x or 20.x)
  * **Ghost-CLI:** Install via Terminal: `npm install -g ghost-cli@latest`
  * **Python3.12+ and setuptoos:** for seting up SQLite database. After activating virtual environment in python, run this command `pip3 install setuptools`.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/lonelyH3b/PersonalGhostBlog.git
    cd PersonalGhostBlog
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```
3.  **Start the development server:**
    ```bash
    ghost start
    ```
    *Note: If this is your first time setting up Ghost in this folder, use `ghost install local` instead.*

-----

## Development Workflow

### Theme Customization

All styling and layout changes should be made within the `content/themes/your-theme-name` directory.

  * **Styles:** Written in CSS/Sass.
  * **Templates:** Handlebars (`.hbs`) files for structural changes.

### Useful Commands

| Command | Description |
| :--- | :--- |
| `ghost stop` | Stops the local Ghost instance. |
| `ghost log` | View real-time error and access logs. |
| `ghost restart` | Restarts the Ghost instance to apply configuration changes. |
| `ghost check-theme` | Validates your theme for any compatibility issues. |

-----

## Deployment

To deploy changes to a live server:

1.  Zip the theme folder: `zip -r theme-name.zip content/themes/your-theme-name`.
2.  Upload the `.zip` file via the Ghost Admin Dashboard (**Settings \> Design \> Change theme**).
3.  Alternatively, set up a **GitHub Action** to deploy automatically on every push to the `main` branch.

-----

## License

This project is licensed under the MIT License - see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.


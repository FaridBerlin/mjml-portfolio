# MJML Portfolio Project

This project contains MJML (Mailjet Markup Language) templates for creating responsive email designs, including a personal portfolio template.

## Description

MJML is a markup language designed to reduce the pain of coding responsive emails. This repository includes:

- `index.mjml`: A simple "Hello, World!" example template
- `Portfolio.mjml`: A professional portfolio email template for Farid Hima, showcasing skills in JavaScript, TypeScript, React, and more
- Compiled HTML versions: `index.html` and `portfolio.html`

## Installation

1. Install Node.js if you haven't already.
2. Install MJML globally:
   ```
   npm install -g mjml
   ```
3. Clone this repository and navigate to the project directory.
4. Install dependencies:
   ```
   npm install
   ```

## Usage

To compile MJML templates to HTML:

```
mjml index.mjml -o index.html
mjml Portfolio.mjml -o portfolio.html
```

You can also use the MJML CLI or integrate it into your build process.

## Files

- `index.mjml`: Basic MJML template
- `Portfolio.mjml`: Portfolio template with custom styling and sections
- `index.html`: Compiled HTML from index.mjml
- `portfolio.html`: Compiled HTML from Portfolio.mjml
- `package.json`: Project dependencies

## Contributing

Feel free to fork this repository and submit pull requests with improvements or additional templates.

## License

This project is open source. Please check the license file if available.

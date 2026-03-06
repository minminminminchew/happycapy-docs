# HappyCapy Documentation

Welcome to the HappyCapy documentation repository! This is a Mintlify-powered documentation site converted from the knowledge base in the Discord customer service skill.

## What's Inside

This documentation covers everything about HappyCapy:

- **Getting Started**: Quick introduction and onboarding
- **Core Concepts**: Understanding agent-native computing and HappyCapy's philosophy
- **Features**: Detailed guides for all capabilities
- **Troubleshooting**: Solutions to common issues
- **Technical**: Architecture and advanced topics

## Project Structure

```
happycapy-docs/
├── mint.json                  # Mintlify configuration
├── introduction.mdx           # Homepage
├── quickstart.mdx            # Quick start guide
├── pricing.mdx               # Pricing information
├── concepts/                 # Core concepts
│   ├── what-is-happycapy.mdx
│   ├── agent-native-computer.mdx
│   └── philosophy.mdx
├── features/                 # Feature documentation
│   ├── overview.mdx
│   ├── image-and-video.mdx
│   ├── document-processing.mdx
│   ├── web-development.mdx
│   ├── writing-and-research.mdx
│   └── automation.mdx
├── troubleshooting/          # Troubleshooting guides
│   ├── common-issues.mdx
│   ├── prompt-too-long.mdx
│   ├── api-errors.mdx
│   └── browser-issues.mdx
├── technical/                # Technical documentation
│   ├── architecture.mdx
│   ├── mcp-and-skills.mdx
│   ├── models-and-routing.mdx
│   └── limitations.mdx
└── api-reference/            # API reference (placeholder)
    └── introduction.mdx
```

## Getting Started with Mintlify

### Prerequisites

- Node.js 16 or higher
- npm or yarn

### Installation

1. **Install Mintlify CLI**:
```bash
npm i -g mintlify
```

2. **Preview Documentation Locally**:
```bash
mintlify dev
```

This will start a local server at `http://localhost:3000` where you can preview your documentation.

### Deployment Options

#### Option 1: Mintlify Cloud (Recommended)

1. **Sign up**: Go to [mintlify.com](https://mintlify.com) and create an account
2. **Connect Repository**: Link your GitHub repository
3. **Auto-deploy**: Mintlify automatically deploys on every push to main branch

#### Option 2: Self-Hosted

You can also deploy Mintlify docs to:
- Vercel
- Netlify
- AWS Amplify
- Any static hosting service

**Build command**:
```bash
mintlify build
```

**Output directory**: `_site`

## Customization

### Brand Colors

Edit `mint.json` to customize colors:

```json
{
  "colors": {
    "primary": "#10b981",
    "light": "#34d399",
    "dark": "#059669"
  }
}
```

### Logo and Favicon

Place your logo and favicon files in the repository:
- `/logo/dark.svg` - Logo for dark mode
- `/logo/light.svg` - Logo for light mode
- `/favicon.png` - Browser favicon

### Navigation

Update the `navigation` section in `mint.json` to modify the sidebar structure.

## Mintlify Features Used

This documentation uses many of Mintlify's powerful features:

### Components

- **`<CardGroup>`** - Grid of cards for features and links
- **`<Card>`** - Individual card with icon and description
- **`<Tabs>`** - Tabbed content for comparisons
- **`<AccordionGroup>`** and **`<Accordion>`** - Collapsible sections
- **`<Steps>`** - Numbered step-by-step guides
- **`<Info>`**, **`<Warning>`**, **`<Tip>`**, **`<Note>`** - Callout boxes

### Code Blocks

Syntax-highlighted code with language specification:

````markdown
```bash
npm install
```
````

### Mermaid Diagrams

```markdown
```mermaid
graph TD
    A[User] --> B[AI Gateway]
    B --> C[Claude Agent SDK]
```
```

## Content Guidelines

### Writing Style

- **Clear and concise**: Short sentences, simple language
- **User-focused**: Address the reader directly ("You can...")
- **Action-oriented**: Start with verbs ("Create", "Build", "Try")
- **Helpful**: Provide examples and context

### Structure

Each page should have:
1. **Title and description** in frontmatter
2. **Introduction** - Brief overview
3. **Main content** - Organized with headings
4. **Next steps** - Links to related pages

### Images

Place images in an `/images` folder and reference them:

```markdown
![Alt text](/images/your-image.png)
```

Or use `<img>` tags for better control:

```markdown
<img src="/images/your-image.png" alt="Description" />
```

## Maintenance

### Updating Content

1. Edit the relevant `.mdx` file
2. Preview changes with `mintlify dev`
3. Commit and push to GitHub
4. Mintlify Cloud auto-deploys (if connected)

### Adding New Pages

1. Create new `.mdx` file in appropriate directory
2. Add page to `navigation` in `mint.json`
3. Link to it from related pages

### Syncing with SKILL.md

When the Discord skill's `SKILL.md` is updated:

1. Review changes in SKILL.md
2. Update corresponding documentation pages
3. Maintain consistency across all pages
4. Test all links and navigation

## Resources

- **Mintlify Documentation**: https://mintlify.com/docs
- **Mintlify Component Library**: https://mintlify.com/docs/components
- **MDX Guide**: https://mdxjs.com/docs/
- **Mermaid Diagrams**: https://mermaid.js.org/

## Contributing

To improve this documentation:

1. **Find errors or outdated info**: Create an issue or PR
2. **Add missing content**: Write new pages following existing style
3. **Improve clarity**: Simplify complex explanations
4. **Add examples**: Real-world use cases help users

## License

This documentation is part of the HappyCapy project. All rights reserved.

## Support

- **HappyCapy Discord**: https://discord.gg/N3vdDbvsF8
- **Website**: https://happycapy.ai
- **Book a Demo**: https://calendly.com/trickle-booking/happycapy-walkthrough

---

**Built with 💚 by the HappyCapy team**

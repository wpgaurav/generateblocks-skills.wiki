# GenerateBlocks Skills

Build editable WordPress layouts with an AI assistant using GenerateBlocks, GenerateBlocks Pro and appropriate core blocks. These skills provide instructions, reference material and validation helpers; they are not a WordPress plugin or a connection to your website.

**Start here:** [Getting Started](https://github.com/wpgaurav/generateblocks-skills/wiki/Getting-Started) → [Installation](https://github.com/wpgaurav/generateblocks-skills/wiki/Installation) → [Your First Layout](https://github.com/wpgaurav/generateblocks-skills/wiki/Your-First-Layout).

The current documented release is [v2026.09.18](https://github.com/wpgaurav/generateblocks-skills/releases/tag/v2026.09.18). The [release notes](https://github.com/wpgaurav/generateblocks-skills/releases/tag/v2026.09.18) include all four skills in `.skill` and `.zip` formats, plus checksums.

## Choose a workflow

| I want to… | Open |
|---|---|
| Create a section or landing page | [Your First Layout](https://github.com/wpgaurav/generateblocks-skills/wiki/Your-First-Layout) |
| Convert HTML, Elementor or Figma | [Conversion Workflows](https://github.com/wpgaurav/generateblocks-skills/wiki/Conversion-Workflows) |
| Control local CSS and mobile layouts | [Styling and Responsive Design](https://github.com/wpgaurav/generateblocks-skills/wiki/Styling-and-Responsive-Design) |
| Deliberately introduce reusable styles or tokens | [Global Styles and Design Tokens](https://github.com/wpgaurav/generateblocks-skills/wiki/Global-Styles-and-Design-Tokens) |
| Build post grids, archives or custom-field content | [Dynamic Content](https://github.com/wpgaurav/generateblocks-skills/wiki/Dynamic-Content) |
| Add tabs, accordions, navigation or forms | [Interactive Blocks and Forms](https://github.com/wpgaurav/generateblocks-skills/wiki/Interactive-Blocks-and-Forms) |
| Plan headers, footers and templates | [Building a Website](https://github.com/wpgaurav/generateblocks-skills/wiki/Building-a-Website) |
| Put generated blocks into WordPress | [WordPress Editing and Publishing](https://github.com/wpgaurav/generateblocks-skills/wiki/WordPress-Editing-and-Publishing) |
| Fix an invalid or incorrectly styled block | [Troubleshooting](https://github.com/wpgaurav/generateblocks-skills/wiki/Troubleshooting) |
| Find a reusable request | [Prompt Library](https://github.com/wpgaurav/generateblocks-skills/wiki/Prompt-Library) |

## Defaults you can rely on

- **Native blocks:** GenerateBlocks/Pro plus suitable core blocks. External code or another builder requires an explicit request.
- **Local styling:** the assistant asks before introducing shared Global Styles or Design Tokens. Existing references are preserved.
- **Editable CSS:** supported styling belongs in the block's `styles`, with matching compiled `css`.
- **IDs without a live record:** use the actual post ID when available; otherwise choose one random four-digit scope for the layout. It is never a WordPress API target.
- **Verification:** check block validity, visible content, responsive behavior and saved content. A valid block can still render incorrectly.

The wiki explains the workflows. The maintained schemas and detailed rules remain in the [Reference Library](https://github.com/wpgaurav/generateblocks-skills/wiki/GenerateBlocks-Skills-Documentation). See [Compatibility and Releases](https://github.com/wpgaurav/generateblocks-skills/wiki/Compatibility-and-Releases) for the tested versions and limits, and [FAQ](https://github.com/wpgaurav/generateblocks-skills/wiki/FAQ) for common questions.

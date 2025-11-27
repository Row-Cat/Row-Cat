# CLAUDE.md - AI Assistant Guide for Row-Cat Repository

**Last Updated:** 2025-11-27
**Repository:** Row-Cat/Row-Cat (GitHub Profile Repository)

## Repository Overview

This is a GitHub profile repository - a special repository that displays on the GitHub profile page. The repository name matches the username (Row-Cat/Row-Cat), which means its README.md appears prominently on the profile.

### Current State
- **Status:** Early stage / Profile repository
- **Primary File:** README.md (GitHub profile content)
- **Language:** Markdown-based
- **Purpose:** Personal GitHub profile showcase

## Repository Structure

```
Row-Cat/
├── README.md          # GitHub profile content (displays on profile page)
└── CLAUDE.md          # This file - AI assistant guidelines
```

### Future Structure Recommendations

As the repository evolves, consider organizing content as:

```
Row-Cat/
├── README.md          # Main profile overview
├── CLAUDE.md          # AI assistant guidelines (this file)
├── projects/          # Showcase of featured projects
├── skills/            # Technical skills and expertise
├── blog/              # Blog posts or articles (if applicable)
└── assets/            # Images, badges, graphics
```

## Development Workflows

### Git Branching Strategy

This repository uses a specific branching convention for AI-assisted development:

1. **Claude Branches**: All AI-assisted work happens on branches with the pattern:
   - Format: `claude/claude-md-<session-id>`
   - Example: `claude/claude-md-mii23j69jg5uxjxz-01HxgfyYcrsQCQZBLYScML88`
   - **CRITICAL**: Push operations will fail with 403 if branch doesn't start with `claude/` and end with matching session ID

2. **Main/Master Branch**: Production-ready profile content
   - Direct pushes should be avoided
   - Changes merged via pull requests

### Git Operations Best Practices

#### Pushing Changes
```bash
# Always use -u flag for first push
git push -u origin <branch-name>

# Retry logic for network failures:
# - Up to 4 retries with exponential backoff (2s, 4s, 8s, 16s)
# - Only retry on network errors, not authentication failures
```

#### Fetching/Pulling
```bash
# Prefer specific branch fetches
git fetch origin <branch-name>

# Use same retry logic as push for network failures
git pull origin <branch-name>
```

### Commit Message Conventions

Since this is a profile repository, commit messages should be clear and descriptive:

- **Profile updates**: `Update profile with [specific change]`
- **Content additions**: `Add [content type]: [brief description]`
- **Visual updates**: `Update visuals: [what changed]`
- **Documentation**: `docs: [what was documented]`

Examples:
```
Update profile with current projects section
Add featured repositories showcase
Update visuals: add skills badges
docs: create CLAUDE.md for AI assistants
```

## Key Conventions for AI Assistants

### General Guidelines

1. **Profile Focus**: This repository is about personal branding and showcasing work
   - Keep content professional and polished
   - Prioritize visual appeal and readability
   - Consider mobile viewing (GitHub profiles are often viewed on mobile)

2. **Markdown Best Practices**:
   - Use proper heading hierarchy
   - Leverage GitHub-flavored markdown features
   - Include badges where appropriate (shields.io)
   - Optimize images for web (compress, use appropriate formats)

3. **Content Updates**:
   - Always read README.md before making changes
   - Preserve existing style and tone
   - Don't add content without user request
   - Keep it concise - profile READMEs should be scannable

### File Operations

1. **README.md Modifications**:
   - ALWAYS read the current content first
   - Use Edit tool for modifications (preserve formatting)
   - Maintain consistent tone and voice
   - Test markdown rendering if making complex changes

2. **Asset Management**:
   - Store images in `assets/` or `images/` directory
   - Use relative paths for images in README.md
   - Optimize images before committing (compress, resize)
   - Prefer SVG for logos and badges

3. **Documentation**:
   - Keep CLAUDE.md up-to-date with repository changes
   - Document any custom workflows or conventions
   - Update last modified date when making changes

### Common Tasks

#### Updating Profile README
```markdown
1. Read current README.md
2. Identify section to modify
3. Use Edit tool to make targeted changes
4. Commit with descriptive message
5. Push to claude/ branch
```

#### Adding New Sections
```markdown
1. Read existing README.md structure
2. Determine appropriate location
3. Draft content maintaining existing style
4. Add section using Edit or Write tool
5. Commit and push
```

#### Adding Badges/Shields
```markdown
Use shields.io format:
![Badge Text](https://img.shields.io/badge/text-value-color)

Common badges for profiles:
- Technology stack
- GitHub stats
- Social media links
- Certifications
```

### What to Avoid

1. **Over-engineering**: This is a profile repository, not a complex application
   - Don't create unnecessary directory structures
   - Don't add build tools unless specifically needed
   - Keep it simple and maintainable

2. **Unsolicited additions**:
   - Don't add sections without user request
   - Don't change tone or voice without permission
   - Don't add emojis unless user explicitly wants them
   - Don't create extra markdown files without need

3. **Large files**:
   - Don't commit large images (compress first)
   - Don't add videos directly (use links instead)
   - Keep repository lightweight

## GitHub Profile Best Practices

### Content Recommendations

1. **Header Section**:
   - Greeting/introduction
   - Brief bio or tagline
   - Current focus/status

2. **About Section**:
   - Skills and technologies
   - Current role or aspirations
   - Interests and expertise

3. **Featured Work**:
   - Pinned repositories
   - Project highlights
   - Contributions

4. **Connect Section**:
   - Social media links
   - Contact information
   - Website/portfolio link

### Visual Elements

1. **GitHub Stats**: Consider adding GitHub stats cards
   ```markdown
   ![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Row-Cat)
   ```

2. **Technology Icons**: Use dev icons or shields
   ```markdown
   ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
   ```

3. **Custom Graphics**: Header images, banners, or animations
   - Keep file size small (<1MB)
   - Use appropriate aspect ratios
   - Consider dark mode compatibility

## Testing and Validation

### Before Committing

1. **Markdown Validation**:
   - Check for broken links
   - Verify image paths
   - Test relative vs absolute URLs
   - Preview in GitHub markdown renderer

2. **Visual Check**:
   - Ensure proper heading hierarchy
   - Check bullet point formatting
   - Verify code block syntax highlighting
   - Test on mobile width (narrow viewport)

3. **Content Review**:
   - Spell check
   - Grammar check
   - Verify accuracy of information
   - Ensure professional tone

## Expanding This Repository

As the repository grows beyond a simple profile README, consider:

### Potential Additions

1. **GitHub Actions**: Automate profile updates
   - Daily quote or fact
   - Recent blog posts
   - Activity summaries

2. **Dynamic Content**: Auto-updating sections
   - Latest blog posts
   - Recent GitHub activity
   - Technology stats

3. **Additional Files**:
   - CODE_OF_CONDUCT.md (if building community)
   - CONTRIBUTING.md (if accepting contributions)
   - LICENSE (for any code shared)

### When to Update CLAUDE.md

Update this file when:
- Repository structure changes significantly
- New conventions are established
- Workflows are modified
- New tools or integrations are added
- Best practices evolve

## Troubleshooting

### Common Issues

1. **Images not displaying**:
   - Check relative paths
   - Verify image is committed
   - Ensure correct file extension
   - Check GitHub CDN caching

2. **Markdown not rendering correctly**:
   - Validate GFM syntax
   - Check for unclosed code blocks
   - Verify heading levels
   - Test in GitHub preview

3. **Push failures (403)**:
   - Verify branch name starts with `claude/`
   - Confirm session ID matches
   - Check repository permissions

## Resources

### Helpful Links

- [GitHub Profile README Guide](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme)
- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
- [Shields.io Badge Generator](https://shields.io/)
- [GitHub Readme Stats](https://github.com/anuraghazra/github-readme-stats)
- [Awesome GitHub Profile README](https://github.com/abhisheknaiidu/awesome-github-profile-readme)

### Markdown Tools

- [Markdown Preview](https://markdownlivepreview.com/)
- [Image Optimization](https://tinypng.com/)
- [SVG Generators](https://www.svgbackgrounds.com/)

## Version History

- **2025-11-27**: Initial creation - Repository analysis and guidelines established

---

**Note for AI Assistants**: This file serves as your primary reference for working with this repository. Always consult it before making changes, and keep it updated as the repository evolves. When in doubt, ask the user for clarification rather than making assumptions about profile content or style.

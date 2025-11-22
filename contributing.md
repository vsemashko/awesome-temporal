# Contribution Guidelines

Please note that this project follows a [Code of Conduct](https://temporal.io/codeofconduct). By participating in this project, you agree to abide by its terms.

## How to Contribute

We welcome contributions from the community! This awesome list aims to provide high-quality, curated resources for the Temporal ecosystem.

### Adding a New Resource

1. **Search existing resources** - Make sure your resource isn't already listed
2. **Quality matters** - Only submit resources that are useful and high quality
3. **Follow the format** - Match the existing structure and formatting
4. **One resource per PR** - Keep pull requests focused on a single addition
5. **Provide context** - Explain why the resource is awesome in your PR

### Quality Criteria

Resources should meet these criteria:

- **Active and maintained** - Projects should be actively maintained (not abandoned)
- **Working links** - All URLs must be valid and accessible
- **Relevant** - Directly related to Temporal or durable execution
- **Quality content** - Well-written, useful, and accurate
- **Not promotional** - Genuine resources, not ads or spam
- **English or multi-language** - Content should be in English or have English documentation

### Formatting Guidelines

- **Use the existing format** - Follow the pattern of similar entries
- **Descriptions** - Keep descriptions concise (one line) and descriptive
- **Links** - Use markdown link format: `[Description](URL)`
- **Alphabetical order** - Within each section, maintain alphabetical order
- **Capitalization** - Use proper capitalization for titles

### For Code/Libraries

When adding code libraries or tools:

- Include the GitHub username/org: `` `username/repo` ``
- Add a brief description of what it does
- Note if it's experimental or production-ready
- Mention any important dependencies

### For Blog Posts/Articles

When adding blog posts or articles:

- Use descriptive link text (not just "here" or "link")
- Include publication date if relevant
- Verify the content is technically accurate
- Check that it's not behind a paywall

### For Videos

When adding videos:

- Include the title of the video
- Note the presenter/organization if notable
- Mention duration for longer videos (>30 min)
- Ensure quality audio and video

## Testing Your Contribution

Before submitting, please test locally:

```bash
# Install dependencies
npm install

# Run linter
npm run lint

# Update table of contents
npm run update-toc
```

**Important:** Always run `npm run update-toc` after modifying the README sections to keep the table of contents in sync.

## Pull Request Process

1. **Fork the repository** and create your branch from `main`
2. **Add your resource** to the appropriate section
3. **Run `npm run update-toc`** to update the table of contents
4. **Run `npm run lint`** to check formatting
5. **Commit your changes** with a clear commit message
6. **Open a pull request** with:
   - The URL of the resource
   - Why it's awesome and belongs in the list
   - Confirmation that you've run linting and TOC update

### Commit Message Format

Use clear, descriptive commit messages:

- ✅ Good: `Add temporal-boost Python framework`
- ✅ Good: `Add Netflix blog post on Temporal automation`
- ❌ Bad: `Update readme.md`
- ❌ Bad: `Add link`

## What Won't Be Accepted

- Broken or dead links
- Duplicate resources
- Resources behind paywalls (unless exceptional)
- Self-promotion without clear value
- Resources unrelated to Temporal
- Low-quality or outdated content
- Commercial products without clear community value

## Suggesting Changes

If you'd like to suggest:

- **New sections** - Open an issue to discuss first
- **Reorganization** - Open an issue with your proposal
- **Removing outdated content** - Submit a PR with explanation

## Questions?

If you have questions about contributing, feel free to:

- Open an issue with the question
- Ask in the [Temporal Slack](https://t.mp/slack)
- Check existing issues for similar questions

Thank you for contributing to awesome-temporal! 🎉

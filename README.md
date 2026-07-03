# kuntschik.online

To create a new post, add a file with the naming convention `YYYY-MM-DD-title.md` to the appropriate language directory. Include the following front matter: 

```yaml
---
layout: post
permalink: your-post-slug
page_id: unique-page-id
lang: en  # or 'de' for German
---

Your post content here...
```

#### Pages

Pages are stored in the `_pages` directory, also organized by language. To create a new page, add a markdown file to the appropriate language directory with the necessary front matter.

### File Structure

- `_config.yml`: Main configuration file
- `_data/`: Contains language-specific strings and data
- `_includes/`: Template partials
- `_layouts/`: Page layouts
- `_pages/`: Site pages organized by language
- `_posts/`: Blog posts organized by language
- `_sass/`: SCSS stylesheets
- `assets/`: Static assets like images, CSS, and JavaScript

## Deployment

### Building for Production

To build the site for production:

```
JEKYLL_ENV=production bundle exec jekyll build
```

This will generate the static site in the `_site` directory.

### Deployment Process

1. Build the site as described above
2. Upload the contents of the `_site` directory to your web server
3. Ensure proper server configuration for handling multilingual content

For automated deployments, consider setting up a CI/CD pipeline using GitHub Actions, GitLab CI, or similar services.

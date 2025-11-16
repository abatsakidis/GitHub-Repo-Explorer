# GitHub Repo Explorer

A simple **HTML + JavaScript** web application to explore GitHub repositories of any user.

## Features

- Fetch all public repositories of a GitHub user.
- Group repositories by **language**, **topics**, or no grouping.
- Sort by **stars**, **updated date**, or **name**.
- Search and filter repositories by name, description, or topic.
- Responsive and hacky UI inspired by terminal/dashboard style.
- Shows repository metadata: stars, forks, language, topics.
- Collapse/expand groups and clear results.
- Optional GitHub Personal Access Token to increase API rate limits.

## Usage

1. Open `index.html` in your browser.
2. Enter a GitHub username or profile URL.
3. (Optional) Enter a GitHub token for higher rate limits.
4. Click **Fetch**.
5. Use filters, grouping, sorting, and search to explore the repositories.

## Notes

- Uses GitHub REST API v3.
- All functionality runs in the browser (no backend required).
- Maximum 100 repositories per page; pagination handled automatically.

## Screenshots

![App Screenshot](screenshot/screen.jpg)

## License

MIT License

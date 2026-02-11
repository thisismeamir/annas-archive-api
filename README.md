# Anna's Archive Downloader

A Python tool for searching and downloading books/documents from Anna's Archive.

## Project Status

🚧 **In Development** - Search functionality framework complete, parsing implementation in progress.

## Features (Planned)

- ✅ Configuration-based mirror management
- ✅ Rate limiting and user agent rotation
- 🚧 Search Anna's Archive by title, author, ISBN
- 🚧 Extract complete book metadata
- ⏳ Download books from LibGen (no CAPTCHA)
- ⏳ Support for multiple file formats (PDF, EPUB, MOBI)
- ⏳ CLI interface with progress bars

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd annas-archive-downloader
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Configure mirrors and settings:
```bash
# Edit config.json as needed
nano config.json
```

## Configuration

The `config.json` file contains:

- **mirrors**: Primary and alternative Anna's Archive URLs (update as domains change)
- **search**: Default search parameters and supported content types
- **download**: Download preferences, timeouts, and retry settings
- **rate_limiting**: Request timing to avoid IP bans
- **user_agent**: Browser identification settings
- **output**: Verbosity and logging options

### Important Configuration Notes

⚠️ **Mirror Domains**: Anna's Archive domains may change due to legal challenges. Update the `mirrors` section in `config.json` if the primary mirror is down.

## Usage

### Basic Search (Currently In Development)

```python
from search import AnnasArchiveSearcher

# Initialize searcher
searcher = AnnasArchiveSearcher()

# Search for books
results = searcher.search("Python programming", limit=10)

# Display results
for result in results:
    print(f"{result['title']} by {', '.join(result['authors'])}")
```

### Running the Test

```bash
python search.py
```

## Project Structure

```
annas-archive-downloader/
├── config.json           # Configuration file
├── requirements.txt      # Python dependencies
├── search.py            # Search and parsing module
├── download.py          # Download module (coming soon)
├── cli.py               # Command line interface (coming soon)
└── README.md            # This file
```

## Development Roadmap

### Phase 1: Search Implementation (Current)
- [x] Project setup and configuration
- [x] Basic search framework
- [ ] HTML parsing for search results
- [ ] Extract: title, authors, year, format, size, MD5
- [ ] Test with various queries

### Phase 2: Download Implementation
- [ ] Parse book detail pages
- [ ] Extract LibGen download links
- [ ] Implement file download with progress
- [ ] Handle retries and errors
- [ ] Support multiple mirrors

### Phase 3: CLI and UX
- [ ] Build CLI with Click
- [ ] Interactive book selection
- [ ] Batch download support
- [ ] Download history tracking

### Phase 4: Advanced Features
- [ ] Cloudflare bypass (if needed)
- [ ] Concurrent downloads
- [ ] Metadata export (CSV, JSON)
- [ ] Download queue management

## Technical Details

### Search URL Structure
```
https://annas-archive.li/search?q={query}&content={type}&lang={language}
```

### Book Detail URL Structure
```
https://annas-archive.li/md5/{md5_hash}
```

### Supported Content Types
- `book_nonfiction` - Non-fiction books
- `book_fiction` - Fiction books
- `journal_article` - Academic articles
- `standards_document` - Standards and specifications
- `magazine` - Magazines and periodicals

## Rate Limiting

The tool implements rate limiting to respect Anna's Archive servers:
- Random delay between 1.5-3.0 seconds (configurable)
- User agent rotation
- Session persistence for cookie management

## Legal Disclaimer

⚠️ This tool is for educational purposes only. Users are responsible for complying with their local laws regarding copyright and digital content. Anna's Archive provides access to shadow library content which may have varying legal status in different jurisdictions.

## Contributing

As this is in active development, contributions are welcome! Focus areas:
1. Robust HTML parsing for search results
2. Testing with various queries and edge cases
3. Error handling improvements
4. Documentation

## Troubleshooting

### Mirror is down
Update the `mirrors.primary` in `config.json` to one of the alternatives or a newly discovered mirror.

### Rate limiting errors
Increase the delay values in `rate_limiting` section of `config.json`.

### Parsing errors
Anna's Archive may change their HTML structure. The parsing logic in `_parse_search_results()` will need updates.

## License

MIT License - See LICENSE file for details

## Acknowledgments

- Anna's Archive team for providing access to knowledge
- Inspired by community tools like anna-dl and similar projects

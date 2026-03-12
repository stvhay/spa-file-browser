# Simple SPA File Browser

A minimal single-page file browser. Handles large directories.

**Features:**

- virtual scrolling
- search/regex filter
- multi-column sorting
- dark/light theme
- copy-to-clipboard

## Usage

The included `docker-compose.yaml` is a very simple example template. Point `DATA_PATH` at your files directory. Expose a port if needed.

## Structure

```
docker-compose.yaml     # template compose file
spa/index.html          # the entire SPA
config/nginx.conf       # nginx config: SPA, JSON directory API, file serving
```

## License

MIT

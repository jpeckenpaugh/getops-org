# getops-org

Education and academic directory for [getops.org](https://getops.org/):
labs, datasets, and runnable experiments on AI systems and operations.

## Local preview

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>.

## Deployment

Pushes to `main` deploy through GitHub Actions to GitHub Pages at
`getops.org`. The custom domain is set in `CNAME`.

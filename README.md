# QuadLoom project page

The project page of **QuadLoom: Agentic Edge-Flow Planning and Construction for Quad Mesh Retopology** by Yuming Zhao
and Junhui Hou (City University of Hong Kong).

- Paper: <https://arxiv.org/abs/2612.09587>
- Page: <https://aidenzhao.github.io/quadloom-page/>
- Code: <https://github.com/AidenZhao/QuadLoom>

## Layout

| Path | What it is |
| --- | --- |
| `index.html`, `style.css`, `main.js` | The page: plain HTML, CSS and JavaScript, with no build step and no dependencies. |
| `media/` | Images and videos. Every image comes as AVIF with a JPEG fallback. |
| `fonts/` | Self-hosted typefaces under the SIL Open Font License 1.1, see [`fonts/README.md`](fonts/README.md). |
| `og.jpg`, `favicon.svg`, `apple-touch-icon.png` | Share card and icons. |

## Preview

```bash
python3 -m http.server 4173
```

Then open <http://localhost:4173/>.

## Publishing

GitHub Pages serves the `main` branch from the repository root (Settings → Pages → Deploy from a branch → `main`,
`/ (root)`). The empty `.nojekyll` file tells Pages to serve the files as they are.

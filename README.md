## QuantumEdge Systems

Landing page for QuantumEdge Systems, a concept quantum-computing-as-a-service startup.

- Live app: https://sairohitp.github.io/quantum-edge/
- Project page: https://sairohitp.github.io/quantum-edge/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Single-page landing site
- Sections on the QCaaS offering
- No build step

### Tech stack

HTML with inline CSS.

### Run locally

| Task | Command |
|---|---|
| Open the app | `python3 -m http.server 8000`, then visit http://localhost:8000 |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `LICENSE` | License |
| `README.md` | This file |
| `index.html` | App entry page |

### License

See [LICENSE](LICENSE).

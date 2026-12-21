# Containers

Custom container images maintained for ReaderWord's local development and CI/CD workflows.

## Available Images

| Image | Base | Description | Documentation |
| --- | --- | --- | --- |
| `act-runner` | `ubuntu:24.04` | Local GitHub Actions runner image for [`act`](https://github.com/nektos/act) with Node.js (`22.24.0`) and PowerShell 7 (`7.7.1`). | [act-runner/README.md](act-runner/README.md) |

## Quick Start

Build an image from the root of this repository:

```powershell
docker build -t local/act-runner:ubuntu-24.04 act-runner
```

See each image's README for build arguments, included packages, and usage examples.

## Repository Structure

```text
containers/
├── act-runner/
│   ├── Dockerfile
│   └── README.md
├── LICENSE
└── README.md
```

## License

This repository is licensed under the [MIT License](LICENSE).

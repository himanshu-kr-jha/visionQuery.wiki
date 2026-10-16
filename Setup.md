# Setup

**Not available yet.**
The project is being scaffolded in milestone [M0](https://github.com/himanshu-kr-jha/visionQuery/issues/1), and task [#9](https://github.com/himanshu-kr-jha/visionQuery/issues/9) writes the setup guide and a CI job that follows it, so it cannot go stale.

When it lands, the guide in the [README](https://github.com/himanshu-kr-jha/visionQuery#setup) will take you from a fresh clone to a running stack with fake cameras, and this page will be updated to match.

## Expected prerequisites

- Docker with Compose
- [uv](https://docs.astral.sh/uv/) for Python
- Node.js for the web app
- For GPU inference: an NVIDIA GPU, its driver, and the NVIDIA Container Toolkit
  (the stack runs without a GPU for development, minus inference)

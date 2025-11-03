# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a biohackathon project (KIDS23-Team12) that integrates Napari with JupyterHub and ChatGPT for interactive image processing pipeline development. The system allows users to design image processing workflows through a Napari plugin that communicates with JupyterHub notebooks and ChatGPT via ZeroMQ sockets.

## Architecture

### Core Components

1. **Docker Container** (`docker/`)
   - Custom Napari environment with Xpra for remote display
   - Base image: `ghcr.io/napari/napari-xpra`
   - Includes btrack and cellpose for cell tracking and segmentation
   - Exposes port 9876 for Xpra HTML interface

2. **Napari Plugin** (`docker/Napari_plugin_for_workflow_design/`)
   - Plugin name: `napari-image-pipeline-dev`
   - Main widget: `Trio` - provides GUI for creating processing pipelines
   - Communication modules:
     - `Napari_Jupyter.py`: ZeroMQ-based communication with JupyterHub
     - `Napari_ChatGPT.py`: Extends Jupyter communication with OpenAI integration
   - Widget file: `_widget.py` - Qt-based interface for pipeline design

3. **JupyterHub Launcher** (`jupyter-app-launcher/`)
   - Flask-based launcher script (`napari_xpra.py`)
   - Configuration: `config.yaml` defines Napari app entry
   - Launches Docker container with appropriate port mappings

### Communication Architecture

The system uses a PUSH-PULL ZeroMQ pattern:
- Napari sends data to JupyterHub/ChatGPT via PUSH socket
- Receives processed results via PULL socket
- Default addresses: `tcp://127.0.0.1:5001` (receive), `tcp://127.0.0.1:5002` (send)
- Data is serialized as JSON with numpy arrays converted to lists

### Plugin Workflow

1. User creates processing steps in Napari plugin UI
2. Each step specifies an operator and target (JupyterHub or ChatGPT)
3. Plugin sends current image layer data through ZeroMQ
4. JupyterHub notebook or ChatGPT processes the data
5. Results are received back and added as new layer in Napari

## Development Commands

### Docker Operations

```bash
cd docker

# Build Docker image
make dockerbuild

# Push to Docker Hub
make dockerpush

# Pull from Docker Hub
make dockerpull

# Stop all running containers
make dockerstop
```

### Plugin Development

The plugin uses setuptools with source in `docker/Napari_plugin_for_workflow_design/src/`:

```bash
cd docker/Napari_plugin_for_workflow_design

# Install plugin in development mode
pip install -e .

# Install with testing dependencies
pip install -e ".[testing]"

# Run tests
pytest -v --color=yes --cov=napari_image_pipeline_dev --cov-report=xml

# Run tests with tox (all environments)
tox
```

### Code Quality

Both plugin directories use identical formatting standards:

```bash
# Format code with black (line length: 79)
black src/

# Lint with ruff (auto-fix enabled)
ruff check src/

# Manual ruff check
ruff check --fix src/
```

Configuration in `pyproject.toml`:
- Line length: 79 characters
- Target: Python 3.8, 3.9, 3.10
- Ruff rules: flake8, pyupgrade, isort, bugbear, comprehensions, simplify

## Key Dependencies

- `napari`: Image viewer framework
- `magicgui`: GUI generation for napari widgets
- `qtpy`: Qt abstraction layer
- `zmq` (pyzmq): ZeroMQ messaging
- `openai`: ChatGPT integration
- `btrack`, `cellpose`: Image analysis tools in Docker

## File Structure Notes

- Two plugin directories exist with similar structure:
  - `docker/Napari_plugin_for_workflow_design/` (working version with communication modules)
  - `docker/napari-image-pipeline-dev/` (cleaner template version)
- Plugin manifests are in `napari.yaml` files
- UI definition in `trio.ui` (Qt Designer format)
- Entry point: Widget class registered via `napari.manifest` in `setup.cfg`

## Testing

Tests use pytest with Qt support:
- Test directory: `src/napari_image_pipeline_dev/_tests/`
- Run with pytest-qt for widget testing
- Coverage reports generated with pytest-cov
- GitHub Actions configured for multi-platform testing (Linux, macOS, Windows)

## Git Structure

- Main branch: `main`
- Contains git submodule: `jupyter_app_launcher` (external repository)
- Recent work focused on Docker container updates and plugin integration

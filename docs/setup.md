# Development Setup Guide

This guide provides step-by-step instructions for setting up the development environment for the AI Engineering Portfolio.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Verification](#verification)
6. [IDE Setup](#ide-setup)
7. [Troubleshooting](#troubleshooting)

## Prerequisites

### System Requirements

- **OS**: macOS, Linux, or Windows (with WSL2 recommended)
- **Python**: 3.10 or higher
- **Git**: Latest version
- **RAM**: Minimum 8GB (16GB recommended for LLM work)
- **Disk Space**: 10GB minimum

### Required Tools

```bash
# Check Python version
python --version  # Should be 3.10+

# Check Git version
git --version

# Install pip (usually comes with Python)
pip --version
```

### Optional Tools

- **Poetry**: For dependency management (alternative to pip)
- **Docker**: For containerized development
- **PostgreSQL**: For local database development
- **Redis**: For caching and session management

## Environment Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Shahid619/ai-engineering-portfolio.git
cd ai-engineering-portfolio
```

### 2. Create Virtual Environment

#### Using venv (Recommended)

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

#### Using Poetry

```bash
# Install Poetry (if not already installed)
curl -sSL https://install.python-poetry.org | python3 -

# Create virtual environment and install dependencies
poetry install

# Activate virtual environment
poetry shell
```

### 3. Verify Virtual Environment

```bash
# Check that you're in the virtual environment
which python  # Should show path to venv/bin/python

# Verify Python version
python --version
```

## Installation

### Install Dependencies

```bash
# Upgrade pip
pip install --upgrade pip

# Install requirements
pip install -r requirements.txt
```

### Install Development Dependencies

```bash
# Install development tools
pip install -r requirements-dev.txt  # If available

# Or install individually
pip install pytest pytest-asyncio pytest-cov
pip install black flake8 mypy isort
pip install pre-commit
```

## Configuration

### 1. Environment Variables

```bash
# Copy example environment file
cp .env.example .env

# Edit .env with your configuration
# Add your API keys and configuration values
```

### Example .env File

```env
# LLM Configuration
OPENAI_API_KEY=your_openai_api_key_here
ANTHROPIC_API_KEY=your_anthropic_api_key_here

# Vector Database
PINCONE_API_KEY=your_pinecone_api_key_here
PINCONE_ENVIRONMENT=your_pinecone_environment

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/portfolio_db
REDIS_URL=redis://localhost:6379

# Application
DEBUG=True
LOG_LEVEL=INFO
MAX_WORKERS=4
```

### 2. Pre-commit Hooks (Optional)

```bash
# Install pre-commit hooks
pre-commit install

# Run hooks manually
pre-commit run --all-files
```

### 3. Database Setup (If Using PostgreSQL)

```bash
# Create database
creatdb portfolio_db

# Run migrations (if applicable)
alembic upgrade head
```

## Verification

### 1. Test Installation

```bash
# Run Python and import key packages
python -c "import langchain; import fastapi; import pydantic; print('All imports successful!')"
```

### 2. Run Tests

```bash
# Run all tests
pytest

# Run with verbose output
pytest -v

# Run with coverage
pytest --cov=src tests/

# Run specific test file
pytest tests/test_specific.py
```

### 3. Code Quality Checks

```bash
# Format code with Black
black src/ tests/

# Check code style with Flake8
flake8 src/ tests/

# Type checking with mypy
mypy src/

# Sort imports with isort
isort src/ tests/
```

## IDE Setup

### Visual Studio Code

#### Extensions

1. **Python** (Microsoft)
   - Provides Python language support
   - Install: `ms-python.python`

2. **Pylance** (Microsoft)
   - Advanced Python language server
   - Install: `ms-python.vscode-pylance`

3. **Pytest** (LittleFoxTeam)
   - Test runner integration
   - Install: `littlefoxteam.vscode-python-test-adapter`

4. **Black Formatter** (Microsoft)
   - Code formatting
   - Install: `ms-python.black-formatter`

#### Settings (.vscode/settings.json)

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/venv/bin/python",
  "python.linting.enabled": true,
  "python.linting.pylintEnabled": false,
  "python.linting.flake8Enabled": true,
  "python.formatting.provider": "black",
  "python.testing.pytestEnabled": true,
  "python.testing.pytestArgs": ["tests"],
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "ms-python.black-formatter",
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.formatOnSave": true
  }
}
```

### PyCharm

1. **Configure Python Interpreter**
   - Settings → Project → Python Interpreter
   - Select the virtual environment

2. **Enable Code Inspections**
   - Settings → Editor → Inspections
   - Enable PEP 8 and type checking

3. **Configure Test Runner**
   - Settings → Tools → Python Integrated Tools
   - Set Default test runner to pytest

## Troubleshooting

### Virtual Environment Issues

**Problem**: Virtual environment not activating

```bash
# Solution: Recreate virtual environment
rm -rf venv
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
```

### Dependency Installation Issues

**Problem**: `pip install` fails with permission error

```bash
# Solution: Upgrade pip and use --user flag
pip install --upgrade pip
pip install --user -r requirements.txt
```

**Problem**: Conflicting dependencies

```bash
# Solution: Use Poetry for better dependency resolution
pip install poetry
poetry install
```

### Import Errors

**Problem**: `ModuleNotFoundError: No module named 'langchain'`

```bash
# Solution: Verify virtual environment is activated
which python  # Should show venv path

# Reinstall requirements
pip install -r requirements.txt
```

### Database Connection Issues

**Problem**: Cannot connect to PostgreSQL

```bash
# Solution: Check database is running
psql -U postgres -d postgres -c "SELECT 1"

# Verify DATABASE_URL in .env
echo $DATABASE_URL
```

### API Key Issues

**Problem**: `AuthenticationError` from LLM provider

```bash
# Solution: Verify API keys in .env
echo $OPENAI_API_KEY  # Should not be empty

# Ensure .env is loaded
python -c "from dotenv import load_dotenv; load_dotenv(); import os; print(os.getenv('OPENAI_API_KEY'))"
```

## Next Steps

1. Read the [Architecture Documentation](architecture.md)
2. Review the [Contributing Guidelines](contributing.md)
3. Explore the project structure
4. Run the test suite
5. Start developing!

## Getting Help

- Check existing issues on GitHub
- Review documentation in `/docs`
- Consult framework documentation:
  - [LangChain Docs](https://python.langchain.com/)
  - [FastAPI Docs](https://fastapi.tiangolo.com/)
  - [Pydantic Docs](https://docs.pydantic.dev/)

---

**Last Updated**: November 27, 2026

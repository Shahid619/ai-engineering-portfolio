# Contributing Guidelines

Thank you for your interest in contributing to the AI Engineering Portfolio! This document provides guidelines for contributing to this project.

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [Development Workflow](#development-workflow)
4. [Coding Standards](#coding-standards)
5. [Commit Messages](#commit-messages)
6. [Pull Request Process](#pull-request-process)
7. [Testing](#testing)
8. [Documentation](#documentation)

## Code of Conduct

This project adheres to a Code of Conduct that all contributors are expected to follow:

- Be respectful and inclusive
- Welcome diverse perspectives
- Focus on constructive feedback
- Report violations to project maintainers

## Getting Started

### 1. Fork the Repository

```bash
# Click "Fork" on GitHub
# Clone your fork
git clone https://github.com/YOUR_USERNAME/ai-engineering-portfolio.git
cd ai-engineering-portfolio
```

### 2. Add Upstream Remote

```bash
# Add upstream remote to stay in sync
git remote add upstream https://github.com/Shahid619/ai-engineering-portfolio.git

# Verify remotes
git remote -v
```

### 3. Set Up Development Environment

Follow the [Development Setup Guide](setup.md) to configure your environment.

## Development Workflow

### 1. Create a Feature Branch

```bash
# Update main branch
git fetch upstream
git checkout main
git merge upstream/main

# Create feature branch
git checkout -b feature/your-feature-name
```

### Branch Naming Conventions

- `feature/description` - New features
- `fix/description` - Bug fixes
- `docs/description` - Documentation updates
- `refactor/description` - Code refactoring
- `test/description` - Test additions
- `chore/description` - Maintenance tasks

### 2. Make Changes

```bash
# Make your changes
# Test frequently
pytest

# Format code
black src/ tests/
isort src/ tests/

# Check code quality
flake8 src/ tests/
mypy src/
```

### 3. Commit Changes

See [Commit Messages](#commit-messages) section for guidelines.

```bash
git add .
git commit -m "feat: add new feature description"
```

### 4. Push to Your Fork

```bash
git push origin feature/your-feature-name
```

## Coding Standards

### Python Style Guide

This project follows [PEP 8](https://www.python.org/dev/peps/pep-0008/) with the following additions:

#### Type Hints

All functions must include type hints:

```python
from typing import Optional, List, Dict, Any

def process_query(
    query: str,
    max_results: int = 10,
    filters: Optional[Dict[str, Any]] = None
) -> List[Dict[str, Any]]:
    """Process a query and return results.
    
    Args:
        query: The search query string
        max_results: Maximum number of results to return
        filters: Optional filters to apply
        
    Returns:
        List of result dictionaries
    """
    pass
```

#### Docstrings

Use Google-style docstrings:

```python
def retrieve_documents(
    query: str,
    top_k: int = 5
) -> List[Document]:
    """Retrieve relevant documents for a query.
    
    This function performs semantic search using embeddings
    to find the most relevant documents.
    
    Args:
        query: The search query
        top_k: Number of top results to return
        
    Returns:
        List of Document objects sorted by relevance
        
    Raises:
        ValueError: If query is empty
        ConnectionError: If vector database is unavailable
        
    Example:
        >>> docs = retrieve_documents("What is RAG?")
        >>> print(len(docs))
        5
    """
    pass
```

#### Naming Conventions

- **Classes**: `PascalCase` (e.g., `DocumentRetriever`)
- **Functions/Methods**: `snake_case` (e.g., `retrieve_documents`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `MAX_RETRIES`)
- **Private**: Prefix with `_` (e.g., `_internal_method`)

#### Code Organization

```python
# 1. Imports (standard library, third-party, local)
import os
from typing import Optional

import numpy as np
from langchain.llms import OpenAI

from .utils import helper_function

# 2. Constants
DEFAULT_MODEL = "gpt-4"
MAX_RETRIES = 3

# 3. Classes
class DocumentRetriever:
    pass

# 4. Functions
def retrieve_documents() -> None:
    pass
```

### Error Handling

```python
from typing import Optional

class ApplicationError(Exception):
    """Base application error"""
    pass

class ValidationError(ApplicationError):
    """Validation failed"""
    pass

def process_input(data: str) -> Optional[str]:
    """Process input with proper error handling."""
    try:
        if not data:
            raise ValidationError("Input cannot be empty")
        return data.strip()
    except ValidationError as e:
        logger.error(f"Validation error: {e}")
        raise
    except Exception as e:
        logger.error(f"Unexpected error: {e}")
        raise ApplicationError(f"Failed to process input: {e}") from e
```

## Commit Messages

Use conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that don't affect code meaning (formatting, etc.)
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `perf`: Code change that improves performance
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to build process, dependencies, etc.

### Examples

```
feat(retrieval): add hybrid search combining BM25 and semantic search

Implement hybrid retrieval strategy that combines:
- BM25 for keyword matching
- Semantic search using embeddings
- Reranking with cross-encoder

Fixes #123

feat(retrieval): add hybrid search combining BM25 and semantic search
fix(rag): handle missing metadata during document retrieval
docs(setup): improve installation instructions
refactor(api): simplify endpoint configuration
test(retrieval): add test cases for edge cases
chore(deps): update langchain to 0.1.0
```

## Pull Request Process

### 1. Create Pull Request

```bash
# Push your branch
git push origin feature/your-feature-name

# Create PR on GitHub
# Fill out the PR template completely
```

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Related Issues
Fixes #(issue number)

## Changes Made
- Change 1
- Change 2

## Testing
Describe testing performed

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Changes reviewed locally
```

### 2. Code Review

- Address all review comments
- Push updates to the same branch
- Request re-review when ready

### 3. Merge

- Ensure all checks pass
- Squash commits if requested
- Delete branch after merge

## Testing

### Unit Tests

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_retrieval.py

# Run with coverage
pytest --cov=src tests/

# Run with verbose output
pytest -v
```

### Test Structure

```python
import pytest
from src.retrieval import DocumentRetriever

class TestDocumentRetriever:
    """Test suite for DocumentRetriever"""
    
    @pytest.fixture
    def retriever(self):
        """Create retriever instance for testing"""
        return DocumentRetriever()
    
    def test_retrieve_documents(self, retriever):
        """Test document retrieval"""
        results = retriever.retrieve("test query")
        assert len(results) > 0
        assert all(hasattr(r, 'content') for r in results)
    
    def test_empty_query_raises_error(self, retriever):
        """Test that empty query raises error"""
        with pytest.raises(ValueError):
            retriever.retrieve("")
```

### Test Coverage

Aim for at least 80% code coverage:

```bash
pytest --cov=src --cov-report=html tests/
# Open htmlcov/index.html to view coverage report
```

## Documentation

### Code Documentation

- Add docstrings to all public functions and classes
- Include type hints
- Provide usage examples

### Project Documentation

- Update README.md if adding new features
- Update relevant docs in `/docs` folder
- Add examples if applicable

### Documentation Format

```markdown
# Feature Title

Brief description of the feature.

## Overview

Detailed explanation.

## Usage

```python
# Code example
```

## Configuration

Any configuration options.

## Troubleshooting

Common issues and solutions.
```

## Questions?

- Check existing issues and discussions
- Review documentation in `/docs`
- Open a new issue for questions

## Recognition

Contributors will be recognized in:
- CONTRIBUTORS.md file
- GitHub contributors page
- Release notes

Thank you for contributing!

---

**Last Updated**: November 27, 2026

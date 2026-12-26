# Contributing to Caelus

Thank you for your interest in contributing to Caelus! We welcome contributions from the community to help build a private, local-first AI desktop companion.

Caelus is an open-source project licensed under the MIT License. By contributing, you agree that your contributions will be licensed under its MIT License.

---

## 1. Development Prerequisites

Because Caelus integrates deeply with Windows platform APIs (`pywin32`, Windows Job Objects, and DPAPI keyring) and ships a Tauri v2 + Rust + React desktop app, the development environment requires:

- **Operating System:** Windows 10 or Windows 11 (64-bit).
- **Python:** Python 3.11 or higher (Python 3.12+ recommended).
- **Git:** Standard Git for Windows.
- **Node.js:** Node.js 20+ (for the `desktop/` React frontend and its Node test runner).
- **Rust:** A stable Rust toolchain (for the Tauri v2 desktop shell in `desktop/src-tauri/`).
- **Local LLM (Optional for GUI):** [Ollama](https://ollama.com/) installed locally with a compatible model (e.g., `llama3.1:8b` or `qwen2.5:7b`).

---

## 2. Setting Up Your Development Environment

1. **Clone the Repository:**
   ```powershell
   git clone https://github.com/Sudhan-io/Caelus.git
   cd Caelus
   ```

2. **Create and Activate a Virtual Environment:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. **Install Dependencies:**
   - **Full Installation (GUI, Speech, Memory, Dev & Test Tools):**
     ```powershell
     pip install -e ".[all]"
     ```
   - **Minimal Headless / Development Only:**
     ```powershell
     pip install -e ".[dev]"
     ```

---

## 3. Running the Automated Test Suite

All tests in Caelus are engineered to run completely offline with mocked endpoints, synthetic test fixtures, and simulated tool environments.

Run the test suite from the repository root:

```powershell
# Run the entire test suite
pytest

# Run tests with concise output
pytest -q

# Run a specific test module (e.g., Security Firewall)
pytest tests/test_firewall_integration.py -v
```

Desktop (Tauri + React) checks, from the repository root:

```powershell
# Rust unit tests for the Tauri shell
cargo test --manifest-path desktop/src-tauri/Cargo.toml

# Type-check and build the desktop frontend
npm --prefix desktop run build

# Desktop frontend unit tests
node --test desktop/tests/markdown.test.mjs
```

Before submitting a pull request, ensure that **100% of tests pass** with zero failures or unexpected regressions.

---

## 4. Code Contribution Expectations

To maintain code quality and security boundaries:

- **Security-First Architecture:** Any modifications involving tool execution, filesystem access, or external network calls must pass through `ExecutionFirewall` and respect permission gates. Never bypass confirmation dialogs for destructive actions.
- **Offline Test Integrity:** Tests must never make live external network calls (e.g., live Ollama or cloud APIs) or access real user files. Use `tmp_path` and synthetic test fixtures.
- **No Hardcoded Secrets or Credentials:** Never commit live API keys, tokens, personal filesystem paths, or private data. Use environment variables or the system keyring.
- **Type Annotations & Documentation:** Provide Python type annotations (`typing`) and clear docstrings for all new functions, classes, and modules.
- **Platform Compatibility:** Maintain compatibility with Windows 10/11 64-bit and dynamic `onedir` packaging (`caelus.spec`).

---

## 5. Submitting a Pull Request

1. **Fork and Branch:** Create a focused feature or fix branch from the repository's published default branch:
   ```powershell
   git checkout -b feature/your-feature-name
   ```

2. **Make Focused Changes:** Keep pull requests focused on a single issue, enhancement, or bugfix.
3. **Verify Locally:**
   - Run the full test suite (`pytest`).
   - Verify that no untracked files or temporary build artifacts are left in the repository (`git status`).
4. **Open a Pull Request:**
   - Provide a clear summary of what the PR does and why.
   - Reference any relevant issues.
   - Include test evidence showing that all unit and integration tests pass.

---

## 6. Security Issues

Please report any security vulnerabilities privately in accordance with our [SECURITY.md](SECURITY.md) policy rather than opening a public issue.

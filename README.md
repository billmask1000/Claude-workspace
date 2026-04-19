# Claude-workspace
# Claude CLI Workspace

## Overview
This repository serves as a cloud-based development environment specifically configured to run the Anthropic Claude Code CLI. By utilizing GitHub Codespaces, this environment ensures full compatibility with the necessary processor instruction sets (such as AVX), seamlessly bypassing local hardware limitations.

## Environment Setup
This workspace is designed to be launched directly within your browser. The Codespaces virtual machine comes pre-equipped with the necessary Node.js package managers.

### Installation Steps
1. Launch this repository within a new GitHub Codespace.
2. Open the integrated terminal (`` Ctrl + ` ``).
3. Install the Claude Code CLI by executing the following command:
   npm install -g @anthropic-ai/claude-code

## Usage

### Initializing Claude
To start the AI assistant, type the following command in your terminal and press Enter:
claude

*Note: Upon your first run, the system will prompt you to authenticate your Anthropic account to grant access.*

### Executing Python Scripts
You may create or upload custom Python files, such as `demo.py`, into this directory. Execute them using the standard terminal command:
python demo.py

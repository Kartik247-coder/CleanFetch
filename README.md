CleanFetch — Technology Stack & Dependencies
CleanFetch is designed with security, isolation, and minimal dependencies in mind. This document summarizes the technologies, libraries, tools, and environments used to build and run the project.
🛠️ Core Technologies
Python 3.12+
Python is the primary programming language used throughout CleanFetch.
It is responsible for:
Host-side CLI — implemented in cli.py
Web fetching and sandbox execution — implemented in entrypoint.py
Content sanitization — implemented in sanitizer.py
Search and request handling — implemented in the src/safe_fetch/ package
Docker
Docker provides the isolated execution environment for the web-fetching process.
CleanFetch runs the potentially untrusted fetching and parsing logic inside a disposable, isolated container rather than directly on the host machine.
The container is configured with security restrictions such as:
No root privileges
Read-only filesystem
Limited capabilities
Disposable execution environment
Network restrictions where applicable
This isolation helps reduce the impact of potentially malicious webpage content or browser-level exploits.
Alpine Linux
CleanFetch uses Alpine Linux as the base Docker image.
Alpine was selected because it is:
Lightweight
Minimal
Fast to start
Designed with a small system footprint
The smaller base image also helps reduce the overall attack surface of the sandbox.
📦 Python Standard Library
CleanFetch intentionally relies heavily on Python's standard library to minimize external dependencies and reduce supply-chain risk.
urllib
Used inside the Docker container to retrieve webpage content.
CleanFetch does not depend on third-party HTTP clients such as:
requests
httpx
It also avoids command-line utilities such as:
curl
wget
argparse
Used by the host-side CLI to define and parse command-line arguments and options.
subprocess
Used by the host CLI to launch the Docker sandbox and stream its output back to the user.
re
Python's regular-expression module is heavily used by the sanitization engine.
It helps detect and remove potentially dangerous patterns such as:
Hidden or suspicious content
Encoded payloads
Base64 strings
Hexadecimal strings
Delimiter manipulation
Potential exfiltration URLs
ipaddress
Used inside the sandbox to analyze IP addresses and determine whether a redirected URL points to localhost or another local/loopback address.
🔌 Third-Party Python Packages
CleanFetch intentionally keeps its third-party dependencies to a minimum.
The Docker container uses the following external packages for HTML parsing:
BeautifulSoup4
Package: beautifulsoup4
BeautifulSoup4 is used to parse and navigate HTML documents.
It allows CleanFetch to extract meaningful webpage text while filtering potentially dangerous or irrelevant HTML elements such as:
<script>
<style>
Hidden elements
Other non-content HTML components
This provides a cleaner representation of webpage content for downstream processing.
lxml
Package: lxml
lxml provides a fast C-based HTML/XML parser.
CleanFetch uses it together with BeautifulSoup4 to improve the performance and reliability of HTML parsing.
🧪 Testing & Quality Control
CleanFetch includes automated testing and code-quality tooling to maintain reliability and security.
Pytest
Package: pytest
Pytest is used to test different components of CleanFetch, including:
CLI behavior
Web-content sanitization
Injection detection
Search functionality
Docker execution
Security-related edge cases
The test suite includes malicious and adversarial HTML fixtures to verify that potentially dangerous content is handled correctly.
pre-commit
Tool: pre-commit
Pre-commit automatically runs configured quality checks before changes are committed.
It helps maintain:
Consistent code formatting
Code quality
Type and style checks
Repository standards
🏗️ Dependency Philosophy
CleanFetch follows a minimal-dependency security philosophy.
The project avoids unnecessary third-party packages wherever Python's standard library is sufficient.
The main goals are:
Reduce the attack surface
Minimize supply-chain dependencies
Keep the Docker image lightweight
Make the system easier to audit
Keep the sandbox simple and disposable
Dependency Overview
Component	Technology	Purpose
Programming Language	Python 3.12+	Core application logic
Containerization	Docker	Process isolation
Base Image	Alpine Linux	Lightweight sandbox environment
HTTP Fetching	urllib	Retrieve webpage content
CLI	argparse	Parse command-line arguments
Process Management	subprocess	Launch Docker sandbox
Sanitization	re	Detect and remove suspicious patterns
IP Validation	ipaddress	Detect local/loopback addresses
HTML Parsing	BeautifulSoup4	Parse and extract webpage content
HTML Parser	lxml	Fast HTML parsing
Testing	Pytest	Automated testing
Quality Control	pre-commit	Automated code-quality checks


🔄 High-Level Architecture
At a high level, CleanFetch follows this architecture:
User
  │
  ▼
Host CLI
(cli.py)
  │
  │ subprocess
  ▼
Docker Sandbox
  │
  ├── urllib
  │     │
  │     ▼
  │   Web Page
  │
  ├── BeautifulSoup4
  │     │
  │     ▼
  │   Parsed Content
  │
  └── Sanitization
        │
        ▼
   Clean Output
        │
        ▼
     Host CLI
        │
        ▼
       User
The key security principle is that untrusted web content is processed inside the isolated Docker environment before being returned to the host application.

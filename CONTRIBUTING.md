CONTRIBUTING: How to request GitHub actions (MCP)

Overview
- Use these templates to avoid errors. Always provide owner and repo. For file operations, provide branch.

Available actions
- create_branch
- create_or_update_file
- push_files
- get_file_contents
- create_repository
- search_repositories

Rules
- owner and repo are always required
- branch is required for create_or_update_file and push_files
- path must be exact with extension and correct case
- content must be plain text string (no JSON objects). For multi-line, write content: <<bloc>> in your request and paste raw text
- add a clear commit message
- updating a file requires sha. I can fetch it via get_file_contents with ref refs/heads/<branch>
- directories in get_file_contents must end with a slash /
- default path for get_file_contents is /

Defaults
- owner defaults to M-Tismos
- branch defaults to main
Tell me if you want these defaults locked for the session

Templates (copy, edit, and send)

Create a branch
Action: create_branch
owner: M-Tismos
repo: <repo>
branch: <new_branch>
from_branch: <source_branch or omit for repo default>

Create or update a file
Action: create_or_update_file
owner: M-Tismos
repo: <repo>
branch: <branch>
path: <path/filename.ext>
content: <<paste raw content here>>
message: <commit message>
sha: <file SHA if updating, otherwise omit>

Push multiple files in one commit
Action: push_files
owner: M-Tismos
repo: <repo>
branch: <branch>
message: <commit message>
files:
- path: <path/name1.ext>
  content: <<content1>>
- path: <path/name2.ext>
  content: <<content2>>

Read a file or list a directory
Action: get_file_contents
owner: M-Tismos
repo: <repo>
path: </ or folder/ or path/name.ext>
ref: refs/heads/<branch> or omit for default branch

Create a repository
Action: create_repository
name: <repo_name>
description: <optional>
private: <true or false>
organization: <optional>
autoInit: <true or false>

Search repositories
Action: search_repositories
query: user:M-Tismos <keywords>
sort: updated
order: desc
page: 1
perPage: 10

Checklist
- owner and repo always set
- for file ops: existing branch specified
- path includes exact extension and correct subfolders and case
- content in plain text, avoid binaries
- clear commit message
- provide sha when updating
- if unsure about path or branch, ask first with get_file_contents

Commit message recommendation
- Use Conventional Commits, for example:
  docs: add contributing guide
  feat: add new feature
  fix: correct bug

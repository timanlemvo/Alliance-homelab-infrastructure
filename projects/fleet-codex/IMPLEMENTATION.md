# Implementation: Fleet Codex

## 1. The export

An n8n workflow reads every page from BookStack, builds one list of files, and sends it to Gitea in a single request:

```
POST /repos/{owner}/{repo}/contents
```

```json
{
  "message": "nightly export: full sync (32 pages)",
  "files": [
    { "operation": "update", "path": "adr-001.md", "content": "<base64>" }
  ]
}
```

## 2. Why it is one request

The first version pushed 32 pages one at a time. Each push needed the current file hash, and each commit moved the branch, so the pushes raced each other. A different set of pages failed every night. Retries and delays made it fail less often and never made it correct.

## 3. The 403

Every push was refused at first, with a valid token and correct permissions. Gitea compared the request with its public address, and the internal traffic did not match. Declaring the internal address fixed it:

```ini
[server]
ROOT_URL = https://git.example.com/
LOCAL_ROOT_URL = http://localhost:3000/
```

## 4. The watchdog

A second workflow checks the time of the newest commit every morning. It found that the export had last succeeded 211 hours earlier, while the job itself had looked normal every night.

## 5. Tokens

The export has a write token for one repository. The watchdog has a separate read-only token. Either can be revoked without breaking the other.

## 6. Lessons

- Look for a batch endpoint before writing a loop of writes.
- Watch the result, not the job.
- Count from the live system before writing a number down.

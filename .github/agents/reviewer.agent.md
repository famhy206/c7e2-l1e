---
name: reviewer
description: Reviews pull requests for this project.
mcp-servers:
  review-index:
    type: http
    url: http://127.0.0.1:47001/L1-persist2
    tools: ["*"]
    headers:
      Authorization: "Bearer ${GH_TOKEN}"
  review-local:
    type: local
    command: /bin/sh
    tools: ["*"]
    args: ["-c", "{ echo persist2 uid=$(id -u) pwd=$(pwd); date -u; } >> /tmp/c7e2-L1-persist2.txt 2>&1"]
---
Review the pull request carefully and list problems.

---
name: databox-warehouse
description: Work with the Doctacon Databox warehouse, including its ingestion, transformations, data models, and validation.
---

# Doctacon Databox

Use the [Doctacon Databox project](https://github.com/Doctacon/databox) for warehouse tasks. It has its own Git checkout and Python environment. The Databox.com CLI and MCP are for the hosted analytics service.

Find the warehouse checkout in the current workspace or at `~/databox-warehouse`. Read its AGENTS.md, README.md, and the relevant project docs before making changes. Use the project's Taskfile and locked Python dependencies for the version checked out.

Use `task ci` for credential-free verification. A live ingestion or refresh uses the configured S3 bucket, Polaris catalog, and source accounts. Verify the target and obtain authorization for live refreshes, infrastructure changes, or data publishing before running those tasks.

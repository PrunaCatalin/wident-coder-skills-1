# sast

Static analysis skills. Each folder is one vulnerability class. They come from [utkusen/sast-skills](https://github.com/utkusen/sast-skills) (MIT, copyright Utku Sen). The license is in this folder.

A scan starts with `sast-analysis`, then the detection skills, then `sast-report`.

| Skill | What it is |
|---|---|
| sast-analysis | Codebase reconnaissance, architecture, entry points, data flows |
| sast-sqli | SQL injection |
| sast-graphql | GraphQL injection |
| sast-xss | Cross-site scripting |
| sast-rce | Remote code execution: command injection, eval, unsafe deserialization |
| sast-ssrf | Server-side request forgery |
| sast-idor | Insecure direct object reference |
| sast-xxe | XML external entity |
| sast-ssti | Server-side template injection |
| sast-jwt | Insecure JWT |
| sast-missingauth | Missing authentication and broken function-level authorization |
| sast-pathtraversal | Path and directory traversal |
| sast-fileupload | Insecure file upload |
| sast-hardcodedsecrets | Hard-coded secrets |
| sast-businesslogic | Business logic flaws: price, workflow, race conditions |
| sast-report | One report of the findings, ranked by severity |

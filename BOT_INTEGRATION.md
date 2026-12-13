# 🤖 Discord Bot & Automation Integration

The **Platinum DevOps Suite** is designed with a "headless-first" philosophy. All core commands support a \`--json\` flag, allowing external applications (like a Node.js Discord bot) to leverage the unit's management logic without a rewrite.

---

## 🏗️ Architecture: The Python Bridge

Instead of porting logic to JavaScript, the bot acts as a **controller** that executes the Python tools as child processes and consumes the results.

### Prerequisites
The server hosting the bot must have:
- **Python 3.10+**
- **Rich & Requests Libraries**: \`pip install rich requests\`
- **System Tools**: \`git\`, \`steamcmd\`, \`hemtt\`

---

## 💻 Node.js Implementation Pattern

We recommend using the \`child_process\` module with \`async/await\` for a clean integration.

### Example: The Core Bridge
\`\`\`javascript
const { exec } = require('child_process');
const path = require('path');

/**
 * Execute a TAG UK command and return the parsed result.
 * @param {string} subCommand - The tool command (e.g., 'dashboard')
 * @returns {Promise<Object>}
 */
async function callUnitTool(subCommand) {
    const managerPath = path.resolve(__dirname, './tools/workspace_manager.py');
    
    return new Promise((resolve, reject) => {
        exec(\`python3 "${managerPath}" --json \${subCommand}\`, (error, stdout, stderr) => {
            if (error) {
                console.error(\`Tool Error: \${stderr}\`);
                return reject(error);
            }
            try {
                resolve(JSON.parse(stdout));
            } catch (e) {
                reject(new Error("Failed to parse tool JSON output"));
            }
        });
    });
}
\`\`\`

---

## 📊 Supported JSON Commands

| Command | Bot Usage | JSON Structure |
| :--- | :--- | :--- |
| \`dashboard\` | Unit-wide status summary | Array of Project Objects (version, components, etc) |
| \`gh-runs\` | Monitoring CI/CD health | Workflow status matrix per repository |
| \`audit-updates\` | Checking for mod updates | List of mods requiring Steam updates |
| \`workshop-info\` | Getting mod metadata | Real-time Steam timestamps and sizes |
| \`classify-mod\` | Single mod requirement check | Probability scores and evidence snippets |
| \`modlist-classify\` | Batch modlist audit | Comprehensive breakdown of a preset's sides |

---

## 🛠️ Handling Real-time Progress
For long-running commands like \`sync\` or \`build\`, avoid \`exec\` and use **\`spawn\`** to stream progress back to a Discord channel:

\`\`\`javascript
const { spawn } = require('child_process');

const child = spawn('python3', ['./tools/workspace_manager.py', 'sync']);

child.stdout.on('data', (data) => {
    // Forward progress to Discord Embed
    console.log(\`Progress: \${data}\`);
});
\`\`\`

---
### 📖 Related Pages
- [Unit Intelligence Dashboards](Unit-Intelligence)
- [Workshop Information](Workshop-Info)

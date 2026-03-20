# Agent Browser - Usage Rules

## Installation (required once per new session)

Each new session starts from a fresh container. Run these steps to install everything:

### 1. Install agent-browser CLI and proxy-chain

```bash
npm i -g agent-browser proxy-chain
```

### 2. Download Chrome

The built-in `agent-browser install` may fail due to DNS issues in this environment. Download Chrome manually:

```bash
curl -sL https://googlechromelabs.github.io/chrome-for-testing/last-known-good-versions-with-downloads.json | python3 -c "
import sys, json
data = json.load(sys.stdin)
stable = data['channels']['Stable']
for d in stable['downloads']['chrome']:
    if d['platform'] == 'linux64':
        print(d['url'])
" | xargs -I{} curl -L -o /tmp/chrome-linux64.zip {}
mkdir -p ~/.cache/agent-browser
unzip -o /tmp/chrome-linux64.zip -d ~/.cache/agent-browser/
rm /tmp/chrome-linux64.zip
```

### 3. Copy config to global location

```bash
mkdir -p ~/.agent-browser
cp agent-browser.json ~/.agent-browser/config.json
```

## Proxy Setup (required before first use in a session)

The environment uses an authenticated proxy. Chrome cannot handle proxy auth natively, so a local proxy bridge is required.

### 1. Start the proxy bridge

```bash
NODE_PATH=$(npm root -g) node /tmp/proxy-bridge.js &
```

If `/tmp/proxy-bridge.js` doesn't exist, create it first:

```bash
cat > /tmp/proxy-bridge.js << 'SCRIPT'
const ProxyChain = require('proxy-chain');
const upstreamProxy = process.env.HTTP_PROXY;
const server = new ProxyChain.Server({
    port: 18080,
    prepareRequestFunction: () => ({
        upstreamProxyUrl: upstreamProxy,
    }),
});
server.listen(() => {
    console.log(`Local proxy listening on port 18080`);
});
SCRIPT
```

Ensure `proxy-chain` is installed globally: `npm i -g proxy-chain`

### 2. Configuration

The file `~/.agent-browser/config.json` auto-configures:
- Chrome executable path
- Local proxy (`http://127.0.0.1:18080`)
- HTTPS error bypass (needed for proxy SSL interception)

No extra flags needed when running from a directory — config is auto-detected.

## Core Workflow

```bash
# 1. Navigate
agent-browser open <url>

# 2. Snapshot (get interactive element refs like @e1, @e2)
agent-browser snapshot -i

# 3. Interact using refs
agent-browser click @e1
agent-browser fill @e2 "text"
agent-browser select @e3 "option"

# 4. Re-snapshot after any navigation or DOM change
agent-browser snapshot -i
```

## Key Commands

| Action | Command |
|---|---|
| Open URL | `agent-browser open <url>` |
| Snapshot | `agent-browser snapshot -i` |
| Click | `agent-browser click @ref` |
| Fill input | `agent-browser fill @ref "text"` |
| Select dropdown | `agent-browser select @ref "value"` |
| Get text | `agent-browser get text @ref` |
| Screenshot | `agent-browser screenshot` |
| Wait for load | `agent-browser wait --load networkidle` |
| Wait for element | `agent-browser wait @ref` |
| Close session | `agent-browser close` |

## Important Rules

- **Always re-snapshot** after clicking links, submitting forms, or any DOM change — refs are invalidated.
- **Always close** the browser session when done: `agent-browser close`
- **Chain commands** with `&&` when you don't need intermediate output.
- **Run separately** when you need to read snapshot output before the next step (e.g., discover refs then interact).
- **Proxy bridge must be running** before any `agent-browser open` command. Check with: `curl -s http://127.0.0.1:18080 >/dev/null && echo "OK" || echo "Not running"`

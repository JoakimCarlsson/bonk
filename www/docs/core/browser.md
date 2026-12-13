# Browser

The `Browser` represents a running Chrome instance. It manages the WebSocket connection, browser contexts, and the Chrome process lifecycle.

## Launch

Start a new Chrome process:

```go
b, err := bonk.Launch()
if err != nil {
    log.Fatal(err)
}
defer b.Close()
```

## Launch Options

```go
b, err := bonk.Launch(
    bonk.Headless(false),              // show browser window
    bonk.Stealth(true),                // anti-detection (default: true)
    bonk.ChromePath("/usr/bin/chromium"), // explicit binary path
    bonk.UserDataDir("./profile"),     // persistent profile directory
    bonk.Args("--proxy-server=socks5://localhost:1080"),
    bonk.Env("DISPLAY=:1"),
    bonk.WithLogger(slog.Default()),   // log all CDP messages
)
```

| Option | Default | Description |
|--------|---------|-------------|
| `Headless(bool)` | `true` | Run Chrome without a visible window |
| `Stealth(bool)` | `true` | Enable anti-detection measures |
| `ChromePath(string)` | auto-detect | Path to Chrome binary |
| `UserDataDir(string)` | temp dir | User data directory (temp dir cleaned up on Close) |
| `Args(...string)` | — | Additional Chrome command-line flags |
| `Env(...string)` | — | Additional environment variables |
| `WithLogger(*slog.Logger)` | — | Enable CDP message logging |

## Connect to Existing Browser

Pass the browser-level Chrome DevTools Protocol WebSocket URL to `bonk.Connect`. For a local Chrome started with `--remote-debugging-port`, use the `webSocketDebuggerUrl` returned by `/json/version`. For hosted Chrome, use the complete `wss://` URL supplied by the browser host, including any path and query. A hosted endpoint can grant control of the browser, so read it from protected configuration and keep it out of logs.

```go
func checkBrowser() error {
    endpoint := os.Getenv("CHROME_CDP_URL")
    if endpoint == "" {
        return errors.New("set CHROME_CDP_URL to the browser WebSocket URL")
    }

    b, err := bonk.Connect(endpoint)
    if err != nil {
        return errors.New("could not connect to Chrome")
    }

    ctx, err := b.NewContext()
    if err != nil {
        return errors.New("could not create a test context")
    }
    defer ctx.Close()

    page, err := ctx.NewPage()
    if err != nil {
        return errors.New("could not create a test page")
    }
    return page.SetContent("<h1>Browser connection check</h1>")
}
```

Run this check as a short-lived command. In a long-running process, reuse the connection and close each job's context when it finishes. Call `b.Close()` only when you intend to shut down the attached Chrome. The example assumes a dedicated test session that you manage separately. For a hosted example, see the [virtual browser setup guide](https://cloudbrowser.tv/virtual-browser#virtual-browser-automation).

`WithLogger` enables CDP logging. Use `ChromePath`, `UserDataDir`, and other process launch options with `Launch`; `Connect` attaches to the Chrome process that is already running.

## Create Contexts

```go
ctx, err := b.NewContext()
```

See [Context](context.md) for context options.

## Close

`Close()` performs a graceful shutdown:

1. Disposes all browser contexts and their pages
2. Sends `Browser.close` CDP command
3. Waits up to 5 seconds for the process to exit
4. Sends SIGTERM, waits another 5 seconds
5. Sends SIGKILL if still running
6. Cleans up temporary directories

Steps 3–6 apply to Chrome launched by bonk. Step 2 applies to both launched and attached browsers.

```go
b.Close()
```

## Connection Recovery

If the WebSocket connection drops unexpectedly, you can reconnect:

```go
b.OnDisconnect(func() {
    log.Println("connection lost, reconnecting...")
    if err := b.Reconnect(); err != nil {
        log.Fatal("reconnect failed:", err)
    }
})
```

`Reconnect()` re-dials the stored WebSocket URL, creates a new RPC connection, and restarts the message listener. Existing browser contexts and pages will need to be re-created.

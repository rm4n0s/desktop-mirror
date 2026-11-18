# CLAUDE.md

Guidance for Claude Code when working in this repository (Go, hosted on GitHub).

## Commands
- Build: `go build ./...`
- Test all: `go test -race -tags debug_mode ./...` and `go test ./...` (since Glutter 1.17 a build without tags is a release build; `-tags debug_mode` makes a debug build, which the UI tests need)
- Test one package: `go test ./internal/foo -run TestName -v`
- Vet: `go vet ./...`
- Lint: `golangci-lint run`
- Format: `gofmt -w .` (or `goimports -w .`)
- After changing dependencies: `go mod tidy`

## Definition of done
Before reporting a task as finished, run `gofmt`, `go vet ./...`, `golangci-lint run` and `go test -race -tags debug_mode ./...` (and `go test ./...`, a release build), and fix anything they report. Say so explicitly if any step was skipped or failed.

## Layout
- `cmd/<app>/` holds entry points; keep `main.go` thin
- `internal/` holds application code
- Tests live next to the code (`foo_test.go`)

## Go conventions
- Never ignore a returned error; handle it or return it
- Pass `context.Context` as the first parameter of anything that does I/O
- Tests are table-driven
- No global mutable state; inject dependencies through constructors
- Prefer the standard library. Ask before adding a new dependency (exception: `github.com/rm4n0s/errors`, see below)

## Error handling
Use `github.com/rm4n0s/errors` for all errors. Never use `fmt.Errorf`, and never import the standard library `errors` package: this package re-exports `errors.Is`, `errors.As` and `errors.Unwrap`, so a single import covers everything.

**Creating errors**
- New failure with a fixed message: `errors.New("Tag", "message", "key", value, ...)`
  - Tag: short PascalCase name of the failure, e.g. `UserAlreadyExists`
  - Trailing arguments are key/value metadata pairs, e.g. `"email", user.Email`
- New failure with a formatted message: `errors.NewErrf("Tag", "format %s", arg)`
- Wrapping an error that is NOT already an `*errors.Error` (stdlib, database driver, third-party): `errors.NewErr("Tag", err)`. Add metadata by chaining `.SetMetadata("key", value)`
- Every `New`, `NewErr` and `NewErrf` call captures the stack at that point

**Propagating errors**
- If the error already came from this package, return it untouched: `return err`. Re-wrapping it would replace the Tag and the stack and break route tests
- Functions return the plain `error` interface, never `*errors.Error` (avoids the non-nil-interface-holding-nil-pointer bug)
- `errors.FromError(err)` is a plain type assertion. It fails if something else wrapped the error, so don't wrap these errors with anything

**Inspecting errors**
- `appErr, ok := errors.FromError(err)`, then use `appErr.Tag`, `appErr.Metadata`, `appErr.Message`
- Use `errors.Is` / `errors.As` / `errors.Unwrap` for the underlying cause stored in `OriginalErr`

**Testing errors**
- Every new failure case gets its own unique Tag and a test that asserts the route, not just that an error occurred:
  ```go
  appErr, ok := errors.FromError(err)
  if !ok {
      t.Fatalf("expected *errors.Error, got %T", err)
  }
  if !appErr.HasRoute("UserService.CreateUser->UserRepository.Save.UserAlreadyExists") {
      t.Errorf("unexpected failure path: %s", appErr.Route())
  }
  ```
- A route lists the call chain from outermost to innermost (`Type.Method` or `Func`, joined by `->`) and ends with the Tag. `HasRoute` matches by substring
- Log errors with `slog`, passing the error as an attribute (`slog.Error("failed", "err", err)`): `*errors.Error` is an `slog.LogValuer` (errors v0.2.0 has no `ToJson` that returns an error)

## Git and GitHub
- Never commit or push directly to `main`; work on a branch named `feat/...` or `fix/...`
- Commit messages: imperative mood, e.g. "Add retry to client"
- Use the `gh` CLI for PRs, issues and CI: `gh pr create`, `gh pr view`, `gh run list`
- PRs: short description, link the issue (`Closes #123`), keep them small
- CI runs in GitHub Actions (`.github/workflows/`); make sure it passes before marking a PR ready

## Don't
- Don't edit generated files (`*.pb.go`, `*_gen.go`); regenerate them with `make generate`
- Don't commit secrets or `.env` files
## Project notes
- Only `internal/ui` imports glutter (`github.com/rm4n0s/glutter`); keep new logic in UI-free packages so it tests without a display. Design and decisions are in `docs/SPEC.md`
- Building needs Go 1.27. On Linux: FFmpeg dev files with libvpx (for `internal/media/ffmpeg`, VP8 through cgo) and the camera is V4L2 (pure Go). On a Mac: Xcode's command line tools only; the codec is H.264 through VideoToolbox (`internal/media/vtbox`, cgo) and the camera is AVFoundation (`internal/camera/avf_darwin.go`, Objective-C in the cgo preamble), chosen by the build tag `darwin && cgo` (`cmd/desktop-mirror/codec_*.go`, `rtc.Config.Codec`). Without cgo `internal/media/ffmpeg` is a stub whose factories fail with `FFmpegUnavailable` and a Mac lists no camera, which lets the rest build and test anywhere
- A test never turns a Mac's camera on by itself: `TestCaptureDeliversFrames` runs on macOS only with `DESKTOP_MIRROR_CAMERA_TEST=1`. A missing camera is reported before the user is asked for the permission
- The widget tree runs on the UI thread. `State.SetState` is safe from any goroutine; change the view model only through the `update` function the page hands its host
- UI tests use `gluttertest` (fake platform, no display) against a fake `host`; `foundation.DebugMode` must be on, which takes `-tags debug_mode` since Glutter 1.17 (without it they skip)

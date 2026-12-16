# IB Labs

Source code for **IB Labs**, Maxim's IB past-paper tracker. The whole app is a single file: `index.html`.

## Where the real source lives

The live app is a **Claude artifact** (`24aa7ac2-519e-4000-8b80-0f105ec812a7`). That artifact is the source of truth. This repo is a copy of it, updated by Claude each time a new build is published.

**Only Claude can publish.** Pushing to this repo does not change the live app. To put a change live, ask Claude in the IB Labs project to publish it.

## It only runs inside Claude

The app uses APIs that exist only when it runs as a Claude artifact:

- **Storage** – saved state between visits
- **Database** – `db.collection(...)` / `db.doc(...)` (papers, sessions, bug reports)
- **`claude.use(...)`** – connectors such as Google Calendar
- **Desktop** – menu bar and notifications in the installed Claude desktop app

Opened as a plain web page, these calls fail. You can still read and edit the code anywhere, but test it by asking Claude to publish it.

## Working with other tools (Gemini, ChatGPT, Claude Code)

1. **Pull before you edit.** Claude commits after every build, so your copy may be out of date.
2. **Edit `index.html`** in any tool. Keep the storage, database, `claude.use` and desktop calls as they are unless you mean to change them.
3. **Push your change** (or paste it back to Claude).
4. **Ask Claude to publish.** Claude checks the change against the Claude-only parts and puts it live as a new build.
5. **Don't let two tools edit at once**, or one will overwrite the other.

## Music

`music/tracks.json` lists the focus-music tracks and their artists. The audio files themselves (about 180 MB of `.webm`/`.mp3`) stay in the artifact and are not copied here, so music won't play from this repo.

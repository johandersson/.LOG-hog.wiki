# .LOG-hog Wiki

Welcome to the **.LOG-hog** wiki.  
.LOG-hog is a very lightweight, cross-platform, pure Java app (no dependencies) for fast note-taking with **encryption-first local storage**.

## What is .LOG-hog?

.LOG-hog is inspired by classic `.LOG` workflows, but built for modern local security:

- Fast timestamped entry workflow
- Strong encrypted storage (AES-GCM)
- Password-based key derivation (PBKDF2)
- Search, filtering, markdown rendering
- Automatic backups and practical tamper hardening

## Project Goals

- Keep writing friction low (quick capture, no workflow overhead)
- Protect sensitive local notes by default
- Stay portable, pure Java and dependency free (no extra libs for safety and to be light weight)
- Work consistently on Windows, macOS, and Linux


## Quick Start

### Requirements
- Java 17 or newer

### Build (Linux/macOS)
```bash
cd src
chmod +x build.sh
./build.sh
```

### Build (Windows)
```bash
cd src
build.bat
```

### Run
```bash
java -jar build/loghog.jar
```

### Run tests
```bash
bash src/run_tests.sh
```

## Security

If you discover a vulnerability, please report it privately using GitHub Security Advisories:

- **Report here:** https://github.com/johandersson/.LOG-hog/security/advisories/new

Please avoid opening public issues for unpatched vulnerabilities.

## Documentation Map

- **README.md** – overview, features, usage
- **ARCHITECTURE.md** – internal structure/design
- **CHANGELOG.md** – release history
- **LICENSE.md** – GPLv3 license terms
- `src/encryption.md` – encryption/security implementation notes

## Contributing

Contributions are welcome.  
For changes touching encryption, storage, or lock/unlock behavior, include clear reasoning and tests where relevant.

## License

.LOG-hog is licensed under **GNU GPL v3**.  
See [`LICENSE.md`](../blob/main/LICENSE.md) in the repository.


If you want, I can also draft the next 3 wiki pages (`Installation`, `Security Model`, `FAQ`) in the same style.

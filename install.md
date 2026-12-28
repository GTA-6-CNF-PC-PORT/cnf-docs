# Install

Build **1.0.2.1**, Windows 10/11 x64, AVX2.

1. Download `CNF-Setup.exe` and `SHA256SUMS.txt`.
2. `Get-FileHash -Algorithm SHA256 .\CNF-Setup.exe`, compare.
3. Install outside the game folder.
4. **Settings → Folders**, point at the game folder.
5. **Verify bindings**, fix what it flags.

| Path | Contents |
|---|---|
| Install folder | Executable, `bindings.ini`, prompt sets, logs |
| `%APPDATA%\app.cnf.launcher\data\7952987A\` | Save backups |
| Game folder | Untouched |

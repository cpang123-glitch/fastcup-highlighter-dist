# FastCup Highlighter — distribution channel

This repository is a public delivery channel only. It contains:

- version.json — plain metadata (version numbers, tags, asset names, SHA-256 of plaintext zips);
- GitHub Release assets — AES-256-CBC encrypted zip archives (.enc).

No extension source code is stored here. Decryption keys are embedded only into builds handed to trusted users. Anonymous visitors can download ciphertext but cannot read it.

# Secure Image Transfer System

**Repo:** [vvvvvivekkk/Secure-Image-Transfer-System](https://github.com/vvvvvivekkk/Secure-Image-Transfer-System) · **Last commit:** Mar 2026 · **Tier:** Small security project

A Tkinter desktop app that encrypts images with AES-256-CBC (PKCS7 padding), sends the `.enc` file over SMTP-SSL, and lets the receiver download it over IMAP and decrypt losslessly. Modules: `encryptor.py`, `decryptor.py`, `key_manager.py`, `email_sender.py`, `email_receiver.py`, `gui.py`.

**Limitations (worth knowing for interviews):** keys come from a plain SHA-256 of the password; a real KDF (PBKDF2/scrypt/Argon2 with salt) is the right choice. CBC without a MAC has no integrity check; AES-GCM would fix both. Commits a `project_report.md.resolved` artefact.

**Brief:** "Built a Python/Tkinter tool for AES-256 image encryption and email transfer (SMTP/IMAP)." Mention that you'd move to AES-GCM + a salted KDF; it shows security judgement.

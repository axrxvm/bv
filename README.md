# **BLACK VAULT — Final Architecture & Development Specification**

ARCHITECTURE APPROVED

BV v1.0

Single-user

**Project codename:** Black Vault (BV)\
**Category:** Self-hosted, encrypted personal knowledge management system\
**Deployment:** Debian home server\
**Remote access:** Tailscale only\
**Primary storage format:** Markdown\
**Backup:** Automatic encrypted GitHub synchronization\
**Clients:** Any modern web browser, including mobile browsers

The decisions establish a clear direction: BV will be a private, single-user, zero-knowledge-capable knowledge base, not a conventional multi-user web application.

There is one architectural principle I want to establish:

**Your server should store and transport your information, not have the ability to read it.**

This principle will influence almost every technical decision below.

# **1. System overview**

# **BLACK VAULT**

SYSTEM ARCHITECTURE · BV 1.0

**Client devices**

Mac · Windows · Linux · Android · iOS

Browser-based

Private Tailscale network · HTTPS

**BV Web Application**

Encryption

Browser-side

Search

Decrypted locally

Markdown

Record management

Audit

Privacy-conscious

**Debian server**

Encrypted storage · API · Git sync worker

**Private GitHub repository**

Ciphertext only

Encrypted records · Attachments · Version history

## **Architecture rules**

1. Plaintext records must never be written to the server's persistent storage.
2. Encryption and decryption happen on trusted client devices.
3. GitHub must never receive readable records or attachments.
4. BV must not require an internet-facing login endpoint.
5. The application must work across devices without requiring a separate native application.
6. Losing the server must not mean losing the vault.

# **2. Technology stack**

These are the technologies I'd actually use for the project.

| Layer             | Technology               | Purpose                            |
| ----------------- | ------------------------ | ---------------------------------- |
| Frontend          | Next.js + TypeScript     | Web application                    |
| Styling           | Tailwind CSS             | Interface                          |
| UI components     | shadcn/ui                | Reusable components                |
| Markdown editor   | CodeMirror 6             | Writing and editing                |
| Markdown renderer | remark + rehype          | Rendering                          |
| Encryption        | libsodium                | Cryptographic operations           |
| Key derivation    | Argon2id                 | Password-based key derivation      |
| Storage           | Filesystem               | Encrypted Markdown and attachments |
| Metadata          | SQLite                   | Record IDs, versions, sync state   |
| Search            | Client-side search index | Full-text search                   |
| Backend           | Next.js API              | Application endpoints              |
| Deployment        | Docker Compose           | Container management               |
| Networking        | Tailscale                | Private access                     |
| Backup            | Git + GitHub             | Encrypted versioned backup         |

### **Why not PostgreSQL?**

You don't need a database server for a single-user application. SQLite is lightweight, dependable, and easy to back up.

More importantly, your actual knowledge base remains Markdown-based rather than being locked inside a database.

### **One important correction to the zero-knowledge design**

There is a subtle security issue with browser-based encryption.

If the server itself serves the JavaScript application, a compromised server could theoretically serve modified JavaScript designed to capture your encryption key.

Therefore, BV should:

- Bundle all application dependencies locally.
- Avoid third-party analytics and external scripts.
- Use a strict Content Security Policy.
- Use signed, versioned application releases.
- Keep encryption keys out of server-side application code.

This provides a much stronger security boundary, although a fully compromised device or maliciously modified application can still compromise an unlocked vault.

# **3. Encryption architecture**

Critical subsystem

This is the most important part of BV.

## **Key hierarchy**

I recommend a two-level key architecture.

**Master passphrase**

Known only to you

Argon2id + unique salt

**Key-encryption key (KEK)**

Derived on the client

Unlocks encrypted vault key

**Random vault encryption key**

Used for records and attachments

Authenticated encryption

**Markdown**

Encrypted records

**Attachments**

Encrypted files

### **Cryptographic choices**

- Password derivation: Argon2id, with parameters benchmarked on your devices.
- Encryption: XChaCha20-Poly1305.
- Unique random nonce for every encryption operation.
- Cryptographically secure random key generation.
- Authenticated encryption to detect tampering.
- Separate key derivation contexts for different purposes.

The vault key should be randomly generated, not directly derived from your password.

### **Recovery mechanism**

This is non-negotiable.

If you forget your master passphrase and lose your recovery material, nobody should be able to recover your vault.

BV should generate a high-entropy recovery key during initial setup.

You must be able to:

- Download a recovery kit.
- Restore the vault on a new device.
- Change your master passphrase without re-encrypting every record.
- Rotate the vault key when necessary.

The recovery key must never be stored in GitHub or on the Debian server.

# **4. Data architecture**

## **Directory structure**

The logical structure and physical encrypted storage should be separate.

Your browser sees a normal knowledge base:

```
BlackVault/
│
├── People/
│   ├── person-alpha.md
│   └── person-beta.md
│
├── Places/
│   └── location-alpha.md
│
├── Organizations/
│   └── organization-alpha.md
│
├── Notes/
│   └── note-001.md
│
└── Attachments/
    ├── image-001.png
    └── document-001.pdf
```

The server and GitHub see something like:

```
vault-data/
│
├── manifest.enc
│
├── records/
│   ├── 7f2a.enc
│   ├── 9b4c.enc
│   └── c8d1.enc
│
├── attachments/
│   ├── a183.enc
│   └── b492.enc
│
├── audit/
│   └── events.enc
│
└── vault-metadata/
    └── key-envelope.enc
```

The server should only receive opaque record identifiers and encrypted content.

Even filenames, tags, titles, and relationship metadata should be encrypted where practical.

Some operational metadata, such as ciphertext size and modification time, may still be observable. This should be documented as a limitation rather than claiming perfect metadata privacy.

## **Record format**

Every record will have:

- A unique UUID.
- A record type.
- A creation timestamp.
- An updated timestamp.
- Markdown content.
- Tags.
- Related record IDs.
- Optional attachments.

Example of what you edit:

```
---
id: 7f2a-xxxx
type: person
created: 2026-12-07
tags:
  - professional
---

# Person Alpha

## Overview

General notes.

## Observations

- Initial entry.

## References

- Public reference URL.

## Related

- [[organization-alpha]]
```

The frontmatter and entire Markdown document are encrypted together before reaching the server.

### **Backlinks**

BV should support Obsidian-style internal links.

For example:

```
Related to [[organization-alpha]]
```

When opening the organization record, BV should show a Backlinks section listing records that reference it.

The relationship index is decrypted and maintained on the client.

# **5. Core functionality specification**

These are the features that constitute BV 1.0.

| Module         | Required functionality                |
| -------------- | ------------------------------------- |
| Authentication | Single-user login and vault unlocking |
| Dashboard      | Overview and recent records           |
| People         | Create, edit, archive and search      |
| Places         | Create, edit, archive and search      |
| Organizations  | Create, edit, archive and search      |
| Notes          | General Markdown notebook             |
| Search         | Full-text, tags, filters              |
| Connections    | Internal links and backlinks          |
| Attachments    | Upload, preview, download             |
| Audit          | Record activity history               |
| Sync           | Automatic encrypted GitHub backup     |
| Recovery       | Recovery kit and restoration          |

## **Dashboard**

The dashboard should include:

- Total records by category.
- Recently edited records.
- Recently created records.
- Search bar.
- Quick-create buttons.
- GitHub sync status.
- Last successful backup.
- Vault lock status.

## **Search**

Search must operate across decrypted content on the device.

Search filters:

- Record type.
- Tags.
- Creation date.
- Modification date.
- Record title.
- Content.

Search should also support partial matches.

**Performance target:** Search 10,000 records without noticeable interface lag on a reasonably modern device.

## **Attachments**

Supported initial formats:

| Format           | Support            |
| ---------------- | ------------------ |
| PNG / JPG / WebP | Preview            |
| PDF              | Preview            |
| TXT / MD         | Preview            |
| DOCX             | Download initially |
| Other files      | Store and download |

Every attachment must be encrypted before upload.

Use chunked encryption for large attachments, with unique nonces and authenticated integrity protection for each chunk.

## **Audit log**

I want this to be useful without becoming a privacy vulnerability.

Track:

- Successful logins.
- Failed login attempts.
- Vault unlock and lock events.
- Record creation.
- Record modification.
- Record deletion or archival.
- Attachment operations.
- Recovery operations.
- GitHub sync successes and failures.

Do not log plaintext content, titles, personal details, or passwords.

The server can maintain operational security events. The detailed record activity history should be encrypted and stored in the vault.

# **6. GitHub synchronization**

Automatic synchronization

GitHub is your encrypted backup and version history system, not your primary application database.

### **Synchronization workflow**

1. **Create or modify a record**

   The browser edits the Markdown document.
2. **Encrypt locally**

   The client encrypts the complete updated record.
3. **Save on Debian**

   The server receives ciphertext and stores it.
4. **Queue synchronization**

   A background worker detects the updated encrypted objects.
5. **Commit and push**

   Git creates a versioned commit and pushes it to your private repository.
6. **Synchronize other devices**

   Other devices retrieve the encrypted updates and decrypt them after unlocking.

### **Sync policy**

| Setting             | Behaviour                 |
| ------------------- | ------------------------- |
| Automatic sync      | Enabled                   |
| Debounce            | 5–10 seconds after edits  |
| Retry               | Exponential backoff       |
| Manual sync         | Available                 |
| Conflict handling   | Never silently overwrite  |
| Git history         | Retained                  |
| Backup verification | Periodic integrity checks |

I'd also introduce a small sync queue so a temporary internet failure never causes lost edits.

### **GitHub repository**

Suggested repository:

```
black-vault-backup
```

Repository configuration:

- Private repository.
- Dedicated fine-grained access token.
- Contents permission only.
- Token restricted to this repository.
- Token stored in server secrets.
- No plaintext `.md` files.
- No recovery keys.
- No encryption passwords.

One caveat: GitHub is a third-party service. Encryption protects content confidentiality, but repository metadata and ciphertext size/timing can still reveal limited information.

# **7. Deployment architecture**

Your existing Debian machine is a suitable starting point.

I'd deploy BV using Docker Compose.

```
black-vault/
│
├── docker-compose.yml
├── .env
│
├── app/
│   ├── frontend/
│   ├── backend/
│   └── encryption/
│
├── data/
│   ├── encrypted-vault/
│   ├── database/
│   └── audit/
│
├── sync/
│   ├── git-worker/
│   └── repository/
│
└── backups/
```

### **Network configuration**

| Service            | Access                    |
| ------------------ | ------------------------- |
| BV web application | Tailscale network only    |
| SQLite             | Internal only             |
| Encrypted storage  | Internal only             |
| Git worker         | Outbound connections only |
| GitHub             | Outbound HTTPS            |
| Docker management  | Not publicly exposed      |

Use Tailscale ACLs to restrict access to your own devices. Configure HTTPS for the BV hostname using Tailscale's HTTPS facilities or an appropriately configured reverse proxy.

Do not expose BV through public port forwarding.

### **Server resource budget**

Your previously described Debian server has an older i3, 8 GB RAM and a 128 GB SSD.

BV should be relatively lightweight.

| Resource              | Initial allocation     |
| --------------------- | ---------------------- |
| Application           | 512 MB–1 GB            |
| SQLite                | Minimal                |
| Git worker            | 256–512 MB             |
| OS and other services | Remaining RAM          |
| Storage               | Depends on attachments |

I would start with a 10–20 GB maximum vault-storage allocation, adjustable later.

# **8. Application interface**

The visual identity should remain consistent throughout BV.

## **BLACK VAULT**

LOCKED SYSTEM

Search your vault...

⌘ K

# **024**

People

# **012**

Places

# **008**

Organizations

# **042**

Notes

**Quick actions**

New person record

New place record

New intel note

LAST SYNC: RECENTLY

SYNC HEALTHY

Illustrative BV dashboard direction. Example figures are placeholders.

### **Main navigation**

- Dashboard
- People
- Places
- Organizations
- Notes
- Search
- Connections
- Attachments
- Audit Log
- Settings

### **Record editor**

The editor should have two modes:

1. **Edit:** Markdown source with syntax highlighting.
2. **Preview:** Rendered Markdown.

Additional features:

- Autosave.
- Tag management.
- Internal record linking.
- Attachment insertion.
- Unsaved-changes indicator.
- Creation and modification dates.
- Archive and restore.

On mobile, the editor should use a responsive layout with a collapsible navigation drawer.

# **9. Important security and reliability requirements**

These are acceptance requirements, not optional enhancements.

| Requirement         | Expected behaviour                                            |
| ------------------- | ------------------------------------------------------------- |
| Server compromise   | Stored vault content remains encrypted                        |
| GitHub compromise   | Repository contents remain encrypted                          |
| Wrong password      | Vault cannot be unlocked                                      |
| Modified ciphertext | Authentication failure                                        |
| Lost device         | Revoke device access and rotate credentials where appropriate |
| Network failure     | Local pending changes retained                                |
| Git conflict        | No silent overwrite                                           |
| Server restart      | Services recover automatically                                |
| Recovery            | Restore from encrypted backup and recovery kit                |
| Session timeout     | Automatic vault locking                                       |

### **Additional security details**

**Browser storage:** Persist ciphertext, not decrypted records. Keep decrypted data in memory where practical, and clear it when the vault locks. Browser caches, screenshots, downloads, clipboard history and device backups remain potential exposure points.

**Audit integrity:** Use authenticated event records and chained hashes for tamper evidence. This doesn't prevent a fully compromised server from rewriting its own logs, so don't treat the server audit log as an independent security authority.

**Device access:** Tailscale authentication controls network membership; it does not replace BV's vault-unlocking mechanism.

**Account recovery:** There should be no password-reset email that silently bypasses encryption. Recovery requires the separately held recovery material.

**Backup restoration:** Test actual restoration, not just successful Git pushes.

# **10. Development roadmap**

I'd build this in six milestones.

1. **M1 — Foundation**

   First
   - Next.js project
   - Docker deployment
   - Tailscale access
   - Login and session management
   - Initial dashboard
2. **M2 — Knowledge Base**
   - Markdown record creation
   - People, Places, Organizations, Notes
   - Record editor and preview
   - Autosave and archival
3. **M3 — Encryption**
   - Argon2id
   - Vault key generation
   - XChaCha20-Poly1305
   - Encrypted storage
   - Recovery kit
   - Encryption testing
4. **M4 — Intelligence Tools**
   - Full-text search
   - Tags and filtering
   - Backlinks
   - Connections
   - Attachments
5. **M5 — Synchronization**
   - Git worker
   - GitHub authentication
   - Automatic pushes
   - Conflict detection
   - Version restoration
6. **M6 — Security & Polish**
   - Audit log
   - Session hardening
   - Security testing
   - Mobile responsiveness
   - Backup restoration testing
   - PWA support

# **11. Definition of done — BV 1.0**

BV is ready for actual use only when these tests pass:

- Login works from a device on your tailnet.
- A record created on your Mac is accessible on your phone.
- Markdown formatting survives editing and synchronization.
- Search works across records.
- Backlinks update correctly.
- Attachments can be uploaded, encrypted, retrieved and decrypted.
- No readable record contents appear in server storage.
- No readable record contents appear in GitHub.
- GitHub synchronization survives temporary network failures.
- Concurrent changes cannot silently destroy records.
- Audit events are recorded without leaking record contents.
- Recovery works on a clean installation.
- Restarting Debian does not break the vault.

# **12. Final architectural decisions**

A few decisions should be treated as permanent design constraints:

| Decision          | Final choice                |
| ----------------- | --------------------------- |
| Application model | Single-user                 |
| Access            | Tailscale only              |
| Login             | Username + password         |
| Vault unlocking   | Separate master passphrase  |
| Encryption        | Client-side                 |
| Record format     | Markdown                    |
| Attachments       | Encrypted blobs             |
| Database          | SQLite                      |
| Search            | Local decrypted search      |
| Backup            | Automatic GitHub            |
| Connections       | Bidirectional links         |
| Activity          | Privacy-conscious audit log |
| Deployment        | Docker on Debian            |
| Interface         | Responsive web application  |

I recommend keeping the account password and vault passphrase separate. The former authenticates you to the application; the latter unlocks your encryption keys. This prevents a server-side account reset from becoming a way to decrypt your data.

Also, because BV concerns records about real people, keep entries limited to lawful, appropriately sourced information. Avoid sensitive personal details, private credentials, or information collected without authorization.

# **13. What I recommend building first**

Recommended starting point

Don't immediately build all six milestones.

Start with **BV Core**, consisting of:

1. Authentication and vault unlocking.
2. Dashboard.
3. Markdown record editor.
4. People, Places, Organizations and Notes.
5. Client-side encryption.
6. Encrypted filesystem storage.
7. Recovery mechanism.

Once this foundation passes security and recovery testing, add search, attachments, backlinks, audit and GitHub synchronization.

The most important engineering rule: **never build a working plaintext storage implementation and promise to encrypt it later.** Encryption must be part of the storage architecture from the first milestone.

## **Project identity**

# **BLACK VAULT**

KNOWLEDGE IS PRIVATE.

BV · PERSONAL KNOWLEDGE MANAGEMENT

ARCHITECTURE

**Local-first**

SECURITY

**Zero-knowledge design**

DEPLOYMENT

**Self-hosted**

BACKUP

**Encrypted Git**

VERSION 1.0 · DECEMBER 2026

**My next recommended step:** turn this specification into a proper software project with a defined repository structure, database schema, API contracts, encryption module specifications, Docker configuration and milestone-by-milestone implementation plan. That should become the actual engineering blueprint before writing application code.

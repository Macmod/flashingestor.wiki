# Welcome to FlashIngestor

FlashIngestor is a Terminal User Interface (TUI) for Active Directory collection compatible with BloodHound Community Edition.

---

## 📚 Documentation

| Page | Description |
|------|-------------|
| [Interface](Interface) | Complete TUI guide: keybindings, navigation, progress indicators |
| [Configuration](Configuration) | All command-line arguments and config.yaml options |
| [Authentication](Authentication) | Supported auth methods and limitations |
| [Object-Model](Object-Model) | Attributes filled for each AD object type |
| [ACL-Parsing](ACL-Parsing) | How ACLs are parsed and resolved |
| [SharpHound-x-FlashIngestor](SharpHound-x-FlashIngestor) | Comparison with SharpHound |

---

## 🔄 Three-Step Workflow

FlashIngestor separates collection into independent steps:

```mermaid
graph TD
    A[1. Ingest Ctrl+L] -->|LDAP queries| B[output/ldap/*.msgpack]
    B --> C[2. Remote Ctrl+R]
    C -->|RPC/HTTP| D[output/remote/*.msgpack]
    B --> E[3. Convert Ctrl+S]
    D --> E
    E -->|Merge & Build| F[output/bloodhound/*.json]
    F -->|Optional| G[output/bloodhound/*.zip]
```

### Step 1: LDAP Ingestion (`Ctrl+L`)
- Queries LDAP for all AD objects (users, computers, groups, OUs, GPOs, PKI objects, etc.)
- Stores raw attributes in msgpack format under `output/ldap/`
- Customizable via `config.yaml` (filters, attributes, trust recursion, forest search)

### Step 2: Remote Collection (`Ctrl+R`)
- Performs active RPC/HTTP collection on computers and CAs
- Collects: sessions, local groups, registry settings, GPO files, CA configs, etc.
- Results stored in msgpack format under `output/remote/`
- Enable/disable specific methods in `config.yaml`

### Step 3: Conversion (`Ctrl+S`)
- Merges LDAP and remote data into BloodHound-compatible JSON
- No network activity, can be run repeatedly with different settings
- Outputs to `output/bloodhound/` with optional ZIP compression

---

## 🛠️ Utilities

### dcprobe
Tests latency to all domain controllers and recommends the fastest for ingestion.

```bash
go build ./cmd/dcprobe
./dcprobe --dns <dns_server> -d <domain> -r <rounds>
```

### ingest2json
Converts intermediate msgpack files to JSON for inspection without loading into BloodHound.

```bash
go build ./cmd/ingest2json
./ingest2json <msgpack_file> -o <output.json>
```

---

## ⚡ Performance

**Large Environments:**
- Experiment with `--remote-workers` for parallel remote collection
- Keep availability checks enabled to filter unreachable/incompatible computers

**Network Optimization:**
- Consider increasing timeouts for slow networks
- Specify `--dc` to avoid SRV lookups
- Use `--dns` to point to DC directly

**Disk Space:**
- Enable `compress_output: true` and `cleanup_after_compression: true` in config.yaml
- Delete msgpack files after importing to BloodHound if re-conversion isn't needed

---

## 🔗 External Resources

- [BloodHound Documentation](https://bloodhound.specterops.io/home)
- [SharpHound](https://github.com/SpecterOps/SharpHound) - Official C# collector
- [BloodHound.py](https://github.com/dirkjanm/BloodHound.py) - Python-based collector by [dirkjanm](https://github.com/dirkjanm)
- [rusthound-ce](https://github.com/g0h4n/RustHound-CE) - Rust-based collector by [g0h4n](https://github.com/g0h4n)
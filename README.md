# DontStarveTogether-Companion

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-7c3aed?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-65a30d?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0891b2?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-e11d48?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

## Overview

**DontStarveTogether-Companion** is a robust, open‑source utility designed to streamline the management of *Don’t Starve Together* (DST) private servers. It provides server administrators with a single, cohesive interface for configuration, player moderation, world generation, and routine maintenance tasks. By abstracting the underlying command‑line intricacies of the official DST server binaries, the Companion enables both seasoned operators and newcomers to focus on creating enjoyable, balanced gameplay experiences without getting bogged down in repetitive manual steps.

The project follows modern software‑engineering best practices, offering a modular architecture that can be extended with plugins, a well‑documented API for integration with external tools, and comprehensive logging to aid in troubleshooting. All configuration is stored in human‑readable YAML files, and the command‑line interface (CLI) is built with clear, descriptive sub‑commands, making automation via scripts or CI pipelines straightforward.

Whether you are running a small community server for a handful of friends or a large, public DST hub supporting dozens of concurrent worlds, **DontStarveTogether-Companion** provides the reliability, flexibility, and transparency needed to keep the server alive and thriving.

---

## Key Features

- **Unified Configuration Management**
 - Centralized YAML configuration files for world settings, cluster parameters, and player permissions.
 - Automatic validation with detailed error messages to prevent malformed configurations from breaking the server.

- **World Generation Wizard**
 - Interactive prompts guide users through selecting preset world types, custom biome distributions, and seasonal cycles.
 - Supports exporting and importing world templates for rapid replication across multiple clusters.

- **Player Moderation Suite**
 - Commands for banning, kicking, and granting temporary admin rights.
 - Integrated whitelist handling with optional expiration timestamps.

- **Scheduled Maintenance**
 - Cron‑style task scheduler for automated backups, log rotation, and periodic world saves.
 - Configurable retention policies to manage disk usage.

- **Extensible Plugin System**
 - Plugin API based on Python entry points, allowing community contributors to add new commands or integrate third‑party services (e.g., Discord notifications, metrics dashboards).

- **Comprehensive Logging & Metrics**
 - Structured JSON logs for easy ingestion by log‑analysis platforms (ELK, Graylog, etc.).
 - Real‑time metrics exposed via a Prometheus endpoint, covering player count, uptime, and resource usage.

- **Cross‑Platform Compatibility**
 - Tested on Windows 10/11, macOS 12+, and major Linux distributions (Ubuntu, Debian, Arch).
 - Docker image provided for containerized deployments, with environment‑variable configuration overrides.

- **Security‑Focused Design**
 - Runs the DST server under a non‑privileged user by default.
 - All network interactions are sandboxed, and optional TLS support is available for remote administration.

---

## Configuration

### Directory Layout

```
DontStarveTogether-Companion/
├─ config/
│ ├─ cluster.yaml # Global cluster settings
│ ├─ world_template.yaml # Default world generation template
│ └─ players.yaml # Whitelist / ban list definitions
├─ logs/
│ └─ companion.log # Runtime logs (rotated automatically)
├─ plugins/
│ └─ (optional custom plugins)
└─ data/
    └─ backups/              # Automatic backup directory
```

### `cluster.yaml` (excerpt)

```yaml
cluster_name: "MyDSTCluster"
shard_count: 2
max_players_per_shard: 16
network:
 bind_ip: "0.0.0.0"
 port: 10999
 enable_tls: false
 tls_cert_path: ""
 tls_key_path: ""
maintenance:
 backup_interval_minutes: 60
 log_rotation:
    size_mb: 50
    retain: 7
```

### `world_template.yaml` (excerpt)

```yaml
world:
 preset: "SURVIVAL_DEFAULT"
 season_length_days: 30
 day_length_seconds: 1500
 world_size: "LARGE"
 custom_biomes:
    - "Grassland"
    - "Forest"
    - "Desert"
 random_seed: null # null → generate random seed on each launch
```

### `players.yaml` (excerpt)

```yaml
whitelist:
 - name: "Alice"
    steam_id: "76561198000000001"
    expires: null
 - name: "Bob"
    steam_id: "76561198000000002"
    expires: "2027-01-01T00:00:00Z"
bans:
 - steam_id: "76561198099999999"
    reason: "Repeated griefing"
    expires: "2025-12-31T23:59:59Z"
```

### Validation

Run the following command to verify that all configuration files are syntactically correct and meet the required schema:

```bash
dstc validate-config
```

If any issues are detected, the utility will output a concise description of the problem along with the line number and expected format, allowing you to correct the file before the server starts.

---

## Usage Steps

1. **Installation**

 - **Python package** (recommended for direct development):

     ```bash
     pip install dst-companion
     ```

 - **Docker** (quick start, isolated environment):

     ```bash
     docker pull ghcr.io/yourorg/dst-companion:latest
     ```

2. **Initial Setup**

   ```bash
 # Create the default configuration directory in the current folder
 dstc init
   ```

 This command copies example configuration files into `./config/` and creates the required sub‑directories (`logs/`, `data/backups/`).

3. **Customize Settings**

 Edit the YAML files in `config/` according to your desired world, cluster, and player policies. Use any text editor of your choice; the files are fully documented with comments.

4. **Generate a World (optional)**

 If you wish to start from a custom world template, run:

   ```bash
 dstc generate-world --template config/world_template.yaml --output data/worlds/custom_world
   ```

 The command will output a summary of the generated world parameters and store the resulting `.world` files in the specified directory.

5. **Start the Server**

   ```bash
 dstc start
   ```

 - The Companion will launch the DST server binaries, apply the configuration, and stream logs to `logs/companion.log`.
 - Press `Ctrl+C` to gracefully shut down the server; all scheduled backups will be completed before termination.

6. **Administer the Server**

 - **Player Management**

     ```bash
     # Add a new player to the whitelist
     dstc player add --name "Charlie" --steam-id 76561198012345678

     # Ban a player for 30 days
     dstc player ban --steam-id 76561198099999999 --duration 30d --reason "utility"
     ```

 - **World Operations**

     ```bash
     # Save the world immediately
     dstc world save

     # Reset the world to the original template
     dstc world reset --template config/world_template.yaml
     ```

 - **Maintenance**

     ```bash
     # Trigger a manual backup
     dstc backup create

     # List recent backups
     dstc backup list
     ```

7. **Monitoring**

 - Access the Prometheus metrics endpoint (default `http://localhost:9090/metrics`).
 - Tail the live log output:

     ```bash
     tail -f logs/companion.log
     ```

8. **Shutdown**

   ```bash
 dstc stop
   ```

 The command ensures that any in‑progress saves are flushed to disk and that the Docker container (if used) is stopped cleanly.

---

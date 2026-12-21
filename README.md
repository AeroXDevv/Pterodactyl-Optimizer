# 🚀 Pterodactyl Optimizer Script

An automated, lightweight bash script designed to supercharge your **Pterodactyl Panel** and **Wings (Daemon)** nodes. Whether you are hosting Minecraft servers or heavy game instances, this script applies production-grade system tweaks, database optimizations, and automated cleanup routines to ensure maximum uptime and low latency.

## ✨ Key Features
- **System & Kernel Tuning:** Optimizes `sysctl.conf` network buffers (BBR congestion control) and file descriptors for high-traffic game servers.
- **Docker & Wings Optimization:** Cleans dangling images/volumes, configures log rotation, and prevents disk space exhaustion.
- **Panel Performance Boost:** Tunes PHP-FPM workers, Redis caching, and MySQL/MariaDB settings for an instant, lag-free dashboard.
- **Safe & Automated:** Includes automatic backup creation before modifying critical system configurations.
- **One-Command Execution:** Simple, interactive CLI menu designed for Ubuntu/Debian servers.

# Daily Linux, Bash & Python Automation Practice

A short, focused daily routine to master system monitoring, troubleshooting, and automation. Spend **30–45 minutes a day** completing these steps.

---

## Step 1: Daily 10-Minute Warmup (System & Network Health)
Open your terminal and manually check your system's health using these core commands:

- [ ] **CPU & Memory:** `top` or `free -h`
- [ ] **Disk & Large Folders:** `df -h` and `du -sh * | sort -hr | head -n 5`
- [ ] **Services & Crash Logs:** `systemctl status <service>` and `journalctl -u <service> -n 15`
- [ ] **Network & Open Ports:** `ss -tulnp` and `curl -I -s https://google.com | head -n 1`
- [ ] **Processes & Error Logs:** `ps aux | grep <app>` and `grep -i "error" /var/log/syslog | tail -n 10`

---

## Step 2: Essential Skills Checklist (Only What Matters)
Do not try to learn everything. Focus strictly on these high-value commands and modules:

### 1. File, Folder & Permission Essentials
- [ ] **Create & Nested Folders:** `touch app.log` and `mkdir -p project/logs/2026`
- [ ] **View & Edit Files:** `cat app.log`, `less app.log`, and `nano app.log`
- [ ] **Copy & Move/Rename:** `cp -r folder1/ folder2/` and `mv old_name.txt new_name.txt`
- [ ] **Delete Safely:** `rm app.log` and `rm -rf folder_name/` *(double-check paths before using `-rf`)*
- [ ] **Check Permissions:** `ls -la`
- [ ] **Give Execute & File Permissions:** `chmod +x script.sh`, `chmod 755 script.sh`, `chmod 600 secret.env`
- [ ] **Change Owner & Group:** `chown -R user:group project/`

### 2. Bash Scripting Essentials
- [ ] **Safe Script Header:** Start scripts with `#!/bin/bash` and `set -euo pipefail`
- [ ] **Core Logic:** Variables, `if/else` conditions, and `for` loops
- [ ] **Exit Codes:** Check `$?` to verify if the previous command succeeded (`0`) or failed
- [ ] **Text Filtering:** `grep`, `awk`, and `cut` to pull specific data from logs
- [ ] **Stop Frozen Apps:** `kill -15 <PID>` (graceful) or `kill -9 <PID>` (force)
- [ ] **Task Scheduling:** Automate scripts using `crontab -e`

### 3. Python Automation Essentials
- [ ] **`os` & `pathlib`:** Check if files/folders exist, create paths, and manage directories
- [ ] **`subprocess`:** Run Linux/Bash commands inside Python and capture the output
- [ ] **`psutil`:** Track live CPU, RAM, and disk usage percentages
- [ ] **`requests` & `json`:** Ping APIs/websites, parse JSON responses, and send webhook alerts
- [ ] **`re` & `logging`:** Search logs using regex and save clean, timestamped `.log` files

---

## Step 3: Weekly Mini-Projects (20–30 Mins/Day)
Build one small script per week. Keep every script under 50 lines of code.

- [ ] **Week 1 (Bash):** Write a script that checks disk usage. If any drive is over 80% full, write a warning to a log file.
- [ ] **Week 2 (Bash):** Write a script that checks if a service (like Nginx, SSH, or Docker) is stopped, and automatically restarts it.
- [ ] **Week 3 (Python):** Write a script using `psutil` and `logging` that records CPU and RAM usage every 5 seconds for 1 minute.
- [ ] **Week 4 (Python):** Write a script that scans a log file for `ERROR` lines, counts them, and saves a short summary report.

---

## Golden Rules for Daily Mastery
1. **No Tutorial Hell:** Read documentation for 5 minutes, write and run code for 25 minutes.
2. **Break Things Safely:** Intentionally stop a test service or fill up a dummy log file to test if your scripts actually catch the issue.
3. **Push to GitHub Daily:** Commit your small scripts every day to build proof of hands-on experience.

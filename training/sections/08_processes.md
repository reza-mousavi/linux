# Processes

In Linux processes has identifiers

- pid # Process id
- ppid # Parent process id
- tid # Thread id

In Lunix priority is determined by nice value. Lower nice higher priority.

```
cat nice.out
```

## Types

- **Interactive** # firefox
- **Batch** # updatedb
- **Daemons** # httpd
- **Thread** # Ligthweight process
- **Kernel Threads** # utilized by kernel

## Load

Following ocmmands could be used to check system load
- `uptime` — Show how long the system has been running and load averages
- `vmstat` — ?
- `w` — Show who is logged in and what they are doing, along with load
- `top` — Interactive process monitor showing load averages
- `ps` — Processes
  - Type-in h while you are in top to get help

## Jobs

Starting/Stopping a process over time could be done using the following utilities

- `sleep` — suspend execution for a specified time
  - `sleep 2s` — Sleep for 2 seconds
  - `sleep 5m` — Sleep for 5 minutes
  - `sleep 1h` — Sleep for 1 hour
  - `sleep 1d` — Sleep for 1 day
- `at` — schedule a command to run at a specific time
  - `at now + 2 days` — Then follow the commands you want to run
  - `at 10:00 AM tomorrow` — Then follow the commands you want to run
  - `at 5 PM June 30` — Then follow the commands you want to run
  - `at -l` — List scheduled jobs
  - `at -d job_number` — Delete scheduled job
  - `atq` — List pending jobs
- cron
- `jobs -l` # shows list of running jobs

## Commands

- `ps` — Show running processes in current shell
  - `ps lf` — Show all running processes in detail
  - `ps -ef` — Show all running processes in detail
  - `ps aux` — Show processes for all users
- `pstree` — Show process tree
- Termination # Sending signal to processes
  - `kill -SIGKILL pid` — Force kill singal to a process
  - `kill -9 pid` — Force kill a process
- Priority # nice value
- `renice +5 pid` — Change process priority
- CPU Load # over 1, 5, 15 minutes
  - `top` — Interactive process monitor
  - `htop` — Enhanced interactive process monitor
  - `w, top, uptime`
  - There are keys like h,1 you can hit and change the view
- Batch Processing
  - `jobs -l` — Show list of running jobs


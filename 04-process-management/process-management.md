# Linux Process Management

## 1. Introduction

Process management in Linux involves monitoring, controlling and managing running processes.

## 2. Viewing Processes

```bash
ps
ps aux
ps -ef
top
```

- `ps`: Displays processes associated with the current terminal.
- `ps aux`: Displays running processes.
- `ps -ef`: Displays processes in full format.
- `top`: Provides real-time process monitoring.

## 3. Finding Processes

```bash
pgrep nginx
pidof sshd
```

## 4. Terminating Processes

```bash
kill PID
kill -9 PID
pkill process_name
```

- `kill`: Sends a signal to a process.
- `kill -9`: Forcefully terminates a process.
- `pkill`: Terminates processes by name.

## 5. Background and Foreground Jobs

```bash
sleep 100 &
jobs
fg
bg
```

- `&`: Starts a command in the background.
- `jobs`: Lists jobs started from the current shell.
- `fg`: Brings a job to the foreground.
- `bg`: Resumes a suspended job in the background.

## 6. Process Priority

```bash
nice -n 10 command
renice 5 -p PID
```

- `nice`: Starts a process with a specified scheduling priority.
- `renice`: Changes the priority of an existing process.

## 7. Practical Exercises

1. Display running processes.
2. Monitor system processes using top.
3. Start a background process.
4. List background jobs.
5. Terminate a process using its PID.

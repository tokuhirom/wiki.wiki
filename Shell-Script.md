# Options

## `shopt -s -o nounset`
abort on unknown variable. It likes `use strict`.

## `set -e`
autodie.

## `set -x`
show every commands. It's useful on debugging.

# Syntax

## Switch case
```
echo "Enter a number between 1 and 10. "
read NUM

case $NUM in
	1) echo "one" ;;
	2) echo "two" ;;
	3) echo "three" ;;
	4) echo "four" ;;
	5) echo "five" ;;
	6) echo "six" ;;
	7) echo "seven" ;;
	8) echo "eight" ;;
	9) echo "nine" ;;
	10) echo "ten" ;;
	*) echo "INVALID NUMBER!" ;;
esac
```

# Tips

## User exists
```
if id -u www-data >/dev/null 2>&1; then
    echo "There is www-data user"
else
    useradd -s /usr/sbin/nologin -r -M www-data
fi
```

## getopt

```
while getopts ":hd:" opt; do
  case $opt in
    d ) echo "directory = $OPTARG"; mydir="$OPTARG"; shift $((OPTIND-1)); OPTIND=1 ;;
    h ) helptext
      graceful_exit ;;
    * ) usage
      clean_up
      exit 1
  esac
done

shift "$((OPTIND - 1))"
```

## PID exists?

```
if pgrep -F $PIDFILE; then
  echo "Already running: $PIDFILE"
fi
```

## Install procps
pgrep, pkill, and some utilities are included in `procps` package.

## User checking

```
if [[ $EUID -ne 0 ]]; then
   echo "This script must be run as root" 
   exit 1
fi
```

## start/stop daemons
I recommend to use systemd, if it's available.

```
#!/bin/bash

#######################################
# Run the daemon process
#
# Arguments:
#   pidfile   PID file
#   logfile   stdout/stderr log file
#   $*        command line for the child process
# Returns:
#   None
#######################################
function start_daemon() {
    local _pidfile=$1
    local _logfile=$2
    shift 2

    if running $_pidfile; then
        echo "Already running"
        exit 1
    fi

    nohup -- $* >> $_logfile 2>&1 &
    local _cpid=$!
    echo $_cpid > $_pidfile
    disown $_cpid
}

#######################################
# Check the process status
#
# Arguments:
#   pidfile   PID file
# Returns:
#   1 if the process is not running
#   0 if the process is running
#######################################
function running {
    local _pidfile=$1

    if [[ -f $_pidfile ]]; then
        local _pid=$(cat $_pidfile)
        if ps -p $_pid > /dev/null; then
            return 0
        fi
    fi
    return 1
}

#######################################
# Kill the process
#
# Arguments:
#   pidfile   PID file
# Returns:
#   None
#######################################
function stop_daemon() {
    local _pidfile=$1

    if [[ -f $_pidfile ]]; then
        local _pid=$(cat $_pidfile)
        if kill -TERM $_pid; then
            echo "Killed previous process: $_pid"
        else
            echo "No previous process"
        fi
        rm $_pidfile
    else
        echo "There is no pid file: $_pidfile"
    fi
}
```

## nohup
Shell sends SIGHUP each child process when exiting shell.
Normally, child processes exits when receiving SIGHUP.

nohup solves this issue.
nohup masks SIGHUP.

Another option, there is a `disown` built-in function in bash.
`disown` removes child process from job table. Then, shell don't send SIGHUP to the process.

## Get pid from pipeline

    ( tail -f $1 & echo $! >&3 ) 3>pid | nc -l -p 9977
    kill $(<pid)

# Ref.

## Google Shell Script Style Guide
https://google-styleguide.googlecode.com/svn/trunk/shell.xml
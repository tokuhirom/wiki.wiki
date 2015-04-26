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

# Ref.

## Google Shell Script Style Guide
https://google-styleguide.googlecode.com/svn/trunk/shell.xml
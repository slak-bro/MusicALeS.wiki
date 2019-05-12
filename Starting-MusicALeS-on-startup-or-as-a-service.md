# Debian (Armbian)
You need to create the file `/etc/init.d/musicales` containing:
```bash
#!/bin/sh

### BEGIN INIT INFO
# Provides:          musicales-daemon
# Required-Start:    $local_fs $network $syslog
# Required-Stop:     $local_fs $network $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: MusicALeS service
# Description:       MusicALeS background service to light waveled from an audio source
### END INIT INFO

NAME="musicales"
PATH="/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin"
APPDIR="/home/arthur/MusicALeS"
APPBIN="/home/arthur/MusicALeS/launch.sh"
APPARGS="--animator fft --screen serial --source sounddevice 0 --brightness 0.4"
USER="root"
GROUP="root"

# Include functions 
set -e
. /lib/lsb/init-functions

start() {
  printf "Starting '$NAME'... "
  start-stop-daemon --start --chuid "$USER:$GROUP" --background \
  --make-pidfile --pidfile /var/run/$NAME.pid --chdir "$APPDIR" \
  --startas /bin/bash -- -c "exec $APPBIN $APPARGS > /var/log/musicales.log 2>&1"
  printf "done\n"
}

#We need this function to ensure the whole process tree will be killed
killtree() {
    local _pid=$1
    local _sig=${2-TERM}
    for _child in $(ps -o pid --no-headers --ppid ${_pid}); do
        killtree ${_child} ${_sig}
    done
    kill -${_sig} ${_pid}
}

stop() {
  printf "Stopping '$NAME'... "
  [ -z `cat /var/run/$NAME.pid 2>/dev/null` ] || \
  while test -d /proc/$(cat /var/run/$NAME.pid); do
    killtree $(cat /var/run/$NAME.pid) 15
    sleep 0.5
  done 
  [ -z `cat /var/run/$NAME.pid 2>/dev/null` ] || rm /var/run/$NAME.pid
  printf "done\n"
}

status() {
  status_of_proc -p /var/run/$NAME.pid "" $NAME && exit 0 || exit $?
}

case "$1" in
  start)
    start
    ;;
  stop)
    stop
    ;;
  restart)
    stop
    start
    ;;
  status)
    status
    ;;
  *)
    echo "Usage: $NAME {start|stop|restart|status}" >&2
    exit 1
    ;;
esac

exit 0
```

Then make it executable `chmod +x /etc/init.d/musicales`

Update daemon script `systemctl daemon-reload`

Activate it on startup `update-rc.d musicales default`

Start manually the service `service musicales start`
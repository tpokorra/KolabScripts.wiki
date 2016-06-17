some useful commands:

    systemctl status guam
    journalctl -f -u guam

some important files:

    /usr/lib/systemd/system/guam.service
    /opt/kolab_guam/bin/kolab_guam
      starts /usr/bin/run_erl, Erlang
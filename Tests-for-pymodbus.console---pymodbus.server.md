some ideas how to test pymodbus.console/server (semi-) automatically

## current manual tests:


### TCP
- uses port 5020 (default of server)
- server: `pymodbus.server run`
- server: `pymodbus.server --no-repl run`
- client: `pymodbus.console tcp --port 5020`
```
    client.connect
    client.read_input_registers address 1 count 1 slave 1
```

### Serial
- uses RTU framing (default of client)
- uses PTYs to emulate serial port, helper tool: socat
- server, client and socat need to be started in the same directory
- socat: `socat PTY,link=p1 PTY,link=p2`
- server: `pymodbus.server run -s serial -p p1 -f rtu`
- server: `pymodbus.server --no-repl run -s serial -p p1 -f rtu`
- client: `pymodbus.console serial --port p2`
```
    client.read_input_registers address 1 count 1 slave 1
```

### UDP
- uses port 5020 (default of server)
- server: `pymodbus.server run -s udp`
- server: `pymodbus.server --no-repl run -s udp`
- client: `pymodbus.console udp --port 5020 --host ::1`
```
    client.connect
    client.read_input_registers address 1 count 1 slave 1
```
- issue 1: server listens on IPv6 only
- issue 2: client needs support for UDP (pull request will be prepared)

### TLS
- issue 1: does not work yet, `openssl s_client` can't connect either
- issue 2: client needs support for TLS
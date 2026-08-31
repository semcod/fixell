# System Architecture Analysis

## Overview

- **Project**: /home/tom/github/wronai/fixell
- **Primary Language**: python
- **Languages**: python: 4, shell: 3
- **Analysis Mode**: static
- **Total Functions**: 19
- **Total Classes**: 2
- **Modules**: 7
- **Entry Points**: 17

## Architecture by Module

### fixell.client
- **Functions**: 7
- **Classes**: 1
- **File**: `client.py`

### fixell.server
- **Functions**: 6
- **Classes**: 1
- **File**: `server.py`

### fixell.utils
- **Functions**: 4
- **File**: `utils.py`

### fixer-server
- **Functions**: 1
- **File**: `fixer-server.sh`

### fixer-curl
- **Functions**: 1
- **File**: `fixer-curl.sh`

## Key Entry Points

Main execution flows into the system:

### fixell.client.FixellClient.interactive
> Tryb interaktywny
- **Calls**: print, self.sock.close, None.strip, self.send, self.receive, response.split, cmd.lower, None.startswith

### fixell.server.FixellServer.handle_client
> Obsługa połączenia klienta
- **Calls**: print, conn.sendall, conn.close, print, None.decode, buffer.split, line.strip, line.startswith

### fixell.server.FixellServer.run
> Uruchom serwer
- **Calls**: print, print, socket.socket, self.server.setsockopt, self.server.bind, self.server.listen, print, None.start

### fixell.client.main
- **Calls**: fixell.client.parse_address, FixellClient, client.connect, client.interactive, len, print, sys.exit

### fixell.utils.extract_commands
> Wyciągnij komendy z odpowiedzi AI (linie zaczynające się od CMD:)
- **Calls**: response.split, line.strip, None.startswith, None.strip, line.upper, commands.append

### fixell.client.FixellClient.connect
> Połącz z serwerem
- **Calls**: socket.socket, self.sock.settimeout, self.sock.connect, print, self.receive, print

### fixell.client.FixellClient.receive
> Odbierz odpowiedź do ---END---
- **Calls**: buffer.strip, None.decode, None.strip, self.sock.recv, buffer.replace

### fixell.server.FixellServer.server_input
> Pozwala operatorowi serwera wysyłać komendy
- **Calls**: print, input, cmd.startswith, c.sendall, None.encode

### fixell.server.main
- **Calls**: FixellServer, server.run, int, len, len

### fixell.utils.is_dangerous_command
> Sprawdź czy komenda jest potencjalnie niebezpieczna
- **Calls**: cmd.lower, re.search, cmd.startswith

### fixell.client.FixellClient.send
> Wyślij wiadomość
- **Calls**: self.sock.sendall, None.encode

### fixell.utils.sanitize_output
> Przytnij i oczyść output
- **Calls**: len

### fixer-server.handle_client

### fixer-curl.chat

### fixell.utils.format_command_result
> Sformatuj wynik komendy

### fixell.client.FixellClient.__init__

### fixell.server.FixellServer.__init__

## Process Flows

Key execution flows identified:

### Flow 1: interactive
```
interactive [fixell.client.FixellClient]
```

### Flow 2: handle_client
```
handle_client [fixell.server.FixellServer]
```

### Flow 3: run
```
run [fixell.server.FixellServer]
```

### Flow 4: main
```
main [fixell.client]
  └─> parse_address
```

### Flow 5: extract_commands
```
extract_commands [fixell.utils]
```

### Flow 6: connect
```
connect [fixell.client.FixellClient]
```

### Flow 7: receive
```
receive [fixell.client.FixellClient]
```

### Flow 8: server_input
```
server_input [fixell.server.FixellServer]
```

### Flow 9: is_dangerous_command
```
is_dangerous_command [fixell.utils]
```

### Flow 10: send
```
send [fixell.client.FixellClient]
```

## Key Classes

### fixell.client.FixellClient
> Klient Fixell
- **Methods**: 5
- **Key Methods**: fixell.client.FixellClient.__init__, fixell.client.FixellClient.connect, fixell.client.FixellClient.send, fixell.client.FixellClient.receive, fixell.client.FixellClient.interactive

### fixell.server.FixellServer
> Serwer naprawczy Fixell
- **Methods**: 4
- **Key Methods**: fixell.server.FixellServer.__init__, fixell.server.FixellServer.handle_client, fixell.server.FixellServer.server_input, fixell.server.FixellServer.run

## Data Transformation Functions

Key functions that process and transform data:

### fixell.utils.format_command_result
> Sformatuj wynik komendy

### fixell.client.parse_address
> Parsuj adres host:port
- **Output to**: address.rsplit, int

## Public API Surface

Functions exposed as public API (no underscore prefix):

- `fixell.client.FixellClient.interactive` - 28 calls
- `fixell.server.FixellServer.handle_client` - 22 calls
- `fixell.server.FixellServer.run` - 13 calls
- `fixell.client.main` - 7 calls
- `fixell.utils.extract_commands` - 6 calls
- `fixell.client.FixellClient.connect` - 6 calls
- `fixell.server.ask_ollama` - 6 calls
- `fixell.client.FixellClient.receive` - 5 calls
- `fixell.server.FixellServer.server_input` - 5 calls
- `fixell.server.main` - 5 calls
- `fixell.utils.is_dangerous_command` - 3 calls
- `fixell.client.parse_address` - 2 calls
- `fixell.client.FixellClient.send` - 2 calls
- `fixell.utils.sanitize_output` - 1 calls
- `fixer-server.handle_client` - 0 calls
- `fixer-curl.chat` - 0 calls
- `fixell.utils.format_command_result` - 0 calls

## System Interactions

How components interact:

```mermaid
graph TD
    interactive --> print
    interactive --> close
    interactive --> strip
    interactive --> send
    interactive --> receive
    handle_client --> print
    handle_client --> sendall
    handle_client --> close
    handle_client --> decode
    run --> print
    run --> socket
    run --> setsockopt
    run --> bind
    main --> parse_address
    main --> FixellClient
    main --> connect
    main --> interactive
    main --> len
    extract_commands --> split
    extract_commands --> strip
    extract_commands --> startswith
    extract_commands --> upper
    connect --> socket
    connect --> settimeout
    connect --> connect
    connect --> print
    connect --> receive
    receive --> strip
    receive --> decode
    receive --> recv
```

## Reverse Engineering Guidelines

1. **Entry Points**: Start analysis from the entry points listed above
2. **Core Logic**: Focus on classes with many methods
3. **Data Flow**: Follow data transformation functions
4. **Process Flows**: Use the flow diagrams for execution paths
5. **API Surface**: Public API functions reveal the interface

## Context for LLM

Maintain the identified architectural patterns and public API surface when suggesting changes.
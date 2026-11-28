# Multi-Client TCP Server — Java

A learning project demonstrating how a Java TCP server can accept multiple client connections and communicate over sockets.

## Concepts explored

- TCP socket programming
- Client-server communication
- Java threads and concurrent client handling
- Input and output streams

## Requirements

- Java Development Kit (JDK)
- A terminal or Java IDE

Check your Java installation:

```bash
java -version
javac -version
```

## Run

Compile the source files:

```bash
javac MultipleClientServer.java tcpclient.java
```

Start the server in one terminal:

```bash
java MultipleClientServer
```

Start one or more clients in separate terminals:

```bash
java tcpclient
```

If your source declares a package, compile and run from the appropriate package root instead.

## Repository structure

```text
multiple-client-server/
├── MultipleClientServer.java
├── tcpclient.java
└── README.md
```

## Learning outcomes

This project is intended to practise socket creation, accepting client connections, exchanging messages, and understanding concurrent server workloads.

## Current scope and future work

This is a foundational TCP server exercise. Potential next steps include graceful client disconnection, clear resource cleanup, configurable host and port settings, and tests for multiple simultaneous clients.

## License

No license has been specified yet. Contact the repository owner before reusing this code.

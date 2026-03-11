# KernelKV - Redis-Compatible Key-Value Store

A high-performance, Redis-compatible in-memory key-value store implemented in C++ with advanced data structures and optimization techniques.

## Overview

KernelKV is a custom implementation of a Redis-compatible key-value store designed for maximum performance and efficiency. It features multiple data structure implementations, memory optimization through memory-mapped files, and advanced synchronization primitives like Read-Copy-Update (RCU).

## Features

### Core Data Structures
- **Hash Table**: Fast O(1) average-case key-value lookups
- **AVL Trees**: Self-balancing binary search trees for sorted data operations
- **Sorted Sets (ZSet)**: Efficient range and rank-based queries
- **Lists**: Doubly-linked list implementation for ordered collections
- **Heaps**: Binary heap for priority queue operations

### Performance Optimizations
- **Multi-threaded Event Loop**: Asynchronous I/O handling with efficient event dispatch
- **Thread Pool**: Configurable worker thread pool for parallel processing
- **Memory-Mapped Store**: Persistent storage with memory-mapped file operations
- **RCU (Read-Copy-Update)**: Lock-free synchronization for high-concurrency scenarios
- **Write-Ahead Logging (WAL)**: Data durability and crash recovery

### Server Capabilities
- **TCP Server**: Scalable socket-based networking
- **Redis Protocol Compatible**: Supports standard Redis commands
- **Persistent Storage**: WAL-based durability guarantees
- **Event-Driven Architecture**: Non-blocking I/O operations

## Project Structure

```
KernelKV-Redis-Compatible-Key-Value-Store/
├── core/                    # Core data structures and implementations
│   ├── avl.h/cpp          # AVL tree implementation
│   ├── hashtable.h/cpp    # Hash table implementation
│   ├── heap.h/cpp         # Binary heap implementation
│   ├── list.h             # Linked list template
│   ├── zset.h/cpp         # Sorted set implementation
│   ├── common.h           # Common definitions and utilities
│   ├── thread_pool.h/cpp  # Worker thread pool
│   └── server.cpp         # Core server implementation
│
├── engine/                  # Storage and concurrency engine
│   ├── event_loop.h/cpp   # Event-driven I/O loop
│   ├── mmap_store.h/cpp   # Memory-mapped file storage
│   ├── rcu.h/cpp          # Read-Copy-Update synchronization
│   ├── wal.h/cpp          # Write-Ahead Logging
│   └── server.cpp         # Engine-level server logic
│
├── bench/                   # Performance benchmarking
│   ├── bench.cpp          # General benchmarks
│   ├── gpu_profiler.h/cpp # GPU profiling utilities
│
├── stages/                  # Incremental development stages
│   ├── 03-07/             # Early client-server implementations
│   ├── 08-09/             # Data structure refinements
│   ├── 10-11/             # AVL tree and sorting improvements
│   ├── 12/                # List and advanced structures
│   └── 13/                # Heap implementation and testing
│
├── Makefile               # Build configuration
└── README.md             # This file
```

## Building

### Prerequisites
- C++17 or later
- g++ or clang compiler
- Make build system

### Compilation

```bash
# Build the project
make

# Build with specific target
make server    # Build server binary
make client    # Build client binary
make bench     # Build benchmark binary
```

### Build Options

```bash
# Debug build with symbols
make DEBUG=1

# Release build with optimizations
make RELEASE=1

# Clean build artifacts
make clean
```

## Usage

### Starting the Server

```bash
./server [--port PORT] [--threads N] [--wal-path PATH]
```

**Options:**
- `--port PORT`: Port to listen on (default: 6379)
- `--threads N`: Number of worker threads (default: CPU count)
- `--wal-path PATH`: Path for Write-Ahead Log (default: ./wal)

### Client Connection

```bash
./client [--host HOST] [--port PORT]
```

### Supported Commands

The server supports standard Redis commands:

**String Operations:**
- `SET key value` - Set a key to hold a string value
- `GET key` - Get the value of a key
- `DEL key [key ...]` - Delete one or more keys
- `EXISTS key [key ...]` - Check existence of keys
- `INCR key` - Increment an integer value
- `DECR key` - Decrement an integer value

**Hash Operations:**
- `HSET key field value` - Set hash field value
- `HGET key field` - Get hash field value
- `HGETALL key` - Get all fields and values
- `HDEL key field` - Delete hash field

**List Operations:**
- `LPUSH key value` - Push value to list head
- `RPUSH key value` - Push value to list tail
- `LPOP key` - Pop from list head
- `RPOP key` - Pop from list tail
- `LRANGE key start stop` - Get list range

**Sorted Set Operations:**
- `ZADD key score member` - Add member with score
- `ZRANGE key start stop` - Get range by index
- `ZRANGEBYSCORE key min max` - Get range by score
- `ZREM key member` - Remove member

## Data Structures Details

### AVL Tree (avl.h/cpp)
- Self-balancing binary search tree
- O(log n) insertion, deletion, and search
- Maintains sorted order
- Used for ordered set operations

### Hash Table (hashtable.h/cpp)
- Dynamic hash table with collision handling
- O(1) average-case operations
- Automatic resizing
- Load factor management

### Sorted Set (zset.h/cpp)
- Combination of hash table and skip list/tree
- O(log n) operations
- Range queries on score
- Member-based lookups

### Heap (heap.h/cpp)
- Binary min/max heap
- O(log n) insertion and deletion
- O(1) peek
- Priority queue implementation

### List (list.h)
- Doubly-linked list template
- O(1) insertion/deletion at both ends
- O(n) random access
- Iterator support

## Concurrency & Synchronization

### RCU (Read-Copy-Update)
- Lock-free read operations
- Writers create copies and update atomically
- Excellent for read-heavy workloads
- Implemented in `engine/rcu.h/cpp`

### Event Loop
- Non-blocking I/O multiplexing
- Efficient socket event handling
- Timer management
- Implemented in `engine/event_loop.h/cpp`

### Thread Pool
- Configurable worker threads
- Task queue management
- Load balancing
- Implemented in `core/thread_pool.h/cpp`

## Persistence

### Write-Ahead Logging (WAL)
- All writes logged before applied to memory
- Crash recovery support
- Configurable log rotation
- Implemented in `engine/wal.h/cpp`

### Memory-Mapped Storage
- Efficient file I/O operations
- Memory-mapped file support
- Page-based access patterns
- Implemented in `engine/mmap_store.h/cpp`

## Performance Benchmarking

Run benchmarks to measure performance:

```bash
make bench
./benchmark
```

Benchmarks measure:
- Operation throughput (ops/sec)
- Latency distribution (min, avg, max, p95, p99)
- Memory usage
- Cache efficiency

GPU profiling utilities are available in `bench/gpu_profiler.h/cpp` for advanced performance analysis.

## Development Stages

The `stages/` directory contains incremental development versions:

- **Stage 03-07**: Basic client-server architecture
- **Stage 08-09**: Hash table refinements and optimizations
- **Stage 10-11**: AVL tree implementation and sorting
- **Stage 12**: List data structure and advanced features
- **Stage 13**: Heap implementation with comprehensive testing

Each stage demonstrates progressive feature additions and optimizations.

## Testing

### Unit Tests
```bash
# Test AVL tree
cd stages/10 && make test_avl

# Test heap
cd stages/13 && make test_heap
```

### Integration Tests
```bash
# Python-based command tests
cd stages/11 && python3 test_cmds.py

# Offset tests
cd stages/11 && ./test_offset
```

## Architecture

### Request Processing Pipeline
1. **Event Loop** receives incoming connections and commands
2. **Thread Pool** dispatches work to available workers
3. **Command Parser** interprets Redis protocol
4. **Data Structure** executes the operation
5. **WAL** logs the change
6. **Response** returned to client

### Memory Management
- Stack allocation for temporary objects
- Heap allocation for persistent structures
- RCU for lock-free concurrent access
- Memory-mapped files for durable storage

## Performance Characteristics

| Operation | Time Complexity | Space Complexity |
|-----------|-----------------|------------------|
| SET/GET (String) | O(1) avg | O(n) |
| HSET/HGET (Hash) | O(1) avg | O(n) |
| LPUSH/LPOP (List) | O(1) | O(n) |
| ZADD/ZRANGE (ZSet) | O(log n) | O(n) |
| Range Query | O(log n + k) | O(k) |

## Future Enhancements

- [ ] Cluster support with sharding
- [ ] Transaction support (MULTI/EXEC)
- [ ] Pub/Sub functionality
- [ ] Lua scripting
- [ ] Replication and backup
- [ ] Query optimization
- [ ] Memory compression
- [ ] Advanced monitoring and metrics

## Contributing

1. Create a feature branch
2. Make your changes with clear commits
3. Add tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## License

[Specify your license here]

## References

- Redis Protocol: https://redis.io/docs/reference/protocol-spec/
- AVL Trees: https://en.wikipedia.org/wiki/AVL_tree
- RCU Synchronization: https://lwn.net/Articles/262464/
- Skip Lists: https://en.wikipedia.org/wiki/Skip_list

## Contact & Support

For issues, questions, or contributions, please contact the development team.

---

**Version**: 1.0.0  
**Last Updated**: March 2026

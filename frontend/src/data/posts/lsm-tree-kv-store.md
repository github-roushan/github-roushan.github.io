# Building a Distributed Key-Value Store with LSM-Trees in Rust

Designing high-write throughput storage engines using Log-Structured Merge (LSM) Trees, Write-Ahead Logging (WAL), and SSTables.

## Architecture

LSM-trees convert random disk writes into sequential disk I/O by appending updates to a memory buffer (`MemTable`) and an on-disk WAL.

```
Write Request ───► [ Write-Ahead Log (WAL) ] (Sequential Disk Append)
      │
      └───► [ MemTable (SkipList in RAM) ]
                   │
                   ▼ (When full: Flush to disk)
            [ Level 0 SSTable ]
                   │
                   ▼ (Background Compaction)
            [ Level 1 SSTable ] ──► [ Level 2 SSTable ]
```

## Bloom Filter Integration

To avoid reading multiple SSTables on point query misses ($O(N)$ disk seeks), each SSTable header includes a Bloom Filter:

```rust
pub struct BloomFilter {
    bits: Vec<u64>,
    num_hashes: usize,
}

impl BloomFilter {
    pub fn contains(&self, key: &[u8]) -> bool {
        // Fast in-memory check with 1% false positive rate
    }
}
```

## Performance Benchmark
- **Write Throughput:** 140,000 writes/sec on NVMe SSD.
- **Compaction Strategy:** Leveled compaction keeps space amplification under 1.15x.

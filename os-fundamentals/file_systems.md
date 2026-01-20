# File Systems & IO (Deep Dive)

How data persists.

## 1. The Inode Structure (ext4)
The **Index Node**.
*   **Direct Pointers (12)**: Point to the first 12 blocks of data (48KB). Most files fit here. Fast.
*   **Single Indirect Pointer**: Points to a block containing a *list* of pointers.
*   **Double/Triple Indirect**: For massive files.
*   **Implication**: Seeking to byte 10GB of a file is slower than byte 1KB (more pointer hops), though Extents mitigate this.

## 2. Hard vs Soft Links (Internals)
*   `ln target link` (Hard):
    *   Creates new directory entry with different Name.
    *   Points to **SAME Inode Number**.
    *   Inode Reference Count increments to 2.
    *   Deleting `target` reduces Ref Count to 1. Data persists.
*   `ln -s target link` (Soft):
    *   Creates new file with **NEW Inode**.
    *   Content of file is path string: `/path/to/target`.
    *   Deleting `target` breaks the link.

## 3. Storage Hierarchy & Latency
Numbers every engineer should know.

| Operation | Time |
| :--- | :--- |
| **L1 Cache** | 0.5 ns |
| **L2 Cache** | 7 ns |
| **Main RAM** | 100 ns |
| **SSD (NVMe)** | 150,000 ns (150 µs) |
| **HDD (Seek)** | 10,000,000 ns (10 ms) |

*   **Conclusion**: Disk is 100,000x slower than RAM. Avoid I/O at all costs.

## 4. Buffered I/O vs Direct I/O
*   **Buffered (Default)**: `write()` writes to RAM (Page Cache). OS flushes to disk later (5-30s).
    *   *Pros*: Fast app response.
    *   *Cons*: Crash = Data Loss.
*   **Direct I/O (`O_DIRECT`)**: `write()` hits physical disk before returning.
    *   *Pros*: Durability (Databases use this).
    *   *Cons*: Slow.

## 5. Journaling (The Crash Recovery)
*   **Metadata Journaling** (Default in ext4):
    1.  Write Data to Disk.
    2.  Write metadata change intent to Journal.
    3.  Commit Journal.
    4.  Update Metadata (Inode size/time) in place.
*   *Recovery*: If crash happens after 3, replay Journal to fix metadata. If crash before 3, ignore.

## Glossary

*   **Direct I/O**: A method of reading/writing where the application bypasses the OS Page Cache and talks directly to the disk controller. Used by Databases for data integrity.
*   **Hard Link**: A directory entry that points to an existing Inode. If the original filename is deleted, the data persists as long as one Hard Link exists.
*   **Inode (Index Node)**: A data structure on a filesystem that stores metadata about a file (permissions, owner, size, disk block locations) but not its name.
*   **Journaling**: A crash-recovery mechanism where the filesystem logs intended changes (the journal) before making them, ensuring consistency after a power failure.
*   **Page Cache**: A section of RAM used by the OS to store copies of data read from disk, speeding up future access.
*   **Soft Link (Symbolic Link)**: A special file that contains a reference (path) to another file or directory. If the target is deleted, the link becomes broken.

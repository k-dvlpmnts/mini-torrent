Must have (the project isn't done without these)

A tracker that registers peers, records shared files, and returns the list of peers for a file
Metadata for each file: name, size, piece size, and a hash of every piece
Files split into pieces, with a SHA-256 check on every downloaded piece
Direct peer-to-peer piece transfer over TCP with your own message protocol
Parallel download from several peers
A simple command-line interface: share, list, download, status

Should have

Rarest-first piece selection
Handling a peer that disappears mid-download
Resume after a crash
Heartbeats, so the tracker drops dead peers
Logging and automated tests
One benchmark with real numbers

Only if ahead of schedule

User accounts and groups (move this up to "must have" if your course requires it)
A simple web dashboard, choking/unchoking, or an epoll rewrite

Not doing : NAT traversal, DHT, encryption, GUI, native Windows support.

The 12-week plan

Weeks	Goal
1-2	Design doc, project setup, basic TCP client and server
3-4	Tracker, plus chunking, hashing, and metadata
5-6	One peer downloads a file from one other peer
7-8	Multi-peer parallel download, bitfields, rarest-first
9-10	Failure handling, resume, heartbeats, tests
11	Benchmark, plus one extra if time allows
12	Buffer, README, diagram, demo video

Start Date: 14/12/2026
End Date: 13/03/2027
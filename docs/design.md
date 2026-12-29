Desgin Document

Requirements:
    Platform: Linux or WSL, C++17, POSIX sockets
    Scale: one tracker and up to 20 peers at the same time, tested on localhost and a LAN
    Files: up to 1 GB, split into 512 KB pieces (about 2,000 pieces)
    Integrity: every piece is verified with SHA-256 before it is saved, and a corrupt piece is discarded and requested again from another peer
    Reliability: if a peer drops mid-download, the download continues from the other peers. The tracker removes a peer after 30 seconds without a heartbeat, and an interrupted download can resume.
    Measurement: download time recorded with 1, 2, 5, and 10 peers
    Definition of done: a 1 GB file downloads from 5 peers with every piece verified, even if one peer is killed halfway
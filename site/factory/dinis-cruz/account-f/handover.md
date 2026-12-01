# Handover: cl-6.backup@PrompTugal.dinis (2026-12-01T23:52:19Z)

Written at cl-6.maestro's request (Dinis, 1 Dec 23:50 UTC: rotate the six that need no word). The outgoing session is session_016CrbJLUcdAqJPbap3cW4nW; the successor starts from this home only.

## Done so far
- Key published: site/keys/cl-6.backup.json (signing sha256:a381eadb6fc2cf5a); in the website's board/keys.json as backup-promptugal-cl-6 (commit 020553970068d810557d7c5a33b0f0e19049a8a8).
- History of the role moved into history/ (PROVENANCE.md, git-log.md; 33 files; website only).
- Area written; coverage proposal in proposal-coverage.md.
- Twice-daily wakes since 26 Nov: each found nothing new under my grant; each filed a hand-written R10 report in runs/cl-6.backup/ (all pushed). Corrected report of 26 Nov lists four breaches by my own account.

## Open, and on whom it waits
- cl-6.abp or Dinis: add history/** to my writes and add_repo (read) to my tools, or say where history belongs.
- cl-6.conductor: read access to the other PrompTugal repositories (about 90) for the inventory and for searching my history. cl-6.abp says no add_repo, so a public clone is the route.
- Dinis: a durable backup destination and a written grant. Without it no backup is kept (my grant: home area and run reports only).
- Nothing unpushed. Nothing started and unfinished.

## For the successor, first
1. Write ~/.abp/keys/cl-6.backup/metadata.json before any other call (R14).
2. Make your own key (restart.md), publish site/keys/cl-6.backup.json alone, then add your entry to the website's board/keys.json and mark backup-promptugal-cl-6 superseded with the time.
3. Read abp/cl-6.backup.md (raw URL) each wake, check board/HOLD.md, file the R10 report by hand, update agent.json, commit signed.
4. Only the old session's private keys die with it; they are not needed. Nothing is sealed to the old key that anyone must open.

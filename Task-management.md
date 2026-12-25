# Task management

## From request to finished item

Every request becomes a ledger item, saved in your words. A session claims an item when it starts it, so two sessions do not build the same item. The budget level decides how many helpers can run at once: ample four, normal three, tight two, critical none except a waiting review.

The item moves through open, doing, done and verified. A fresh reviewer checks it; a failed review returns it to doing. It is only done when a fresh reviewer passes it. After three failed rounds on the same defects, Budgit stops and sends a short note with what failed, what it tried and your options.

## Your day

The morning summary shows ledger counts, batches and the order of the next version. It changes nothing. The session can also show decisions waiting for you.

Use `budgit ledger list` to see items. New ideas can wait in the later list until the smallest working version is ready.

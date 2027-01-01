# The Ukubona ledger: noise, smoke and other trouble in Uganda

Reports come from https://ukubona-llc.github.io/ears/. Air reports hold only choices from a list, so they go in at once and are marked `unchecked`. A person checks every other kind before it's added.

`ledger.ndjson` holds one event a line. Lines are only added. Each carries the fingerprint (`hash`) of itself and of the line before (`prev`), so a quiet edit shows.

- `report`: what, where, when. `pin` is rounded to about 1 km. `db` is decibels, and `source` says whether a phone measured it or someone typed it in. Phones are rough. `key` is the fingerprint of a secret on the reporter's phone, so only they can add news.
- `status`: the reporter says it was `reported`, someone `came`, or it `stopped`.
- `withdrawn`: that report no longer counts.

A report is what somebody said happened. It isn't proof. Names, house numbers and phone numbers don't belong here.

Status of each branch as of <time datetime="2023-03-14">Pi Day 2023</time>:


| branch                                | `python ante50.py`    | `pytest test_ante50.py`  |
| ------------------------------------- | --------------------- | ------------------------ |
| _[main](../../tree/main)_             | 🟨 _conditional fail_ | 🟩 8 pass                |
| _[cs50](../../tree/cs50)_             | 🟩 _runs_             | 🟨 1 fail*, 10 pass      |
| _[gui](../../tree/gui)_               | 🟥 AttrErr (l. 323)   | 🟥 1 error               |
| _[meson](../../tree/meson)_           | 🟨 _conditional fail_ | 🟥 1 error               |
| _[montecarlo](../../tree/montecarlo)_ | 🟨 _conditional fail_ | 🟩 8 pass                |
| _[sql](../../tree/sql)_               | 🟨 _conditional fail_ | 🟩 8 pass                |

* In _cs50_ branch, sometimes unit testing is successful. The board should be explicitly defined, and random tests should occur in a large loop
* In _gui_ branch, `Player` has no attribute `check_or_call` in `get_action` (This has a TODO tag)
* In _gui_ branch, `Strategy` cannot be imported during unit testing
* In _main_, _meson_, _montecarlo_, and _sql_ branches, `Player` has no attribute `current_bet` if option 1 or 3 is used as first input
  * [ ] Can this be detected during unit testing?
* In _meson_ branch, `Game` cannot be imported during unit testing



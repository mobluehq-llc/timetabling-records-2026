# New best solutions for timetabling benchmarks

Solutions that are, or were when published, the best values listed on two public benchmark boards: the IHTC 2024 hospital timetabling board (ihtc2024.github.io/ihtp) and PESPlib (timpasslib.aalto.fi/pesplib.html). Lower is better on both.

## IHTC 2024 hospital timetabling (IHTP)

As of 19 December 2026 the official IHTP board lists Adam Faust, MOBLUEHQ, Inc. as best on 26 of its 60 instances. For these 26 instances, each solution file in `solutions/` is the one the board lists, except m13 and m24, which are newer, better solutions sent to the board on 19 December 2026 and not yet listed.

| Instance | Total cost | Status on the IHTP board |
|---|---|---|
| i04 | **1,862** | Best listed (since 11 Dec 2026) |
| i06 | **10,669** | Best listed (since 7 Dec 2026) |
| i09 | **6,516** | Best listed (since 9 Dec 2026) |
| i10 | **20,415** | Best listed (since 15 Dec 2026) |
| i11 | **25,934** | Best listed (since 7 Dec 2026) |
| i13 | **17,190** | Best listed (since 17 Dec 2026) |
| i15 | **12,166** | Best listed (since 15 Dec 2026) |
| i18 | **37,556** | Best listed (since 18 Dec 2026) |
| i20 | **28,564** | Best listed (since 16 Dec 2026) |
| i23 | **36,658** | Best listed (since 16 Dec 2026) |
| i24 | **33,219** | Best listed (since 7 Dec 2026) |
| i25 | **10,932** | Best listed (since 17 Dec 2026) |
| i28 | **74,722** | Best listed (since 16 Dec 2026) |
| i30 | **36,309** | Best listed (since 19 Dec 2026) |
| m07 | **7,161** | Best listed (since 13 Dec 2026) |
| m13 | **31,115** | Sent 19 Dec 2026; improves our listed 31,118 |
| m14 | **12,875** | Best listed (since 19 Dec 2026) |
| m17 | **22,084** | Best listed (since 18 Dec 2026) |
| m18 | **7,612** | Best listed (since 19 Dec 2026) |
| m19 | **21,586** | Best listed (since 19 Dec 2026) |
| m21 | **24,395** | Best listed (since 19 Dec 2026) |
| m24 | **30,083** | Sent 19 Dec 2026; improves our listed 30,084 |
| m25 | **33,552** | Best listed (since 19 Dec 2026) |
| m26 | **69,245** | Best listed (since 19 Dec 2026) |
| m29 | **46,703** | Best listed (since 17 Dec 2026) |
| m30 | **30,659** | Best listed (since 18 Dec 2026) |

Earlier versions of this record also included best-listed values for i08 (6,050), i14 (9,321), i17 (39,675), i19 (42,805) and i29 (11,975). They were the best listed values when published and have since been improved by others; their files remain in `solutions/`.

## PESPlib periodic timetabling

| Instance | Previous best | This record |
|---|---|---|
| BL1 | 6,134,104 (Ramos) | **6,133,852** |

## How they were found

Found with AL, the automated learning software developed by MOBLUEHQ, using stock solvers.

## Check it yourself

- **IHTP:** the `solutions/sol_*.json` files are in the competition's JSON format. Score them with the official validator (IHTP_Validator.cc, on the competition site) and the public instances. For m13 and m24 the official validator reports 0 violations and the costs shown; the other 24 files in the table are the ones the board lists, at the costs shown.
- **PESPlib:** `solutions/BL1-6133852.sol` uses the same format as the published BL1 solutions: one `activity; duration` line per activity, period 60. The objective is the weighted slack, sum of weight × (duration − lower bound), which is 6,133,852. It was checked by a separate program against the BL1 instance from PESPlib Set-02.

## Credit

IHTC 2024 instances and validator: Ceschia, Rosati, Schaerf, Smet, Vanden Berghe and Zanazzo (CC BY 4.0). PESPlib: Goerigk and Schöbel; previous BL1 solution by Ramos.

Our hospital plans were improved starting from plans that other teams had posted on the IHTC 2024 board:

- Sangyeon Wang: i10, i13, i15, i18, i23, i25, i28, i30, m13, m14, m17, m18, m21, m24, m25, m26, m29, m30
- Uran Lajçi and Kadri Sylejmani (University of Prishtina): i04, i08, i09, i14, i20, i29, m07, m19
- Listed on the board under Nohaila Ahssinou, Flore Caye, Prakash Gawas, Erfaneh Nikzad and Camille Pinçon: i06, i11
- Anot: i17, i19
- mizopl: i24

22 of these 31 plans keep every patient's day and room from a plan that team had posted; the other nine keep at least 94% of them. Earlier versions of i18 in this record started from a plan by Kratz, Pfau, Zschaler, Kosiol and Schürr.

The board states no licence for submitted plans. Our CC BY 4.0 licence covers only our own contribution to these files, not the work of those teams.

## Author and licence

Adam Faust, MOBLUEHQ, Inc. Our own contribution to the solution files is released under CC BY 4.0. Work by others that we started from stays theirs.

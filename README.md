# New best solutions for timetabling benchmarks

Solutions that beat the best values listed on two public benchmark boards. Lower is better on both.

| Benchmark | Instance | Previous best | This record |
|---|---|---|---|
| IHTC 2024 hospital timetabling (IHTP) | i06 | 10,671 (Ahssinou, Caye, Gawas, Nikzad, Pinçon) | **10,669** |
| IHTC 2024 hospital timetabling (IHTP) | i11 | 25,938 (Ahssinou, Caye, Gawas, Nikzad, Pinçon) | **25,934** |
| IHTC 2024 hospital timetabling (IHTP) | i04 | 1,865 (Lajçi, Sylejmani) | **1,862** |
| IHTC 2024 hospital timetabling (IHTP) | i08 | 6,060 (Lajçi, Sylejmani) | **6,050** |
| IHTC 2024 hospital timetabling (IHTP) | i09 | 6,517 (Lajçi, Sylejmani) | **6,516** |
| IHTC 2024 hospital timetabling (IHTP) | i14 | 9,333 (Lajçi, Sylejmani) | **9,321** |
| IHTC 2024 hospital timetabling (IHTP) | i15 | 12,251 (Lajçi, Sylejmani) | **12,246** |
| IHTC 2024 hospital timetabling (IHTP) | i17 | 39,685 (Anot) | **39,675** |
| IHTC 2024 hospital timetabling (IHTP) | i18 | 37,617 (Kratz, Pfau, Zschaler, Kosiol, Schürr) | **37,613** |
| IHTC 2024 hospital timetabling (IHTP) | i19 | 42,815 (Anot) | **42,805** |
| IHTC 2024 hospital timetabling (IHTP) | i20 | 28,586 (Lajçi, Sylejmani) | **28,566** |
| IHTC 2024 hospital timetabling (IHTP) | i29 | 11,981 (Lajçi, Sylejmani) | **11,975** |
| IHTC 2024 hospital timetabling (IHTP) | i30 | 36,559 (Lajçi, Sylejmani) | **36,552** |
| PESPlib periodic timetabling | BL1 | 6,134,104 (Ramos) | **6,133,852** |

"Previous best" is the value listed on the IHTP page (ihtc2024.github.io/ihtp) and the PESPlib page (timpasslib.aalto.fi/pesplib.html) on 7 December 2026 (i06, i11, BL1), 8 December 2026 (i04, i09, i18, i19, i30) and 9 December 2026 (i14, i15, i17, i29; i08, i20). For i18 the value shown improves the 37,614 previously listed under this record, for i20 (v1.4, 10 December 2026) the 28,577, and for i04 (v1.5, 10 December 2026) the 1,864.

## Status

On 12 December 2026 (v1.6), five IHTC values from this record are still the best listed on the official IHTP board: i04, i06, i09, i11 and i20. A sixth MOBLUEHQ value, i24 (33,219), was sent separately and is also listed. The other eight (i08, i14, i15, i17, i18, i19, i29, i30) have since been improved by S. Wang (12 December 2026); they were the best listed values when this record was published. PESPlib BL1 (6,133,852) is still the best listed value.

## How they were found

With AL, the automated learning software developed by MOBLUEHQ, using CP-SAT large-neighbourhood search. The solutions have been sent to both boards' maintainers.

## Check it yourself

- **IHTP:** the `solutions/sol_i*.json` files are in the competition's JSON format. Score them with the official validator (IHTP_Validator.cc, on the competition site) and the public instances; it reports 0 violations and the total costs in the table.
- **PESPlib:** `solutions/BL1-6133852.sol` uses the same format as the published BL1 solutions: one `activity; duration` line per activity, period 60. The objective is the weighted slack, sum of weight × (duration − lower bound), which is 6,133,852. It was checked by a separate program against the BL1 instance from PESPlib Set-02.

## Credit

IHTC 2024 instances and validator: Ceschia, Rosati, Schaerf, Smet, Vanden Berghe and Zanazzo (CC BY 4.0). PESPlib: Goerigk and Schöbel; previous BL1 solution by Ramos.

## Author and licence

Adam Faust, MOBLUEHQ, Inc. Solution files released under CC-BY-4.0.

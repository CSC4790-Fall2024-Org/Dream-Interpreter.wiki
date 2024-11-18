Tests- Passing in the context of dream means delivers detailed Gemini interpretation (or intended failed generation)
| # | Test Description | 1: P/F | 2: P/F | 3: P/F | 11/11 | 11/18 |
| ------------- | ------------- |------------- | ------------- | ------------- | --- | --- |
| 1 | unchecked disclaimer- should create pop-up saying must check disclaimer to generate dream | P | P | P| F | P |
| 2 | checked disclaimer, "bought a rock from a sand vendor" | P | P | P | F | P |
| 3 | checked disclaimer, inappropriate dream- should return error (will implement error catching later) | P | P | P | F | P |
| 4 | checked disclaimer, "put socks on" | P | P | P | F | P |
| 5 | checked disclaimer, "hi"- should return request for dream description | P | P | P | F | P |
| 6 | checked disclaimer, "old person at a frog factory" | P | P | P | F | P |

Gooey Tests (limited to avoid running over animation limit)- pass = caused intended effect
| # | Test Description | 1: P/F | 11/11 | 11/18 |
| ------------- | ------------- |------------- | --- | --- |
| 1 | unchecked disclaimer- should create pop-up saying must check disclaimer to generate dream | P | F | P |
| 2 | checked disclaimer, "wizard" | P | F | P |
| 3 | checked disclaimer, "zebra" | P | F | P |
| 4 | checked disclaimer, "gory"- should fail to generate | F (generated) | F | F |

Login Tests
| # | Test Description | 11/18: P/F |
| ------------- | ------------- |------------- |
| 1 | incorrect password | P |
| 2 | bad email | P |
| 3 | no password | P |
| 4 | no email | P |
| 5 | correct email and password | P |

Dream log tests
| # | Test Description | 11/18: P/F |
| ------------- | ------------- |------------- |
| 1 | not signed in- should not appear | P |
| 2 | signed in sam | P |
| 3 | signed in lorin | P |
| 4 | Gemini output | P |
| 5 | Gooey link | F |

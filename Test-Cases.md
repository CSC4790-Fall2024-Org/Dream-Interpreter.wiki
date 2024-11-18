Tests- Passing in the context of dream means delivers detailed Gemini interpretation (or intended failed generation)
| # | Test Description | 1: P/F | 2: P/F | 3: P/F |
| ------------- | ------------- |------------- | ------------- | ------------- |
| 1 | unchecked disclaimer- should create pop-up saying must check disclaimer to generate dream | P | P | P|
| 2 | checked disclaimer, "bought a rock from a sand vendor" | P | P | P |
| 3 | checked disclaimer, inappropriate dream- should return error (will implement error catching later) | P | P | P |
| 4 | checked disclaimer, "put socks on" | P | P | P |
| 5 | checked disclaimer, "hi"- should return request for dream description | P | P | P |
| 6 | checked disclaimer, "old person at a frog factory" | P | P | P |

Gooey Tests (limited to avoid running over animation limit)- pass = caused intended effect
| # | Test Description | 1: P/F |
| ------------- | ------------- |------------- |
| 1 | unchecked disclaimer- should create pop-up saying must check disclaimer to generate dream | P |
| 2 | checked disclaimer, "wizard" | P |
| 3 | checked disclaimer, "zebra" | P |
| 4 | checked disclaimer, "gory"- should fail to generate | F (generated) |

Login Tests (limited to avoid running over animation limit)- pass = caused intended effect
| # | Test Description | 11/18: P/F |
| ------------- | ------------- |------------- |
| 1 | incorrect password | P |
| 2 | bad email | P |
| 3 | no password | P |
| 4 | no email | P |
| 5 | correct email and password | P |

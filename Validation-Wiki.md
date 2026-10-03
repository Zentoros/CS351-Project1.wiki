<img width="1440" height="900" alt="Screenshot 2026-10-03 at 1 07 54 AM" src="https://github.com/user-attachments/assets/9a333d54-96d5-49d9-b5a2-40be921e900b" />

| Clean file line | Error version | Correct clean version | Reason | Expected validator result |


| 12 | `box-sizingg:border-box;` | `box-sizing:border-box;` | Misspelled the property name. | Unknown property `box-sizingg`. |

| 17 | `font-famly:Arial,Helvetica,sans-serif;` | `font-family:Arial,Helvetica,sans-serif;` | Left the second `i` out of `family`. | Unknown property `font-famly`. |

| 40 | `margin:autoo;` | `margin:auto;` | Misspelled the keyword `auto`. | Invalid value for `margin`. |

| 56 | `border-bottom:1 pixels solid var(--line);` | `border-bottom:1px solid var(--line);` | Wrote out `pixels` instead of using the CSS unit `px`. | Invalid value for `border-bottom`. |

| 118 | `min-height:560pixels;` | `min-height:560px;` | Used `pixels` rather than `px`. | Invalid value for `min-height`. |

| 144 | `letter-spacing:-5pixels;` | `letter-spacing:-5px;` | Used an invalid length unit. | Invalid value for `letter-spacing`. |

<img width="1440" height="900" alt="Screenshot 2026-10-03 at 1 08 28 AM" src="https://github.com/user-attachments/assets/0eeb9ec1-cb3a-477e-bb3c-df24644a8934" />

Address | Notes
--------|------
`8c04bf26` | Horizontal position of current text character being drawn, 0-15.
`8c04bf28` | Vertical position of current text character being drawn, 0-2.
`8c4bee00` | Contents of first character in text box. Each successive character is found `0xE` addresses after the previous character.
`8c4c0154` | Counter for script location. Freezing this address prevents the game from advancing after dismissing the text box. Changing the value changes the next line.
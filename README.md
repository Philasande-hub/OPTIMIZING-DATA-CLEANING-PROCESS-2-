## Data Cleaning Exercise 2: Cosmetics Inc. Product Data

In this exercise, I parsed, restructured, and standardized messy text strings across a product inventory dataset using string manipulation functions.

### Key Techniques & Functions Applied
* **Substring Extraction (`LEFT`, `RIGHT`, `MID`):**
  * Used `=LEFT(A2, 5)` to isolate the 5-digit product code prefix (e.g., `51993`) from combined product strings.
  * Used `=RIGHT(A2, 4)` to extract the 4-character product category abbreviation (e.g., `Masc`) from the end of each string.
  * Used `=MID(D2, 4, 2)` to extract embedded two-letter state codes starting at the fourth character position.
* **String Reassembly (`CONCATENATE`):**
  * Combined the separated product code and category substrings using `=CONCATENATE(H2, I2)` to generate clean, standardized product identifiers.
* **Whitespace Standardization (`TRIM`):**
  * Applied `=TRIM(C2)` across text fields to strip extra leading, trailing, and repeated spaces for consistent formatting.

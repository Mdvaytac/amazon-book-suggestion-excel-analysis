### About the project
This project models a book-genre recommendation policy for user sessions on the Amazon website using Excel. For each session, a suitable book category is suggested based on the user's age, session duration and email type. Average session duration is then analyzed by genre.

### File structure
| Sheet | Description |
|-------|-------------|
| `Task Set` | Tasks, genre rules table, chart and analysis commentary |
| `Raw` | Raw data (~10,000 sessions): session ID, customer, date of birth, age, city, email, session duration and calculated columns |
| `Sheet1` | Helper data for the chart (suggested genre, age, session duration) |

### Recommendation rules
| Category/Genre | Age | Session duration | Email |
|---|---|---|---|
| Fantasy | 16–30 | ≤ 3 min | None |
| Fantasy Comedy | 16–25 | > 3 min | gmail or yahoo |
| Romance | 35–55 | 3–5 min | gmail or yandex |
| Mechanics | ≥ 45 | ≤ 3 min | None |
| Computer Games | 16–22 | ≥ 5 min | yandex |
| Physics | ≥ 45 | 1–5 min | gmail or yandex |
| Chemistry | 20–45 | ≤ 3 min | yahoo |

Sessions that match no rule are labeled **"No suggestion" ("Təklif yoxdur")**.

### Tasks
1. Build the book category suggestion for each session.
2. Create a chart showing session duration distribution by suggestion and interpret the results.

### Key calculations
- **Age** = current year − birth year
- **Email type**: gmail / yahoo / yandex / none (using `FIND`)
- **Book category suggestion**: nested `IF`, `AND`, `OR` formula

### Excel functions used
`IF`, `AND`, `OR`, `ISNUMBER`, `FIND`, `YEAR`, `TODAY`, Charts

### Key findings
- Computer Games and Fantasy Comedy have the highest average session duration.
- Fantasy, Mechanics and Chemistry have shorter sessions, suggesting weaker user interest.
- Users with no suggestion also show high activity, so engagement does not depend only on personalized recommendations.

### How to use
1. Download the file and open it in Excel.
2. Review the formulas in the `Raw` sheet.
3. See the chart and commentary in the `Task Set` sheet.

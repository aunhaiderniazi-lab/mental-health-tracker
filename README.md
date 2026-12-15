# Mental Health Tracker

A PHP + MySQL web app for logging a daily mood and keeping a private journal, with a small Chart.js dashboard. Built for the Introduction to Web Technologies course at Foundation University School of Science and Technology (FUSST).

![Sign-in screen](docs/screenshot.png)

## What it does

- Register and log in; passwords are hashed with `password_hash()` and queries use `mysqli` prepared statements
- Pick a mood from five states: Excellent, Good, Neutral, Not Great, Difficult
- Write a dated journal entry, then edit or delete past entries
- Dashboard shows average mood, number of check-ins and the best day, plus a 7-entry trend line and a mood distribution doughnut chart
- Light/dark toggle that stays set in `localStorage`

## Files

| File | Description |
| :--- | :--- |
| `mht.sql` | Creates the `mht` database with the `users` and `journal_entries` tables |
| `connection.php` | `mysqli` connection, `utf8mb4` |
| `user_register.php` | Registration with a duplicate email check |
| `index.php` | Login page |
| `final.php` | Dashboard: mood selector, journal add/edit/delete, stats, charts |
| `logout.php` | Ends the session and returns to `index.php` |

## Local setup (XAMPP / WAMP)

1. Start **Apache** and **MySQL**.
2. Open `http://localhost/phpmyadmin`, go to the **SQL** tab, paste the contents of `mht.sql`, and click **Go**.
3. Copy the `.php` files into `C:\xampp\htdocs\mht\`.
4. Open `http://localhost/mht/user_register.php`, create an account and sign in.

## Notes

- The page uses Bootstrap 5 with a maroon and champagne gold theme.
- This is a course project for mood journaling and self-reflection. It is not medical advice or a diagnosis tool.

## Author

Aun Haider Niazi, BS Information Engineering Technology, Foundation University Islamabad (FUSST)

## License

MIT License. See [LICENSE](LICENSE).

{% docs dim_ftp_validity_window %}
Each FTP test row is valid from its `valid_from` date (equal to `test_date`) up to and
including its `valid_to` date. `valid_to` is calculated as the athlete's **next** test date
minus one day, using `lead(test_date) over (partition by athlete_id order by test_date)`.

- The latest test for an athlete has `valid_to = null` (open-ended, still in force).
- Earlier tests get a closed window ending the day before the following test.
- Windows are per athlete and should not overlap or leave gaps between consecutive tests.

To find the FTP that applied on a given activity date, join on
`athlete_id` and `activity_date between valid_from and coalesce(valid_to, <far future date>)`.

Note: because `valid_to` is produced by `date - interval '1 day'`, it is stored as
`timestamp without time zone` (midnight), not `date`.
{% enddocs %}

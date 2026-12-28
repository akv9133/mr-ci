# ci

Scheduled jobs for a private code repo, run here because public repos have unmetered Actions minutes.
The code is checked out at run time with a read-only deploy key. Logs are public, so every command's
output goes to a private log (`quiet.sh`) that `mail_failure.py` mails when a job fails; the log here
shows exit codes and counts only. Names, URLs and arguments come from secrets.

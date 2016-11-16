With our particular topic of news articles, we noticed that our API sources updated their information several times a day. Since we already had two python scripts to pull and format information from the APIs and place the information in our database, we decided to automate the process on our hosting server in order to keep our news articles up to date.

Using `cron`, our two scripts could be scheduled to run at a specific time and to also email the scripts' outputs to us, so that we could confirm that everything worked as it should. This would also serve to notify us if something went wrong, allowing us to get the website fixed as quickly as possible. 

Here's the `cron` configuration used to automatically run the two scripts every day at 5:30 and 6:00 (Note the hosting server's clock was set to UTC):
```
# m h dom mon dow command
MAILTO=email@email.com
30 11 * * * /var/www/html/cs373-idb/data/getData.py 2>&1
00 12 * * * /var/www/html/cs373-idb/app/parse_db.py 2>&1
```
A few changes were necessary on the hosting server and to the scripts themselves to allow this feature to work. Using `chmod` the two python scripts were made executable so they could be run by `cron`. `msmtp` was also installed on the hosting server and rerouted through the `sendmail` command in order to allow `cron` to email the results of each script execution to us. The `2>&1` at the end of the command told `cron` to place in the email's body either the output from `stdout` or `stderror`. Regardless of the script functioning properly or not, the results would still be emailed to us.

Using `cron` we were able to automatically update the articles stored in our database every day. Since our website pulls in the data dynamically from our database, this didn't even require the website to be restarted.

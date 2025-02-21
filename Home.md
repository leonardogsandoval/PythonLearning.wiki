# PYthon Learning summary


## SMTP LIB 

This library is used to connect to a mail server and send emails from it.

`import smtplib`
`my_email = "heccosmetologa1@gmail.com"`
`password="ifwikfwgyminmfvj"`
`with smtplib.SMTP("smtp.gmail.com") as connection:`
        `connection.starttls()`
        `connection.login(user=my_email, password=password)`
        `connection.sendmail(`
            `from_addr=my_email, `
            `to_addrs="leonardog.sandoval@gmail.com", `
            `msg=f"subject: Today is {content}'s Birthday\n\n{mail_body}")`



## DATETIME MODULE

`import datetime as dt`

 to use the date time class, and the method now from the datetime class

`now = dt.datetime.now()`
`print(now)`

The now metthos has attributes like, year, day, month, hour, minute

`year = now.year`
`day = now.day`
`day_of_week = now.weekday()`

we can provide a date to the datetime module
`date_of_birth = dt.datetime(year=1995, month=12, day=15, hour=4)`

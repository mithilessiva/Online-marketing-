pip install pandas
#csv file
name,email
mithiles@example.com
siva@example.com
import smtplib
import pandas as pd
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# Email account credentials
sender_email = "youremail@gmail.com"
password = "yourpassword"  # Use app-specific password for Gmail

# Load contacts
contacts = pd.read_csv("contacts.csv")

# Create SMTP session
server = smtplib.SMTP("smtp.gmail.com", 587)
server.starttls()
server.login(sender_email, password)

# Loop through contacts and send email
for index, row in contacts.iterrows():
    name = row['name']
    receiver_email = row['email']

    subject = "🔥 Special Offer Just for You!"
    body = f"""\
    Hi {name},

    We’re excited to offer you an exclusive deal only available for the next 48 hours!

    Visit our website to grab it now.

    Cheers,
    Your Company Team
    """

    msg = MIMEMultipart()
    msg["From"] = sender_email
    msg["To"] = receiver_email
    msg["Subject"] = subject

    msg.attach(MIMEText(body, "plain"))

    # Send the email
    server.sendmail(sender_email, receiver_email, msg.as_string())
    print(f"✅ Email sent to {name} at {receiver_email}")

server.quit()

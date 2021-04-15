Endpoint:<br>
/get-email/start_date/end_date<br>
<br>
Date Format:<br>
yyyy-mm-dd<br>
Example Response:<br>
[
    {
        "id": 7,
        "message_subject": "You are invited to an experiment by the Economic Science Institute.",
        "message_text": "[first name],\r\n\r\nYou are invited to an experiment by the Economic Science Institute.",
        "user_list": [
            {
                "email": "abc@123.edu",
                "variables": [
                    {
                        "name": "first name",
                        "text": "Rick"
                    }
                ]
            }
        ],
        "email_result": {
            "mail_count": 1,
            "error_message": ""
        },
        "memo": "Manually invitation for session: 10506",
        "app": "Recruiter_prod",
        "timestamp": "04/15/2021 15:52:17 UTC"
    },
    {
        "id": 8,
        "message_subject": "This email is a reminder that you are confirmed to participate in an Economic Science Institute experiment.",
        "message_text": "[first name],\r\n\r\nThe experiment will take place on: 04/16/2021 10:51 AM US/Pacific",
        "user_list": [
            {
                "email": "abc@123.edu",
                "variables": [
                    {
                        "name": "first name",
                        "text": "Rick"
                    }
                ]
            }
        ],
        "email_result": {
            "mail_count": 1,
            "error_message": ""
        },
        "memo": "Send reminders for session day: 18275",
        "app": "Recruiter_prod",
        "timestamp": "04/15/2021 15:55:00 UTC"
    },


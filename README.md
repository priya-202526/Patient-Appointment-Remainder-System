# 🏥 Patient Appointment Reminder System

An automated cloud-based patient appointment reminder system built using **AWS Lambda, Amazon DynamoDB, Amazon Connect, Amazon SES, and Python**. The system automatically retrieves upcoming appointments, initiates outbound voice calls to patients, captures appointment confirmations, and sends email notifications.

## 🚀 Project Overview

The Patient Appointment Reminder System automates the process of notifying patients about their scheduled appointments using AWS cloud services.

The application uses AWS Lambda to retrieve appointment information from DynamoDB and Amazon Connect to initiate automated outbound voice calls. Patients can confirm their appointments or request rescheduling through interactive voice responses. Amazon SES is integrated to send appointment-related email notifications.

## ✨ Key Features

- **Automated Voice Calls:** Initiates outbound appointment reminder calls using Amazon Connect.
- **Appointment Management:** Retrieves scheduled appointment details from DynamoDB.
- **Voice-Based Confirmation:** Allows patients to confirm appointments through interactive voice responses.
- **Rescheduling Requests:** Supports patient requests to reschedule appointments.
- **Email Notifications:** Sends appointment confirmation and update emails using Amazon SES.
- **Database Updates:** Updates patient appointment and confirmation records in DynamoDB.
- **Serverless Processing:** Uses AWS Lambda and Python for automated backend processing.
- **Secure Integration:** Uses AWS IAM roles and policies for service permissions.

## 🏗️ AWS Architecture

The project follows an event-driven, serverless architecture that integrates AWS services to automate patient appointment reminders.

### Architecture Diagram

```mermaid
flowchart TB
    A["Patient / Admin"] --> B["Appointment Details"]
    B --> C[("Amazon DynamoDB")]

    D["Scheduled Trigger"] --> E["AWS Lambda<br/>DailyReminderTrigger.py"]
    E --> C

    E --> F["Amazon Connect<br/>Outbound Voice Call"]

    F --> G["Patient"]
    G --> H{"Voice Response"}

    H -->|"Press 1 - Confirm"| I["AWS Lambda<br/>ProcessConnectResponse.py"]
    H -->|"Press 2 - Reschedule"| I

    I --> C
    I --> J["Amazon SES<br/>Email Notification"]
    I --> K["Amazon Connect<br/>Rescheduling Task"]

    L["AWS IAM"] -.-> E
    L -.-> F
    L -.-> I
    L -.-> J
```

### Architecture Workflow

1. Patient appointment details are stored in Amazon DynamoDB.
2. A scheduled trigger invokes the `DailyReminderTrigger` Lambda function.
3. Lambda retrieves upcoming appointments from DynamoDB.
4. Lambda invokes Amazon Connect to initiate automated outbound voice calls.
5. Amazon Connect plays an appointment reminder message to the patient.
6. Patients respond through the interactive voice menu:
   - **Press 1:** Confirm the appointment.
   - **Press 2:** Request appointment rescheduling.
7. Amazon Connect invokes the `ProcessConnectResponse` Lambda function.
8. Lambda processes the patient's response and updates the appointment status in DynamoDB.
9. Amazon SES sends an email notification containing the appointment update.
10. If the patient requests rescheduling, an Amazon Connect task is created for further follow-up.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS Lambda | Executes appointment processing functions |
| Amazon DynamoDB | Stores appointment and confirmation records |
| Amazon Connect | Initiates automated outbound voice calls |
| Amazon SES | Sends appointment-related email notifications |
| AWS IAM | Manages service permissions and access |
| Python | Backend automation and business logic |
| Boto3 | Python SDK for AWS service integration |

## 📂 Project Structure

```text
Patient-Appointment-Remainder-System/
│
├── DailyReminderTrigger.py
│   └── Retrieves upcoming appointments and initiates
│       outbound voice calls through Amazon Connect.
│
├── ProcessConnectResponse.py
│   └── Processes patient voice responses, updates
│       DynamoDB records, sends emails, and creates tasks.
│
├── ReminderOutboundFlow.json
│   └── Amazon Connect outbound reminder contact flow.
│
├── RescheduleRequestTaskFlow.json
│   └── Amazon Connect rescheduling task contact flow.
│
└── README.md
    └── Project documentation.
```

## ⚙️ AWS Services Configuration

### 1. Amazon DynamoDB
- Create a DynamoDB table to store patient appointment information.
- Maintain patient IDs, appointment dates, contact numbers, and confirmation statuses.
- Allow Lambda functions to retrieve and update appointment records.

### 2. AWS Lambda
Create and configure the following Lambda functions:

**DailyReminderTrigger**
- Retrieves upcoming appointments from DynamoDB.
- Identifies appointments requiring reminders.
- Invokes Amazon Connect to initiate outbound calls.

**ProcessConnectResponse**
- Receives patient responses from Amazon Connect.
- Updates appointment confirmation records.
- Sends email notifications through Amazon SES.
- Creates a rescheduling task when requested.

### 3. Amazon Connect
- Create and configure an Amazon Connect instance.
- Configure an outbound voice contact flow.
- Integrate the contact flow with the Lambda functions.
- Configure the approved outbound caller ID.
- Set up a rescheduling task workflow.

### 4. Amazon SES
- Verify the sender email address.
- Configure the appropriate SES permissions.
- Integrate SES with the response-processing Lambda function.

### 5. AWS IAM
- Create appropriate Lambda execution roles.
- Configure DynamoDB read/write permissions.
- Allow Lambda to initiate Amazon Connect outbound calls.
- Configure SES email-sending permissions.

## 🔐 Environment Variables

Configure the required environment variables in the respective Lambda functions.

**DailyReminderTrigger**

```text
TABLE_NAME
CONNECT_INSTANCE_ID
CONTACT_FLOW_ID
SOURCE_PHONE_NUMBER
```

**ProcessConnectResponse**

```text
TABLE_NAME
NOTIFY_EMAIL
CONNECT_INSTANCE_ID
TASK_FLOW_ID
TASK_TEMPLATE_ID
```

Use your actual AWS resource identifiers and verified email address when configuring these values.

## ▶️ Deployment Steps

1. Create an Amazon DynamoDB table for appointment records.
2. Create an Amazon Connect instance.
3. Configure the outbound reminder contact flow.
4. Configure the rescheduling task flow.
5. Create the required AWS Lambda functions.
6. Upload the Python Lambda code.
7. Configure Lambda environment variables.
8. Attach the required IAM execution policies.
9. Verify the sender email address in Amazon SES.
10. Integrate Amazon Connect with the Lambda functions.
11. Configure a scheduled trigger for appointment reminders.
12. Test outbound calls, patient responses, database updates, and email notifications.

## 🎯 Project Objectives

- Automate patient appointment reminder notifications.
- Reduce manual appointment follow-ups.
- Enable voice-based appointment confirmation.
- Maintain appointment records and patient responses.
- Simplify appointment rescheduling workflows.
- Demonstrate practical integration of AWS cloud and serverless technologies.

## 🔒 Security Considerations

- Use IAM roles instead of hardcoding AWS credentials.
- Apply least-privilege access policies.
- Protect patient contact and appointment information.
- Avoid exposing sensitive patient information in application logs.
- Use verified email identities with Amazon SES.

## 👩‍💻 Author

**Priyanka K**

GitHub: [priya-202526](https://github.com/priya-202526)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

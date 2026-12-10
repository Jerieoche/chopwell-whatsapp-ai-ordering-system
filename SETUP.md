# CHOPWELL – Setup Guide

This guide covers the basic configuration required to run the CHOPWELL WhatsApp ordering workflow in n8n.

## Prerequisites

Before importing the workflow, you need:

- An n8n instance.
- A WhatsApp Business Cloud API account.
- A Telegram bot and administrator chat ID.
- An OpenAI API account.
- A PostgreSQL database.
- The exported CHOPWELL workflow JSON file.

## 1. Import the Workflow

1. Open your n8n instance.
2. Go to **Workflows**.
3. Select **Import from File**.
4. Upload the CHOPWELL workflow JSON.
5. Open the imported workflow and review its nodes.

## 2. Configure Credentials

Connect the required credentials in n8n:

- **WhatsApp:** Configure your WhatsApp Business Cloud API credentials.
- **Telegram:** Connect your Telegram bot.
- **OpenAI:** Add your OpenAI API credentials.
- **PostgreSQL:** Connect your database credentials.

## 3. Update Configuration Values

Review the workflow and replace all placeholder values with your actual configuration.

These include:

- WhatsApp phone number ID.
- Telegram administrator chat ID.
- Telegram bot token.
- PostgreSQL connection details.
- n8n webhook URLs and IDs.
- Payment account name and account number.
- Business contact number.

Do not publish API keys, bot tokens, passwords, or private credentials in your repository.

## 4. Configure the Database

Set up PostgreSQL and ensure the required tables and columns are available for customer sessions, cart information, orders, and payment status.

The database structure must match the queries used by the workflow.

## 5. Configure the WhatsApp and Telegram Integrations

- Set up the WhatsApp webhook and verify the connection.
- Configure the Telegram bot to receive administrator callbacks.
- Ensure the administrator chat ID is correctly configured.
- Confirm that receipt images can be forwarded to the administrator.

## 6. Test the Workflow

Before using the system with real customers, test the following:

1. Send a WhatsApp message to the business number.
2. Browse the menu and add items to an order.
3. Select pickup or delivery.
4. Confirm the order and check the payment instructions.
5. Submit a payment receipt image.
6. Verify that the receipt reaches the Telegram administrator.
7. Test both payment confirmation and rejection.
8. Verify that the customer receives the correct WhatsApp notification.

## Important Notes

- The exported workflow contains placeholder values that must be configured.
- Review all workflow nodes and connections before activation.
- Test payment confirmation and rejection carefully.
- Use parameterized database queries and validate incoming data.
- Keep credentials and sensitive customer information private.

**Note:** This repository contains the workflow implementation and documentation. It does not include live API credentials or a ready-configured database.

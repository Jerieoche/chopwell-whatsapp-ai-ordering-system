# Fast Food WhatsApp AI Agent

An AI-powered WhatsApp food ordering system built with n8n, OpenAI, PostgreSQL, and Telegram. It allows customers to browse a restaurant menu, place orders, receive payment instructions, and submit payment receipts through WhatsApp.

## Overview

The system uses an AI agent to manage customer conversations and guide them through the ordering process. Once an order is confirmed, the workflow saves the order details and sends payment instructions to the customer.

Customers can then submit a payment receipt, which is forwarded to an administrator through Telegram for review.

## Key Features

- **AI-powered WhatsApp ordering:** Customers interact with an AI assistant to browse the menu and place orders.
- **Menu management:** Retrieves food items and prices from the configured menu.
- **Delivery fee calculation:** Matches delivery addresses against configured delivery zones.
- **Order management:** Stores customer sessions, cart details, order totals, and payment status in PostgreSQL.
- **Payment instructions:** Generates payment instructions after an order is created.
- **Receipt submission:** Customers can submit payment receipt images through WhatsApp.
- **Telegram admin confirmation:** Administrators can confirm or reject submitted payment receipts using Telegram buttons.
- **Customer notifications:** Sends payment and order status updates through WhatsApp.
- **Duplicate action handling:** Checks whether an order has already been processed before handling another admin action.

## Tech Stack

- n8n
- WhatsApp Business Cloud API
- OpenAI (GPT-4o mini)
- Telegram Bot API
- PostgreSQL

## Workflow

1. Customer sends a WhatsApp message.
2. The AI assistant helps the customer browse the menu and build an order.
3. The system calculates the order total and applicable delivery fee.
4. The customer confirms the order.
5. Order details are saved in PostgreSQL.
6. Payment instructions are sent to the customer.
7. Customer submits a payment receipt.
8. The receipt is forwarded to the administrator through Telegram.
9. The administrator confirms or rejects the payment.
10. The customer receives a WhatsApp notification with the payment status.

## Project Structure

```text
fast-food-whatsapp-ai-agent/
│
├── fast-food-whatsapp-ai-agent.json
└── README.md
```

## Setup Requirements

Before running the workflow, configure:

- WhatsApp Business Cloud API credentials.
- Telegram bot credentials and administrator chat ID.
- OpenAI API credentials.
- PostgreSQL database credentials and required tables.
- Your n8n instance webhook URL.
- Restaurant payment details and WhatsApp phone number configuration.

Update the menu, delivery zones, and payment instructions to match your restaurant.

## Security Note

The workflow file uses placeholders for sensitive configuration values. Add your actual credentials securely inside n8n. Do not commit API tokens, passwords, private account details, or other secrets to GitHub.

## Disclaimer

This project is a workflow implementation and requires configuration of the relevant services, credentials, database, and webhook endpoints before it can run.

# CHOPWELL – AI-Powered WhatsApp Food Ordering System

CHOPWELL is an AI-powered food ordering system built with n8n that allows customers to browse a restaurant menu, place orders, calculate delivery fees, and receive payment instructions directly through WhatsApp.

The system also integrates Telegram to help administrators review submitted payment receipts and update order payment status.

## Overview

CHOPWELL uses an AI agent to manage customer conversations and guide them through the ordering process.

Customers can interact with the assistant, select food items, specify quantities, choose pickup or delivery, and confirm their orders.

Once an order is created, the system stores the relevant information in PostgreSQL and sends payment instructions through WhatsApp. Customers can then submit receipt images, which are forwarded to an administrator through Telegram for review.

## Key Features

- **AI-powered WhatsApp ordering:** Customers interact with an AI assistant to browse the menu and place orders.
- **Menu management:** Retrieves available food items and prices.
- **Delivery fee calculation:** Calculates delivery charges based on configured delivery zones.
- **Order management:** Stores customer sessions, cart details, order totals, and payment status in PostgreSQL.
- **Payment instructions:** Sends payment details to customers after order creation.
- **Receipt submission:** Accepts payment receipt images through WhatsApp.
- **Telegram admin confirmation:** Allows administrators to review receipts and confirm or reject payments.
- **Customer notifications:** Sends payment status updates through WhatsApp.

## Tech Stack

- n8n – Workflow automation and orchestration
- WhatsApp Business Cloud API – Customer communication
- OpenAI GPT-4o mini – AI-powered conversations
- Telegram Bot API – Administrator notifications and payment review
- PostgreSQL – Session and order data storage
- JavaScript – Data processing and workflow logic

## How It Works

1. Customer sends a WhatsApp message.
2. The AI assistant helps the customer browse the menu and build an order.
3. The system calculates the order total and applicable delivery fee.
4. Customer confirms the order.
5. Order details are saved in PostgreSQL.
6. Payment instructions are sent through WhatsApp.
7. Customer submits a payment receipt image.
8. The receipt is forwarded to the administrator through Telegram.
9. The administrator reviews and confirms or rejects the payment.
10. The customer receives a WhatsApp notification about the payment status.

## Screenshots

### WhatsApp Ordering

The customer-facing ordering experience, from menu interaction to order confirmation.

![WhatsApp Ordering 1](screenshots/whatsapp-ordering1.png)

![WhatsApp Ordering 2](screenshots/whatsapp-ordering2.png)

![WhatsApp Ordering 3](screenshots/whatsapp-ordering3.png)

![WhatsApp Ordering 4](screenshots/whatsapp-ordering4.png)

### Workflow Overview

The n8n workflow connecting WhatsApp, the AI agent, PostgreSQL, and Telegram.

![Workflow Overview](screenshots/workflow-overview.png)

### Telegram Payment Confirmation

The administrator interface for reviewing submitted payment receipts.

![Telegram Payment Confirmation](screenshots/telegram-payment-confirmation.png)

## Project Structure

```text
fast-food-whatsapp-ai-agent/
│
├── README.md
├── SETUP.md
├── system-architecture.md
├── fast-food-whatsapp-ai-agent.json
│
└── screenshots/
    ├── whatsapp-ordering1.png
    ├── whatsapp-ordering2.png
    ├── whatsapp-ordering3.png
    ├── whatsapp-ordering4.png
    ├── workflow-overview.png
    └── telegram-payment-confirmation.png
```

## Setup Requirements

To run this workflow, you need:

- An n8n instance.
- WhatsApp Business Cloud API credentials.
- OpenAI API credentials.
- Telegram bot credentials and administrator chat ID.
- PostgreSQL database credentials and the required database structure.
- Configured webhook URLs and restaurant payment details.

See [SETUP.md](SETUP.md) for configuration instructions and [system-architecture.md](system-architecture.md) for a breakdown of the system.

## Security

The workflow export uses placeholders for sensitive configuration values. Actual credentials should be configured securely inside n8n.

Never commit API keys, bot tokens, passwords, or private customer information to GitHub.

## Disclaimer

CHOPWELL is a workflow implementation and is not a ready-to-use hosted service. It requires the appropriate integrations, credentials, database configuration, and webhook setup before deployment.

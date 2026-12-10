# CHOPWELL – System Architecture

## 1. Project Overview

CHOPWELL is an AI-powered WhatsApp food ordering system built with n8n. It allows customers to interact with a restaurant through WhatsApp, browse available meals, build an order, choose pickup or delivery, calculate delivery fees, and receive payment instructions.

The system uses an AI agent to manage customer conversations and PostgreSQL to store customer sessions and order information.

It also includes a Telegram-based payment confirmation process. When a customer submits a payment receipt through WhatsApp, the system forwards the receipt and order details to an administrator on Telegram. The administrator can then confirm or reject the payment.

The goal is to reduce manual work involved in taking food orders and handling payment verification.

## 2. Core Features

- AI-powered WhatsApp ordering assistant.
- Conversational menu browsing.
- Cart and quantity management.
- Automatic subtotal and order total calculation.
- Pickup and delivery selection.
- Delivery fee calculation based on delivery zones.
- Customer session management using PostgreSQL.
- Automatic order creation after customer confirmation.
- Payment instructions sent through WhatsApp.
- Payment receipt submission through WhatsApp.
- Telegram payment review and administrator actions.
- WhatsApp payment status notifications.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| WhatsApp Business Cloud API | Customer communication |
| OpenAI GPT-4o mini | AI-powered customer interaction |
| PostgreSQL | Customer sessions and order data |
| Telegram Bot API | Administrator payment review |
| JavaScript | Data processing and workflow logic |

## 4. System Architecture

The system consists of three connected workflow sections:

1. WhatsApp customer interaction.
2. Order creation and payment instruction generation.
3. Telegram payment verification and customer notification.

### 4.1 WhatsApp Customer Interaction

The customer interaction workflow begins when a customer sends a message to the CHOPWELL WhatsApp number.

The WhatsApp Trigger receives incoming messages and passes them to the message-processing stage.

The Parse Incoming Message node extracts relevant information, including:

- Customer phone number.
- Message type.
- Text content.
- Media ID.
- WhatsApp message ID.

The system then checks PostgreSQL for an existing customer session or creates a new session.

An IF node determines whether the incoming message is a payment receipt.

If the message is an image and the customer's conversation state is `awaiting_payment`, it is routed to the receipt-processing branch.

Otherwise, the message is passed to the AI Agent.

### 4.2 AI Ordering Assistant

The AI Agent handles the customer's ordering conversation.

It is connected to the OpenAI GPT-4o mini model and PostgreSQL-based session memory.

The agent has access to three tools:

**Get Menu**

Retrieves the available menu items, categories, and prices.

The AI Agent uses the returned information to display the menu in a readable WhatsApp format.

**Check Delivery Fee**

Checks the delivery address against the configured delivery zones and returns the applicable delivery fee.

**Create Order**

Sends the confirmed order details to the order-creation webhook.

The AI Agent follows an ordering process:

1. Welcome the customer.
2. Display the menu when requested.
3. Help the customer select meals and quantities.
4. Maintain the customer's cart.
5. Ask whether the customer prefers pickup or delivery.
6. Request and validate the delivery address when necessary.
7. Calculate the subtotal and final order total.
8. Present the complete order summary.
9. Obtain explicit customer confirmation.
10. Create the order after confirmation.

The agent is instructed not to create an order before the customer confirms the latest order summary.

### 4.3 Order Creation Workflow

After the customer confirms an order, the AI Agent calls the Create Order tool.

This tool sends a POST request to the Create Order Webhook in n8n.

The webhook receives the following information:

- Customer phone number.
- Cart items.
- Fulfillment type.
- Delivery address.
- Delivery fee.
- Final order total.

The Code in JavaScript node processes the incoming data and prepares it for database storage.

The Save New Order node updates the customer's record in PostgreSQL.

The system stores the cart, fulfillment details, delivery fee, total, order ID, conversation state, and payment status.

The order is assigned an order ID and its initial payment status is set to `pending`.

The Build Payment Instructions node then generates the payment message containing the order total, payment account details, and order ID.

The customer receives the payment instructions through WhatsApp and is asked to submit a screenshot of the payment.

### 4.4 Payment Receipt Processing

When a customer sends a receipt image, the main WhatsApp workflow checks whether the customer is currently in the `awaiting_payment` state.

If the conditions are met, the system processes the receipt.

The receipt-processing sequence is:

1. Get Media URL retrieves the WhatsApp media URL.
2. Download Receipt Image downloads the image.
3. Send Receipt to Admin (Telegram) forwards the receipt to the administrator.
4. The Telegram message includes the order ID, customer information, order items, fulfillment details, and total.
5. The Telegram message includes Confirm and Reject action buttons.
6. Mark Awaiting Confirmation updates the customer's conversation state.
7. Send message1 notifies the customer that payment verification is underway.

This creates a human-in-the-loop payment verification process. The system forwards payment evidence to an administrator rather than treating receipt submission alone as proof of payment.

### 4.5 Telegram Administrator Workflow

The Telegram workflow starts when an administrator interacts with one of the payment action buttons.

The Telegram Trigger listens for callback queries.

The Parse Telegram Callback node extracts:

- Payment action.
- Order ID.
- Callback query ID.
- Telegram message ID.
- Administrator chat ID.
- Administrator name.

The Get Order by ID node retrieves the corresponding customer order from PostgreSQL.

The workflow then passes the callback through the Already processed? condition before reaching the order status update stage.

The Update Order Status node supports two actions:

**Payment confirmed**

- Sets `payment_status` to `confirmed`.
- Sets `conversation_state` to `order_confirmed`.

**Payment rejected**

- Sets `payment_status` to `rejected`.
- Sets `conversation_state` to `awaiting_payment`.

The workflow then responds to the Telegram callback, updates the Telegram message, and sends a WhatsApp notification to the customer.

The customer receives a different message depending on whether the payment was confirmed or rejected.

## 5. Data and Session Management

PostgreSQL is used to maintain customer sessions and order information.

The workflow references a `customer_sessions` table.

The table is used to store information such as:

| Field | Purpose |
|---|---|
| phone_number | Identifies the customer |
| conversation_state | Tracks the current stage of the conversation |
| cart | Stores selected items and quantities |
| fulfillment_type | Records pickup or delivery |
| delivery_address | Stores the delivery address |
| delivery_fee | Stores the delivery charge |
| total | Stores the final order total |
| order_id | Identifies the order |
| payment_status | Tracks payment verification |
| updated_at | Records the latest update time |

The workflow uses conversation states to control the ordering and payment process.

Important states include:

- `chatting`
- `awaiting_payment`
- `awaiting_confirmation`
- `order_confirmed`

Payment status values used by the workflow include:

- `pending`
- `confirmed`
- `rejected`

## 6. End-to-End Customer Journey

The complete intended customer journey is:

1. Customer sends a WhatsApp message.
2. CHOPWELL responds through the AI ordering assistant.
3. Customer views the menu and selects meals.
4. Customer chooses pickup or delivery.
5. Delivery fees are calculated when applicable.
6. Customer reviews the order summary.
7. Customer confirms the order.
8. The system creates and stores the order.
9. Payment instructions are sent through WhatsApp.
10. Customer makes payment and submits a receipt.
11. The receipt is forwarded to the administrator on Telegram.
12. Administrator reviews the receipt and selects Confirm or Reject.
13. The order payment status is updated.
14. Customer receives a WhatsApp payment status notification.

## 7. Workflow Components

The main n8n workflow contains the following functional groups.

| Component | Responsibility |
|---|---|
| WhatsApp Trigger | Receives customer messages |
| Parse Incoming Message | Extracts incoming message data |
| Get or Create Session | Retrieves or creates customer session |
| Is this a receipt? | Routes receipt images |
| AI Agent | Handles customer conversations |
| OpenAI Chat Model | Powers AI responses |
| Session Memory (Postgres) | Maintains conversational memory |
| Get Menu | Provides menu information |
| Check Delivery Fee | Calculates delivery charges |
| Create Order | Calls the order-creation webhook |
| Create Order Webhook | Receives confirmed order details |
| Save New Order | Stores order information |
| Build Payment Instructions | Generates payment instructions |
| Telegram Trigger | Receives administrator actions |
| Update Order Status | Updates payment and conversation states |
| WhatsApp Send Message nodes | Send customer notifications |

## 8. Configuration Requirements

Before deploying the workflow, the following services and configurations are required:

- An n8n instance.
- WhatsApp Business Cloud API credentials.
- A configured WhatsApp phone number ID.
- An OpenAI API credential.
- A PostgreSQL database.
- A Telegram bot created through BotFather.
- The administrator's Telegram chat ID.
- The required PostgreSQL table and columns.
- The Create Order webhook URL.
- Valid restaurant payment account information.

The imported workflow must be connected to the correct credentials and configured with the actual deployment values.

## 9. Security and Reliability Considerations

The system handles customer information, order records, and payment receipt images. These should be protected appropriately.

Important considerations include:

- Store API credentials in n8n credentials rather than directly in workflow code.
- Do not publish Telegram bot tokens, OpenAI API keys, database credentials, or private payment information.
- Restrict Telegram payment actions to authorized administrators.
- Validate incoming webhook data before processing orders.
- Use parameterized database queries to reduce SQL injection risks.
- Prevent duplicate order creation and repeated payment processing.
- Keep customer phone numbers and payment records protected.
- Test all workflow branches before production deployment.

## 10. Implementation Notes

The uploaded workflow JSON is a configurable workflow export, not a ready-to-run deployment package.

Before production use, review the following items:

- Replace the placeholder credentials, webhook URL, phone number, Telegram chat ID, and payment details.
- Configure the WhatsApp recipient fields to use the appropriate customer's phone number rather than a fixed placeholder.
- Verify that the database table and required columns exist.
- Review the `Already processed?` condition. In the current export, it checks whether the callback action is different from `confirmed`, rather than checking the order's existing payment status. As written, this can prevent rejected payments from reaching the status update node.
- Make the Telegram callback response and message caption reflect both confirmation and rejection correctly.
- Test duplicate button clicks and invalid order IDs.
- Test the complete customer journey using test payment details before going live.

These checks are important because the intended workflow behaviour and the actual configured node logic must agree.

## 11. Future Improvements

Possible improvements include:

- Stronger administrator authorization.
- Better duplicate-payment protection.
- Dedicated order tracking.
- An administrator dashboard.
- Improved error handling and execution monitoring.
- More flexible menu management.
- Customer order history.
- Automated order preparation notifications.
- Delivery status tracking.

## 12. Conclusion

CHOPWELL demonstrates how AI, workflow automation, messaging APIs, and database integration can work together to automate a restaurant ordering process.

By combining an AI-powered WhatsApp assistant with PostgreSQL session management and Telegram-based human payment verification, the system provides a structured approach to customer ordering and payment handling.

The project showcases the use of n8n to coordinate multiple services, process customer information, manage order states, and automate communication across different platforms.

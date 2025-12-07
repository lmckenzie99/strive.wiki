# Strive API Documentation

## Overview

Strive helps users save money by connecting their bank accounts, analyzing spending patterns with AI, and visualizing spending habits. The app integrates two powerful APIs:

- **Plaid API** - Secure bank account connection and transaction data retrieval
- **Google Gemini API** - AI-powered purchase summaries and spending insights

## Table of Contents

1. [Getting Started](#getting-started)
2. [Authentication](#authentication)
3. [Plaid Integration](#plaid-integration)
4. [Gemini Integration](#gemini-integration)
5. [Data Visualization](#data-visualization)
6. [Error Handling](#error-handling)
7. [Environment Variables](#environment-variables)

---

## Getting Started

### Core User Flow

1. **Connect Bank Account** - User links their bank through Plaid Link
2. **Fetch Transactions** - Retrieve recent purchases and transactions
3. **AI Summary** - Gemini analyzes and summarizes spending patterns
4. **Visualize** - Display spending insights through charts and graphs
5. **Save** - Provide actionable insights to help users save money

---

## Authentication

### Required API Keys

```bash
# Plaid - For bank connectivity
PLAID_CLIENT_ID=your_plaid_client_id
PLAID_SECRET=your_plaid_secret
PLAID_ENV=sandbox  # sandbox, development, or production

# Gemini - For AI-powered insights
GEMINI_API_KEY=your_gemini_api_key
```

### User Authentication

Strive uses its own authentication system for users. Each user's bank access tokens are securely stored and associated with their account.

---

## Plaid Integration

Plaid provides secure access to users' bank accounts and transaction history.

### 1. Initialize Bank Connection

#### Create Link Token

Generates a link token to initialize Plaid Link UI component.

**Endpoint:** `POST /api/plaid/create-link-token`

**Request:**
```json
{
  "userId": "user_abc123"
}
```

**Response:**
```json
{
  "linkToken": "link-sandbox-abc123...",
  "expiration": "2024-11-20T10:30:00Z"
}
```

**Implementation:**
```javascript
// Client-side: Initialize Plaid Link
const { linkToken } = await fetch('/api/plaid/create-link-token', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ userId: currentUser.id })
}).then(r => r.json());

const handler = Plaid.create({
  token: linkToken,
  onSuccess: (public_token) => {
    // Exchange token on success
    exchangePublicToken(public_token);
  }
});

handler.open();
```

### 2. Complete Bank Connection

#### Exchange Public Token

Exchanges temporary public token for permanent access token after user successfully links their bank.

**Endpoint:** `POST /api/plaid/exchange-token`

**Request:**
```json
{
  "publicToken": "public-sandbox-xyz789...",
  "userId": "user_abc123"
}
```

**Response:**
```json
{
  "access_token": "access-sandbox-dfa5c403-d7a6-4039-802a-ba8eb90e0f9a",
  "item_id": "Q5k5eXLM9jfmLLe7NKjnHRjrb5yeyotpBJ47K",
  "request_id": "gzen5yPAFxTpKd9"
}
```

**Critical: Save These Values**

After successful token exchange, you must save both values to Firestore:

1. **access_token** ⭐ MOST IMPORTANT
   - Used for all future API calls to get transactions
   - Never expires (unless revoked or user disconnects)
   - Store in: `users/{userId}/plaid_access_token`

2. **item_id**
   - Plaid's unique identifier for this bank connection
   - Used to track which bank account is connected
   - Needed for removing/updating connections
   - Store in: `users/{userId}/plaid_item_id`

**Recommended Firestore Structure:**

Single bank connection per user:
```
users/{userId}/
  - email: "user@example.com"
  - plaid_access_token: "access-sandbox-xxx..."
  - plaid_item_id: "item-xxx..."
  - bank_connected: true
  - bank_connected_at: timestamp
```

Multiple bank connections per user:
```
users/{userId}/plaid_connections/{itemId}/
  - access_token: "access-sandbox-xxx..."
  - item_id: "item-xxx..."
  - institution_name: "Chase"
  - connected_at: timestamp
```

### 3. Fetch Recent Transactions

#### Get Transactions

Retrieves recent transactions for spending analysis and visualization.

**Endpoint:** `POST /api/plaid/transactions`

**Request:**
```json
{
  "access_token": "access-sandbox-dfa5c403-d7a6-4039-802a-ba8eb90e0f9a",
  "cursor": null
}
```

**Note:** Uses Plaid's sync endpoint for continuous transaction updates. The `cursor` parameter allows pagination through results.

**Response:**
```json
{
  "added": [
    {
      "account_id": "BxBXxLj1m3FXzzXXLVskUPprZGngGgiXZR9Br",
      "amount": 89.40,
      "date": "2024-11-15",
      "name": "Uber",
      "merchant_name": "Uber",
      "category": ["Transportation", "Taxis and Ride Shares"],
      "category_id": "22016000",
      "pending": false,
      "transaction_id": "txn_001"
    },
    {
      "account_id": "BxBXxLj1m3FXzzXXLVskUPprZGngGgiXZR9Br",
      "amount": 12.50,
      "date": "2024-11-14",
      "name": "McDonald's",
      "merchant_name": "McDonald's",
      "category": ["Food and Drink", "Restaurants"],
      "category_id": "13005000",
      "pending": false,
      "transaction_id": "txn_002"
    }
  ],
  "modified": [],
  "removed": [],
  "has_more": false,
  "next_cursor": "eyJsYXN0X3VwZGF0ZWRfZGF0ZXRpbWUi..."
}
```

**Response Fields:**
- `added` - New transactions since last sync
- `modified` - Updated transactions
- `removed` - Deleted/cancelled transactions
- `has_more` - Whether more results exist
- `next_cursor` - Use this for pagination (send in next request)

### 4. Get Account Balances

#### Fetch Balances

Retrieves current account balances to show users their available funds.

**Endpoint:** `POST /api/plaid/balances`

**Request:**
```json
{
  "userId": "user_abc123"
}
```

**Response:**
```json
{
  "accounts": [
    {
      "accountId": "acc_123",
      "name": "Chase Checking",
      "type": "checking",
      "balance": {
        "current": 3456.78,
        "available": 3456.78,
        "currency": "USD"
      }
    },
    {
      "accountId": "acc_124",
      "name": "Chase Savings",
      "type": "savings",
      "balance": {
        "current": 12500.00,
        "available": 12500.00,
        "currency": "USD"
      }
    }
  ],
  "totalBalance": 15956.78
}
```

### 5. Disconnect Bank

#### Remove Bank Connection

Allows users to disconnect their bank account from Strive.

**Endpoint:** `POST /api/plaid/disconnect`

**Request:**
```json
{
  "userId": "user_abc123",
  "itemId": "item_123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Bank account disconnected successfully"
}
```

---

## Gemini Integration

Gemini analyzes transaction data to provide AI-powered spending summaries and savings insights.

### 1. Generate Spending Summary

#### Summarize Recent Purchases

Uses AI to create a natural language summary of recent spending.

**Endpoint:** `POST /api/gemini/summarize-spending`

**Request:**
```json
{
  "userId": "user_abc123",
  "transactions": [
    {
      "date": "2024-11-17",
      "amount": 45.32,
      "merchant": "Whole Foods Market",
      "category": "Groceries"
    },
    {
      "date": "2024-11-16",
      "amount": 8.50,
      "merchant": "Starbucks",
      "category": "Coffee Shop"
    }
  ],
  "userGoal": "Save $500 per month for emergency fund"
}
```

**Alternative: Direct JSON Analysis**

The Gemini API is capable of parsing raw JSON directly. You can send the entire Plaid transaction response:

```json
{
  "userId": "user_abc123",
  "prompt": "Analyze this transaction data and give me spending insights: [raw Plaid JSON response]. Keep your response under 250 words and focus on: 1. Main spending categories, 2. One positive habit, 3. One area to improve, 4. One specific action I can take this week",
  "conversationId": "user_abc123_financial_coach"
}
```

**Response:**
```json
{
  "summary": "Over the past month, you've spent $2,456 across 87 transactions. Your biggest expense category was dining out at $687, followed by groceries at $532. You visited coffee shops 18 times, spending an average of $6.50 per visit. Compared to last month, your spending increased by 12%, primarily due to dining expenses.",
  "keyInsights": [
    "Coffee shop visits cost you $117 this month",
    "Grocery spending is consistent at ~$18 per day",
    "Weekend spending is 40% higher than weekdays"
  ],
  "topCategories": [
    {
      "category": "Dining Out",
      "amount": 687.00,
      "percentage": 28,
      "transactionCount": 23
    },
    {
      "category": "Groceries",
      "amount": 532.00,
      "percentage": 22,
      "transactionCount": 15
    },
    {
      "category": "Transportation",
      "amount": 245.00,
      "percentage": 10,
      "transactionCount": 8
    }
  ]
}
```

**Custom Function: Format Transactions for AI**

For better AI analysis, create a custom formatting function:

```dart
import 'dart:convert';

Future<String> formatTransactionsForAI(List<dynamic>? transactions) async {
  if (transactions == null || transactions.isEmpty) {
    return "No transactions found.";
  }
  
  StringBuffer formatted = StringBuffer();
  double totalSpending = 0;
  
  // Group by category for better insights
  Map<String, double> categoryTotals = {};
  
  for (var transaction in transactions) {
    double amount = (transaction['amount'] ?? 0).toDouble();
    String merchant = transaction['merchant_name'] ?? transaction['name'] ?? 'Unknown';
    String date = transaction['date'] ?? '';
    List<dynamic> categories = transaction['category'] ?? [];
    String category = categories.isNotEmpty ? categories[0] : 'Other';
    
    // Only count positive amounts (money going out)
    if (amount > 0) {
      totalSpending += amount;
      categoryTotals[category] = (categoryTotals[category] ?? 0) + amount;
      
      formatted.writeln('- \${amount.toStringAsFixed(2)} at $merchant on $date ($category)');
    }
  }
  
  // Add summary at the top
  String summary = 'Total Spending: \${totalSpending.toStringAsFixed(2)}\n\n';
  summary += 'Spending by Category:\n';
  categoryTotals.forEach((category, total) {
    summary += '  • $category: \${total.toStringAsFixed(2)}\n';
  });
  summary += '\nRecent Transactions:\n';
  
  return summary + formatted.toString();
}
```

**Function Parameters:**
- **Name:** `formatTransactionsForAI`
- **Return Type:** `String`
- **Arguments:**
  - `transactions` (List<JSON>) - Raw transaction data from Plaid

### 2. Get Savings Recommendations

#### Generate Savings Insights

Provides actionable recommendations to help users save money based on spending patterns.

**Endpoint:** `POST /api/gemini/savings-recommendations`

**Request:**
```json
{
  "userId": "user_abc123",
  "monthlySpending": {
    "dining": 687.00,
    "groceries": 532.00,
    "coffee": 117.00,
    "entertainment": 234.00,
    "transportation": 245.00
  },
  "monthlyIncome": 5000.00
}
```

**Response:**
```json
{
  "potentialMonthlySavings": 350.00,
  "recommendations": [
    {
      "category": "Coffee & Beverages",
      "currentSpending": 117.00,
      "suggestion": "Making coffee at home instead of daily coffee shop visits",
      "potentialSaving": 85.00,
      "priority": "high",
      "difficulty": "easy"
    },
    {
      "category": "Dining Out",
      "currentSpending": 687.00,
      "suggestion": "Reduce dining out frequency from 23 to 15 times per month",
      "potentialSaving": 240.00,
      "priority": "high",
      "difficulty": "medium"
    },
    {
      "category": "Entertainment",
      "currentSpending": 234.00,
      "suggestion": "Consider free entertainment options like parks, libraries, or community events",
      "potentialSaving": 100.00,
      "priority": "medium",
      "difficulty": "medium"
    }
  ],
  "savingsGoal": {
    "monthly": 350.00,
    "yearly": 4200.00,
    "achievement": "You could save for a vacation or build your emergency fund"
  }
}
```

### 3. Analyze Spending Trends

#### Identify Spending Patterns

Detects trends and patterns in user spending over time.

**Endpoint:** `POST /api/gemini/analyze-trends`

**Request:**
```json
{
  "userId": "user_abc123",
  "historicalData": {
    "currentMonth": {
      "total": 2456.78,
      "categories": {...}
    },
    "previousMonth": {
      "total": 2198.45,
      "categories": {...}
    },
    "threeMonthsAgo": {
      "total": 2087.23,
      "categories": {...}
    }
  }
}
```

**Response:**
```json
{
  "trends": {
    "overall": "increasing",
    "percentageChange": 12,
    "concerning": true
  },
  "patterns": [
    {
      "pattern": "Weekend spending spikes",
      "description": "Your spending increases by 40% on Fridays and Saturdays",
      "suggestion": "Plan budget-friendly weekend activities"
    },
    {
      "pattern": "Coffee subscription opportunity",
      "description": "You visit Starbucks 18+ times per month",
      "suggestion": "Consider a coffee subscription or investing in a home espresso machine"
    }
  ],
  "alerts": [
    "Dining spending up 25% compared to 3 months ago",
    "Entertainment expenses doubled this month"
  ],
  "projection": {
    "nextMonth": 2650.00,
    "confidence": 0.78,
    "reasoning": "Based on current trend, spending is projected to continue increasing"
  }
}
```

### 4. Natural Language Query

#### Ask Questions About Spending

Users can ask natural language questions about their spending.

**Endpoint:** `POST /api/gemini/query`

**Request:**
```json
{
  "userId": "user_abc123",
  "question": "How much did I spend on restaurants this week?",
  "context": {
    "transactions": [...],
    "timeframe": "current_week"
  }
}
```

**Response:**
```json
{
  "answer": "You spent $142.50 on restaurants this week across 5 visits. That's about $28.50 per meal. Your most expensive meal was $45 at Italian Bistro on Wednesday.",
  "data": {
    "total": 142.50,
    "transactionCount": 5,
    "averagePerTransaction": 28.50,
    "topMerchant": "Italian Bistro",
    "topAmount": 45.00
  }
}
```

---

## Data Visualization

### Get Visualization Data

Provides formatted data for charts and graphs to visualize spending habits.

**Endpoint:** `POST /api/analytics/visualization-data`

**Request:**
```json
{
  "userId": "user_abc123",
  "timeframe": "last_30_days",
  "chartTypes": ["category_breakdown", "daily_spending", "trends"]
}
```

**Response:**
```json
{
  "categoryBreakdown": {
    "type": "pie",
    "data": [
      { "category": "Dining Out", "amount": 687.00, "percentage": 28, "color": "#FF6384" },
      { "category": "Groceries", "amount": 532.00, "percentage": 22, "color": "#36A2EB" },
      { "category": "Transportation", "amount": 245.00, "percentage": 10, "color": "#FFCE56" },
      { "category": "Entertainment", "amount": 234.00, "percentage": 9, "color": "#4BC0C0" },
      { "category": "Coffee Shops", "amount": 117.00, "percentage": 5, "color": "#9966FF" },
      { "category": "Other", "amount": 641.78, "percentage": 26, "color": "#C9CBCF" }
    ]
  },
  "dailySpending": {
    "type": "line",
    "data": [
      { "date": "2024-10-19", "amount": 45.67 },
      { "date": "2024-10-20", "amount": 23.50 },
      { "date": "2024-10-21", "amount": 89.32 },
      { "date": "2024-10-22", "amount": 156.78 }
    ],
    "average": 78.82
  },
  "monthlyTrends": {
    "type": "bar",
    "data": [
      { "month": "August", "amount": 2087.23 },
      { "month": "September", "amount": 2198.45 },
      { "month": "October", "amount": 2456.78 }
    ],
    "trend": "increasing"
  },
  "savingsOpportunity": {
    "currentMonthlySpending": 2456.78,
    "recommendedBudget": 2100.00,
    "potentialMonthlySavings": 356.78,
    "annualSavings": 4281.36
  }
}
```

---

## Error Handling

### Standard Error Response

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {}
  },
  "status": 400
}
```

### Common Errors

#### Plaid Errors

| Code | Description | Solution |
|------|-------------|----------|
| `ITEM_LOGIN_REQUIRED` | User needs to re-authenticate with bank | Prompt user to reconnect bank account via Plaid Link |
| `INVALID_ACCESS_TOKEN` | Access token expired or invalid | User must reconnect bank account |
| `RATE_LIMIT_EXCEEDED` | Too many API requests | Implement exponential backoff, try again later |
| `PLAID_ERROR` | General Plaid service error | Retry request, contact support if persistent |

#### Gemini Errors

| Code | Description | Solution |
|------|-------------|----------|
| `INSUFFICIENT_DATA` | Not enough transaction data for analysis | Inform user more transaction history is needed |
| `QUOTA_EXCEEDED` | AI API rate limit reached | Queue request for later processing |
| `ANALYSIS_FAILED` | AI failed to generate insights | Fall back to basic statistical summary |
| `INVALID_INPUT` | Transaction data format incorrect | Validate and format data properly |

### Example Error Handling

```javascript
async function fetchSpendingSummary(userId) {
  try {
    const response = await fetch('/api/gemini/summarize-spending', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ userId })
    });

    if (!response.ok) {
      const error = await response.json();
      
      switch(error.error.code) {
        case 'INSUFFICIENT_DATA':
          return { message: 'Connect your bank and wait a few days for transactions to sync' };
        case 'ITEM_LOGIN_REQUIRED':
          // Trigger re-authentication flow
          window.location.href = '/reconnect-bank';
          break;
        default:
          console.error('Error:', error.error.message);
      }
    }

    return await response.json();
  } catch (err) {
    console.error('Network error:', err);
    return { error: 'Unable to fetch spending summary. Please try again.' };
  }
}
```

---

## Environment Variables

### Complete Configuration

```bash
# Plaid Configuration
PLAID_CLIENT_ID=your_plaid_client_id
PLAID_SECRET=your_plaid_secret
PLAID_ENV=sandbox  # Options: sandbox, development, production

# Gemini AI Configuration
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-pro

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/strive

# Application
NODE_ENV=development
PORT=3000
API_BASE_URL=http://localhost:3000

# Session & Security
SESSION_SECRET=your_session_secret
JWT_SECRET=your_jwt_secret

# Optional: Analytics
ANALYTICS_ENABLED=true
```

### Environment Setup by Stage

#### Development (Local)

```bash
PLAID_ENV=sandbox
# Use Plaid sandbox credentials - no real bank data
# Test with dummy transactions
```

#### Staging

```bash
PLAID_ENV=development
# Test with real institutions using approved test accounts
```

#### Production

```bash
PLAID_ENV=production
# Live environment with real user data
# Requires completed Plaid compliance review
```

---

## Implementation Examples

### Complete User Flow Implementation

```javascript
// 1. User connects their bank
async function connectBank(userId) {
  // Get link token
  const { linkToken } = await fetch('/api/plaid/create-link-token', {
    method: 'POST',
    body: JSON.stringify({ userId })
  }).then(r => r.json());

  // Open Plaid Link
  const handler = Plaid.create({
    token: linkToken,
    onSuccess: async (publicToken) => {
      // Exchange token
      const exchangeResponse = await fetch('/api/plaid/exchange-token', {
        method: 'POST',
        body: JSON.stringify({ publicToken, userId })
      }).then(r => r.json());
      
      // Save to Firestore
      await saveToFirestore(userId, {
        plaid_access_token: exchangeResponse.access_token,
        plaid_item_id: exchangeResponse.item_id,
        bank_connected: true,
        bank_connected_at: new Date()
      });
      
      // Proceed to fetch transactions
      await fetchAndAnalyzeTransactions(userId);
    }
  });
  
  handler.open();
}

// 2. Fetch and analyze transactions
async function fetchAndAnalyzeTransactions(userId) {
  // Get access token from Firestore
  const userData = await getFromFirestore(`users/${userId}`);
  const accessToken = userData.plaid_access_token;
  
  // Get transactions using sync endpoint
  const { added: transactions, next_cursor } = await fetch('/api/plaid/transactions', {
    method: 'POST',
    body: JSON.stringify({
      access_token: accessToken,
      cursor: null // Use null for first request, then use next_cursor for pagination
    })
  }).then(r => r.json());
  
  // Format transactions for AI
  const formattedTransactions = await formatTransactionsForAI(transactions);
  
  // Get AI analysis
  const aiPrompt = `Here's my recent spending:
  
${formattedTransactions}

My financial goal is: ${userData.financial_goal || 'Save money'}

What insights and recommendations do you have for me? Keep it under 250 words and focus on:
1. Main spending categories
2. One positive habit
3. One area to improve  
4. One specific action I can take this week`;

  const aiResponse = await fetch('/api/gemini/chat', {
    method: 'POST',
    body: JSON.stringify({ 
      userId,
      message: aiPrompt,
      conversationId: `${userId}_financial_coach`
    })
  }).then(r => r.json());
  
  return { transactions, formattedTransactions, aiInsights: aiResponse.answer };
}

// 3. Helper: Format transactions for AI (can also be done as custom Dart code)
function formatTransactionsForAI(transactions) {
  if (!transactions || transactions.length === 0) {
    return "No transactions found.";
  }
  
  let totalSpending = 0;
  const categoryTotals = {};
  let formatted = "";
  
  transactions.forEach(txn => {
    const amount = parseFloat(txn.amount || 0);
    const merchant = txn.merchant_name || txn.name || 'Unknown';
    const date = txn.date || '';
    const category = txn.category?.[0] || 'Other';
    
    // Only count positive amounts (money going out)
    if (amount > 0) {
      totalSpending += amount;
      categoryTotals[category] = (categoryTotals[category] || 0) + amount;
      formatted += `- ${amount.toFixed(2)} at ${merchant} on ${date} (${category})\n`;
    }
  });
  
  // Build summary
  let summary = `Total Spending: ${totalSpending.toFixed(2)}\n\n`;
  summary += 'Spending by Category:\n';
  Object.entries(categoryTotals).forEach(([category, total]) => {
    summary += `  • ${category}: ${total.toFixed(2)}\n`;
  });
  summary += '\nRecent Transactions:\n';
  
  return summary + formatted;
}

// 4. Display visualization
async function displaySpendingVisualization(userId) {
  const vizData = await fetch('/api/analytics/visualization-data', {
    method: 'POST',
    body: JSON.stringify({ 
      userId, 
      timeframe: 'last_30_days',
      chartTypes: ['category_breakdown', 'daily_spending']
    })
  }).then(r => r.json());
  
  // Render pie chart for categories
  renderPieChart(vizData.categoryBreakdown);
  
  // Render line chart for daily spending
  renderLineChart(vizData.dailySpending);
  
  // Display savings opportunity
  displaySavingsGoal(vizData.savingsOpportunity);
}
```

### FlutterFlow Action Flow Example

**Button: "Analyze Spending" or "Get Insights"**

```
1. Firestore Query
   └─ Collection: users
   └─ Document: [Authenticated User UID]
   └─ Store in: [Action Output] → userData

2. API Call: plaid_get_transactions
   └─ access_token: [userData → plaid_access_token]
   └─ cursor: null
   └─ Store in: [Action Output] → transactionData

3. Custom Action: formatTransactionsForAI
   └─ transactions: [transactionData → added]
   └─ Store in: [Action Output] → formattedTransactions

4. API Call (Gemini): FinancialCoach
   └─ Conversation ID: [Authenticated User UID]_financial_coach
   └─ Message: "Here's my recent spending:
   
      [formattedTransactions]
      
      My financial goal is: [userData → financial_goal]
      
      What insights and recommendations do you have for me?"
   └─ Store in: [Action Output] → aiInsights

5. Navigate To: InsightsPage
   └─ Pass parameters: aiInsights, transactionData
```

**Alternative: Simplified Flow (Send Raw JSON to AI)**

```
1. Firestore Query → Get access_token

2. API Call: plaid_get_transactions
   └─ Store in: transactionData

3. API Call (Gemini): FinancialCoach  
   └─ Message: "Analyze this transaction data: [transactionData → added]
   
      Focus on: main spending categories, one positive habit, 
      one improvement area, one specific action for this week.
      Keep under 250 words."
   └─ Store in: aiInsights

4. Navigate To: InsightsPage
```

---

## Rate Limits & Best Practices

### API Rate Limits

**Plaid:**
- Sandbox: 100 requests/minute
- Development: 100 requests/minute
- Production: 300 requests/minute (default)

**Gemini:**
- Free tier: 60 requests/minute
- Paid tier: 1,000+ requests/minute

### Best Practices

1. **Cache transaction data** - Don't fetch transactions on every page load
2. **Batch AI requests** - Combine multiple analyses into single requests
3. **Update incrementally** - Only fetch new transactions since last sync
4. **Implement loading states** - AI analysis can take 2-5 seconds
5. **Handle errors gracefully** - Always have fallback UI for failed requests

```javascript
// Example: Caching strategy
const CACHE_DURATION = 5 * 60 * 1000; // 5 minutes

async function getCachedTransactions(userId) {
  const cached = localStorage.getItem(`transactions_${userId}`);
  
  if (cached) {
    const { data, timestamp } = JSON.parse(cached);
    if (Date.now() - timestamp < CACHE_DURATION) {
      return data;
    }
  }
  
  // Fetch fresh data
  const transactions = await fetchTransactions(userId);
  localStorage.setItem(`transactions_${userId}`, JSON.stringify({
    data: transactions,
    timestamp: Date.now()
  }));
  
  return transactions;
}
```

---

## Security & Privacy

### Data Security

1. **Encryption at Rest** - All user data encrypted in database
2. **Encryption in Transit** - HTTPS/TLS for all API communications
3. **Token Security** - Plaid access tokens encrypted and stored securely
4. **No Credential Storage** - Bank credentials never stored (handled by Plaid)
5. **API Key Protection** - Keys stored in environment variables only

### User Privacy

1. **Data Minimization** - Only fetch necessary transaction data
2. **User Control** - Users can disconnect banks anytime
3. **Transparent AI** - Explain how AI analyzes their data
4. **No Data Selling** - User financial data never shared or sold
5. **Compliance** - Follow banking regulations and data protection laws

---

## Support Resources

### Documentation

- **Plaid Docs:** [https://plaid.com/docs/](https://plaid.com/docs/)
- **Gemini Docs:** [https://ai.google.dev/docs](https://ai.google.dev/docs)

### Strive Support

- **GitHub:** `https://github.com/lmckenzie99/strive`
- **Issues:** `https://github.com/lmckenzie99/strive/issues`

---

## Quick Reference

### Essential Endpoints

```bash
# Bank Connection
POST /api/plaid/create-link-token
POST /api/plaid/exchange-token
POST /api/plaid/transactions

# AI Analysis
POST /api/gemini/summarize-spending
POST /api/gemini/savings-recommendations

# Visualization
POST /api/analytics/visualization-data
```

### Typical Response Times

- Link Token Creation: < 500ms
- Transaction Fetch: 2-5 seconds
- AI Summary Generation: 3-8 seconds
- Visualization Data: < 1 second
# Razorpay Integration Setup

## Overview

Razorpay payment gateway has been integrated into the checkout process for UPI and Card payments.

## Setup Instructions

### 1. Get Razorpay API Keys

1. Go to [Razorpay Dashboard](https://dashboard.razorpay.com/)
2. Sign up or log in to your account
3. Navigate to Settings → API Keys
4. Generate API keys (Key ID and Key Secret)
5. **Important**: Keep your Key Secret secure and never expose it in frontend code

### 2. Configure Environment Variables

#### Client-side (.env file in /client folder)

Create a `.env` file in the `client` folder with:

```
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id_here
```

**Note**: Only the Key ID should be in the frontend. The Key Secret should be stored securely on the backend.

### 3. Test Mode vs Live Mode

- Razorpay provides test keys for development
- Test keys start with `rzp_test_`
- Live keys start with `rzp_live_`
- Use test keys during development

### 4. Test Card Details (Test Mode Only)

When using test keys, you can use these test cards:

- **Card Number**: 4111 1111 1111 1111
- **CVV**: Any 3 digits
- **Expiry**: Any future date
- **Name**: Any name

### 5. UPI Testing

In test mode, use any UPI ID (e.g., success@razorpay, failure@razorpay)

## Payment Flow

1. User selects UPI or Card payment method
2. Clicks "Place Order"
3. Razorpay checkout modal opens
4. User completes payment
5. On success, order is created with payment details
6. User is redirected to order confirmation page

## Features Implemented

✅ Razorpay SDK integration
✅ Dynamic amount calculation
✅ UPI payment support
✅ Card payment support
✅ Cash on Delivery (without Razorpay)
✅ Payment response handling
✅ Order creation with payment details
✅ Error handling and user notifications

## Backend Integration (Optional Enhancement)

For better security, consider implementing:

1. Create Razorpay order on backend
2. Verify payment signature on backend
3. Store Key Secret only on backend

### Backend Endpoint Structure:

```javascript
// POST /api/orders/create-razorpay-order
{
  amount: 1000, // in paise
  currency: "INR"
}

// Response
{
  id: "order_xyz123",
  amount: 1000,
  currency: "INR"
}
```

## Security Notes

⚠️ **NEVER commit your .env file to version control**
⚠️ Add `.env` to your `.gitignore` file
⚠️ Only use Key ID in frontend, keep Key Secret on backend
⚠️ Verify payment signatures on the backend

## Troubleshooting

### Payment modal not opening?

- Check if Razorpay script is loaded (check console for errors)
- Verify Key ID is correctly set in .env file
- Check browser console for any errors

### Payment succeeds but order not created?

- Check backend API endpoint
- Verify order data structure
- Check network tab for API response

### Testing in production?

- Switch from test keys to live keys
- Complete Razorpay KYC verification
- Test with real payment methods

## Support

For Razorpay-specific issues, refer to:

- [Razorpay Documentation](https://razorpay.com/docs/)
- [Razorpay Support](https://razorpay.com/support/)

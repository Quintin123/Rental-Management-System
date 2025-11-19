# Payment Gateway Setup Guide

This application integrates with **PayFast** payment gateway for processing tenant payments in South Africa.

## 🔧 Configuration

### PayFast Setup

1. **Create a PayFast Account**
   - Visit [PayFast](https://www.payfast.co.za/)
   - Sign up for a merchant account
   - Complete the verification process

2. **Get Your Credentials**
   - Log into your PayFast merchant dashboard
   - Navigate to Settings > Integration
   - Copy your Merchant ID and Merchant Key

3. **Update Configuration**
   - Open `src/services/paymentGatewayService.js`
   - Update the `PAYFAST_CONFIG` object:
   ```javascript
   const PAYFAST_CONFIG = {
     merchantId: 'YOUR_MERCHANT_ID',
     merchantKey: 'YOUR_MERCHANT_KEY',
     sandbox: false, // Set to false for production
     passphrase: 'YOUR_PASSPHRASE', // Optional, for additional security
     returnUrl: `${window.location.origin}/payment-success`,
     cancelUrl: `${window.location.origin}/payment-cancel`,
     notifyUrl: `${window.location.origin}/payment-notify`
   }
   ```

## 🧪 Testing (Sandbox Mode)

For testing, PayFast provides sandbox credentials:
- **Merchant ID:** `10000100`
- **Merchant Key:** `46f0cd694581a`
- **Sandbox URL:** `https://sandbox.payfast.co.za/eng/process`

Test card numbers:
- **Visa:** `4000000000000002`
- **Mastercard:** `5200000000000007`
- Use any future expiry date and any CVV

## 🔒 Security Notes

### Important Security Considerations:

1. **Signature Generation**
   - Currently uses a simplified hash function for demo purposes
   - **For production:** Install `crypto-js` and use proper MD5 hashing:
   ```bash
   npm install crypto-js
   ```
   Then update the `generatePayFastSignature` function to use:
   ```javascript
   import CryptoJS from 'crypto-js'
   return CryptoJS.MD5(stringToHash).toString()
   ```

2. **Backend Integration (Recommended)**
   - Payment signature generation should be done on the backend
   - Never expose merchant keys in frontend code
   - Implement ITN (Instant Transaction Notification) callbacks on your backend
   - Verify payment status server-side

3. **HTTPS Required**
   - PayFast requires HTTPS in production
   - Ensure your production site uses SSL/TLS

## 📋 Payment Flow

1. **Tenant initiates payment** → Selects "Payment Gateway" option
2. **System generates payment request** → Creates PayFast payment URL
3. **Redirect to PayFast** → Tenant completes payment on PayFast's secure page
4. **Payment callback** → PayFast redirects back to your site
5. **ITN notification** → PayFast sends server-to-server notification (requires backend)
6. **Payment verification** → Verify payment status and update records

## 🔄 Demo Mode

The application includes a demo mode for development:
- Automatically enabled when `sandbox: true` and `NODE_ENV === 'development'`
- Simulates payment processing without actual charges
- Useful for testing the payment flow

## 📝 Payment Methods Supported

- **Credit/Debit Cards** (Visa, Mastercard, etc.)
- **Instant EFT** (South African banks)
- **PayPal** (if enabled in PayFast account)
- **Manual EFT** (Bank transfer with reference number)

## 🚀 Production Checklist

- [ ] Replace sandbox credentials with production credentials
- [ ] Set `sandbox: false` in config
- [ ] Implement proper MD5 signature generation (crypto-js)
- [ ] Set up backend ITN endpoint for payment verification
- [ ] Configure return/cancel URLs
- [ ] Enable HTTPS on production site
- [ ] Test payment flow thoroughly
- [ ] Set up payment notifications/emails
- [ ] Configure passphrase for additional security

## 📚 Additional Resources

- [PayFast Documentation](https://developers.payfast.co.za/)
- [PayFast Integration Guide](https://developers.payfast.co.za/docs)
- [PayFast Sandbox Testing](https://sandbox.payfast.co.za/)

## 🔄 Alternative Payment Gateways

The service can be extended to support other gateways:
- **Paystack** (Pan-African)
- **Stripe** (International)
- **Yoco** (South African)
- **Ozow** (South African)

To add a new gateway, create a new service file following the same pattern as `paymentGatewayService.js`.


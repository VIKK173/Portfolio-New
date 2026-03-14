# EmailJS Setup Guide for Contact Form

## 🚀 Setting up Email Functionality

Your contact form is now ready to send emails! Follow these steps to make it work:

### 1. Create EmailJS Account
1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for a free account
3. Verify your email

### 2. Create Email Service
1. In your EmailJS dashboard, go to "Email Services"
2. Add a new service (Gmail, Outlook, etc.)
3. Connect your email account and verify

### 3. Create Email Template
1. Go to "Email Templates" in your dashboard
2. Create a new template with these variables:
   - `{{from_name}}` - Sender's name
   - `{{from_email}}` - Sender's email
   - `{{subject}}` - Email subject
   - `{{message}}` - Message content
   - `{{reply_to}}` - Reply-to email

### 4. Update Your HTML File
Replace the placeholders in your `index.html`:

```javascript
// Replace YOUR_PUBLIC_KEY with your EmailJS Public Key
emailjs.init("YOUR_PUBLIC_KEY");

// Replace with your actual Service ID and Template ID
emailjs.send("service_your_service_id", "template_your_template_id", {
```

### 5. Get Your IDs
- **Public Key**: Found in Account → General
- **Service ID**: Found in Email Services (format: `service_xxxxxxxx`)
- **Template ID**: Found in Email Templates (format: `template_xxxxxxxx`)

### 6. Test Your Form
1. Open your website
2. Fill out the contact form
3. Submit a test message
4. Check your email for the message

## 📧 Features Added

- ✅ **Contact Form** with validation
- ✅ **Email sending** via EmailJS
- ✅ **Message history** (stored locally)
- ✅ **Success/error feedback**
- ✅ **Responsive design**
- ✅ **Fallback to mailto** if EmailJS fails

## 🔧 Troubleshooting

- **Form not sending**: Check your Service ID and Template ID
- **Emails not received**: Verify your email service connection
- **Console errors**: Check browser console for EmailJS errors

## 📱 Message History

The form now saves sent messages locally in your browser, so you can see a history of messages you've sent (for demo purposes).

---

**Need help?** Check the [EmailJS documentation](https://www.emailjs.com/docs/) or their support.</content>
<parameter name="filePath">c:\Users\vs500\Desktop\V3\EMAILJS_SETUP.md
# WebVoiceAgent – Embed Instructions

This guide explains how to embed the WebVoiceAgent widget into both WordPress websites and custom-coded websites.

---

## 1. Embedding in a WordPress Website

If your website is built on WordPress:

1. Log in to your WordPress admin panel.  
2. Go to **Plugins → Add New Plugin**.  
3. Install any plugin that allows adding custom HTML (for example, “Custom HTML Block” or “Insert Headers & Footers”).  
4. Open the page or template where you want the WebVoiceAgent to appear.  
5. Add a **Custom HTML** block.  
6. Paste the WebVoiceAgent embed code into the block.  
7. Save or update the page.

The WebVoiceAgent widget will now be displayed on your WordPress website.

---

## 2. Embedding in a Custom-Coded Website

If your website is built using standard HTML, React, Next.js, PHP, or any other coding framework:

1. Open your main HTML file or layout file.  
2. Locate the `<body>` section of the page.  
3. Paste the WebVoiceAgent embed code **just before the closing `</body>` tag**, or before your main script tag.  
4. Save and deploy your changes.

Example placement:

```html
<!-- WebVoiceAgent Embed Code -->
<script src="https://your-webvoiceagent-url/script.js"></script>

<!-- Existing website scripts -->
<script src="/assets/app.js"></script>
</body>
</html>

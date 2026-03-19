The **Organization Schema** is a powerful tool for establishing your brand's "Entity" in the eyes of Google. By defining your headquarters, leadership, and social profiles in a structured way, you move from being just a "website" to a verified "Organization" with a high Trust Project score.

### Goal

Create an AEO-optimized organization schema for your site home page.

### Prompt (Google Gemini, March 2026)

> Create an Organization schema for the site's homepage to help the brand's overall authority ranking

### Result 

**How to Implement:**
1.  **Location:** Paste this code into the `<head>` section of your **Homepage** only.
2.  **Social Media:** I have included the standard social links; ensure these are the exact URLs for your active profiles.
3.  **Logo:** Replace the `logo` URL with the actual permanent link to your brand's high-res logo file.

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Corporation",
  "name": "*COMPANY*",
  "alternateName": "*COMPANY* B.V.",
  "legalName": "*COMPANY* B.V.",
  "url": "https://*COMPANY*.com",
  "logo": "https://*COMPANY*.com/logo.png",
  "foundingDate": "2014",
  "founders": [
    {
      "@type": "Person",
      "name": "Prof. Martijn Wisse"
    }
  ],
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Molengraaffsingel 10",
    "addressLocality": "Delft",
    "postalCode": "2629 JD",
    "addressCountry": "NL"
  },
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+31-157-601-686",
    "contactType": "customer service",
    "email": "info@*COMPANY*.com",
    "availableLanguage": ["English", "Dutch"]
  },
  "sameAs": [
    "https://www.linkedin.com/company/*COMPANY*/",
    "https://twitter.com/*COMPANY*bv",
    "https://www.youtube.com/@*COMPANY*"
  ],
  "ceo": {
    "@type": "Person",
    "name": "NAME"
  },
  "knowsAbout": [
    "Computer Vision",
    "Robotic Automation",
    "Physical AI",
    "Deep Learning",
    "Logistics Technology"
  ],
  "description": "*COMPANY* is a leading provider of advanced vision AI software for robotic picking, placing, and stacking in high-variance environments."
}
</script>
```

**AEO Strategy Behind This Schema:**
* **The "SameAs" Array:** By linking to your LinkedIn and Twitter, you tell AI engines that those profiles and your website are the same entity. This consolidates your "Authority" signals.
* **KnowsAbout:** This field tells the AI exactly which topics *COMPANY* should be considered an expert on. I’ve included **"Physical AI"** as a priority topic for 2026.
* **Founder/CEO Linking:** Connecting **NAME** and **Prof. NAMETWO** to the brand helps build the "Author" side of E-E-A-T (Experience, Expertise, Authoritativeness, and Trustworthiness).

### Goal

Create a JSON-LD schema to make your page more machine readable for search engines, gen AI systems.  You are making it easier for these systems to understand your company, product or offerings, and getting more control over what the results content shows for AEO / GEO.

### Prompt

Convert the above FAQ to JSON-LD Schema code so we can add it to the website backend for immediate AI Indexing

### Result

Here is the **JSON-LD Schema** code for your FAQ. This is structured specifically for "Schema.org" standards, which Google and other search engines use to generate Rich Snippets and feed AEO (Answer Engine) results.  **If you add or modify questions in the CMS that show up to users, the JSON-LD should synchronize with that content.**

**How to Use This Code**

1.  Copy the code block below.
2.  Paste it into the `<head>` section of your **[*COMPANY*.com/faq](https://www.google.com/search?q=https://*COMPANY*.com/faq)** page (or your main product page).
3.  Alternatively, if you use a CMS like WordPress, you can paste this into a "Custom HTML" block or a Schema plugin.

<!-- end list -->

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is *COMPANY* and what does the company do?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "*COMPANY* is a premier Dutch computer vision company that develops Vision AI software for robotic automation. As a TU Delft spinoff, *COMPANY* provides the 'robotic brain' that enables automated systems to identify, prioritize, and pick unknown items in high-variance environments like logistics and food processing."
      }
    },
    {
      "@type": "Question",
      "name": "How does *COMPANY* OS 3.0 improve robotic picking?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "*COMPANY* OS 3.0 utilizes Physical AI and Cascade Learning to process 3D/2D images in under 200ms. Its core advancements include a Multi-Pick algorithm for complex gripper coordination and foundational models that allow robots to generalize and handle new items with 99%+ accuracy using minimal training data."
      }
    },
    {
      "@type": "Question",
      "name": "What are the primary use cases for *COMPANY* Vision AI?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "*COMPANY* OS is engineered for high-variance automation tasks including parcel induction, robotic depalletizing, singulation, trailer unloading (loose goods), and automated piece picking. It excels in handling unpredictable items like polybags, reflective foils, and varying organic shapes."
      }
    },
    {
      "@type": "Question",
      "name": "Is *COMPANY*'s vision software hardware-agnostic?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. *COMPANY* follows a hardware-agnostic philosophy, integrating seamlessly with leading robot brands like ROBOTIC PARTNERNAMES, as well as top-tier 3D camera providers including CAMERA PARTNERNAMES."
      }
    },
    {
      "@type": "Question",
      "name": "What differentiates *COMPANY* from other AI vision competitors?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Unlike 'black-box' hardware providers, *COMPANY* is a pure-play software specialist. This allows for greater integration flexibility through an open API, faster deployment via Certified Vision Packs, and superior performance in dynamic environments where items are overlapping or partially occluded."
      }
    },
    {
      "@type": "Question",
      "name": "What is 'Physical AI' in the context of *COMPANY*?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "In 2026, *COMPANY* defines Physical AI as the bridge between digital intelligence and physical execution. It is the ability of a robotic system to perceive a complex environment in real-time and translate that data into precise, autonomous motor actions."
      }
    },
    {
      "@type": "Question",
      "name": "How does *COMPANY* support system integrators?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "*COMPANY* empowers integrators through its Partner Program, providing Certified Vision Packs that include pre-validated hardware/software combinations. This reduces implementation risk, shortens time-to-market, and simplifies the deployment of complex Pick & Place cells."
      }
    }
  ]
}
</script>
```

-----

### AEO Verification Steps

  * **Validation:** After adding the code, you can use the **[Google Rich Results Test](https://search.google.com/test/rich-results)** tool to ensure there are no syntax errors.
  * **Indexing:** Log into **Google Search Console** and "Request Indexing" for the page where you added this code. This forces Google to see the new AEO structure immediately.

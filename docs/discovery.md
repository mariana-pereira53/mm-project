# Clozt - discovery

> **Status:** Initial product hypotheses, not validated market research or legal advice. Verify competitor features, pricing, store policies, and applicable law before launch.

## Product opportunity

Clozt aims to turn a user's existing wardrobe into a practical daily outfit, rather than a shopping list. It combines garment photos, local weather, and calendar context, while prioritizing keeping photos on the user's device.

| Product | Adjacent value proposition | Potential Clozt distinction to test |
|---|---|---|
| Whering | Digital wardrobe and outfit planning | Faster, weather- and occasion-aware daily recommendations |
| Acloset | Wardrobe cataloging with AI-assisted styling | A privacy-first flow with explicit control over what leaves the device |
| Cladwell | Guided outfit suggestions and wardrobe planning | Recommendations grounded in the user's own tagged garments and calendar |

These are broad positioning hypotheses, not a feature-by-feature or current pricing comparison. Research current product versions before making comparative claims.

## Target users

- **Primary hypothesis:** People who own enough clothes but spend time deciding what to wear, especially on busy mornings.
- **Secondary hypothesis:** Users who want to wear existing clothes more often and account for weather or an occasion.
- **Early adopters to recruit:** Smartphone users willing to photograph and label garments and give feedback on recommendation relevance.

Validate onboarding effort, trust in recommendations, calendar value, and repeat use with interviews and a small pilot.

## Privacy, regulation, and platform rules

- **Photos:** Treat wardrobe photos as personal data when they can identify a person or reveal personal context. Store locally by default, limit access, and provide deletion/export controls. Avoid cloud photo storage unless the product requirement and user consent are explicitly changed.
- **AI boundary:** A remote multimodal model cannot analyze a raw photo without receiving it. For the on-device-photo promise, send only user-approved garment attributes to the backend/model. Confirm whether on-device image analysis is feasible; do not silently upload images.
- **Calendar:** Request access only when the user enables calendar-aware suggestions. Prefer the minimum metadata needed (for example, time window and a user-selected occasion/dress-code label); avoid event titles, attendee lists, descriptions, and location unless demonstrably necessary. Explain the use and offer a non-calendar path.
- **GDPR and related privacy obligations:** Determine applicable roles and lawful basis, provide clear notices and rights workflows, set retention/deletion rules, secure data in transit and at rest, assess processors/transfers, and evaluate whether a DPIA is needed. Confirm requirements with qualified privacy counsel for launch markets.
- **Apple platforms:** Request system permission in context, use accurate purpose strings, and request only needed data. Review current App Store privacy disclosures and calendar/event access entitlements and policies for the chosen integration.
- **Google Play / Android:** Request runtime permissions only when needed and provide a clear, prominent disclosure where required. Minimize Calendar permissions and verify current Google Play User Data, sensitive-permission, and disclosure requirements before submission.

**Open validation:** Target countries, age range, AI provider/model retention and training terms, image-processing approach, calendar integration method, and current Apple/Google review requirements are not yet selected.

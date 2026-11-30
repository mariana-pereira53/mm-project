# Clozt architecture

> **Status:** Proposed high-level design. No Flutter implementation exists yet; validate framework/plugin choices and the photo/AI boundary before building.

## Flutter layers

- `lib/screens/` - route-level screens and user flows.
- `lib/widgets/` - reusable presentation components.
- `lib/models/` - typed domain entities and request/response models (garment, availability, forecast, occasion, outfit).
- `lib/services/` - persistence, permissions, weather, calendar, recommendation, and backend clients. Keep platform and network details out of widgets.

Screens compose widgets and call services; services return typed results and do not own presentation state. Keep wardrobe state and recommendation constraints explicit and testable.

## Data flow

1. The user captures/selects a garment photo. Save it in app-private device storage; keep the local path/reference in the wardrobe model.
2. A resized copy of the photo is sent transiently once to the backend proxy for multimodal AI tagging (category, color, warmth, formality) and is discarded immediately without server storage; the user confirms or edits the suggested tags.
3. The weather service requests the forecast from Open-Meteo using a user-selected/coarse location; cache only what's needed for the near-term forecast.
4. The calendar service, only when enabled and authorized, inspects event titles locally on-device for dress-code keywords (e.g., wedding, presentation) and outputs only an abstract occasion tag (such as formal or casual) without transmitting raw event details.
5. A deterministic rules layer filters the wardrobe by availability, weather suitability, and occasion constraints.
6. The recommendation service sends a minimal structured payload to the Clozt backend proxy. The backend holds provider credentials and calls the multimodal/model provider; the client validates the response and maps garment IDs to local items.

**Privacy constraint:** Garment photos are stored permanently on-device only. A downscaled image may be sent transiently once through the backend proxy for initial AI attribute extraction and must never be persisted or logged server-side; daily outfit recommendations transmit text attributes only.

## Security boundaries

- Never embed AI-provider/API secrets in the Flutter app. Treat all client binaries and configuration as inspectable.
- The backend proxy authenticates/limits requests as appropriate, stores secrets server-side, validates payloads, and avoids logging sensitive wardrobe or calendar data.
- Use TLS, least privilege, secure platform storage for any required tokens, and app-private photo storage. Define deletion, retention, and backup behavior before release.
- Request camera, photo-library, location, and calendar permissions only at the relevant user action; support denial and manual alternatives.
- Minimize and document each field sent to Open-Meteo, the Clozt backend, and any model provider. Review vendor retention and training settings.

## Deterministic constraints

Apply deterministic eligibility rules before model ranking; an AI response must not override them:

- Exclude garments marked **in laundry** or otherwise unavailable.
- Exclude or warn on items outside their supported temperature/precipitation range, based on explicit garment attributes and forecast conditions.
- Treat user-selected or locally mapped calendar dress code/occasion (e.g., formal) as a hard constraint; keep keyword matching on event titles strictly on-device and never send raw calendar text to the backend.
- Preserve user-locked items during regeneration and reject model output that replaces or duplicates them.
- If essential forecast/context is missing, disclose the limitation and fall back to a safe manual flow rather than inventing conditions.

Thresholds, layering logic, and the division between hard filters and model ranking are product assumptions to validate with users and tests.

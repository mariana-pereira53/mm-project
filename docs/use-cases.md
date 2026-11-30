# Clozt - core use-cases

> **Status:** Initial journeys; usability, permission wording, and recommendation quality are unvalidated.

## 1. Onboard and tag a garment

1. User opens Clozt and sees a short explanation of wardrobe storage and optional permissions.
2. User adds a garment by taking a photo or choosing one from the device.
3. Clozt stores the photo on-device and asks the user to confirm or edit suggested attributes (for example, category, color, warmth, and formality).
4. User saves the garment; it becomes available to recommendations.
5. Clozt explains that any remote AI request uses approved garment attributes, not the photo, under the current privacy assumption.

**Alternative:** User can enter garment details manually or skip optional AI assistance.

## 2. Get a morning recommendation

1. User opens the daily recommendation screen.
2. Clozt fetches the forecast for the user's chosen location from Open-Meteo and shows the relevant conditions and time window.
3. If enabled, Clozt reads the minimum calendar information needed for today's context; otherwise, the user may select an occasion manually.
4. Clozt filters out unavailable garments and applies deterministic weather and dress-code rules.
5. Clozt asks the backend for a recommendation using a minimal structured wardrobe/context payload; no client-held provider API key and no raw photo are sent.
6. Clozt displays an outfit with a short rationale and lets the user replace or lock individual pieces.

**Failure path:** If weather, calendar, or AI is unavailable, explain what is missing and offer a manual occasion/outfit flow. Never imply a personalized forecast or recommendation was generated when it was not.

## 3. Lock an item and regenerate

1. User locks one recommended garment (for example, a jacket they want to wear).
2. Clozt keeps that item fixed and marks it unavailable for replacement within this generation.
3. User chooses **Regenerate**.
4. Clozt generates alternatives for the remaining items using the same weather, occasion, and wardrobe constraints.
5. Clozt preserves the lock until the user unlocks or changes the outfit.

## 4. Mark an item as in laundry

1. User opens a garment from the wardrobe or recommendation.
2. User selects **In laundry**.
3. Clozt updates the garment's availability state and excludes it from new recommendations.
4. User can mark it available again when clean.
5. If an existing outfit contains that garment, Clozt flags it and offers a replacement rather than silently changing the outfit.

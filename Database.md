<details>
  <summary>Nullable Fields: Updateable vs Overwrite</summary>

In the database, nullable fields in tables should be marked either **updateable** or **overwrite**. This distinction controls how new data is applied when a row already exists.

---

## 1. Updateable Fields
- **Definition:** Fields that should only be updated if the new data is **non-null**.  
- **Behavior:** If the new value is `null` or absent, the old value remains unchanged.  
- **Use case:** Fields where missing data does not mean the previous value is invalid, such as vehicle features or optional attributes.

**Example:**

| Field | Old Value | New Value | Result |
|-------|-----------|-----------|--------|
| hasLowFloor | true | null | true (unchanged) |
| hasAirConditioning | false | true | true (changed) |

---

## 2. Overwrite Fields
- **Definition:** Fields that always reflect the **latest truth**. Even if the new value is `null`, the old value is replaced.  
- **Behavior:** On update, Drift will write the new value to the database, including `NULL` if necessary.  
- **Use case:** Fields that represent real-time status, schedules, or information that can change frequently.

**Example:**

| Field | Old Value | New Value | Result |
|-------|-----------|-----------|--------|
| estimatedDepartureUtc | 12:30 | null | null (changed) |
| scheduledDepartureUtc | 12:35 | 12:40 | 12:40 (changed) |

---

## 3. Summary Table

| Property Type | Meaning | Behavior on null | Example Fields |
|---------------|---------|-----------------|----------------|
| **Updateable** | Only update if new value is provided | Old value remains | hasLowFloor, hasAirConditioning |
| **Overwrite** | Always overwrite with new value | Null replaces old value | scheduledDepartureUtc, estimatedDepartureUtc |

---

## 4. Why This Matters
- Ensures that **optional or partial feeds** do not accidentally erase correct information.
- Maintains **accuracy and trustworthiness** for users of the transport app.
- Separates **static info** (vehicle features) from **dynamic info** (real-time departures).

</details>
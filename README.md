# api-ethics-assignment

This repository contains my responses for the API ethics assignment.

## Task 1 — PII Classification and Handling

Here is how I classified each field in the dataset:

| Field | Type | What I would do | Why |
|---|---|---|---|
| `full_name` | Direct PII | Drop | A full name directly identifies a person. |
| `email` | Direct PII | Drop | An email address is a direct identifier. |
| `date_of_birth` | Indirect PII | Mask | A full date of birth can help identify someone when combined with other fields. |
| `zip_code` | Indirect PII | Mask | A zip code can narrow down a person too much, especially with other details. |
| `job_title` | Indirect PII | Mask or drop | A job title may help identify a person when combined with location and birth date. |
| `diagnosis_notes` | Sensitive health data | Pseudonymize and redact | This is very sensitive and may contain identifying information inside the text. |

## Task 2 — Ethical Compliance Review

### 1. Using a free-tier API key for company use
The script uses a free-tier key, but company or commercial use usually requires a paid or approved license.

### 2. Missing pause between calls
The script lacks rate limiting or delay between requests, which may violate API usage policies or overload the provider.

## Corrected code example

```python
import os
import time
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("HEALTHSTATS_API_KEY")

records = []

for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
    time.sleep(1)

# Store all records permanently in company database
save_to_database(records)

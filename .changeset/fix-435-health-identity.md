---
"@magnitudedev/cli": patch
---

- Keep `/health` liveness public while returning the inference service's build and instance identity only to a caller bearing the owner capability (#435).

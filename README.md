# Maps Data 2

Static client location map asset for the Clients Map slide deck.

## Asset

- `assets/client_location_map.png` contains a pre-rendered, offline-friendly client map with numbered location markers.
- The image includes each client's name, physical address, phone number, and email address in the details panel.

## Regeneration

Run the generator after updating client details:

```bash
python3 scripts/generate_client_location_map.py
```

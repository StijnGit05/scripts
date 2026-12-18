# QR-code generator

Korte tool om QR-codes te genereren voor URL's en WiFi-netwerken. Werkt via command-line argumenten of interactief (zonder argumenten).

## Installatie

```powershell
python -m pip install -r qr/requirements.txt
```

## Gebruik

### URL

```powershell
python qr/generate_qr.py url https://example.com --out example_url.png
```

### WiFi

```powershell
python qr/generate_qr.py wifi --ssid MijnNet --password geheim --security WPA --out wifi.png
```

Opties voor `wifi`:

| Optie | Betekenis |
| --- | --- |
| `--ssid` | Netwerknaam (verplicht) |
| `--password` | Wachtwoord; weglaten voor open netwerken |
| `--security` | `WPA` (standaard), `WEP` of `nopass`/`open`/`NONE` voor open netwerken |
| `--hidden` | Markeer het netwerk als verborgen |
| `--out` | Outputbestand (png); standaard `qr_wifi.png` of `qr_url.png` |

### Interactieve modus

Zonder argumenten start het script een interactieve menu:

```powershell
python qr/generate_qr.py
```

Het script zoekt dan zelf naar JSON-configbestanden in de map van het script en laat je er een kiezen, of je voert de gegevens handmatig in.

## Voorbeeldconfiguraties

- `example.url.json`: voorbeeld voor URL-generatie
- `example.wifi.json`: voorbeeld voor WiFi-generatie

```json
{
  "url": "https://example.com",
  "out": "example_url.png"
}
```

```json
{
  "ssid": "MyNet",
  "password": "secret",
  "security": "WPA",
  "hidden": false,
  "out": "wifi.png"
}
```

## Requirements

- `qrcode[pil]` (zie `requirements.txt`)

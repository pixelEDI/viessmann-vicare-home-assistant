# ViCare in Home Assistant einrichten

Diese Anleitung zeigt, wie du einen eigenen Client im Viessmann Developer Portal anlegst und die offizielle ViCare-Integration in Home Assistant einrichtest.

[📺 pixeledi auf YouTube](https://youtube.com/@pixeledi)

## Voraussetzungen

- Ein Viessmann-Konto mit sichtbarer Anlage in der ViCare-App
- Zugriff auf das [Viessmann Developer Portal](https://app.developer.viessmann-climatesolutions.com/)
- Eine aktuelle Home-Assistant-Installation

## Client anlegen

Melde dich im Developer Portal an und erstelle unter **Your clients** einen Client mit diesen Einstellungen:

| Einstellung | Wert |
| --- | --- |
| Name | `HomeAssistant` |
| Redirect URI | `https://my.home-assistant.io/redirect/oauth` |
| Google reCAPTCHA | Deaktiviert, falls angezeigt |

![Übersicht des Viessmann Developer Portals](2026-12-11_07-47-47.png)

![Einstellungen des HomeAssistant-Clients](2026-12-11_07-48-10.png)

> Kopiere die Client ID nicht in öffentliche Dateien. Ein neuer Client kann bis zu einer Stunde benötigen, bevor er für die Anmeldung akzeptiert wird. Für Home Assistant musst du im Portal keinen Access Token erzeugen.

## Integration einrichten

1. Öffne in Home Assistant **Einstellungen → Geräte & Dienste** und füge **Viessmann ViCare** hinzu.
2. Gib die Client ID des angelegten Clients ein und folge dem Anmeldedialog.
3. Das Client Secret wird von der offiziellen Integration nicht verwendet. Falls das Formular einen Wert verlangt, kannst du einen beliebigen Platzhalter eintragen.

Die verfügbaren Geräte und Messwerte hängen von deiner Anlage ab. Die Integration verbindet sich über die Viessmann-Cloud; Werte werden daher nicht zwingend sofort aktualisiert.

## Fehlerbehebung

- **Invalid redirection URI:** Prüfe, ob die Redirect URI exakt `https://my.home-assistant.io/redirect/oauth` lautet.
- **Client not registered:** Entferne gegebenenfalls unter **Einstellungen → Geräte & Dienste → Anwendungs-Zugangsdaten** einen veralteten ViCare-Eintrag und starte die Einrichtung erneut.
- **Geräte oder Werte fehlen:** Verfügbarkeit und Umfang unterscheiden sich je nach Anlage und Firmware.

## Links

- [Viessmann Developer Portal](https://app.developer.viessmann-climatesolutions.com/)
- [Home Assistant: Viessmann ViCare-Integration](https://www.home-assistant.io/integrations/vicare/)
- [Viessmann Developer Portal – Informationen](https://developer.viessmann-climatesolutions.com/)
- [Viessmann Vitoconnect](https://www.viessmann.at/de/produkte/smart-und-connect/vitoconnect.html)

Weitere Projekte findest du auf [pixeledi.eu](https://pixeledi.eu).

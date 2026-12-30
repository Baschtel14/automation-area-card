# Automation Area Card

A Home Assistant dashboard card that summarizes the automations of selected areas. It looks like a standard tile card and shows how many automations are active and inactive. Tap the card to open a popup where you can turn each automation on or off.

![Card and popup in light and dark mode](docs/uebersicht.png)

> [!NOTE]
> This project is mainly developed by AI.

## Features

- Visual editor with multi-area selection
- Popup with a switch for each automation, one switch for all, and the time each was last triggered
- Tap an automation in the popup to open its details
- Dialog on desktop, bottom sheet on mobile
- Keyboard support
- English and German, based on the language in your Home Assistant profile (English for all other languages)

## Installation

Home Assistant 2026.3 or newer is recommended.

### Marketplace

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Baschtel14&repository=automation-area-card&category=dashboard)

### HACS

1. Open HACS, then the three-dot menu, and select **Custom repositories**.
2. Add `https://github.com/Baschtel14/automation-area-card` with the type **Dashboard**.
3. Download the card and clear your browser cache.

If the card is not found, add `/hacsfiles/automation-area-card/automation-area-card.js` as a **JavaScript module** under **Settings → Dashboards → Resources**.

## Configuration

Add the card from the card picker. All options are available in the visual editor.

```yaml
type: custom:automation-area-card
name: Automations
areas:
  - bedroom
  - cinema
```

| Option | Default | Description |
|--------|---------|-------------|
| `type` | **required** | `custom:automation-area-card` |
| `areas` | `[]` | One or more **area IDs**, as a list or separated by commas (`bedroom, cinema`) |
| `name` | `Automations`, translated | Card title |
| `popup_title` | card title and area names | Popup title |
| `icon` | `mdi:robot` | Card icon |
| `show_badge` | `true` | Show the total number of automations on the icon |
| `show_last_triggered` | `true` | Show when each automation was last triggered |

## Good to know

- An automation belongs to an area if the automation itself or its device is assigned to that area.
- Unavailable automations count as inactive and cannot be switched individually.
- The card uses internal Home Assistant components, so its appearance may change after a Home Assistant update.
- Still seeing the old version after an update? Clear the browser cache, or the frontend cache in the Companion app.

## License

[MIT](LICENSE)

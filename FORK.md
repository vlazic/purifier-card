# This fork

Home Assistant 2026.10 stopped registering the `round-slider` element the card relies on, and
upstream has not released a fix (issue #717). This branch, `vlazic`, is:

- upstream PR #732 (bundled slider as `purifier-round-slider`, stats templates without
  `ha-template`), on top of upstream `main`;
- the fix for issue #696: a `service` shortcut passed `target` as the data and `service_data`
  as the target;
- a shortcut option `number: { entity_id, value }`, set after the shortcut's preset, for a
  level kept in its own number entity (a Xiaomi purifier's favorite level under xiaomi_miot);
- the AQI is shown as a whole number, as the three-digit display expects (xiaomi_miot reports 25.0);
- a shortcut is active only when every condition it sets holds, so several shortcuts with one
  preset and different levels are told apart;
- the card no longer registers a placeholder `ha-icon-button`. Loaded before Home Assistant's own
  code, the placeholder took the name, Home Assistant's `define` threw, and every page stayed blank.

```yaml
shortcuts:
  - name: 50%
    icon: mdi:circle-slice-4
    preset_mode: Favorite
    number:
      entity_id: number.zhimi_mb3_0f36_favorite_fan_level
      value: 7
```

Releases are tagged `v<upstream>-vlazic.<n>`, with the built `purifier-card.js` attached.
Build: `npm ci --ignore-scripts && npm run lint && npm run build`.

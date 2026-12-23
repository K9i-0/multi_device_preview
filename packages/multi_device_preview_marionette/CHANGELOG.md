## 1.1.3

- Works with marionette_flutter 1.1.0. Use marionette_mcp of the same version.
- README: how to set up apps built with `material_ui` or `cupertino_ui`.

## 1.1.2

- Requires marionette_flutter 1.0.0. Use marionette_mcp 1.0.0 with it.

## 1.1.1

- README: the setup passes the devices to the controller and initializes
  Marionette before any other binding.

## 1.1.0

- Requires multi_device_preview 1.2.0. The `setDevice` and `addDevice` tools
  take its new `orientation` parameter, and `getState` reports it.

## 1.0.0

- First release: registers the multi_device_preview commands (`getState`,
  `listPresets`, `setSync`, `restart`, `setDevice`, `addDevice`,
  `removeDevice`, `saveScreenshot`, `panZoom`) as Marionette extensions with
  typed input schemas.

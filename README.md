# Camunda Modeler Plugins :electric_plug:

[![CI](https://github.com/camunda/camunda-modeler-plugins/actions/workflows/CI.yml/badge.svg)](https://github.com/camunda/camunda-modeler-plugins/actions/workflows/CI.yml)

A list of community-maintained plugins for the [Camunda Modeler](https://github.com/camunda/camunda-modeler).

You can find the plugins below in an accessible, structured format in the [`plugins.json`](./plugins.json) file.

> [!NOTE]
> Looking for a starting point to create your own plugin? Check out our [plugin starter project](https://github.com/camunda/camunda-modeler-plugin-example) or consult the [plugins documentation](https://docs.camunda.io/docs/components/modeler/desktop-modeler/plugins/).
>
> Check out our [contribution guidelines](#contribute) to add more plugins to the list.

## Local Examples

### General

* [Menu Plugin Example](./menu-plugin-example) - An example of how to create a Camunda Modeler menu plugin.

### bpmn-js

* [bpmn-js Plugin Example](./bpmn-js-plugin-example) - An example of how to create a bpmn-js plugin.
* [Embedded Comments Plugin](./bpmn-js-plugin-embedded-comments) - A plugin based off [bpmn-js-embedded-comments](https://github.com/bpmn-io/bpmn-js-embedded-comments).
* [Transaction Boundaries Plugin](./camunda-transaction-boundaries-plugin) - A plugin based off [camunda-transaction-boundaries](https://github.com/bpmn-io/camunda-transaction-boundaries).

### dmn-js

* [dmn-js Plugin Example](./dmn-js-plugin-example) - an example of how to create a dmn-js plugin.

### Other

* [Style Plugin Example](./style-plugin-example) - An example of how to create a style plugin.

## Plugins in other repositories

> [!WARNING]
> These plugins are community-maintained and come with no warranties. Review what you install and use it at your own risk.

### General

* [Autosave Plugin](https://github.com/pinussilvestrus/camunda-modeler-autosave-plugin) - A plugin that automatically saves your diagrams.
* [Internationalization Plugin](https://github.com/FlowSquad/camunda-modeler-i18n-plugin) - A plugin that allows you to translate the UI.
* [Multi-Diagram Plugin](https://github.com/sharedchains/camunda-modeler-plugin-multidiagram) - A plugin that allows managing multiple diagrams on a single BPMN file.
* [Script Box Height Plugin](https://github.com/shepda/camunda-modeler-script-box-height-plugin) - A plugin that increases the height of the script box.
* [Dracula Theme Plugin](https://github.com/hlucasfranca/camunda-modeler-plugin-dracula) - A plugin which enables a dark theme inspired by [dracula's](https://draculatheme.com) color theme.
* [Navigator Plugin](https://github.com/momennemrat/camunda-navigator) - A plugin to navigate complex BPMN/DMN projects with ease using keyboard shortcuts and global search.

### bpmn-js

* [bpmn-js Resize Tasks Plugin](https://github.com/philippfromme/camunda-modeler-plugin-resize-tasks) - A plugin that makes tasks resizable in bpmn-js.
* [Color Picker](https://github.com/camunda-community-hub/camunda-modeler-plugin-color-picker) - A color picker plugin that lets you choose any color for your BPMN elements.
* [Generated Form Preview](https://github.com/camunda-community-hub/camunda-modeler-plugin-usertask-generatedform-preview) - A plugin that allows you to preview forms.
* [Process I/O Specification](https://github.com/camunda/camunda-modeler-process-io-specification-plugin) - A plugin that allows you to document your process input and output specifications.
* [Reduced Palette](https://github.com/camunda-community-hub/camunda-modeler-plugin-reduced-palette) - A plugin that reduces the number of available entries in the palette and the context menu.
* [Token Simulation Plugin](https://github.com/camunda/camunda-modeler-token-simulation-plugin) - A plugin based off [bpmn-js-token-simulation](https://github.com/bpmn-io/bpmn-js-token-simulation).
* [Technical ID Generator](https://github.com/camunda-community-hub/camunda-modeler-plugin-rename-technical-ids) - A plugin that generates technical IDs for BPMN elements according to best practices.
* [Tooltip Plugin](https://github.com/viadee/camunda-modeler-tooltip-plugin) - Adds tooltips to various BPMN elements, revealing hidden properties and conditional flows.
* [Data Outline Plugin](https://github.com/camunda/camunda-modeler-data-outline-plugin) - Adds a tree-view for variables in Camunda 8 to the bottom panel.
* [Property Info Plugin](https://github.com/mesoneer-ag/camunda-modeler-property-info-plugin) - Shows different properties of BPMN elements as an overlay.
* [Enhanced Color Picker](https://github.com/kommitters/camunda-modeler-plugin-enhanced-color-picker) - A plugin for the Camunda Modeler that adds a flexible color picker to the toolbar, allowing you to apply preset colors to your BPMN elements easily.
* [BPMN Diff Plugin](https://github.com/renis1235/camunda-modeler-diffing) - A plugin that lets you compare two BPMN 2.0 diagrams side-by-side inside the Camunda Modeler.
* [Process Simulator Plugin](https://github.com/BFH-Process-Digitalization/process-simulator) - A discrete-event BPMN 2.0 simulator with token playback, queues, value stream analysis, cost and revenue calculation, and multi-replication scenario comparison.
* [Label Style Fonts Plugin](https://github.com/paul0x7CF/camunda-modeler-label-style-fonts-plugin) - A plugin that sets the font size of BPMN labels and stores it in the diagram as `BPMNLabelStyle`.

### dmn-js

* [DMN Testing Plugin](https://github.com/bpmn-io/dmn-testing-plugin) - A plugin to test your DMN decision tables and decision graphs using an embedded Camunda decision engine.
* [Excel Import Plugin](https://github.com/pinussilvestrus/camunda-modeler-excel-import-plugin) - A plugin to import Excel Sheets to DMN Tables.

### Linter Rules

* [Default Linter Rules Plugin](https://github.com/jonathanlukas/camunda-modeler-linter-default-rules) - A plugin that contributes the default linter rules (formerly provided through the linter plugin).
* [Custom Linter Rules Plugin](https://github.com/camunda/camunda-modeler-custom-linter-rules-plugin) - A plugin to contribute custom (BPMN) lint rules to the editor.

## Contribute

Would you like to contribute to this list? [Propose your addition](https://github.com/camunda/camunda-modeler-plugins/edit/main/README.md) by editing the plugins list.

Add your plugin to the [`plugins.json`](./plugins.json) to make it accessible in a structured manner.

```json
{
  "id": "my-plugin",
  "displayName": "Example Plugin",
  "version": "0.1.0",
  "description": "A Camunda Modeler example plugin",
  "url": "https://github.com/example/camunda-modeler-example-plugin",
  "category": "General"
}
```

## Additional Resources

* [Plugins documentation](https://docs.camunda.io/docs/components/modeler/desktop-modeler/plugins/)
* [Plugin Starter Project](https://github.com/camunda/camunda-modeler-plugin-example)


## License

MIT _(unless noted otherwise)_



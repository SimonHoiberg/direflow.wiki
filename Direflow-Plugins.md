## Direflow Plugins

### Definition

#### Type  
A Direflow Plugin is a function of the type `PluginRegistrator` that has the following type definition:
```typescript
type PluginRegistrator = (
  element: HTMLElement,
  plugins: IDireflowPlugin[] | undefined,
  app?: JSX.Element,
) => [JSX.Element, Element?] | void;
```

#### Arguments
- `element: HTMLElement`: A reference to the Web Component that the plugin is applied to.
- `plugins: IDireflowPlugin[] | undefined`: A list of Direflow Plugins that are defined when configuring the Direflow Component.
- `app?: JSX.Element`: Optionally, a reference to the React app that renders underneath the Web Component.  
  This becomes useful if the plugin needs to wrap the React app in another React component.

#### Returns
Either a tuple of `[JSX.Element, Element?]` or nothing.  
The tuple consists of two elements:
- `JSX.Element`: A React component that will replace the React app that renders underneath the Web Component, or piped on into the next plugin. If the plugin wrapped the `app` argument, then the wrapper should be returned here.
- `Element?`: Optionally, an element that will be injected directly into the shadow root upon creation of the Web Component.  
  This element will be _prepended_ as a direct child to the shadow root. If shadow root is disabled, this element will be discarded and garbage collected.

### Create a new plugin
Navigate to the folder `packages/direflow-components/src/plugins/` and create a new file for the plugin.  
Create a function and make sure to define it as a `PluginRegistrator`:
```typescript
const newPlugin: PluginRegistrator = (
  element: HTMLElement,
  plugins: IDireflowPlugin[] | undefined,
  app?: JSX.Element,
) => {

  // Implementation goes here

}

export default newPlugin;
```
After finishing the plugin, go and register it in the file `packages/direflow-components/src/plugins/plugins.ts`:
```typescript
const plugins = [
  registerPlugin(fontLoaderPlugin),
  registerPlugin(iconLoaderPlugin),
  registerPlugin(externalLoaderPlugin),
  registerPlugin(styledComponentsPlugin),
  registerPlugin(materialUiPlugin),
  registerPlugin(newPlugin), // <- Add your plugin here
];
```
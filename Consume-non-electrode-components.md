While the explorer works great with electrode components, you can modify the scripts to make it work with any other component.

Your component needs to have a `demo` file, which imports your components and displays them ([example]). All you will need to do is in `scripts/post-install-module.sh`, babel transpile your jsx files in to js, and use webpack (or other bundle tools) to bundle your component with the demo file as the entry point.

[example]: https://github.com/electrode-io/example-components-electrode-explorer/blob/explorer/demo/demo.jsx

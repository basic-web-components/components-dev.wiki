The components in the Basic Web Components are set up for distribution via the [Bower](http://basic.io) package manager, which presents some limitations. Specifically, it is hard to organize files so that the component repository can be used in *both* of the following ways:

1. As a component installed with Bower. When a component is installed with Bower, the contents of the component repo generally end up inside a folder called `bower_components` (or, often, just `components`). This means the component, the component demo, and any other auxiliary imports all expect to find the component's dependencies in peer folders. If a component called basic-list-box has a dependency on another component called basic-element, it expects to find that dependency at the peer location "../basic-element/basic-element.html".

2. As a component repository cloned directly with git. This is often a quick way to get a component's source on to your machine, e.g., so that you can try out a component and confirm it does what you want.

For now, the project repositories are optimized for scenario #1 (installation with Bower), since that's the most common way people will pick up these components.

This means that cloning a Basic Web Component repository and running `bower install` inside the top folder will likely **not** give you what you want. You'll end up with the component's dependencies installed inside a new bower_components *subfolder*. The component source will not be expecting the dependencies to end up there, so the demo will not work.

# Creating a minimal project that includes a component

If you just want to try out a component, the simplest way may to create a trivial project that includes that component:
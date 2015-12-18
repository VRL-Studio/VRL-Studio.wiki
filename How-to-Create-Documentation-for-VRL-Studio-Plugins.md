## Introduction

Just like any software, VRL-Studio plugins should contain documentation that explains how to use the provided functionality. The information/documentation dialog of each plugin can be accessed by selecting the plugin in the `Plugins` menu. A click on the `Help` button will reveal the requested documentation:

<img src="https://farm6.staticflickr.com/5746/23747352971_0588b8b6d2_n.jpg" width="320" height="217" alt="vrl-plugin-doc-01">

## How to Create the Documentation

It is recommended to create the documentation with the [VMM](https://github.com/miho/VMM) editor. To install the editor, open the [vmm-documentation.vrlp]() project. If the VMM project was not previously installed VRL-Studio has to be restarted. In this case, open the project again.

To open the VMM editor, click on `Tools->VMM-Editor`. Download and unpack the [documentation template](). Now open the index.md file in the template folder. The VMM-Editor should show the following document:

<img src="https://farm6.staticflickr.com/5772/23748871371_cb2718044d_n.jpg" width="320" height="219" alt="vrl-plugin-doc-03">

Changes to the document are automatically shown in the preview window. To save the document as HTML file, click on `File->Export HTML` and choose a filename (usually, `index.html`). It is recommended to save the HTML document in the same folder as the original markdown file.

## How to Embed the Documentation

Documentation can be easily embedded into existing plugins. To accomplish this

- open the [vmm-documentation.vrlp]() file
- select the folder that contains the `index.md` file in the `ZipHelpFolder` component

<img src="https://farm6.staticflickr.com/5718/23536020750_03e664500f_n.jpg" width="320" height="216" alt="vrl-plugin-doc-05">

- choose the source plugin (plugin without documentation) and the destination plugin (plugin with documentation)
- click on the `invoke` button in the `PluginContentAdder`component to create the plugin with documentation

<img src="https://farm1.staticflickr.com/743/23204920963_0e2761c314_n.jpg" width="320" height="216" alt="vrl-plugin-doc-06">

Well done! The plugin is ready for installation.
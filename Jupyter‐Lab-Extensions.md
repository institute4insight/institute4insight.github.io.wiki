A list of notable extensions. Most of them are installed on the systems where they are relevant.

- The [jupyterlab-git extension](https://github.com/jupyterlab/jupyterlab-git) allows you to use version control via Git, within JupyterLab’s UI. You can see the differences between file versions, check out different branches and tags. One of the chief complaints of Jupyter files in the past has been an inability to collaborate with others, and implement version control. The Git extension is a great way to add this functionality to any user’s experience.

- The [nbdime extension](https://nbdime.readthedocs.io/en/latest/extensions.html#usage), which stands for notebook diff and merge, provides a content-aware, visual way to see and compare the differences between notebook files. Ipynb files are complex and the extension provides a UI similar to the diffs and merges one sees in GitHub. This extension provides an intuitive solution and interface to the problems discussed above when working with Jupyter notebook files.

- The [Resource Usage extension](https://github.com/jupyter-server/jupyter-resource-usage) provides a new right hand panel including information about CPU and memory usage. It also adds some information in the toolbar at the bottom of JupyterLab for quick reference.

- Built by the D. E. Shaw group, the aptly named [jupyterlab-execute-time](https://github.com/deshaw/jupyterlab-execute-time) extension displays execution time after each cell once its run. Below every cell a small gray rectangle displays the time of execution as well as the time it took to complete.

- The [Variable Inspector](https://github.com/jupyterlab-contrib/jupyterlab-variableInspector) extension is well-maintained and has a simple UI for checking out different variables and their properties. You can install the extension directly through the Extension Manager, and then right-click anywhere in JupyterLab to select the option “Open Variable Inspector.” NOTE: you may need to relaunch JupyterLab after installation. However, if you’re coming from a background in R using RStudio, or another similar IDE, the Variable Inspector is a great and familiar addition to JupyterLab.

- Run by a fundamental open-source community, the matplotlib extension or [ipympl](https://matplotlib.org/ipympl/) allows you to create interactive widgets of matplotlib charts and graphs within JupyterLab. This way, you can experience matplotlib in a whole new way, enabling panning and zooming, all within the JupyterLab interface.

- Another popular plotting library, [plotly](https://github.com/plotly/plotly.py), also has created a JupyterLab support that allows for greater interactivity within JupyterLab. You can autoscale, pan, highlight certain sections, and more. Given that a huge draw of plotly graphs are their interactivity, it’s great to be able to maximize it while in JupyterLab.

- The [JupyterLab Code Formatter](https://github.com/ryantam626/jupyterlab_code_formatter), once installed, is available as a button in the toolbar. It will provide pop-ups regarding any cells it has trouble parsing and will standardize things like spacing and line breaks.

Source: https://www.einblick.ai/blog/jupyterlab-extensions/#7.-jupyter-resource-usage
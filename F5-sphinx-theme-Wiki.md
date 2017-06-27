# Usage

The f5-sphinx-theme is intended for use by projects under development in either the [F5 Networks](https://github.com/f5networks) or [F5 DevCentral](https://github.com/f5devcentral) GitHub orgs. 

There are a number of helpful extensions and tools built in that improve the look and feel of documentation using the f5-sphinx-theme.

- Support for Font Awesome icons (and other awesome things) from [sphinxjp-themes-basicstrap](https://pythonhosted.org/sphinxjp.themes.basicstrap/design.html#font-icon). These can be added anywhere in rST docs using 
  ```
  :fonticon:`fa fa-<icon_name>`
  ```
- Support for additional table formatting options from the [Cloud Sphinx theme](https://cloud-sptheme.readthedocs.io/en/latest/lib/cloud_sptheme.ext.table_styling.html).

- Special admonition for TMSH commands:
  ```
  .. admonition:: TMSH

     tmsh show sys hardware
  ```
- Special admonition for "to-dos":
  ```
  .. todo:: 

     Something that you need to do
  ``` 


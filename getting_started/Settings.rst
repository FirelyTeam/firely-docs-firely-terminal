.. _settings:

Settings and config.json
========================

Firely Terminal keeps your settings per user, for all projects on your computer. Use the commands
below to change them. Run a command without a value to see the current setting.

.. list-table::
   :header-rows: 1
   :widths: 35 40 25

   * - Setting
     - Command
     - Default
   * - Default FHIR version
     - ``fhir spec <version>``
     - R4
   * - Package server
     - ``fhir source <url>``
     - packages.simplifier.net
   * - Amount of output
     - ``fhir logging <level>``
     - Normal
   * - Colors in the output
     - ``fhir logging --colors``
     - Monochrome
   * - Default for ``fhir inflate``
     - ``fhir config inflate <value>``
     - Snapshots
   * - Snapshot regeneration
     - ``fhir config regenerate on|off``
     - off
   * - Validator engine
     - ``fhir config validate <flavor>``
     - Firely

The settings are saved in a file called ``config.json``:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - System
     - Location
   * - Windows
     - ``%LOCALAPPDATA%\Torinox\config.json``
   * - macOS
     - ``~/Library/Application Support/Torinox/config.json``
   * - Linux
     - ``~/.local/share/Torinox/config.json``

The file is created the first time you change a setting or log in. FHIR servers that you add with
``fhir server add``, including their headers, are stored next to it in ``server-entries.json``.

.. warning::

   ``config.json`` also contains your Simplifier login tokens, and ``server-entries.json`` can contain
   passwords or tokens for your servers. Do not share these files or add them to source control.

We recommend that you do not edit ``config.json`` by hand. If the file is not valid JSON, no
``fhir`` command that reads it will work. To go back to the default settings, delete ``config.json``.
You then need to log in to Simplifier again.

The package feed is not stored here. It is a setting per project, see :doc:`../package_management/Private-Package-Feeds`.

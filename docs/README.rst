.. _readme:

firefox-browser-formula
=======================

A SaltStack formula designed to facilitate the installation of the Firefox browser onto select host-types. As of this writing, supported hosts types only include RPM-based Linux distributions (RHEL and clones/work-alikes) and Windows-based systems (only specifically exercised on Server 2022 with CI-testing of Server 2019, 2022, and 2025).

.. contents:: **Table of Contents**
    :depth: 1

General notes
-------------

See the full `SaltStack-Formulas’ Documentation <https://salt-formulas.readthedocs.io/en/latest/>`_.

This formula is intended to be used as part of a larger, `SaltStack <https://docs.saltproject.io>`_-based configuration-automation framework (such as `Watchmaker <https://watchmaker.readthedocs.io/>`_).

If you need (non-default) configuration, please refer to:

- `how to configure the formula with map.jinja <map.jinja.rst>`_
- the ``pillar.example`` file
- the `Pillar`_ section

Pillar
------

On Windows, set ``installer_uri_win`` under ``firefox-browser:lookup`` to download a specific Firefox installer. See ``pillar.example``. If it is not set, the formula downloads the latest release from the URL in ``pkg:install_uri``.

Available states
----------------

.. contents::
    :local:

``firefox-browser``
^^^^^^^^^^^^^^^^^^^

*Meta-state (This is a state that includes other states)*.

This installs the Firefox browser. It includes ``firefox-browser.package``.

``firefox-browser.package``
^^^^^^^^^^^^^^^^^^^^^^^^^^^

This state installs the Firefox browser. On Linux, it installs the package. On Windows, it downloads the installer and runs it silently.

``firefox-browser.clean``
^^^^^^^^^^^^^^^^^^^^^^^^^

*Meta-state (This is a state that includes other states)*.

This state undoes what the ``firefox-browser`` meta-state did. It includes ``firefox-browser.package.clean``.

``firefox-browser.package.clean``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This state removes the Firefox package on Linux. On Windows, it runs the uninstaller and removes the install directory and registry keys.

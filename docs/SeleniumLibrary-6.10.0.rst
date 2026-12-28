======================
SeleniumLibrary 6.10.0
======================


.. default-role:: code


SeleniumLibrary_ is a web testing library for `Robot Framework`_ that utilizes
the Selenium_ tool internally. SeleniumLibrary 6.10.0 is a new release with
some bug fixes.

If you have pip_ installed, just run

::

   pip install --upgrade robotframework-seleniumlibrary

to install the latest available release or use

::

   pip install robotframework-seleniumlibrary==6.10.0

to install exactly this version. Alternatively you can download the source
distribution from PyPI_ and install it manually.

SeleniumLibrary 6.10.0 was released on Monday December 28, 2026. SeleniumLibrary supports
Python 3.11 through 3.15, Selenium 4.44.0 through 4.52.0 and
Robot Framework 6.1.1 and 7.5.1.

.. _Robot Framework: http://robotframework.org
.. _SeleniumLibrary: https://github.com/robotframework/SeleniumLibrary
.. _Selenium: http://seleniumhq.org
.. _pip: http://pip-installer.org
.. _PyPI: https://pypi.python.org/pypi/robotframework-seleniumlibrary
.. _issue tracker: https://github.com/robotframework/SeleniumLibrary/issues?q=milestone%3Av6.10.0


.. contents::
   :depth: 2
   :local:

Most important enhancements
===========================

- "Table Footer Should Contain" should take into account <th> elements (`#1436`_)
  A footer can have <th> in addition to <tr> and this fix allows for those columns.
- Fix cross-frame drag-and-drop tests in headless Chrome (`#2001`_)
- Bumped minimum RF requirement to 6.1.1 within the install requirements (`#1995`_)

Acknowledgements
================

I want to thank to following people who helped get out this release

- [René Rohner](https://github.com/Snooz82) for spotting that older RF versions (`#1995`_)
- [Vamsi Punnam](https://github.com/b-vamsipunnam) for providing the fix to the cross-frame drag-and-drop tests in headless Chrome (`#2001`_)
- [Slava Semushin](https://github.com/php-coder) for reporting and Vamsi for fixing the Table Footer Should Contain"
  should take into account <th> elements issue (`#1436`_)
- [Haziz Cisse](github.com/HazizCISSE) for fixing the translation template init documentation issue(`#2004`_)

Full list of fixes and enhancements
===================================

.. list-table::
    :header-rows: 1

    * - ID
      - Type
      - Priority
      - Summary
    * - `#1995`_
      - enhancement
      - critical
      - Bumped minimum RF requirement to 6.1.1
    * - `#2001`_
      - bug
      - high
      - Fix cross-frame drag-and-drop tests in headless Chrome
    * - `#2003`_
      - bug
      - high
      - Updated and corrected acceptance tests
    * - `#1436`_
      - enhancement
      - high
      - "Table Footer Should Contain" should take into account <th> elements
    * - `#2004`_
      - bug
      - medium
      - Fix translation template init documentation
    * - `#2002`_
      - ---
      - ---
      - Latest versions nov2026

Altogether 6 issues. View on the `issue tracker <https://github.com/robotframework/SeleniumLibrary/issues?q=milestone%3Av6.10.0>`__.

.. _#1995: https://github.com/robotframework/SeleniumLibrary/issues/1995
.. _#2001: https://github.com/robotframework/SeleniumLibrary/issues/2001
.. _#2003: https://github.com/robotframework/SeleniumLibrary/issues/2003
.. _#1436: https://github.com/robotframework/SeleniumLibrary/issues/1436
.. _#2004: https://github.com/robotframework/SeleniumLibrary/issues/2004
.. _#2002: https://github.com/robotframework/SeleniumLibrary/issues/2002

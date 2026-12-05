Exceptions in virtual methods
=============================

.. versionadded:: 1.1

.. note::

    ``PySide6 6.5.2+`` automatically captures exceptions that happen during the Qt event loop and
    re-raises them when control is moved back to Python, so the functionality described here
    does not work with ``PySide6`` (nor is necessary).

It is common in Qt programming to override virtual C++ methods to customize
behavior, like listening for mouse events, implement drawing routines, etc.

Fortunately, all Python bindings for Qt support overriding these virtual methods
naturally in your Python code:

.. code-block:: python

    class MyWidget(QWidget):
        # mouseReleaseEvent
        def mouseReleaseEvent(self, ev):
            print(f"mouse released at: {ev.pos()}")

In ``PyQt5`` and ``PyQt6``, exceptions in virtual methods will by default call
abort(), which will crash the interpreter. All other Qt wrappers will print the
exception stacktrace and return a default value back to C++/Qt (if a return
value is required).

This might be surprising for Python users which are used to exceptions
being raised at the calling point: For example, the following code will just
print a stack trace without raising any exception:

.. code-block:: python

    class MyWidget(QWidget):
        def mouseReleaseEvent(self, ev):
            raise RuntimeError("unexpected error")


    w = MyWidget()
    QTest.mouseClick(w, QtCore.Qt.LeftButton)


To make testing Qt code less surprising, ``pytest-qt`` automatically
installs an exception hook which captures errors and fails tests when exceptions
are raised inside virtual methods, like this::

    E           Failed: Qt exceptions in virtual methods:
    E           ________________________________________________________________________________
    E             File "x:\pytest-qt\pytestqt\_tests\test_exceptions.py", line 14, in event
    E               raise RuntimeError('unexpected error')
    E
    E           RuntimeError: unexpected error


Disabling the automatic exception hook
--------------------------------------

You can disable the automatic exception hook on individual tests by using a
``qt_no_exception_capture`` marker:

.. code-block:: python

    @pytest.mark.qt_no_exception_capture
    def test_buttons(qtbot):
        ...

Or even disable it for your entire project in your ``pytest.ini`` file:

.. code-block:: ini

    [pytest]
    qt_no_exception_capture = true

This might be desirable if you plan to install a custom exception hook.

The ini option is parsed as a boolean by pytest, so it accepts values such as
``true``/``false``, ``1``/``0``, ``yes``/``no`` and ``on``/``off``:
``qt_no_exception_capture = false`` or ``qt_no_exception_capture = 0`` keeps the
exception hook enabled. Any other value, including an empty one, is rejected as an
error.

.. versionchanged:: 4.6

    The ``qt_no_exception_capture`` ini option is now parsed as a boolean.
    Previously any non-empty value, including ``0`` and ``false``, disabled
    exception capture.

Overriding the ini setting for individual tests
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``qt_no_exception_capture`` marker always takes precedence over the ini option.
It also accepts an optional boolean argument: ``qt_no_exception_capture(True)``
disables capture (the same as using the marker without arguments), and
``qt_no_exception_capture(False)`` enables it. When the marker is applied at several
levels (module, class, function), the one closest to the test wins.

The argument must be a ``bool``: passing any other value (such as ``0`` or
``"false"``), more than one argument, or keyword arguments raises a
``pytest.UsageError``.

For example, you can disable exception capture for the entire project and
re-enable it only for a few specific tests:

.. code-block:: ini

    [pytest]
    qt_no_exception_capture = true

.. code-block:: python

    @pytest.mark.qt_no_exception_capture(False)
    def test_buttons(qtbot):
        # Exceptions in virtual methods fail this test, even though
        # capture is disabled in the ini file.
        ...

.. versionadded:: 4.6

    The ``qt_no_exception_capture`` marker now accepts a boolean argument.


.. note::

    Starting with ``PyQt5.5``, exceptions raised during virtual methods will
    actually trigger an ``abort()``, crashing the Python interpreter. For this
    reason, disabling exception capture in ``PyQt5.5+`` and ``PyQt6`` is not
    recommended unless you install your own exception hook.

.. note::

    As explained in the note at the top of the page, ``PySide6 6.5.2+`` has its own
    exception capture mechanism, so disabling or enabling exception capture (with
    the ini option or the marker) has no effect when using this library.

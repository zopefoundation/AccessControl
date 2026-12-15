Change log
==========

For changes before version 3.0, see ``HISTORY.rst``.


7.10 (unreleased)
-----------------


7.9 (2026-12-15)
----------------

- Fix ``requestmethod`` and ``postonly`` making methods publishable.
  The ZPublisher only publishes methods that have a docstring, or that are
  marked with ``ZPublisher.zpublish``.  When the decorated method had no
  docstring, the decorators gave it the docstring ``"None"``, so it could be
  called through the web anyway.  Now such a method stays unpublishable.

  If you relied on calling such a method through the web, it now gives a
  404 Not Found.  Give it a docstring or mark it with ``@zpublish`` to make
  it publishable again.

- Keep the attributes of the method decorated by ``requestmethod`` or
  ``postonly``, like ``functools.wraps`` does.  The ``ZPublisher.zpublish``
  decorator now works in any order with these decorators.  Before, its mark
  was lost when ``@zpublish`` was applied before them.


7.8 (2026-11-10)
----------------

- Let the C ``SecurityManager`` take part in cyclic garbage collection.
  Its references to the security context, the policy and cached policy
  methods were invisible to the collector, so reference cycles through a
  security manager were never freed and leaked everything reachable from
  them, for example whole ZODB connection caches.
  (`#177 <https://github.com/zopefoundation/AccessControl/issues/177>`_)


7.7 (2026-11-03)
----------------

- Add ``guarded_bytes`` which passes an iterable argument through
  ``guarded_iter``. RestrictedPython 8.6 removes the unguarded ``bytes`` from
  ``safe_builtins``.
  (`RestrictedPython#337 <https://github.com/zopefoundation/RestrictedPython/pull/337>`_)

- Add ``guarded_sorted`` and ``guarded_tuple`` which pass their argument
  through ``guarded_iter``. RestrictedPython 8.6 removes the unguarded
  ``sorted`` and ``tuple`` from ``safe_builtins``. Both keep accepting
  generators, as their items come from an already guarded iteration.
  (`RestrictedPython#337 <https://github.com/zopefoundation/RestrictedPython/pull/337>`_)


7.6 (2026-10-30)
----------------

- Add ``freeze_security_declarations``.  Call it once all code has been
  loaded, for example when Zope has started.  Afterwards, any change to
  module security declarations, for example with ``allow_module`` or
  ``ModuleSecurityInfo``, raises ``Forbidden``.  The same is true for
  ``allow_class``, ``allow_type`` and other changes to
  ``ContainerAssertions``.  Dangerous modules like ``os``, ``subprocess``,
  ``AccessControl`` itself, and third-party network libraries like
  ``requests`` and ``httpx``, that are
  fully accessible from restricted code, for example with ``allow_module``,
  are logged as a warning.  Pass ``dangerous_modules`` to change which
  modules are dangerous.  Calling it a second time does nothing.  Call
  ``check_dangerous_modules`` to check other modules, also after the freeze.

- Remove module security declaration for ``sets``.
  This module only existed in Python 2.

- Add additional safeguards to ``SecurityInfo.allow_class`` / ``allow_module``
  and ``SimpleObjectPolicies.allow_type`` to prevent use from untrusted code.

- Add support for Python 3.15.

- Drop support for Python 3.10.


7.5 (2026-08-20)
----------------

- Add final support for Python 3.15.

- Switch to PyPI Trusted Publishing.


7.4 (2026-07-13)
----------------

- Prevent information disclosure through the ``format`` and ``format_map``
  methods of ``str`` subclasses: the guards which route these methods to the
  safe formatter only covered ``str`` itself, so a subclass instance could be
  used to read otherwise inaccessible objects via attribute access and
  subscription in a format string
  (fixes `GHSA-pq59-9fq7-m886
  <https://github.com/zopefoundation/AccessControl/security/advisories/GHSA-pq59-9fq7-m886>`_,
  CVE-2026-77401).

- Fix a parity defect between the Python and C implementations of
  ``guarded_getattr``: the pure-Python implementation keyed the container
  assertion on ``type(value.__self__)`` instead of ``type(inst)``, so under
  ``PURE_PYTHON`` a bound method of an allow-listed simple type (e.g.
  ``tuple``/``bytes``/``range``) was returned without calling ``validate()``.
  The Python implementation now keys on ``type(inst)``, matching the C
  implementation, and a regression test guards the behaviour.

- Add preliminary support for Python 3.15 as of 3.15b1.

- Add support for automatically building and publishing Windows/ARM64 wheels.

- Add support for automatically building and publishing source distributions.


7.3 (2025-11-16)
----------------

- Move all supported package metadata into ``pyproject.toml``.

- Add support for Python 3.14.

- Drop support for Python 3.8 and 3.9.


7.2 (2024-11-03)
----------------

- Prevent untrusted access to ``AccessControl.userfolder.UserFolder.data``
  (fixes `GHSA-g5vw-3h65-2q3v <https://github.com/zopefoundation/AccessControl/security/advisories/GHSA-g5vw-3h65-2q3v>`_).


7.1 (2024-10-10)
----------------

- Add final support for Python 3.13.

- Respect ``PURE_PYTHON`` environment variable set to ``0`` when running tests.

- Let the roles access in ``rolesForPermissionOn`` interpret ``AttributeError``
  and ``Unauthorized`` as "no roles definition for this permission at this
  object" and report any other exception (for the Python and C implementation).
  We have to treat ``Unauthorized`` like ``AttributeError`` to support
  ``Shared.DC.Scripts.Bindings.UnauthorizedBinding`` which raises
  ``Unauthorized`` for any access.


7.0 (2024-05-30)
----------------

- Add preliminary support for Python 3.13 as of 3.13b1.

- Remove support for Python 3.7.

- Build Windows wheels on GHA.

- Make dict views (`.keys()`, `.items()` and `.values()`) behave like their
  unrestricted versions.
  (`#147 <https://github.com/zopefoundation/AccessControl/pull/147>`_)

- Make `.items()` validate each keys and values, like `.keys()` and
  `.values()` do.

- Fix build errors on recent macOS versions.


6.3 (2023-11-20)
----------------

- Add support for Python 3.12.


6.2 (2023-09-04)
----------------

- Fix information disclosure through ``str.format_map``.
  (CVE-2023-41050)


6.1 (2023-05-22)
----------------
- Update C header files for ``ExtensionClass`` and ``Acquisition``
  from the original packages where needed.
  (`#140 <https://github.com/zopefoundation/AccessControl/issues/140>`_)

- Add preliminary support for Python 3.12a5.


6.0 (2023-01-12)
----------------

- Build Linux binary wheels for Python 3.11

- Drop support for Python 2.7, 3.5, 3.6.


5.7 (2022-11-17)
----------------

- Add support for building arm64 wheels on macOS.


5.6 (2022-11-03)
----------------

- Add support for final Python 3.11 release.


5.5 (2022-10-10)
----------------

- Switch from ``-Ofast`` to ``-O3`` when compiling code for Linux wheels.
  (`#133 <https://github.com/zopefoundation/AccessControl/pull/133>`_)

- Add support for Python 3.11 (as of 3.11.0rc2).


5.4 (2022-08-26)
----------------

- Add support for Python 3.11 (as of 3.11.0b5).

- Support ``default`` argument in ``next`` built-in function.
  (`#131 <https://github.com/zopefoundation/AccessControl/pull/131>`_)


5.3.1 (2022-03-29)
------------------

- Prevent race condition in guarded_import
  (`#123 <https://github.com/zopefoundation/AccessControl/issues/123>`_)


5.3 (2022-02-25)
----------------

- Provide ``AccessControl.get_safe_globals`` to facilitate safe use.

- Honor ``PURE_PYTHON`` environment variable to enable python implementation
  during runtime.

- Add support for Python 3.10.


5.2 (2021-07-30)
----------------

- Fix Appveyor configuration so tests can run and wheels build.


5.1 (2021-07-30)
----------------
NOTE: This release has been yanked from PyPI due to wheel build issues.

- Fix a remote code execution issue by preventing access to
  ``string.Formatter`` from restricted code.


5.0 (2020-10-07)
----------------

- Add support for Python 3.9.

- Remove deprecated classes and functions in
  (see `#32 <https://github.com/zopefoundation/AccessControl/issues/32>`_):

  + ``AccessControl/DTML.py``
  + ``AccessControl/Owned.py``
  + ``AccessControl/Role.py``
  + ``AccessControl/Permissions.py``

- Add deprecation warnings for BBB imports in:

  + ``AccessControl/AuthEncoding.py``
  + ``AccessControl/Owned.py``
  + ``AccessControl/Role.py``
  + ``AccessControl/User.py``

- Although this version might run on Zope 4, it is no longer supported because
  of the dropped deprecation warnings.


4.2 (2020-04-20)
----------------

- Add missing permission ``Manage WebDAV Locks``

- Fix regression for BBB import of ```users.UnrestrictedUser``
  (`#94 <https://github.com/zopefoundation/AccessControl/issues/94>`_)

- Add a check if database is present in ``.owner.ownerInfo``.
  (`#91 <https://github.com/zopefoundation/AccessControl/issues/91>`_).


4.1 (2019-09-02)
----------------

- Python 3: Allow iteration over the result of ``dict.{keys,values,items}``
  (`#89 <https://github.com/zopefoundation/AccessControl/issues/89>`_).


4.0 (2019-05-08)
----------------

Changes since 3.0.12:

- Add support for Python 3.5, 3.6, 3.7 and 3.8.

- Restore simple access to bytes methods in Python 3
  (`#83 <https://github.com/zopefoundation/AccessControl/issues/83>`_)

- Clarify deprecation warnings for several BBB shims.
  (`#32 <https://github.com/zopefoundation/AccessControl/issues/32>`_)

- Add a test to prove that a user folder flag cannot be acquired elsewhere.
  (`#7 <https://github.com/zopefoundation/AccessControl/issues/7>`_)

- Tighten basic auth string handling in ``BasicUserFolder.identify``
  (`#56 <https://github.com/zopefoundation/AccessControl/issues/56>`_)

- Prevent the Zope 4 ZMI from showing an add dialog for the user folder.
  (`#82 <https://github.com/zopefoundation/AccessControl/issues/82>`_)

- Fix order of roles returned by
  ``AccessControl.rolemanager.RoleManager.userdefined_roles``.

- Add configuration for `zodbupdate`.

- Add ``TaintedBytes`` besides ``TaintedString`` in ``AccessControl.tainted``.
  (`#57 <https://github.com/zopefoundation/AccessControl/issues/57>`_)

- Security fix: In ``str.format``, check the security for attributes that are
  accessed. (Ported from 2.13).

- Port ``override_container`` context manager here from 2.13.

- Add AppVeyor configuration to automate building Windows eggs.

- Fix for compilers that only support C89 syntax (e.g. on Windows).

- Sanitize and test `RoleManager` role handling.

- Depend on RestrictedPython >= 4.0.

- #16: Fixed permission handling by avoiding column and row numbers as
  identifiers for permissions and roles.

- Extract ``.AuthEncoding`` to its own package for reuse.

- Declare missing dependency on BTrees.

- Drop `Record` dependency, which now does its own security declaration.

- Remove leftovers from history support dropped in Zope.

- Remove duplicate guard against * imports.
  (`#60 <https://github.com/zopefoundation/AccessControl/issues/60>`_)


3.0.12 (2015-12-21)
-------------------

- Avoid acquiring ``access`` from module wrapped by
  ``SecurityInfo._ModuleSecurityInfo``.  See:
  https://github.com/zopefoundation/AccessControl/issues/12


3.0.11 (2014-11-02)
-------------------

- Harden test fix for machines that do not define `localhost`.


3.0.10 (2014-11-02)
-------------------

- Test fix for machines that do not define `localhost`.


3.0.9 (2014-08-08)
------------------

- GitHub #6: Do not pass SecurityInfo instance itself to declarePublic/declarePrivate
  when using the public/private decorator. This fixes ``Conflicting security declarations``
  warnings on Zope startup.

- LP #1248529: Leave existing security manager in place inside
  ``RoleManager.manage_getUserRolesAndPermissions``.


3.0.8 (2013-07-16)
------------------

- LP #1169923:  ensure initialization of shared ``ImplPython`` state
  (used by ``ImplC``) when using the "C" security policy.  Thanks to
  Arnaud Fontaine for the patch.


3.0.7 (2013-05-14)
------------------

- Remove long-deprecated 'Shared' roles support (pre-dates Zope, never
  used by Zope itself)

- Prevent infinite loop when looking up local roles in an acquisition chain
  with cycles.


3.0.6 (2012-10-31)
------------------

- LP #1071067: Use a stronger random number generator and a constant time
  comparison function.


3.0.5 (2012-10-21)
------------------

- LP #966101: Recognize special `zope2.Private` permission in ZCML
  role directive.


3.0.4 (2012-09-09)
------------------

- LP #1047318: Tighten import restrictions for restricted code.


3.0.3 (2012-08-23)
------------------

- Fix a bug in ZopeSecurityPolicy.py. Global variable `rolesForPermissionOn`
  could be overridden if `__role__` had custom rolesForPermissionOn.


3.0.2 (2012-06-22)
------------------

- Add Anonymous as a default role for Public permission.


3.0.1 (2012-05-24)
------------------

- Fix tests under Python 2.6.


3.0 (2012-05-12)
----------------

- Added decorators for public, private and protected security declarations.

- Update tests to take advantage of automatic test suite discovery.

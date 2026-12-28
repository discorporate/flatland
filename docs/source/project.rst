The Flatland Project
====================


License
-------

Copyright © The Flatland authors and contributors

Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.


Authors & Contributors
----------------------

.. include:: ../../AUTHORS


History
-------

Flatland is a Python implementation of techniques I've been using for form
and web data processing for ages, in many different languages.  It is an
immediate conceptual descendant and re-write of "springy", a closed-source
library used internally at Virtuous, Inc.  The Genshi filter support was
donated to the Flatland project by Virtuous.


Making a Release
----------------

* If the translations were changed, run ``make compile-messages`` and commit the
  ``*.mo`` files.
* Update ``CHANGES`` and commit it to the master branch.
* Create a signed, annotated tag and push it::

    git tag -s 1.2.3 -m "release 1.2.3"
    git push upstream 1.2.3

The rest is automated, see ``.github/workflows/ci.yml`` and ``release.yml``:

* The tests are run for the tagged commit.
* The sdist and the wheel are built, checked and attested, and a **draft** GitHub
  release is created with them.
* The upload to PyPI waits for a maintainer's approval. Check the packages in the
  draft release before approving, the upload can not be undone.

Finally, review the notes of the draft release and publish it.

If something fails before the upload to PyPI, delete the draft release and the
tag, fix the problem and create the tag again.

The provenance of a package can be verified with::

    gh attestation verify --repo discorporate/flatland flatland-1.2.3.tar.gz


Documentation Todo List
-----------------------

.. todolist::

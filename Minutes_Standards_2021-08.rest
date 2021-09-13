.. _standards-call-2021-08:

======================
Standards Call 2021-08
======================

------
Agenda
------

*  Continue discussion on WG products from `Call 2021-07`_.
*  Continue discussion regarding Travis (`#484`_) from `Call 2021-06`_.
*  Continue discussion on single-cell representation (`#409`_). Comments
   since the last call `start here`_.
*  JSON vs. YAML: We are using both formats for similar tasks. Can we
   formalize our expectations whether one or both MUST/SHOULD/MAY (NOT)
   be provided or accepted by tools?
*  A growing number of tools is "AIRR compliant". Is this only support
   for ``Rearrangement`` or also for ``Repertoire``?
*  Current status of the discussion on ``Germline``/``Genotype``
   representation in the Schema (`#530`_).


-------
Minutes
-------

Meta
====

*  Date: Mon, 2021-08-09 18:00 UTC
*  Present:
*  Regrets:


Topics
======

* Review AIRR Glossary of terms and comment. See:

  1. https://zenodo.org/record/5095381#.YT6UCp5Kjyo
  2. https://docs.airr-community.org/en/stable/appendix/terms.html

* We will attempt to reduce the runtime of Travis CI test first, then test GitHub Actions if that is insufficient.

* `#409`

  1. We can use `sample_processessing_id` for the library identifier.
  2. We're good to proceed to experimental schema definition with these rules.
  3. Discussion of `CellPropertyVector`.

* Discussion of whether YAML or JSON should be the default for Repertoire and other non-TSV schema. To be continued...

* September meeting we be moved off-cycle, 1 week later, to accommodate the US labor day holiday.

.. ======================================================================
.. == Unlisted Links to AIRR Standards Github issues and pull requests ==
.. ======================================================================

.. _`Call 2021-07`: https://github.com/airr-community/airr-standards/wiki/Minutes_Standards_2021-07
.. _`#484`: https://github.com/airr-community/airr-standards/issues/484
.. _`Call 2021-06`: https://github.com/airr-community/airr-standards/wiki/Minutes_Standards_2021-06
.. _`#409`: https://github.com/airr-community/airr-standards/issues/409
.. _`start here`: https://github.com/airr-community/airr-standards/issues/409#issuecomment-893789702
.. _`#530`: https://github.com/airr-community/airr-standards/issues/530

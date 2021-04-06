----------------------
Standards Call 2021-01
----------------------

Meta
====

*  Date: Mon, 2021-01-11 18:00 UTC
*  Present: ...


Topics
======

*  Welcome Katharina Imkeller, Kira Neller, Nicole Knoetze, and Ulrik
   Stervbo!
*  We will setup a new mailing list opt-in for GDPR compliance and
   cleanup of the mailing list post-merger. We will drop everyone from
   the airr-standards mailing list and have people re-enroll, notifying
   the airr-standards and airr-datarep lists. The airr-datarep list will
   be disabled after the switch.
*  We will move formal minutes to GitHub. MiniStd minutes are [here](https://github.com/airr-community/airr-standards/blob/ministd_minutes/docs/standards/minutes_ministd.rst).
*  @schristley will setup a subgroup to knuckle down and make progress
   on DataProcessing.
*  The ComRepo manuscript will be separate from the Standards manuscript
   and focus on a user view of the AIRR Data Commons.
*  The Standards manuscript will combine the single-cell extension to
   MiAIRR alongside the other standards changes since v1.3 into a
   unified standards paper. This will require a rewrite. We will get
   agreement on the scope in the next call and tie the manuscript to
   v2.0.
*  OpenAPI V3 may break backwards compatibility. Proposed that we
   maintain V2 and V3 in separate files, with AIRR Standards v1.4
   introducing OpenAPI V3, AIRR Standards v2.0 deprecating OpenAPI V2,
   then maintain both for a while (until AIRR Standards v3.0?).
*  We should focus on the work we have this year over new areas. The
   "new stuff" exceptions being hammering out [DataProcessing](https://github.com/airr-community/airr-standards/projects/8), [Repertoire Grouping](https://github.com/airr-community/airr-standards/projects/10), and [Manifest](https://github.com/airr-community/airr-standards/projects/11).
*  Some discussion on [identifiers](https://github.com/airr-community/airr-standards/projects/13); how to structure to source identifiers (repository, repertoire, etc) and when/if to use an official PID format.
*  Think of v1.4 as v1.3 wishlist and push the v1.4 release out as soon as we can.
*  We should tag issues/PRs with appropriate milestones and projects.
*  Ask the Comms group if they can help with outreach.


----------------------
Standards Call 2021-02
----------------------

Meta
====

*  Date: Mon, 2021-02-08
*  Present: ...


Topics
======

*  Previous Minutes: `Standards Call 2021-01`_
*  There will be a follow-up/confirmation email for the mail list swap.
*  We went through the outline for the manuscript and nailed down the
   topics to include. The target timeline for a completed manuscript is
   end of 2021.  The outline can has been shared via email.
*  We decided to anoint czars for each active project/topic. The intent
   being to reduce the collective workload of tracking issues/progress,
   and focus on smaller teams that tackle specific topics.

The project czar volunteers are:

1. [ADC API](https://github.com/airr-community/airr-standards/projects/3)  - `@bcorrie`_
2. [Germlines](https://github.com/airr-community/airr-standards/projects/14) - `@bcorrie`_
3. [Identifiers](https://github.com/airr-community/airr-standards/projects/13) - `@bcorrie`_
4. [Single Cell](https://github.com/airr-community/airr-standards/projects/2) - @bussec
5. [Receptors](https://github.com/airr-community/airr-standards/projects/9) - @bussec
6. [Data Processing](https://github.com/airr-community/airr-standards/projects/8) - @schristley
7. [Python Package](https://github.com/airr-community/airr-standards/projects/6) - @schristley, @franasa
8. [R Package](https://github.com/airr-community/airr-standards/projects/5) - @ssnn-airr, @imkeller, @ustervbo
9. [Manifest](https://github.com/airr-community/airr-standards/projects/11) - @scharch
10. [Lineage](https://github.com/airr-community/airr-standards/projects/1) - @scharch
11. [Rearrangement](https://github.com/airr-community/airr-standards/projects/7) - @javh
12. [Documentation](https://github.com/airr-community/airr-standards/projects/4) - @javh
13. [Repertoire Grouping](https://github.com/airr-community/airr-standards/projects/10) - TBD
14. [Ontologies](https://github.com/airr-community/airr-standards/projects/12) - @lgcowell, @bussec

First order of business is to claim open issues by assigning them to the correct project(s).


----------------------
Standards Call 2021-03
----------------------

Meta
====

*  Date: Mon, 2021-03-08
*  Present: ...


Topics
======

*  We reviewed [project](https://github.com/airr-community/airr-standards/projects) status, particularly open pull requests.
*  Status updates and action items are posted in the individual issues
   and PRs.
*  Project leads please edit the Description for your projects so that
   they include your GitHub handles, to facilitate targeted pestering.
*  Gur Yaari is setting up a meeting to discuss preprocessing of
   AIRR-seq data - could be a good opportunity to discuss
   DataProcessing.
*  Some discussion on the relationship of the ADC API to schema objects.
   We need to work through the details of cross-references for queries.

.. _`@bcorrie`: https://github.com/bcorrie

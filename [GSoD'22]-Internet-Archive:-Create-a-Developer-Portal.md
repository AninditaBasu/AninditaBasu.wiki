# ToC

-  [The project](#the-project)
   -  [Scope](#scope)
   -  [Success metrics](#success-metrics)
-  [The work](#the-work)
   -  [MRs](#mrs)
   -  [Tools](#tools)
   -  [Summary of work done](#summary-of-work-done)
   -  [Results](#results)
   -  [Metrics](#metrics)

## The project

Details are [here](https://docs.google.com/document/d/1ToZ2OzxHOyQtXB7IpvVHM2bJw0wed6iwvEwCBgAtJGQ/edit?usp=sharing). Excerpts:

### Scope

> Create a new developer portal page, located at `archive.org/developers`, `developer.archive.org`, or someplace similar. It should present a friendly landing page for developers, providing guidance to where the developer should head to get their needs met, whether it be to a tutorial or one of the existing API references.
>
> In addition, make the existing API documentation more consistent, by auditing the existing API documentation, migrating it to a common platform, and improving it.

### Success metrics

-  Increase by, say, 10% in page views for all APIs. Page metrics, like the documentation pages themselves, are scattered across different platforms. Once consolidated, it should be straightforward to generate total metrics.
-  Increase in page activity on the new welcome page. About 1k page views per day.
-  Decrease in the volume of service inquiries to Patron Services vis-a-vis APIs, Python library, and command-line tool.

## The work

### MRs

The files reside on a hosted GitLab instance, so the MRs can't be viewed unless you're added to the list, but here are the links: 
-  https://git.archive.org/ia/apidocs/-/merge_requests/27
-  https://git.archive.org/ia/apidocs/-/merge_requests/33
-  https://git.archive.org/ia/apidocs/-/merge_requests/34

### Tools

Sphinx, ReStructured Text, Markdown, GitLab, Swagger UI, Python

### Summary of work done

-  Merged the following 3 sites into one coherent, consistent developer experience: archive.org/services/docs/api/, https://archive.readme.io/docs, and openlibrary.org/developers/api. See the [new developer site](https://archive.org/developers).
-  Created a Quick start section for faster developer onboarding. See [Quick start](https://archive.org/developers/index-quickstart.html).
-  Wrote the JSON schemas for the 5 working APIs and exposed them as try-it-out sandboxes. See [Quick start with the APIs](https://archive.org/developers/quick-start-sandbox.html).
-  Wrote 5 tutorials to help developers get a sense of the resources available to them. See [Tutorials](https://archive.org/developers/index-tutorials.html).

### Results

#### [https://archive.org/services/docs/api/](https://archive.org/services/docs/api/)

| Before | After |
| --- | --- |
|![archive.org/services/docs/api/](https://github.com/AninditaBasu/AninditaBasu/blob/master/gsod/internetArchive/archive.org_services_docs_api_.png) | ![archive.org/services/docs/api/](https://github.com/AninditaBasu/AninditaBasu/blob/master/gsod/internetArchive/archive.org_services_docs_api_after.png) |

#### [https://archive.readme.io/docs](https://archive.readme.io/docs)

| Before | After |
| --- | --- |
|![archive.readme.io/docs](https://github.com/AninditaBasu/AninditaBasu/blob/master/gsod/internetArchive/archive.readme.io_docs.png) | All info audited and relevant info merged with the main site. Sandboxes created for APIs that are not deprecated. |

#### [https://openlibrary.org/developers/api](https://openlibrary.org/developers/api)

| Before | After |
| --- | --- |
| ![openlibrary.org/developers/api](https://github.com/AninditaBasu/AninditaBasu/blob/master/gsod/internetArchive/openlibrary.org_developers_api.png) | All info audited and relevant info merged with the main site. Sandboxes created for APIs that are not deprecated. |

### Metrics

Awaited

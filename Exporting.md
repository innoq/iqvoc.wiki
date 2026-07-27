iQvoc supports exporting SKOS vocabularies on the command line or directly via
the web interface (Dashboard > Export - requires administrator role).

## CLI

    rake iqvoc:export TYPE=<ttl|nt|xml> NAMESPACE='<URI>' [FILE=<path>] [ZIP=true]

iQvoc supports exporting RDF data as Turtle (`.ttl`), N-Triples (`.nt`) and
RDF/XML (`.xml`) serialisation. The export is written to `public/export` by
default.

For example, to export your current iQvoc database as N-Triples:

    rake iqvoc:export TYPE=nt NAMESPACE='http://hobbies.com#'

To export as a ZIP archive:

    rake iqvoc:export TYPE=nt NAMESPACE='http://hobbies.com#' ZIP=true

The output file will be named `iqvoc_dump-<timestamp>.nt.zip` and contain
`iqvoc_dump-<timestamp>.nt` as the archive entry.

To write the export to a specific path, use `FILE`. The value is used as-is,
so include the desired extension:

    rake iqvoc:export TYPE=nt NAMESPACE='http://hobbies.com#' FILE=/tmp/vocab.nt
    rake iqvoc:export TYPE=nt NAMESPACE='http://hobbies.com#' FILE=/tmp/vocab.nt ZIP=true

When `ZIP=true` is set and `FILE` does not end in `.zip`, the suffix is
appended automatically.

## Web interface

Open Dashboard > Export, select the RDF serialisation format, enter the
default namespace, optionally check **ZIP archive**, and click
**Request Export**. The export runs as a background job; reload the page to
check its status. Once finished, click **Download**.

**Note**: [Import data](Importing) must be in N-Triples format. Export your
data in N-Triples or use tools like [Raptor](http://librdf.org/raptor/) to
convert your data.

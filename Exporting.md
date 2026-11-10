iQvoc supports exporting SKOS vocabularies on the command line or directly via
the web interface (Dashboard > Export - requires administrator role).

## CLI

    rake iqvoc:export TYPE=<ttl|nt|xml> NAMESPACE='<URI>' [FILE=<path>] [ZIP=true]

iQvoc supports exporting RDF data as Turtle (`.ttl`), N-Triples (`.nt`) and
RDF/XML (`.xml`) serialisation. The export is written to `public/export` by
default.

For example, to export your current iQvoc database as N-Triples:

    rake iqvoc:export TYPE=nt NAMESPACE='http://hobbies.com/'

To export as a ZIP archive:

    rake iqvoc:export TYPE=nt NAMESPACE='http://hobbies.com/' ZIP=true

The output file will be named `<prefix>-<timestamp>.nt.zip` and contain
`<prefix>-<timestamp>.nt` as the archive entry. `<prefix>` is `iqvoc-data` in
iQvoc's own initializer and can be changed in `config/initializers/iqvoc.rb`:

    Iqvoc.export_file_prefix = 'my-thesaurus'

To keep a stable download URL while the file name carries the creation date,
use `LINK` to maintain a symlink pointing at the dump just written:

    rake iqvoc:export TYPE=nt NAMESPACE='http://hobbies.com/' ZIP=true \
      LINK=public/export/umthes-dump.nt.zip

    public/export/umthes-dump.nt.zip -> umthes-2026-09-09_03-15.nt.zip

The symlink is created under a temporary name and then renamed into place, so a
concurrent download never sees a missing file. Its target is relative, so the
link survives the export directory being moved. Because the archive entry is
derived from the real file name, the date is still visible after unpacking a
download made through the stable URL.

Note that the web server has to follow symlinks for this (the default in nginx;
Apache needs `Options FollowSymLinks`).

To write the export to a specific path, use `FILE`. The value is used as-is,
so include the desired extension:

    rake iqvoc:export TYPE=nt NAMESPACE='http://hobbies.com/' FILE=/tmp/vocab.nt
    rake iqvoc:export TYPE=nt NAMESPACE='http://hobbies.com/' FILE=/tmp/vocab.nt ZIP=true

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

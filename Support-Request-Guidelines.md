# Support-Request-Guidelines

## Known problems

Before submitting an issue, please make sure this isn't a known problem. Known problems are either already on my radar,
or there are problems preventing me from implementing a fix. Either way, submitting a bug report will do no good.

* **Duplicate keys**: In case you have ambiguous keys (both resolve to Smith2013 for example), drag and drop won't yield
  the same keys as export (which does disambiguate them). You will have to either:
  * Set an explicit cite key for at least one of them, or
  * Configure your generator to generate non-ambigous keys (see below)
* **You see the BBT translator listed twice**. If you see a duplicate translator for Better BibLaTeX, go to
  "preferences/advanced/files", reset translators and restart.
* **Odd characters after import**. Zotero doesn't seem to handle importing of non-utf8 files particularly gracefully. If
  you're coming from JabRef, please verify using file-database properties that your bibliography is saved in utf-8
  format before importing.

## Submitting an issue - please read carefully

My time is extremely limited for a number of very great reasons (you shall have to trust me on this). Because of this, I
cannot accept bug reports or support requests on anything but the latest version, currently at **0.5.14**.

If you submit an issue report,

* Please make *sure* you are on the latest version, currently **0.5.14**. Auto-update will usually take care of it.
* Please include *specifics* of what doesn't work. I use this plugin every day myself, so "it doesn't work" is trivially
  false. Please tell me what you expected and what you see happening, and the relevant difference between them.
* One problem/feature request, one issue.
* Do not hijack existing issues. You can chime in on existing issues if you're close to certain it is the same problem,
  otherwise, open a new issue. I rather have duplicate issues than issues I cannot close because they are in fact two or
  more issues.
* If your problem pertains to importing BibTeX files, you *must* put up a sample for me to reproduce the issue with.
  *Do not* paste the sample in the issue, as the issue tracker will format it into oblivioin. Instead, choose one of
  these two options:
  * Post an URL in the issue where I can download your sample, or
  * Put the sample in a [gist](https://gist.github.com/) and post the URL of the gist into the issue
* If your problem pertains to exporting BibTeX files, you *must* put up a sample for me to reproduce the issue with, in
  CSL-JSON format (Zotero can do CSL-JSON export). For making the sample available to me: see 'import issues' in the
  point directly above.
* If your problem pertains to BBT interfering with other plugins, and this interference has something to do with
  importing, you *must* include a sample file that triggers the issue. Don't just say "any file I import does" -- I need
  a *specific* file that does.

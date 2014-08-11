BBT offers you control over your citation keys.

# Set your own, fixed citation keys

You can fix the citation key for a reference by adding the text "bibtex: [your citekey]" (sans quotes) anywhere in the
"extra" field of the reference, or by using biblatexcitekey[my_key]. You can generate a fixed citation key by
selecting references, right-clicking, and selecting "Generate BibTeX key".

# Drag and drop/hotkey citations

You can drag and drop citations into your LaTeX editor, and it will add a proper \cite{citekey}. The actual command is
configurable by setting the config option in the BBT preferences (see below). Do not include the leading backslash. This
feature requires a one-time setup: go to zotero preferences, tab Export, under Default Output Format, select "LaTeX Citation".

If you want even more convenience (and you're on Windows), install [AutoHotKey](http://www.autohotkey.com/), modify the
[Zotero sample macro](https://raw.github.com/ZotPlus/zotero-better-bibtex/master/FastCite.ahk), and add it to your AutoHotKey.ahk. If you use this macro unmodified, when you select one or more entries in Zotero, it will copy them, bring TeXMaker to the forground, and paste your citation at the cursor. Caution: this macro does *not* check that you are in Zotero when you activate it, nor that TeXMaker is actually running.

# Find duplicate keys through integration with [Report Customizer](https://github.com/ZotPlus/zotero-report-customizer)

The plugin will generate BibTeX comments to show whether a key conflicts and with which entry. BBT integrates with
[Zotero: Report Customizer](https://github.com/ZotPlus/zotero-report-customizer) to display the BibTeX key plus any
conflicts between them in the zotero report.

# Configurable citekey generator

BBT also implements a new citekey generator for those entries that don't have one set explicitly; the formatter
follows the [JabRef key formatting syntax](http://jabref.sourceforge.net/help/LabelPatterns.php), with a twist; you can
set multiple patterns separated by a vertical bar, of which the first will be applied that yields a non-empty string. If
all return a empty string, a random key will be generated. Note that in addition to the 'special' fields listed JabRef
also allows all 'native' fields as key values; the plugin does the same but allows for *Zotero* native fields (case
sensitive!) not Bib(La)TeX native fields. The possible fields are:

|                      |                      |                      |                      |
| -------------------- | -------------------- | -------------------- | -------------------- |
| AbstractNote         | AccessDate           | ApplicationNumber    | Archive              |
| ArchiveLocation      | ArtworkMedium        | ArtworkSize          | Assignee             |
| Attachments          | AudioFileType        | AudioRecordingFormat | BillNumber           |
| BlogTitle            | BookTitle            | CallNumber           | CaseName             |
| Code                 | CodeNumber           | CodePages            | CodeVolume           |
| Committee            | Company              | ConferenceName       | Country              |
| Court                | Date                 | DateAdded            | DateDecided          |
| DateEnacted          | DateModified         | DictionaryTitle      | Distributor          |
| DocketNumber         | DocumentNumber       | DOI                  | Edition              |
| EncyclopediaTitle    | EpisodeNumber        | Extra                | FilingDate           |
| FirstPage            | ForumTitle           | Genre                | History              |
| Institution          | InterviewMedium      | ISBN                 | ISSN                 |
| Issue                | IssueDate            | IssuingAuthority     | ItemType             |
| JournalAbbreviation  | Label                | Language             | LegalStatus          |
| LegislativeBody      | LetterType           | LibraryCatalog       | ManuscriptType       |
| MapType              | Medium               | MeetingName          | Month                |
| NameOfAct            | Network              | Notes                | Number               |
| NumberOfVolumes      | NumPages             | Pages                | PatentNumber         |
| Place                | PostType             | PresentationType     | PriorityNumbers      |
| ProceedingsTitle     | ProgrammingLanguage  | ProgramTitle         | PublicationTitle     |
| PublicLawNumber      | Publisher            | References           | Related              |
| Reporter             | ReporterVolume       | ReportNumber         | ReportType           |
| Rights               | RunningTime          | Scale                | Section              |
| Series               | SeriesNumber         | SeriesTeXt           | SeriesTitle          |
| Session              | ShortTitle           | Source               | Studio               |
| Subject              | System               | Tags                 | ThesisType           |
| Title                | University           | Url                  | Version              |
| VideoRecordingFormat | Volume               | WebsiteTitle         | WebsiteType          |

## Advanced usage

BBT adds a few fields, flags and filter functions that JabRef (perhaps wisely) doesn't. These are:

### Functions

- **journal**: returns the journal *abbreviation* (I know, counterintuitive, but best mimics JabRef). If you want the
  full journal title, use **PublicationTitle**. **journal** returns the same as **JournalAbbreviation**, if set; if not
  set, and 'automatic journal abbreviation' is enabled in the BBT settings, will use the same abbreviation filter Zotero
  uses in the wordprocessor integration. You might want to use the *nopunct* filter (see below) on this.

### Flags

- **+initials** adds initials to any author name function. Specify using e.g. [auth+initials]

### Filters

- **nopunct**: removes punctuation
- **condense**: this replaces spaces in the value passed in. You can specify what to replace it with by adding it as a
  parameter, e.g *condense,_* will replace spaces with underscores. **Parameters should not contain spaces** unless you
  want the spaces in the value passed in to be replaced with those spaces in the parameter
- **skipwords**: filters out common words like 'of', 'the', ...
- **select**: selects words from the value passed in. The format is *select,start,number* (1-based), so *select,1,4*
  would select the first four words. It is important to note that `select' works only on values that have the words
  separated by whitespace, so the caveat below applies.
- **ascii**: removes all non-ascii characters
- **fold**: tries to replace diacritics with ascii look-alikes.
- **capitalize**: uppercases the first letter of each word

*Usage note*: the functions *skipwords*, *capitalize* and *select* rely on whitespaces for word handling. The JabRef functions strip
whitespace and thereby make these filter functions sort of useless. You will in general want to use the fields from the
table above, which give you the values from Zotero without any changes.

Example: mimicking zotero's original key generation, but replacing underscores with points (e.g. because LaTeX may choke
on underscores):

Given authors and titles

- Mercier (2013) The function of reasoning [...]
- de Groot & van Hell (2005) Handbook of Bilingualism [...]

"\[author\].\[year\].\[Title:skipwords:select,1,1\]" results in

- "Mercier.2013.function" and
- "deGroot.2005.Handbook"

Note that when the word from the `Title` field that ends up at the beginning after the *skipwords* treatment is a
lowercase word, it remains just that. You can change that with the `capitalize' function if so desired.

# Duplicate keys

In case you have ambiguous keys (both resolve to Smith2013 for example), drag and drop won't yield the same keys
as export (which does disambiguate them). You will have to either:
* Set an explicit cite key for at least one of them, or
* Configure your generator to generate non-ambigous keys (see above)
* Disable conflict resolution in the preferences. If you disable this (it's enabled by default), BBT will not add
  postfixes to your keys on generation to disambiguate them. This makes the keys more stable, but you'll have to keep a
  keen eye on key conflicts yourself. BibLaTeX will report them, but they're not fatal errors, and they're not always
  easy to spot in the compilation log

## <a name="stable-keys"></a>Generation of stable keys and syncing

**None of this applied to you unless you sync with the Zotero servers**

Better BibTeX versions after 0.5.46 generate stable citation keys across your entire library. Quite a bit of trickery
is involved in doing this, and some of this trickery could cause an undue burden on the Zotero sync infrastructure.
Because of this, you will be required to sync your library every 1000 or so item changes -- and a citekey generation
*counts as an item change*. You could be confronted with an error message during export using Better Bib(La)TeX (only!
other translators are not affected!) saying you need to sync (in fact you most likely ended up here because of that
message). At this point you will not be able to export using Better BibTeX until you have synced or have disabled sync.
I am terribly sorry having to do this, but not doing this would risk sync being permanently impossible, as the Zotero
server will kick you out if a sync takes too long. I realize this hack is incredibly inconvenient, but it's for your own
safety. If you have auto-sync enabled (which the Zotero team highly recommends) you will likely never trigger this
failsafe.

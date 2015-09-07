Please have a look at the [documentation](https://zotplus.github.io/better-bibtex/export.html).

For BibTeX only, on `webpage` entries, add a note for the last accessed date, and a `\url` tag within the `howpublished` field:
```js
if (this.item.itemType === 'webpage' && Translator.BetterBibTeX) {
    if (this.has.urldate) {
      this.add({ name: 'note', value: "(accessed " + this.has.urldate.value + ")" });
    }
    if (this.has.url) {
      this.add({ name: 'howpublished', bibtex: "{\\url{" + this.enc_verbatim({value: this.has.url.value}) + "}}" });
    }
  }
```
Note: using `bibtex:`, `this.has.url.value` does not take into account the `fancyURLs` setting.

The following script does:
```js
if (this.item.itemType === 'webpage' && Translator.BetterBibTeX) {
    if (this.has.urldate) {
      this.add({ name: 'note', value: "(accessed " + this.has.urldate.value + ")" });
    }
    if (this.has.url) {
      this.add({name: 'howpublished', value: this.has.url.value, enc: 'url'});
    }
  }
```
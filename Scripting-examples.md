Please have a look at the [documentation](https://zotplus.github.io/better-bibtex/scripting.html).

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
Note: encoding `this.has.url.value` this way does not take into account the `Translator.fancyURLs` setting.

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

If you want to retain commas in your keywords (e.g. for chemical elements) and separate with a comma-space, you could do:

```js
this.add({ name: 'keywords', replace: true, value: this.item.tags, sep: ', ' });
```

as the default encoder knows what to do with arrays, if you give it a separator.

# Bible Request Parameter definitions for each type of method in the Bible Service. 

<dl>

<dd></dd>
<dt><a href="#BiblesRequestParam">BiblesRequestParam</a></dt>
<dd></dd>
<dt><a href="#BooksRequestParam">BooksRequestParam</a></dt>
<dd></dd>
<dt><a href="#BookRequestParam">BookRequestParam</a></dt>
<dd></dd>
<dt><a href="#ChaptersRequestParam">ChaptersRequestParam</a></dt>
<dd></dd>
<dt><a href="#ChapterRequestParam">ChapterRequestParam</a></dt>
<dd></dd>
<dt><a href="#PassageRequestParam">PassageRequestParam</a></dt>
<dd></dd>
<dt><a href="#VerseRequestParam">VerseRequestParam</a></dt>
</dl>

<a name="BiblesRequestParam"></a>

## BiblesRequestParam
used for `getBibles()`

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| language | <code>string</code> | ISO 639-3 three digit language code used to filter results |
| abbreviation | <code>string</code> | Bible abbreviation to search for |
| name | <code>string</code> | Bible name to search for |
| ids | <code>Array.&lt;string&gt;</code> | Comma separated list of Bible Ids to return |

<a name="BooksRequestParam"></a>

## BooksRequestParam
used for `.getBooks()`

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | id of the Bible whose book to fetch |
| [includeChapters] | <code>boolean</code> | <code>false</code> | An array of chapter summaries should be in the results. |
| [includeChaptersAndSections] | <code>boolean</code> | <code>false</code> | Arrays of chapter summaries and sections should be in the results |

<a name="BookRequestParam"></a>

## BookRequestParam
use for `getBook()`

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | id of the Bible whose book to fetch |
| bookId | <code>string</code> |  | id of the book to fetch (e.g. GEN) |
| [includeChapters] | <code>boolean</code> | <code>false</code> | Array of chapter summaries should be in the results. |

<a name="ChaptersRequestParam"></a>

## ChaptersRequestParam
use for `getChaptersFromBook()`

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | id of the Bible whose book to fetch |
| chapterId | <code>string</code> |  | id of the chapter to fetch (e.g. GEN.1) |
| [includeChapters] | <code>boolean</code> | <code>false</code> | An array of chapter summaries should be in the results. |

<a name="ChapterRequestParam"></a>

## ChapterRequestParam
use for `getChapter()`

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | id of the Bible whose book to fetch |
| chapterId | <code>string</code> |  | id of the chapter to fetch (e.g. GEN.1) |
| [contentType] | <code>string</code> |  | html, json, text |
| [includeNotes] | <code>boolean</code> |  | include footnotes in content |
| [includeTitles] | <code>boolean</code> |  | include footnotes in content |
| [includeChapterNumbers] | <code>boolean</code> |  | include chapter numbers in content |
| [includeVerseNumbers] | <code>boolean</code> |  | include verse numbers in content |
| [includeVerseSpans] | <code>boolean</code> |  | include spans that wrap verse numbers and verse text for bible content |
| [parallels] | <code>Array.&lt;string&gt;</code> |  | comma separated list of bibleIds |
| [includeChapters] | <code>boolean</code> | <code>false</code> | Boolean indicating if an array of chapter summaries should be in the results. |

<a name="PassageRequestParam"></a>

## PassageRequestParam
use for `getPassage()`

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | id of the Bible whose book to fetch |
| passageId | <code>string</code> |  | id of the passage to fetch (e.g. GEN.1.1-GEN.2.20) |
| [contentType] | <code>string</code> | <code>&quot;html&quot;</code> | html, json, text |
| [includeNotes] | <code>boolean</code> |  | include footnotes in content |
| [includeTitles] | <code>boolean</code> | <code>true</code> | include footnotes in content |
| [includeChapterNumbers] | <code>boolean</code> | <code>false</code> | include chapter numbers in content |
| [includeVerseNumbers] | <code>boolean</code> | <code>false</code> | include verse numbers in content |
| [includeVerseSpans] | <code>boolean</code> | <code>false</code> | include spans that wrap verse numbers and verse text for bible content |
| [parallels] | <code>Array.&lt;string&gt;</code> |  | comma separated list of bibleIds |
| [useOrgId] | <code>boolean</code> | <code>false</code> | Use the supplied id(s) to match the verseOrgId instead of verseId. |

<a name="VerseRequestParam"></a>

## VerseRequestParam
use for `getVerse()`

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | id of the Bible whose book to fetch |
| verseId | <code>string</code> |  | id of the verse to fetch (e.g. GEN.1.1) |
| [contentType] | <code>string</code> | <code>&quot;html&quot;</code> | html, json, text |
| [includeNotes] | <code>boolean</code> |  | include footnotes in content |
| [includeTitles] | <code>boolean</code> | <code>true</code> | include footnotes in content |
| [includeChapterNumbers] | <code>boolean</code> | <code>false</code> | include chapter numbers in content |
| [includeVerseNumbers] | <code>boolean</code> | <code>false</code> | include verse numbers in content |
| [includeVerseSpans] | <code>boolean</code> | <code>false</code> | include spans that wrap verse numbers and verse text for bible content |
| [parallels] | <code>Array.&lt;string&gt;</code> |  | comma separated list of bibleIds |
| [useOrgId] | <code>boolean</code> | <code>false</code> | Use the supplied id(s) to match the verseOrgId instead of verseId. |
| previous | <code>object</code> | verse number and ID of the previous verse in the book |
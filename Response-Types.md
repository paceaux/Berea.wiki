## Responses the bibleService can return

<dl>

<dt><a href="#BibleResponse">BibleResponse</a></dt>
<dd></dd>
<dt><a href="#BookResponse">BookResponse</a></dt>
<dd></dd>
<dt><a href="#ChapterSummaryResponse">ChapterSummaryResponse</a></dt>
<dd></dd>
<dt><a href="#ChapterResponse">ChapterResponse</a></dt>
<dd></dd>
<dt><a href="#VerseSummaryResponse">VerseSummaryResponse</a></dt>
<dd></dd>
<dt><a href="#PassageResponse">PassageResponse</a></dt>
<dd></dd>
<dt><a href="#VerseResponse">VerseResponse</a></dt>
<dd></dd>
</dl>


<a name="BibleResponse"></a>

## BibleResponse
**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | unique identifier of the bible |
| dblId | <code>string</code> | not sure. Similar to id, but without trailing -01 |
| abbreviation | <code>string</code> | 3-letter common abbreviation (e.g. ASV, KJV, NIV) |
| abbreviationLocal | <code>string</code> | localized abbreviation |
| copyright | <code>string</code> | copyright notice |
| language | <code>object</code> | ISO language |
| countries | <code>Array.&lt;object&gt;</code> | countries bible was published for |
| name | <code>string</code> | name of bible |
| nameLocal | <code>string</code> | localized (translated) name |
| description | <code>string</code> | Summary of the bible |
| descriptionLocal | <code>string</code> | localized (Translated) summary |
| info | <code>string</code> | metadata |
| type | <code>string</code> | kind of bible |
| updatedAt | <code>Date</code> | last time content was updated |
| relatedDbl | <code>string</code> | not sure |
| audioBibles | <code>Array.&lt;object&gt;</code> | audio versions of this bible |

<a name="BookResponse"></a>

## BookResponse
**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | 3-letter identifier of the book |
| bibleId | <code>string</code> | id of the bible |
| abbreviation | <code>string</code> | user readable abbreviation |
| name | <code>string</code> | name of the book |
| nameLong | <code>string</code> | extended name |
| chapters | [<code>Array.&lt;ChapterSummaryResponse&gt;</code>](#ChapterSummaryResponse) | Small details of the chapters within the book |

<a name="ChapterSummaryResponse"></a>

## ChapterSummaryResponse
**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | 3-letter identifier for book and integer (e.g. GEN.1) |
| bibleId | <code>string</code> | id of the containing bible |
| number | <code>string</code> | integer; chapter number |
| bookId | <code>string</code> | 3-letter identifier for book |
| content | <code>string</code> | text |
| reference | <code>string</code> | reader friendly version (e.g. Genesis 1) |

<a name="ChapterResponse"></a>

## ChapterResponse
**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | 3-letter identifier for book and integer (e.g. GEN.1) |
| bibleId | <code>string</code> | id of the containing bible |
| number | <code>string</code> | integer; chapter number |
| bookId | <code>string</code> | 3-letter identifier for book |
| content | <code>string</code> | text |
| reference | <code>string</code> | reader friendly version (e.g. Genesis 1) |
| verseCount | <code>number</code> | quantity of verses |
| copyright | <code>string</code> | copyright information |
| next | <code>object</code> | chapter number and ID of the next chapter in the book |
| previous | <code>object</code> | chapter number and ID of the previous chapter in the book |

<a name="VerseSummaryResponse"></a>

## VerseSummaryResponse
**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | 3-letter identifier for book and integer (e.g. GEN.1.1) |
| bibleId | <code>string</code> | id of the containing bible |
| bookId | <code>string</code> | 3-letter identifier for book |
| chapterId | <code>string</code> | 3-letter book name with chapter number (e.g. GEN.1) |
| orgId | <code>string</code> | no idea |
| reference | <code>string</code> | reader friendly version (e.g. Genesis 1.1) |

<a name="PassageResponse"></a>

## PassageResponse
**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | 3-letter identifier for book and integer (e.g. GEN.1.1-GEN.2.1) |
| bibleId | <code>string</code> | id of the containing bible |
| orgId | <code>string</code> | no idea |
| reference | <code>string</code> | reader friendly version (e.g. Genesis 1:1-21) |
| content | <code>string</code> | text content |
| verseCount | <code>number</code> | quantity of verses |
| copyright | <code>string</code> | copyright information |

<a name="VerseResponse"></a>

## VerseResponse
**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | 3-letter identifier for book and integer (e.g. GEN.1) |
| bibleId | <code>string</code> | id of the containing bible |
| bookId | <code>string</code> | 3-letter identifier for book |
| chapterId | <code>string</code> | 3-letter book name with chapter number (e.g. GEN.1) |
| orgId | <code>string</code> | no idea |
| content | <code>string</code> | text content |
| reference | <code>string</code> | reader friendly version (e.g. Genesis 1:1) |
| verseCount | <code>number</code> | quantity of verses |
| copyright | <code>string</code> | copyright information |
| next | <code>object</code> | verse number and ID of the next verse in the book |
| previous | <code>object</code> | verse number and ID of the previous verse in the book |
| previous | <code>object</code> | verse number and ID of the previous verse in the book |
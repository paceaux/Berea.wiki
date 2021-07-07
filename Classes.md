The Bible Classes are not required. They're just an ORM-style convenience for working with data. 


<dl>
<dt><a href="#Entity">Entity</a></dt>
<dd></dd>
<dt><a href="#BibleEntity">BibleEntity</a></dt>
<dd></dd>
<dt><a href="#Bible">Bible</a></dt>
<dd></dd>
</dl>

## Typedefs

<a name="Entity"></a>

## Entity
**Kind**: global class
<a name="new_Entity_new"></a>

### new Entity(data, bibleService)

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> \| <code>string</code> | <p>full data object returned from api, or the id of a bible</p> |
| bibleService | <code>BibleService</code> \| <code>string</code> | <p>the BibleService, or the apikey that could be used to instantiate a service</p> |

<a name="BibleEntity"></a>

## BibleEntity
**Kind**: global class

* [BibleEntity](#BibleEntity)
    * [new BibleEntity(data, bible)](#new_BibleEntity_new)
    * [.bible](#BibleEntity+bible) : [<code>Bible</code>](#Bible)

<a name="new_BibleEntity_new"></a>

### new BibleEntity(data, bible)

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | <p>Some sort of response data</p> |
| bible | [<code>Bible</code>](#Bible) | <p>A Bible object</p> |

<a name="BibleEntity+bible"></a>

### bibleEntity.bible : [<code>Bible</code>](#Bible)
**Kind**: instance property of [<code>BibleEntity</code>](#BibleEntity)
**Access**: public
<a name="Bible"></a>

## Bible : <code>undefined</code>
**Kind**: global typedef

<a name="Bible"></a>

## Bible : <code>undefined</code>
**Kind**: global typedef

* [Bible](#Bible) : <code>undefined</code>
    * [.books](#Bible+books) : <code>Array.&lt;Book&gt;</code>
    * [.refreshData()](#Bible+refreshData)
    * [.getBooks(params)](#Bible+getBooks) ⇒ <code>Promise.&lt;Array.&lt;Book&gt;&gt;</code>
    * [.prepareRequest(params, requestId)](#Bible+prepareRequest) ⇒ <code>object</code>
    * [.getBook(params)](#Bible+getBook) ⇒ <code>Promise.&lt;Book&gt;</code>
    * [.getChapter(params)](#Bible+getChapter) ⇒ <code>Promise.&lt;Chapter&gt;</code>
    * [.getPassage(params)](#Bible+getPassage) ⇒ <code>Promise.&lt;Passage&gt;</code>
    * [.getVerse(params)](#Bible+getVerse) ⇒ <code>Promise.&lt;Verse&gt;</code>

<a name="Bible+books"></a>

### bible.books : <code>Array.&lt;Book&gt;</code>
<p>All books in the bible. populated after running refreshData()</p>

**Kind**: instance property of [<code>Bible</code>](#Bible)
**Access**: public
<a name="Bible+refreshData"></a>

### bible.refreshData()
<p>Retrieves data from API and populates data property and books property.</p>

**Kind**: instance method of [<code>Bible</code>](#Bible)
<a name="Bible+getBooks"></a>

### bible.getBooks(params) ⇒ <code>Promise.&lt;Array.&lt;Book&gt;&gt;</code>
<p>Gets all of the books associated with the Bible</p>

**Kind**: instance method of [<code>Bible</code>](#Bible)
**Returns**: <code>Promise.&lt;Array.&lt;Book&gt;&gt;</code> - <p>Shallow copies of books</p>

| Param | Type | Description |
| --- | --- | --- |
| params | [<code>BooksRequestParam</code>](#BooksRequestParam) | <p>parameters for retrieving books</p> |

<a name="Bible+prepareRequest"></a>

### bible.prepareRequest(params, requestId) ⇒ <code>object</code>
<p>formats a request object so it to have the bible's id as id</p>

**Kind**: instance method of [<code>Bible</code>](#Bible)
**Returns**: <code>object</code> - <p>request object with bibleId as id</p>

| Param | Type | Description |
| --- | --- | --- |
| params | <code>object</code> | <p>parameters to submit to a request</p> |
| requestId | <code>string</code> | <p>dude idk</p> |

<a name="Bible+getBook"></a>

### bible.getBook(params) ⇒ <code>Promise.&lt;Book&gt;</code>
<p>Gets a book from the Bible</p>

**Kind**: instance method of [<code>Bible</code>](#Bible)
**Returns**: <code>Promise.&lt;Book&gt;</code> - <p>Data for book of the bible</p>

| Param | Type | Description |
| --- | --- | --- |
| params | [<code>BookRequestParam</code>](#BookRequestParam) \| <code>string</code> | <p>either an object with id or bookId, or a string that is the bookId</p> |

<a name="Bible+getChapter"></a>

### bible.getChapter(params) ⇒ <code>Promise.&lt;Chapter&gt;</code>
<p>Gets a chapter by Id from the Bible</p>

**Kind**: instance method of [<code>Bible</code>](#Bible)
**Returns**: <code>Promise.&lt;Chapter&gt;</code> - <p>fully-populated chapter object</p>

| Param | Type | Description |
| --- | --- | --- |
| params | [<code>ChapterRequestParam</code>](#ChapterRequestParam) \| <code>string</code> | <p>options to pass into request</p> |

<a name="Bible+getPassage"></a>

### bible.getPassage(params) ⇒ <code>Promise.&lt;Passage&gt;</code>
<p>Gets a passage (range of verses)</p>

**Kind**: instance method of [<code>Bible</code>](#Bible)
**Returns**: <code>Promise.&lt;Passage&gt;</code> - <p>fully-populated chapter object</p>

| Param | Type | Description |
| --- | --- | --- |
| params | [<code>PassageRequestParam</code>](#PassageRequestParam) \| <code>string</code> | <p>options to pass into request</p> |

<a name="Bible+getVerse"></a>

### bible.getVerse(params) ⇒ <code>Promise.&lt;Verse&gt;</code>
<p>Gets a verse by Id from the Bible</p>

**Kind**: instance method of [<code>Bible</code>](#Bible)
**Returns**: <code>Promise.&lt;Verse&gt;</code> - <p>fully-populated verse object</p>

| Param | Type | Description |
| --- | --- | --- |
| params | [<code>VerseRequestParam</code>](#VerseRequestParam) \| <code>string</code> | <p>options to pass into request</p> |
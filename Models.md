The Bible Classes are not required. They're just an ORM-style convenience for working with data. 


<dl>
<dt><a href="#Entity">Entity</a></dt>
<dd></dd>
<dt><a href="#BibleEntity">BibleEntity</a></dt>
<dd></dd>
<dt><a href="#Bible">Bible</a></dt>
<dd></dd>
<dt><a href="#Book">Book</a></dt>
<dd></dd>
<dt><a href="#Chapter">Chapter</a></dt>
<dd></dd>
<dt><a href="#Verse">Verse</a></dt>
<dd></dd>
<dt><a href="#Passage">Passage</a></dt>
<dd></dd>
</dl>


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


<a name="Book"></a>

## Book ⇐ <code>BibleEntity</code>
**Kind**: global class
**Extends**: <code>BibleEntity</code>

* [Book](#Book) ⇐ <code>BibleEntity</code>
    * [new Book()](#new_Book_new)
    * [.chapters](#Book+chapters) : <code>Array.&lt;Chapter&gt;</code>
    * [.name](#Book+name) : <code>string</code>
    * [.longName](#Book+longName) : <code>string</code>
    * [.abbreviation](#Book+abbreviation) : <code>string</code>
    * [.refreshData()](#Book+refreshData) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.getChapters([params])](#Book+getChapters) ⇒ <code>Promise.&lt;Array.&lt;Chapter&gt;&gt;</code>

<a name="new_Book_new"></a>

### new Book()
<p>Book of a Bible</p>

<a name="Book+chapters"></a>

### book.chapters : <code>Array.&lt;Chapter&gt;</code>
<p>All chapters in the book. populated after running refreshData()</p>

**Kind**: instance property of [<code>Book</code>](#Book)
**Access**: public
<a name="Book+name"></a>

### book.name : <code>string</code>
<p>Name of the book</p>

**Kind**: instance property of [<code>Book</code>](#Book)
<a name="Book+longName"></a>

### book.longName : <code>string</code>
<p>Full name (or short description)</p>

**Kind**: instance property of [<code>Book</code>](#Book)
<a name="Book+abbreviation"></a>

### book.abbreviation : <code>string</code>
<p>Abbreviation used by the API</p>

**Kind**: instance property of [<code>Book</code>](#Book)
<a name="Book+refreshData"></a>

### book.refreshData() ⇒ <code>Promise.&lt;void&gt;</code>
<p>Populates data if constructed with a string, or retrieves data not present at instantiation
This will load the chapters property with chapters</p>

**Kind**: instance method of [<code>Book</code>](#Book)
<a name="Book+getChapters"></a>

### book.getChapters([params]) ⇒ <code>Promise.&lt;Array.&lt;Chapter&gt;&gt;</code>
<p>Retrieves all chapters for this book</p>

**Kind**: instance method of [<code>Book</code>](#Book)
**Returns**: <code>Promise.&lt;Array.&lt;Chapter&gt;&gt;</code> - <p>an array of chapters in the book</p>

| Param | Type | Description |
| --- | --- | --- |
| [params] | <code>ChapterRequestParam</code> | <p>request parameters</p> |

<a name="BookResponse"></a>

## BookResponse : [<code>BookResponse</code>](https://github.com/paceaux/BibleApi/wiki/Response-Types#BookResponse)
**Kind**: global typedef

<a name="Chapter"></a>

## Chapter ⇐ <code>BibleEntity</code>
**Kind**: global class
**Extends**: <code>BibleEntity</code>

* [Chapter](#Chapter) ⇐ <code>BibleEntity</code>
    * [new Chapter()](#new_Chapter_new)
    * [.name](#Chapter+name) : <code>string</code> \| <code>undefined</code>
    * [.bookId](#Chapter+bookId) : <code>string</code>
    * [.number](#Chapter+number) : <code>number</code>
    * [.content](#Chapter+content) : <code>string</code>
    * [.verseCount](#Chapter+verseCount) : <code>number</code>
    * [.verseList](#Chapter+verseList) : <code>Array.&lt;string&gt;</code>
    * [.previousChapter](#Chapter+previousChapter) : [<code>Chapter</code>](#Chapter) \| <code>null</code>
    * [.nextChapter](#Chapter+nextChapter) : [<code>Chapter</code>](#Chapter) \| <code>null</code>
    * [.getPrevious()](#Chapter+getPrevious) ⇒ [<code>Chapter</code>](#Chapter) \| <code>null</code>
    * [.getNext()](#Chapter+getNext) ⇒ [<code>Chapter</code>](#Chapter) \| <code>null</code>
    * [.refreshData()](#Chapter+refreshData) ⇒ <code>Promise.&lt;void&gt;</code>

<a name="new_Chapter_new"></a>

### new Chapter()
<p>Chapter of a Book</p>

<a name="Chapter+name"></a>

### chapter.name : <code>string</code> \| <code>undefined</code>
<p>Name of book and chapter, or undefined if data not refreshed</p>

**Kind**: instance property of [<code>Chapter</code>](#Chapter)
<a name="Chapter+bookId"></a>

### chapter.bookId : <code>string</code>
<p>id for the book which contains this chapter</p>

**Kind**: instance property of [<code>Chapter</code>](#Chapter)
<a name="Chapter+number"></a>

### chapter.number : <code>number</code>
<p>chapter number. Intros will return 0</p>

**Kind**: instance property of [<code>Chapter</code>](#Chapter)
<a name="Chapter+content"></a>

### chapter.content : <code>string</code>
<p>Trimmed raw content from API if data has been refreshed or loaded</p>

**Kind**: instance property of [<code>Chapter</code>](#Chapter)
<a name="Chapter+verseCount"></a>

### chapter.verseCount : <code>number</code>
<p>number of verses in the chapter or 0 if data has not been refreshed or loaded</p>

**Kind**: instance property of [<code>Chapter</code>](#Chapter)
<a name="Chapter+verseList"></a>

### chapter.verseList : <code>Array.&lt;string&gt;</code>
<p>Array of verses if data has been refreshed or loaded</p>

**Kind**: instance property of [<code>Chapter</code>](#Chapter)
<a name="Chapter+previousChapter"></a>

### chapter.previousChapter : [<code>Chapter</code>](#Chapter) \| <code>null</code>
<p>The previous chapter in the book, or null if data is not refreshed/loaded</p>

**Kind**: instance property of [<code>Chapter</code>](#Chapter)
<a name="Chapter+nextChapter"></a>

### chapter.nextChapter : [<code>Chapter</code>](#Chapter) \| <code>null</code>
<p>The next chapter in the book, or null if data is not refreshed/loaded</p>

**Kind**: instance property of [<code>Chapter</code>](#Chapter)
<a name="Chapter+getPrevious"></a>

### chapter.getPrevious() ⇒ [<code>Chapter</code>](#Chapter) \| <code>null</code>
<p>gets previous chapter in the book</p>

**Kind**: instance method of [<code>Chapter</code>](#Chapter)
**Returns**: [<code>Chapter</code>](#Chapter) \| <code>null</code> - <p>preceding chapter in book</p>
<a name="Chapter+getNext"></a>

### chapter.getNext() ⇒ [<code>Chapter</code>](#Chapter) \| <code>null</code>
<p>gets next chapter in the book</p>

**Kind**: instance method of [<code>Chapter</code>](#Chapter)
**Returns**: [<code>Chapter</code>](#Chapter) \| <code>null</code> - <p>succeeding chapter in book</p>
<a name="Chapter+refreshData"></a>

### chapter.refreshData() ⇒ <code>Promise.&lt;void&gt;</code>
<p>Populates data if constructed with a string, or retrieves data not present at instantiation
This will load the content, verses, and previous/nextChapters properties</p>

**Kind**: instance method of [<code>Chapter</code>](#Chapter)
<a name="ChapterResponse"></a>

## ChapterResponse : [<code>ChapterResponse</code>](https://github.com/paceaux/BibleApi/wiki/Response-Types#ChapterResponse)
**Kind**: global typedef


<a name="Verse"></a>

## Verse ⇐ <code>BibleEntity</code>
**Kind**: global class
**Extends**: <code>BibleEntity</code>

* [Verse](#Verse) ⇐ <code>BibleEntity</code>
    * [new Verse()](#new_Verse_new)
    * [.name](#Verse+name) : <code>string</code> \| <code>undefined</code>
    * [.bookId](#Verse+bookId) : <code>string</code>
    * [.chapterId](#Verse+chapterId) : <code>string</code>
    * [.number](#Verse+number) : <code>number</code>
    * [.chapter](#Verse+chapter) : <code>Chapter</code>
    * [.content](#Verse+content) : <code>string</code>
    * [.previousVerse](#Verse+previousVerse) : <code>Chapter</code> \| <code>null</code>
    * [.nextVerse](#Verse+nextVerse) : <code>Chapter</code> \| <code>null</code>
    * [.getPrevious()](#Verse+getPrevious) ⇒ [<code>Verse</code>](#Verse) \| <code>null</code>
    * [.getNext()](#Verse+getNext) ⇒ [<code>Verse</code>](#Verse) \| <code>null</code>
    * [.refreshData()](#Verse+refreshData) ⇒ <code>Promise.&lt;void&gt;</code>

<a name="new_Verse_new"></a>

### new Verse()
<p>Verse of a Chapter</p>

<a name="Verse+name"></a>

### verse.name : <code>string</code> \| <code>undefined</code>
<p>Name of book and chapter, or undefined if data not refreshed</p>

**Kind**: instance property of [<code>Verse</code>](#Verse)
<a name="Verse+bookId"></a>

### verse.bookId : <code>string</code>
<p>id for the book which contains this chapter</p>

**Kind**: instance property of [<code>Verse</code>](#Verse)
<a name="Verse+chapterId"></a>

### verse.chapterId : <code>string</code>
<p>id for the chapter which contains this chapter</p>

**Kind**: instance property of [<code>Verse</code>](#Verse)
<a name="Verse+number"></a>

### verse.number : <code>number</code>
<p>chapter number. Intros will return 0</p>

**Kind**: instance property of [<code>Verse</code>](#Verse)
<a name="Verse+chapter"></a>

### verse.chapter : <code>Chapter</code>
<p>Chapter that contains the verse</p>

**Kind**: instance property of [<code>Verse</code>](#Verse)
<a name="Verse+content"></a>

### verse.content : <code>string</code>
<p>Trimmed raw content from API if data has been refreshed or loaded</p>

**Kind**: instance property of [<code>Verse</code>](#Verse)
<a name="Verse+previousVerse"></a>

### verse.previousVerse : <code>Chapter</code> \| <code>null</code>
<p>The previous verse in the chapter, or null if data is not refreshed/loaded</p>

**Kind**: instance property of [<code>Verse</code>](#Verse)
<a name="Verse+nextVerse"></a>

### verse.nextVerse : <code>Chapter</code> \| <code>null</code>
<p>The next verse in the chapter, or null if data is not refreshed/loaded</p>

**Kind**: instance property of [<code>Verse</code>](#Verse)
<a name="Verse+getPrevious"></a>

### verse.getPrevious() ⇒ [<code>Verse</code>](#Verse) \| <code>null</code>
<p>gets previous verse in the book</p>

**Kind**: instance method of [<code>Verse</code>](#Verse)
**Returns**: [<code>Verse</code>](#Verse) \| <code>null</code> - <p>preceding verse in chapter</p>
<a name="Verse+getNext"></a>

### verse.getNext() ⇒ [<code>Verse</code>](#Verse) \| <code>null</code>
<p>gets next verse in the book</p>

**Kind**: instance method of [<code>Verse</code>](#Verse)
**Returns**: [<code>Verse</code>](#Verse) \| <code>null</code> - <p>succeeding verse in chapter</p>
<a name="Verse+refreshData"></a>

### verse.refreshData() ⇒ <code>Promise.&lt;void&gt;</code>
<p>Populates data if constructed with a string, or retrieves data not present at instantiation
This will load the content, verses, and previous/nextChapters properties</p>

**Kind**: instance method of [<code>Verse</code>](#Verse)
<a name="VerseResponse"></a>

## VerseResponse : [<code>VerseResponse</code>](https://github.com/paceaux/BibleApi/wiki/Response-Types#VerseResponse)
**Kind**: global typedef


<a name="Passage"></a>

## Passage ⇐ <code>BibleEntity</code>
**Kind**: global class
**Extends**: <code>BibleEntity</code>

* [Passage](#Passage) ⇐ <code>BibleEntity</code>
    * [new Passage()](#new_Passage_new)
    * [.name](#Passage+name) : <code>string</code> \| <code>undefined</code>
    * [.firstVerseId](#Passage+firstVerseId) : <code>string</code>
    * [.lastVerseId](#Passage+lastVerseId) : <code>string</code>
    * [.bookId](#Passage+bookId) : <code>string</code>
    * [.chapterIds](#Passage+chapterIds) : <code>Array.&lt;string&gt;</code>
    * [.chapters](#Passage+chapters) : <code>Array.&lt;string&gt;</code>
    * [.verseCount](#Passage+verseCount) : <code>number</code>
    * [.verseList](#Passage+verseList) : <code>Array.&lt;string&gt;</code>
    * [.content](#Passage+content) : <code>string</code>
    * [.refreshData()](#Passage+refreshData) ⇒ <code>Promise.&lt;void&gt;</code>

<a name="new_Passage_new"></a>

### new Passage()
<p>Passage of a Bible</p>

<a name="Passage+name"></a>

### passage.name : <code>string</code> \| <code>undefined</code>
<p>Name of book and chapter, or undefined if data not refreshed</p>

**Kind**: instance property of [<code>Passage</code>](#Passage)
<a name="Passage+firstVerseId"></a>

### passage.firstVerseId : <code>string</code>
<p>Id of the first verse in the passage</p>

**Kind**: instance property of [<code>Passage</code>](#Passage)
<a name="Passage+lastVerseId"></a>

### passage.lastVerseId : <code>string</code>
<p>Id of the last verse in the passage</p>

**Kind**: instance property of [<code>Passage</code>](#Passage)
<a name="Passage+bookId"></a>

### passage.bookId : <code>string</code>
<p>id for the book which contains this passage</p>

**Kind**: instance property of [<code>Passage</code>](#Passage)
<a name="Passage+chapterIds"></a>

### passage.chapterIds : <code>Array.&lt;string&gt;</code>
<p>ids for the chapters the passage spans</p>

**Kind**: instance property of [<code>Passage</code>](#Passage)
<a name="Passage+chapters"></a>

### passage.chapters : <code>Array.&lt;string&gt;</code>
<p>Chapters the passage spans</p>

**Kind**: instance property of [<code>Passage</code>](#Passage)
<a name="Passage+verseCount"></a>

### passage.verseCount : <code>number</code>
<p>number of verses in the chapter or 0 if data has not been refreshed or loaded</p>

**Kind**: instance property of [<code>Passage</code>](#Passage)
<a name="Passage+verseList"></a>

### passage.verseList : <code>Array.&lt;string&gt;</code>
<p>Array of verses if data has been refreshed or loaded</p>

**Kind**: instance property of [<code>Passage</code>](#Passage)
<a name="Passage+content"></a>

### passage.content : <code>string</code>
<p>Trimmed raw content from API if data has been refreshed or loaded</p>

**Kind**: instance property of [<code>Passage</code>](#Passage)
<a name="Passage+refreshData"></a>

### passage.refreshData() ⇒ <code>Promise.&lt;void&gt;</code>
<p>Populates data if constructed with a string, or retrieves data not present at instantiation
This will load the content, verses, and previous/nextChapters properties</p>

**Kind**: instance method of [<code>Passage</code>](#Passage)
<a name="PassageResponse"></a>

## PassageResponse : [<code>PassageResponse</code>](https://github.com/paceaux/BibleApi/wiki/Response-Types#PassageResponse)
**Kind**: global typedef
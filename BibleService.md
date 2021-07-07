## Creating a new Bible Service
You may want multiple services if you plan on using different versions of the api, or fetching text and audio. 

### Basic Example
```
const {BibleService} = require('bibleapi');

const service = new BibleService('someLongToken');
```

### Setting a Version
As the API itself is version controlled, the library is too. This is an optional second parameter:

```
const {BibleService} = require('bibleapi');

const service = new BibleService('someLongToken', 1);
```


### Setting the medium
The Bible API itself offers text and audio. As you may want one over the other, this is an optional third parameter. The options are `text` or `audio`. 

```
const {BibleService} = require('bibleapi');

const service = new BibleService('someLongToken', 1, 'audio');
```

<a name="BibleService"></a>

## BibleService
**Kind**: global class

* [BibleService](#BibleService)
    * [new BibleService(apikey, [version], [medium], [dependencies])](#new_BibleService_new)
    * _instance_
        * [.version](#BibleService+version) : <code>string</code>
        * [.dependencies](#BibleService+dependencies) : <code>object</code>
        * [.apikey](#BibleService+apikey) : <code>string</code>
        * [.axios](#BibleService+axios) : <code>object</code>
        * [.BibleTypes](#BibleService+BibleTypes) : <code>enum</code>
        * [.RequestParameters](#BibleService+RequestParameters) : <code>enum</code>
        * [.getBibles([request])](#BibleService+getBibles) ⇒ <code>Promise.&lt;Array.&lt;BibleResponse&gt;&gt;</code>
        * [.getBible(id)](#BibleService+getBible) ⇒ [<code>Promise.&lt;BibleResponse&gt;</code>](#BibleResponse)
        * [.getBooks(request)](#BibleService+getBooks) ⇒ <code>Promise.&lt;Array.&lt;BookResponse&gt;&gt;</code>
        * [.getBook(request, [bookIdStr])](#BibleService+getBook) ⇒ [<code>Promise.&lt;BookResponse&gt;</code>](#BookResponse)
        * [.getChaptersFromBook(request, [bookIdStr])](#BibleService+getChaptersFromBook) ⇒ <code>Promise.&lt;Array.&lt;ChapterSummaryResponse&gt;&gt;</code>
        * [.getChapter(request, chapterIdStr)](#BibleService+getChapter) ⇒ [<code>Promise.&lt;ChapterResponse&gt;</code>](#ChapterResponse)
        * [.getPassage(request, passageIdStr)](#BibleService+getPassage) ⇒ [<code>Promise.&lt;PassageResponse&gt;</code>](#PassageResponse)
        * [.getVersesFromChapter(request, [chapterIdStr])](#BibleService+getVersesFromChapter) ⇒ <code>Promise.&lt;Array.&lt;ChapterResponse&gt;&gt;</code>
        * [.getVerse(request, [verseIdStr])](#BibleService+getVerse) ⇒ <code>Promise.&lt;Array.&lt;VerseResponse&gt;&gt;</code>
    * _static_
        * [.getAxiosInstance(dependencies, apiKey, version)](#BibleService.getAxiosInstance) ⇒ <code>object</code>
        * [.hyphenateParameters(params)](#BibleService.hyphenateParameters) ⇒ <code>object</code>
        * [.getRoutesAndParamFromRequest(request)](#BibleService.getRoutesAndParamFromRequest) ⇒ [<code>ParsedApiRequest</code>](#ParsedApiRequest)

<a name="new_BibleService_new"></a>

### new BibleService(apikey, [version], [medium], [dependencies])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| apikey | <code>string</code> |  | api key needed |
| [version] | <code>number</code> \| <code>string</code> | <code>1</code> | version of api |
| [medium] | <code>BibleTypes</code> | <code>&#x27;text&#x27;</code> | audio or text bible |
| [dependencies] | <code>object</code> | <code>{Axios}</code> | axios library |

<a name="BibleService+version"></a>

### bibleService.version : <code>string</code>
**Kind**: instance property of [<code>BibleService</code>](#BibleService)
**Access**: public
<a name="BibleService+dependencies"></a>

### bibleService.dependencies : <code>object</code>
**Kind**: instance property of [<code>BibleService</code>](#BibleService)
**Access**: public
<a name="BibleService+apikey"></a>

### bibleService.apikey : <code>string</code>
**Kind**: instance property of [<code>BibleService</code>](#BibleService)
**Access**: public
<a name="BibleService+axios"></a>

### bibleService.axios : <code>object</code>
**Kind**: instance property of [<code>BibleService</code>](#BibleService)
**Access**: public
<a name="BibleService+BibleTypes"></a>

### bibleService.BibleTypes : <code>enum</code>
enum for kinds of media for the bible (text or audio)

**Kind**: instance enum of [<code>BibleService</code>](#BibleService)
**Read only**: true
<a name="BibleService+RequestParameters"></a>

### bibleService.RequestParameters : <code>enum</code>
enum for all the parameters that can be submitted through any of the service methods

**Kind**: instance enum of [<code>BibleService</code>](#BibleService)
**Read only**: true
<a name="BibleService+getBibles"></a>

### bibleService.getBibles([request]) ⇒ <code>Promise.&lt;Array.&lt;BibleResponse&gt;&gt;</code>
**Kind**: instance method of [<code>BibleService</code>](#BibleService)
**Returns**: <code>Promise.&lt;Array.&lt;BibleResponse&gt;&gt;</code> - An array of bibles

| Param | Type | Description |
| --- | --- | --- |
| [request] | [<code>BiblesRequestParam</code>](#BiblesRequestParam) | options to send |

<a name="BibleService+getBible"></a>

### bibleService.getBible(id) ⇒ [<code>Promise.&lt;BibleResponse&gt;</code>](#BibleResponse)
**Kind**: instance method of [<code>BibleService</code>](#BibleService)
**Returns**: [<code>Promise.&lt;BibleResponse&gt;</code>](#BibleResponse) - Bible data

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | Gets Bible by Id |

<a name="BibleService+getBooks"></a>

### bibleService.getBooks(request) ⇒ <code>Promise.&lt;Array.&lt;BookResponse&gt;&gt;</code>
**Kind**: instance method of [<code>BibleService</code>](#BibleService)
**Returns**: <code>Promise.&lt;Array.&lt;BookResponse&gt;&gt;</code> - an array of bookdata

| Param | Type | Description |
| --- | --- | --- |
| request | [<code>BooksRequestParam</code>](#BooksRequestParam) \| <code>string</code> | id of the bible or object containing id and parameters |

<a name="BibleService+getBook"></a>

### bibleService.getBook(request, [bookIdStr]) ⇒ [<code>Promise.&lt;BookResponse&gt;</code>](#BookResponse)
**Kind**: instance method of [<code>BibleService</code>](#BibleService)
**Returns**: [<code>Promise.&lt;BookResponse&gt;</code>](#BookResponse) - book data

| Param | Type | Description |
| --- | --- | --- |
| request | <code>string</code> \| [<code>BookRequestParam</code>](#BookRequestParam) | id of the bible or object containing id, bookId, and parameters |
| [bookIdStr] | <code>string</code> | id of the book to fetch. Not required if the request is an object. |

<a name="BibleService+getChaptersFromBook"></a>

### bibleService.getChaptersFromBook(request, [bookIdStr]) ⇒ <code>Promise.&lt;Array.&lt;ChapterSummaryResponse&gt;&gt;</code>
Gets chapters from a single book

**Kind**: instance method of [<code>BibleService</code>](#BibleService)
**Returns**: <code>Promise.&lt;Array.&lt;ChapterSummaryResponse&gt;&gt;</code> - Chapterdata

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| request | [<code>ChaptersRequestParam</code>](#ChaptersRequestParam) \| <code>string</code> |  | id of the bible or object containing id, bookId, and parameters |
| [bookIdStr] | <code>string</code> | <code>&quot;&#x27;&#x27;&quot;</code> | id for the book. Not needed if request is an object and has bookId |

<a name="BibleService+getChapter"></a>

### bibleService.getChapter(request, chapterIdStr) ⇒ [<code>Promise.&lt;ChapterResponse&gt;</code>](#ChapterResponse)
**Kind**: instance method of [<code>BibleService</code>](#BibleService)  
**Returns**: [<code>Promise.&lt;ChapterResponse&gt;</code>](#ChapterResponse) - The chapter

| Param | Type | Description |
| --- | --- | --- |
| request | [<code>ChapterRequestParam</code>](#ChapterRequestParam) \| <code>string</code> | options object |
| chapterIdStr | <code>string</code> | chapter id. not needed if request has chapterId |

<a name="BibleService+getPassage"></a>

### bibleService.getPassage(request, passageIdStr) ⇒ [<code>Promise.&lt;PassageResponse&gt;</code>](#PassageResponse)
**Kind**: instance method of [<code>BibleService</code>](#BibleService)
**Returns**: [<code>Promise.&lt;PassageResponse&gt;</code>](#PassageResponse) - passageData

| Param | Type | Description |
| --- | --- | --- |
| request | [<code>PassageRequestParam</code>](#PassageRequestParam) \| <code>string</code> | options or string with bible id |
| passageIdStr | <code>string</code> | id of passage (e.g. GEN.1.1-GEN.2.2) |

<a name="BibleService+getVersesFromChapter"></a>

### bibleService.getVersesFromChapter(request, [chapterIdStr]) ⇒ <code>Promise.&lt;Array.&lt;ChapterResponse&gt;&gt;</code>
Gets verses from a single chapter

**Kind**: instance method of [<code>BibleService</code>](#BibleService)
**Returns**: <code>Promise.&lt;Array.&lt;ChapterResponse&gt;&gt;</code> - chapterdata

| Param | Type | Description |
| --- | --- | --- |
| request | [<code>ChaptersRequestParam</code>](#ChaptersRequestParam) \| <code>string</code> | id of the bible or object containing id, bookId, and parameters |
| [chapterIdStr] | <code>string</code> | chapterId (e.g. GEN.1) |

<a name="BibleService+getVerse"></a>

### bibleService.getVerse(request, [verseIdStr]) ⇒ <code>Promise.&lt;Array.&lt;VerseResponse&gt;&gt;</code>
Get a verse

**Kind**: instance method of [<code>BibleService</code>](#BibleService)
**Returns**: <code>Promise.&lt;Array.&lt;VerseResponse&gt;&gt;</code> - versedata

| Param | Type | Description |
| --- | --- | --- |
| request | [<code>VerseRequestParam</code>](#VerseRequestParam) \| <code>string</code> | id of the bible or object containing id, bookId, and parameters |
| [verseIdStr] | <code>string</code> | verseId (e.g. GEN.1.1) not needed if the request parameter has verseId |

<a name="BibleService.getAxiosInstance"></a>

### BibleService.getAxiosInstance(dependencies, apiKey, version) ⇒ <code>object</code>
**Kind**: static method of [<code>BibleService</code>](#BibleService)
**Returns**: <code>object</code> - Axios instance

| Param | Type | Description |
| --- | --- | --- |
| dependencies | <code>object</code> | the dependencies object passed it, containing an Axios |
| apiKey | <code>string</code> | apikey needed for.. the api |
| version | <code>number</code> | version of the api |
